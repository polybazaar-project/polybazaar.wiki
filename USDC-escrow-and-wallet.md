# USDC escrow and wallet

A booking can be paid in **cash** (the default, settled outside the app) or in **USDC** through the `RentalEscrow` smart contract on Arc testnet. With USDC, the renter's money waits in the escrow during the rental and only goes to the lender, or back to the renter, once they agree or an admin decides. The app never holds a private key: every payment is signed in the user's own wallet app (MetaMask, etc.) through WalletConnect.

[← Back to the wiki home](Polybazaar)

## The pieces

| Piece | Where | Role |
|---|---|---|
| `RentalEscrow` | `contracts/src/RentalEscrow.sol` | Holds the price: `deposit` (renter), `release` (renter pays the lender), `refund` (lender pays the renter back), `resolve` (admin settles a dispute). |
| `EscrowConfig` | `booking/model` | The escrow and USDC addresses, Arc's RPC, and `IS_USDC_OFFERED`, which shows the cash / USDC choice on the request screen. |
| `WalletRepository` / `FirebaseWalletRepository` | `wallet/model` | Saves the user's wallet as `users/{uid}.walletAddress`, and refuses to change it while it is locked (see below). |
| `WalletConnection`, `AppKitSession`, `AppKitWalletConnection` | `wallet/model` | The WalletConnect session (Reown AppKit): the connected address, and `sendTransaction`. |
| `EscrowCalls` | `wallet/model` | Encodes `approve`, `deposit`, `release` and `refund` as raw EVM calls; `usdcUnits` turns a price into USDC's 6 decimals. |
| `TransactionReceipts` | `wallet/model` | Reads from Arc whether a sent transaction was mined. |
| `WalletViewModel`, `WalletScreen`, `WalletServices` | `wallet/` | The wallet screen, opened from **Settings**: connect, see the saved wallet, disconnect. |
| `EscrowPaymentViewModel`, `EscrowPayCard` | `booking/` | The **Pay** card under an accepted USDC booking: approve, deposit, then sync. |
| `EscrowSettleViewModel`, `EscrowSettleCard` | `booking/` | The answers on a funded booking, from **My bookings** and the received requests. |
| `EscrowTransactions.kt` | `booking/viewmodel` | What paying and settling share: send within a timeout, wait until mined, then `awaitEscrow`. |
| `EscrowSyncRepository` / `FirebaseEscrowSyncRepository` | `booking/model` | Calls the `syncEscrow` Cloud Function. |
| `syncEscrow` → `syncEscrowPayment` | `functions/src/escrowSync.js` | Reads the escrow onchain and writes the booking's `payment` mirror. |
| `notifyDispute`, `checkEscrowDeadlines` | `functions/src/adminNotify.js` | Tell the admins about disputes and escrows still funded too long. |
| `add-admin.js`, `resolve-dispute.js` | `functions/scripts/` | Make someone an admin; settle a dispute with the admin's key. |

## 1. Connecting a wallet

The user opens **Settings → Wallet** and picks their wallet app in AppKit's list (shown in a Material bottom sheet, since AppKit's own sheet needs a navigator our `NavHost` doesn't use). Connecting **is** saving: the connected address becomes `walletAddress` on the profile, and disconnecting removes it. The rules only accept an EVM address (`^0x[0-9a-fA-F]{40}$`).

AppKit is started the first time the wallet screen opens, not at app start, so WalletConnect only opens its network relay for users who use USDC, and never in tests.

### Why the wallet is locked

The escrow pays the wallets it recorded at the deposit, and `syncEscrow` checks them against the profiles. So `FirebaseWalletRepository` refuses to change the wallet (`WalletLockedException`) while one of the user's bookings, as renter or lender:

- has USDC in the escrow (`payment.state == FUNDED`), or
- is an accepted USDC booking with a day still to come and no payment recorded yet. The renter may already have deposited and the app been killed before the sync, and a new wallet would make that deposit impossible to find.

Both checks read from the **server**, so offline the change fails instead of guessing. The lock is in the app only; the rules don't check it. A modified client could change its wallet anyway, and `syncEscrow` would then refuse the booking's payment as a mismatch.

## 2. Requesting and paying

1. The renter picks **USDC** on the request screen. The rules require `agreedPrice` to equal the listing's current price, so the escrow asks for what the renter saw.
2. Once the lender **accepts**, the renter gets a **Pay** card under the booking.
3. `EscrowPaymentViewModel` first checks that a wallet is connected, that it's the one saved on the profile, and that the lender has a wallet too. A deposit from another wallet would lock the money with nothing to show for it.
4. The wallet sends USDC's `approve`, and the app waits until it is **mined**. Otherwise the wallet simulates the deposit, sees it revert, and refuses to send it (review of #639).
5. The wallet sends `RentalEscrow.deposit(bookingId, lender, amount)`, where the amount is the agreed price × the number of days. The app waits until it is mined, then calls `syncEscrow` a few times until the booking shows `FUNDED`. Arc mines in about a second.

Once the deposit hash is known, **Retry never sends a second deposit**: it only asks `syncEscrow` to read the escrow again.

Each step has its own error and way out on the card (`PayError`): offline, no wallet, wrong wallet, refused in the wallet, not mined, and so on.

## 3. The mirror: `payment` and `syncEscrow`

The chain is the source of truth. The booking's `payment` field (`state`, `amount`, `txHash`) is a copy that **only `syncEscrow` writes**; the rules refuse it from any client. The app calls it after each transaction it sends, and on refresh.

`syncEscrowPayment` checks, in order:

- the caller is the renter or the lender, and the booking is paid in USDC,
- an already settled escrow (`RELEASED`, `REFUNDED`) is returned as it is: it never changes again,
- a **first** deposit is only mirrored on a `CONFIRMED` booking. A request could still be withdrawn or declined, which would leave money with no booking to settle it from, so an early deposit is mirrored after the accept,
- the given `txHash` succeeded, was sent to the escrow, and is about **this** booking, so a booking can never point to someone else's payment,
- the escrow's renter, lender and amount match the booking and both profiles' wallets (`MismatchError` otherwise).

It writes in a transaction and only moves forward (`isNewer`), so two syncs at once can't put an older state over a newer one.

**Escrow key.** The contract stores each escrow under `keyOf(keccak256(booking id), renter's wallet)`, not the booking id alone. The id is public as soon as a deposit is in the mempool, so with the id alone a stranger could front-run the renter with a 1-unit deposit and block that booking for good.

## 4. During the rental

- The lender can only notify the **handover** once the booking is `FUNDED` (or already `RELEASED`): `isPaidOrCash` in the rules.
- A `FUNDED` booking **can't be cancelled**: the lender has to refund the escrow first.

## 5. Settling

Four answers on a funded booking, two per party (`EscrowAnswer`):

| Answer | Who | Moves money? | How |
|---|---|---|---|
| Satisfied | renter | yes, pays the lender | `release`, sent from the renter's wallet, then `syncEscrow` → `RELEASED` |
| Refund | lender | yes, pays the renter back | `refund`, sent from the lender's wallet, then `syncEscrow` → `REFUNDED` |
| Refund request | renter | no | `renterRefundRequested: true` on the booking, at any step |
| Satisfied | lender | no | `lenderSatisfied: true` on the booking, once the item is back |

The two that move no money are plain Firestore writes (`isEscrowAnswer` in the rules), queued offline like the rest. They are final once given. The two onchain ones go through the same send → mined → `syncEscrow` path as the deposit. A reverted transaction moved nothing, so its hash is forgotten and Retry sends it again.

## 6. Disputes and admins

When the renter asks for a refund **and** the lender says they're satisfied, the booking is **disputed** (`Booking.isDisputed`). Then:

- `onBookingUpdated` calls `notifyDispute`, which pushes a notice to every admin (`admins/{uid}`, readable by no client),
- every day at 09:00 (Zurich), `checkEscrowDeadlines` tells the admins about escrows still funded **3 days after the rental** (`SETTLE_DAYS_AFTER_RENTAL`),
- an admin decides and runs `resolve-dispute.js`, which calls `RentalEscrow.resolve` with the admin's key, then mirrors the result with `syncEscrowPayment` (`trusted`).

```sh
# once per admin (Application Default Credentials)
(cd functions && node scripts/add-admin.js <email>)

# settle a dispute: pay the lender, or refund the renter
read -s ADMIN_PRIVATE_KEY && export ADMIN_PRIVATE_KEY
(cd functions && ESCROW_ADDRESS=0x… node scripts/resolve-dispute.js <bookingId> lender|renter)
```

Never commit the admin key or leave it in the shell history.

## Configuration and deploying

- The deployed contract's address, deployment transaction, token and admin are listed in `contracts/README.md` (**Deployed on Arc testnet**). The app reads `EscrowConfig.ESCROW_ADDRESS`.
- The functions read `ESCROW_ADDRESS` (and optionally `ARC_RPC_URL`) from `functions/.env` at deploy time. Without it, `syncEscrow` refuses every call with "The escrow isn't deployed yet", and `checkEscrowDeadlines` does nothing.
- **A redeploy of the contract** means updating three places together: `contracts/README.md`, `EscrowConfig.ESCROW_ADDRESS` and the functions' `ESCROW_ADDRESS`. The token and the admin are fixed by the constructor, so changing either one is a redeploy.
- Testing by hand needs test USDC from the Circle faucet on Arc testnet (USDC is also Arc's gas token) and two wallets.

## Known limits

- **Testnet only.** Arc testnet, test USDC.
- **APK size.** AppKit adds about 27 MB to the release APK, mostly native libraries. The measurements and the alternative that was considered are in `docs/wallet-connection-options.md`.
- **Blocked addresses.** USDC's issuer can block an address. If the lender's wallet is blocked, only a refund to the renter works; if both are, the money stays in the escrow.
- **One admin key**, held by whoever runs `resolve-dispute.js`. A multisig would need a new deployment.

## Where to start when changing this

- Tests: `EscrowPaymentViewModelTest`, `EscrowSettleViewModelTest`, `WalletViewModelTest`, `FirebaseWalletRepositoryTest`, `EscrowCallsTest`; `functions/test/` for `escrow.js`, `escrowSync.js` and the admin notices; `forge test` in `contracts/`.
- Keep the **Traceability** table in `contracts/README.md` and the `@custom:app` tags in `RentalEscrow.sol` up to date in every PR that touches the escrow.
- A new rule on `payment` or the answers goes in `firestore.rules`, with tests in `rules-tests/`; see [Firestore and Storage rules](Firestore-and-Storage-rules).

Related PRs and issues: #554–#562 (escrow stories), #566–#569 (sync, answers, admins), #572 / #574 / #636 (wallet), #639 / #640 / #704 / #705 (paying), #707 / #708 (settling), #715 (USDC on requests).
