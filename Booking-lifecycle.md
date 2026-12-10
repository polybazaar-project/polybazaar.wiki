# Booking lifecycle

A booking is a renter's request for some days of a listing. The days don't need to follow each other. This page explains the states a booking goes through, who can move it, and which checks the security rules enforce on the server (the app checks the same things, but the rules are what a modified client can't skip).

[← Back to the wiki home](Polybazaar)

## Classes involved

| Class | Package | Role |
|---|---|---|
| `Booking`, `BookingStatus`, `ConfirmationAction`, `PaymentMethod` | `booking/model` | The data. |
| `BookingRepository` / `FirebaseBookingRepository` | `booking/model` | Every write on a booking. |
| `DateSelection.kt` | `booking/model` | Pure calendar logic (which days can be picked, `upcomingDays`). |
| `ConfirmationJournal` / `SharedPreferencesConfirmationJournal` | `booking/model` | Remembers handover and return confirmations until the server has them. |
| `BookingRequestViewModel` | `booking/viewmodel` | The renter picks days and sends the request. |
| `BookingViewModel` | `booking/viewmodel` | The renter's bookings. |
| `ReceivedRequestsViewModel` | `booking/viewmodel` | The lender's received requests: accept or decline. |
| `EscrowPaymentViewModel`, `EscrowPayCard` | `booking/` | The renter's **Pay** card: paying a USDC booking into the escrow. |
| `EscrowSettleViewModel`, `EscrowSettleCard` | `booking/` | The answers on a funded USDC booking, from My bookings and the received requests. |
| `EscrowSyncRepository`, `EscrowConfig` | `booking/model` | Calls the `syncEscrow` Cloud Function; where the escrow is deployed. |
| `bookings/{bookingId}` in `firestore.rules` | | The server-side checks. |

## The states

```
                  accept (lender)
   REQUESTED ──────────────────────► CONFIRMED ──► handover ──► return ──► done (reviews)
     │   │                              │
     │   │ decline (lender)             │ cancel (either party, before the handover)
     │   ▼                              ▼
     │  DECLINED                     CANCELLED
     │
     └─ withdraw (renter) → the document is deleted
```

### 1. Request (renter)

`REQUESTED`. Who: any verified user, on someone else's listing. The rules (`validBooking`) check that:

- `renterUid` is the writer, `lenderUid` is the listing's owner, and they are not the same person,
- neither user has blocked the other (`blockedBetween`), and the listing is not paused,
- every day is currently offered (`availableDates`), with no duplicates, and there are at most `maxRentalDays` of them,
- the first day is not in the past **by server time**. Rules can't loop over a list, so only `days[0]` is checked; the app always sends the days earliest first. A modified client could slip a past day in the middle (accepted limit, #346),
- `agreedCompensation` equals the item's current refund value (a service has none), so a later edit of the listing can't change what a damage claim asks,
- for USDC, `agreedPrice` equals the current price, and `payment` is absent (only the Cloud Function writes it).

Works offline: the request is queued by Firestore and sent later. A refusal arrives through `onWriteFailure`.

### 2. Withdraw (renter)

The renter takes back a request still waiting. This **deletes** the document (#400): a withdrawn request has nothing worth keeping. Only allowed while it is `REQUESTED` and its last day is not past. The lender is told through the `onBookingDeleted` Cloud Function. Because of this, only a `CONFIRMED` booking ever becomes `CANCELLED`.

### 3. Accept or decline (lender)

**Accept** (`isAccept`): `REQUESTED → CONFIRMED`, in **one transaction** that also:

- moves the booked days from the listing's `availableDates` to its `bookedDates`, so no one can request them again (#399),
- declines every other waiting request that asks for one of those days.

The rules require the days to still be offered **before** the write and gone **after** it. So two requests that share a day can never both be accepted, even when accepted at the same moment: the second one sees the day gone. Accepting also fails if the users have blocked each other since. **Accepting needs a connection** (it's a transaction); the transaction reads the request again and reports one withdrawn meanwhile as `BookingWithdrawnException`.

**Decline** (`isDecline`): `REQUESTED → DECLINED`, by the lender only, while the last day isn't past. Declining a request that is already declined is allowed (two answers at the same time must not make one fail). Saving the listing without one of a request's days also declines that request, after asking the lender (`ListingFormViewModel`).

### 4. Cancel (either party)

`CONFIRMED → CANCELLED` (`isCancel`). Either party can cancel **until the lender notifies the handover**, and only if the booking isn't finished (last day not past). The days go back to the listing (`availableDates`) in the same write. If the listing was deleted, or recreated under the same id by someone else, only the status changes.

For USDC: a `FUNDED` booking can't be cancelled; the lender must refund the escrow first.

### 5. Handover and return

Four confirmations, in this exact order (`isHandoverOrReturn`). Each party can only set **its own** step, only to `true`, and only after the previous one:

1. `lenderHandoverConfirmed`: the lender notifies the handover. For USDC, only once the escrow is `FUNDED` or `RELEASED` (`isPaidOrCash`),
2. `renterHandoverConfirmed`: the renter confirms they got it,
3. `renterReturnConfirmed`: the renter notifies the return,
4. `lenderReturnConfirmed`: the lender confirms it came back.

Instead of step 4, the lender can **report damage** (`isDamageReport`, #32): the claim and the return confirmation in one write, once, claiming exactly the `agreedCompensation`.

Confirmations are queued offline. `ConfirmationJournal` records each one until the server has it, so a confirmation made offline is recovered after the app is closed, or reported as `CONFIRMATION_NOT_SAVED` if it was lost.

### 6. Afterwards: reviews

Once the lender confirmed the return, both parties can review each other. If the lender never confirms it, the renter can review 7 days after the last booked day. See `ReviewRules` and the `reviews` rules.

## Who can do what (summary)

| Action | Renter | Lender | Needs connection | Rule |
|---|---|---|---|---|
| Request | ✅ | | no | `validBooking` |
| Withdraw a request | ✅ | | no | `allow delete` |
| Accept | | ✅ | **yes** | `isAccept` |
| Decline | | ✅ | no | `isDecline` |
| Cancel a confirmed booking | ✅ | ✅ | no | `isCancel` |
| Handover / return steps | own steps | own steps | no | `isHandoverOrReturn` |
| Damage report | | ✅ | no | `isDamageReport` |
| Escrow answer (USDC) | refund request | satisfied | no | `isEscrowAnswer` |
| Write `payment` | | | | Cloud Function `syncEscrow` only |

Only the two parties can read a booking.

## Paying in USDC

A booking can be paid in cash (default, settled outside the app) or in USDC through the `RentalEscrow` contract (`contracts/`). The renter picks USDC on the request screen, and pays from the **Pay** card once the lender accepts. The `payment` field mirrors the escrow and is written **only** by the `syncEscrow` Cloud Function after reading the chain.

For the wallet, paying, settling and disputes, see [USDC escrow and wallet](USDC-escrow-and-wallet).

## Notifications

Request, accept, decline, cancel and withdraw each send a push notification to the other party. Handover and return steps don't. See [Notifications](Notifications).

## Where to start when changing this

- A new transition needs: the repository method, the rule in `firestore.rules`, tests in `rules-tests/firestore.test.js`, and possibly a case in `functions/src/booking.js` for its notification.
- Rules are deployed by hand; see [Firestore and Storage rules](Firestore-and-Storage-rules).

Related PRs and issues: #26, #310 (requests and days), #398 (decline), #399 (booked days), #400 (withdraw), #448 (confirmation journal), #32 (damage), #554–#561 (USDC escrow), #704–#715 (paying and settling from the app).
