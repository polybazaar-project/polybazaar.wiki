<!-- Co-authored-by: Claude Code (Claude Opus 5.5) -->
# Offline listing drafts

A lender can create, edit, pause, resume and delete a listing with no connection. Firestore queues plain writes on its own, but it can't hold photos (they go to Storage) and it can't tell whether an offline edit is still safe to apply later. So the app keeps that work on the device itself, in an outbox, and sends it once the connection is back.

[← Back to the wiki home](Polybazaar)

## The classes involved

| Class | Package | Role |
|---|---|---|
| `PendingListingQueue` / `FilePendingListingQueue` | `listing/model` | The outbox on disk: drafts (`PendingListing`) and changes to published listings (`PendingListingChange`). |
| `ListingRepository.newListingId()` | `listing/model` | Gives the draft its Firestore id while still offline (Firestore generates ids on the device). |
| `ListingRepository.publishListing(id, listing)` | `listing/model` | Publishes a draft under that id, only if it isn't there yet. |
| `ListingRepository.applyQueuedEdit(base, edit)` | `listing/model` | Saves an offline edit only if the listing is still as it was when the edit was made. |
| `ListingFormViewModel` | `listing/viewmodel` | Offline, saves a new listing as a draft (`enqueue`) and an edit as a change (`enqueueChange` with the edit and its base). |
| `ListingDetailViewModel` | `listing/viewmodel` | Offline, queues a pause, resume or delete as a change. |
| `ListingOutboxSyncViewModel` | `listing/viewmodel` | Sends the outbox when the app starts online, when the connection returns or when a user signs in, and reports what happened (`ListingSyncNotice`). |
| `ToolboxViewModel` | `toolbox/viewmodel` | Shows the drafts and queued changes in the Toolbox, marked as waiting to sync. |

The queue lives for the whole process (it is created in `MainActivity`'s companion), because ViewModels outlive a rotated activity and must all see the same queue. The sender ViewModel is hosted by the background composable `SyncListingOutboxWhenOnline` in `AppNavHost`, so it runs whatever screen is open.

## What is kept on the device

Everything sits under `pending_listings/<listingId>/` in app storage (not the cache, which Android may clear):

- a **draft**: `draft.json` and copies of its photos, `photo_0.jpg`, `photo_1.jpg`, …
- a **change** to a published listing: `change.json`, and the new photos of an edit as `change_photo_<n>.jpg`.

Photos are **copied** into the folder. The draft must not depend on the camera file (which the form deletes) or on a gallery read grant (which expires).

Files are written aside and then renamed (or moved with `Files.move` for a change), so a crash never leaves half a file. A folder with neither `draft.json` nor `change.json` is a save that was cut short, since those files are written last; it is deleted when the app starts. Leftover edit photos that no change points to are deleted at start too.

## Publishing a draft: why the id is chosen on the device

A draft gets its id from `newListingId()` the moment it is saved, and keeps it until it is published. This is the key to never publishing a listing twice:

1. Publishing can be cut short at any point: the app closes, the connection drops, Firestore accepted the write but the device never heard back.
2. On the next try, `publishListing` first waits for any write still queued from an earlier try (`waitForPendingWrites`), then reads the document **from the server** (`Source.SERVER`; the cache may not know of a publish the device never heard back about).
3. If the document exists and belongs to the user, the draft was already published: it succeeds without writing anything. If it belongs to someone else, it fails with `PERMISSION_DENIED`.
4. Only if it doesn't exist are the photos uploaded and the document written. Photo paths are fixed by the listing id, so a retry overwrites the same files instead of piling up new ones.

Other rules the sender follows:

- Only the signed-in user's drafts are sent. Another account's drafts stay on the device until that account signs in.
- Each draft is tried **once per session** (online + signed-in user). A failed draft stays and is tried again when the connection returns or the user changes, never in a loop.
- Passes never overlap: a single `collectLatest` runs them one after the other, and going offline or signing out cancels the current pass.
- Publishing a draft has a 60 s timeout (`PUBLISH_TIMEOUT_MILLIS`, generous because it includes the photo uploads). The device can claim to be online while Firestore never answers (captive portal, very weak network); after the timeout the draft is kept and counted as failed.
- Available days already in the past are dropped before publishing.
- Every listing needs a photo now. A draft saved before that rule and without a photo would be refused forever, and the user can't open a draft to fix it, so it is removed and the user is told.

## Pause, resume, delete and edit made offline

A change to an already published listing is one `PendingListingChange` per listing. A new change is merged into the one already kept (`followedBy`):

- a later pause or resume wins over an earlier one,
- a later edit wins, but keeps the **base** of the first edit (see below),
- a delete replaces everything.

When sent, a delete is applied alone. Otherwise the edit is saved first, then the pause or resume. If the pause fails after the edit was saved, the change is kept; the next try finds the edit already saved and moves on.

Saving a pause or a delete twice changes nothing, so a change that was saved but not yet removed from the queue does no harm.

## The conflict rule for offline edits (#484)

> An offline edit is **dropped** if the listing was changed or deleted elsewhere in the meantime. Nothing is overwritten, and the user is told.

How it works: when the user saves an edit offline, the queue stores the listing as it was stored at that moment, the `base`, next to the `edit`. When the edit is sent, `applyQueuedEdit` reads the listing from the server and compares:

| Server has | Result |
|---|---|
| exactly the edit already | already saved by an earlier try, nothing written (`alreadySaved`) |
| exactly the base (pause state aside) | the edit is written, still checked against the base |
| something else | `AppError.CHANGED_ELSEWHERE`: the edit is dropped (`changesConflicted`) |
| no document | `NOT_FOUND`: the change is dropped (`changesDropped`) |

The "already saved" check comes first on purpose: an edit that changed nothing is also equal to its own base, and must not be written a second time.

Why drop and not merge? A listing has bookings and requests that depend on its days and price. Silently applying an old offline edit over a newer one could, for example, offer days that were booked meanwhile. Dropping is predictable and easy to explain to the user; they can simply edit again.

An edit without a photo (saved before photos were required) is left out, but its pause or resume is still saved (`editsWithoutPhoto`).

## What the user sees

- The Toolbox shows drafts first, and each queued change on its listing, marked as waiting to sync. A listing deleted offline is hidden.
- After each sync pass, `ListingSyncNotice` gives the counts (published, failed, saved, dropped, conflicted, without photo), shown as a notice.
- The offline banner is shown on every screen while `isOnline` is false.

## Where to start when changing this

- Tests: `ListingOutboxSyncViewModelTest`, `FilePendingListingQueueTest`, and the repository tests for `publishListing` and `applyQueuedEdit`.
- Keep the invariants: an id given on the device, a server read before writing, one try per session, and a change removed only once saved or dropped.
- Update the **Offline** section of [ARCHITECTURE.md](https://github.com/polybazaar-project/polybazaar/blob/main/ARCHITECTURE.md#offline) when the behaviour changes.

Related PRs and issues: #411, #428, #429 (drafts), #482 (pause and delete offline), #484 / #495 (edits offline).
