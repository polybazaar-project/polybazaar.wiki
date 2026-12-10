# Design decisions

The main design choices in PolyBazaar, and why we made them. The short list is in **Decisions** in [ARCHITECTURE.md](https://github.com/polybazaar-project/polybazaar/blob/main/ARCHITECTURE.md#decisions); this page explains the reasoning. Read the reason before changing one of them.

[← Back to the wiki home](Polybazaar)

## Architecture

**No server of our own: the security rules are the backend.** The app talks to Firestore and Storage directly. So every check that matters is done twice: in the app, for a clear error message, and in `firestore.rules` / `storage.rules`, so a modified client can't skip it. Cloud Functions only do what a client must not be trusted with: notifications, review visibility, trust summaries and the escrow mirror. → [Firestore and Storage rules](Firestore-and-Storage-rules)

**No DI framework.** `MainActivity` builds the repository implementations by hand and passes them to `AppNavHost` as interfaces; each screen's ViewModel is built there from them. All the wiring is in one place you can read, and tests pass fakes through the same parameters. Objects that must outlive a rotated activity live in `MainActivity`'s companion or `PolyBazaarApplication` (see **Wiring** in `ARCHITECTURE.md`).

**Shared fakes in `sharedTest/`.** Unit and instrumented tests use the same `FakeListingRepository`, `InMemoryBackend` and so on, so a fake fixed once is fixed everywhere (#291).

**Errors are `AppError`s, never raw exceptions.** Screens show a message from a fixed set (`AppError` → `strings.xml`), so users never see a Firebase stack message and every error can be translated and tested (#135).

## Offline

**Ids are chosen on the device.** A listing draft and a chat photo get their Firestore id before they are sent, and a review's id is fixed (`{bookingId}_{authorUid}`). A retry then writes to the same id, so nothing is ever published twice, even when the first try reached the server but the phone never heard back. → [Offline listing drafts](Offline-listing-drafts), [Photo queues](Photo-queues)

**Offline listing edits are dropped on conflict, not merged.** If the listing changed elsewhere meanwhile, the offline edit is thrown away and the user is told. A listing has bookings that depend on its days and price, and silently applying an old edit could offer days that were booked since. Dropping is predictable and easy to explain (#484).

**Our own outboxes, on top of Firestore's.** Firestore queues writes offline but can't hold photos (they go to Storage), so drafts, photo messages and profile edits keep copies in app storage (not the cache, which Android may clear) until they are sent.

## Bookings

**Withdrawing a request deletes it.** A withdrawn request has nothing worth keeping, and deleting it means only a confirmed booking is ever `CANCELLED` (#400). The lender is told through `onBookingDeleted`.

**Accepting is a transaction; everything else is queued offline.** Accepting moves the days off the listing and declines overlapping requests in one write, so two requests sharing a day can never both be accepted. That needs the server, so only accepting requires a connection. → [Booking lifecycle](Booking-lifecycle)

**The price is frozen on the booking.** `agreedCompensation` and, for USDC, `agreedPrice` are copied from the listing when the request is made, so a later edit of the listing can't change what a damage claim or the escrow asks.

## Notifications

**Data-only messages; the app writes the words.** The Cloud Functions send facts (`type`, `senderName`, `preview`…), and the app builds the text from `strings.xml`. All user-visible copy stays in one place and the app decides what a tap opens (#453).

**Devices are Firebase installation ids, not FCM tokens.** We store one document per installation id and FCM sends to it directly, which avoids keeping tokens in sync (#458).

**Functions run in `europe-west1`**, next to the Firestore database in `eur3` (#464).

## Privacy and trust

**Listing locations are snapped to a ~500 m grid**, and the rules check it. A lender's exact address stays private: the map shows an approximate area, never their door (#23, #666). Older listings on the earlier 0.02° grid are test data and are not re-snapped.

**Reviews stay hidden until both parties reviewed, or 7 days.** Nobody can write theirs in reaction to the other's. Average ratings are recomputed from all visible reviews rather than incremented, since a trigger can run twice. → [Reviews and trust summaries](Reviews-and-trust-summaries)

**A block works both ways, and you're never told who blocked whom.** Your app can't read other users' blocks, so a refusal caused by one shows a neutral message. → [Safety](Safety)

## Payments

**Cash by default; USDC through an escrow, never custody.** Users sign every payment in their own wallet; the app holds no keys. The money waits in the `RentalEscrow` contract until both sides agree or an admin decides. → [USDC escrow and wallet](USDC-escrow-and-wallet)

**The booking's `payment` is a mirror only a Cloud Function writes.** The chain is the source of truth; `syncEscrow` reads it and copies it to Firestore, so no client can mark a booking as paid.

**The escrow is keyed by booking *and* renter wallet.** With the booking id alone, anyone watching the mempool could front-run the renter's deposit and block the booking forever.

**WalletConnect inside the app (Reown AppKit), not a hosted pay page.** It gives the smoothest flow and the transaction hash comes straight back to the app, at the cost of a much larger APK. Both options were measured; see `docs/wallet-connection-options.md`.
