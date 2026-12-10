# Safety: blocking and reporting

A user can **block** another user, which stops all new contact between them in both directions, and **report** them to the moderators. Both are in the ⋮ menu on another user's profile and in a conversation.

[← Back to the wiki home](Polybazaar)

## The classes involved

| Class | Where | Role |
|---|---|---|
| `SafetyRepository` / `FirebaseSafetyRepository` | `safety/model` | `observeBlocked`, `block`, `unblock`, `report`. Writes are queued, so they work offline. |
| `Report`, `ReportReason`, `ReportRules` | `safety/model` | A report and its limits; the same as `validReport` in `firestore.rules`. |
| `UserMenu` / `BlockUserMenu` | `safety/ui` | The ⋮ button and its menu, with the Block / Unblock and Report dialogs. `AppNavHost` puts it on the lender profile and in the conversation (`OtherUserMenu`). |
| `BlockUserViewModel` | `safety/viewmodel` | Block or Unblock for one other user. |
| `ReportViewModel`, `ReportDialog` | `safety/` | The report dialog. |
| `BlockedUsersViewModel`, `BlockedUsersScreen` | `safety/` | **Settings → Blocked users**, each one with Unblock. |
| `BlockedCountViewModel` | `safety/viewmodel` | The count shown next to that Settings row. |
| `blockedBetween`, `users/{uid}/blocked`, `reports` in `firestore.rules` | | The server-side checks. |

## Blocking

A block is one document, `users/{blockerUid}/blocked/{blockedUid}`, with only `blockedAt` (server time). **Only the blocker can read it.** Blocking someone already blocked just stores the new time, so a double tap or a second device doesn't fail.

It works **both ways**. While either user has blocked the other, the rules (`blockedBetween`) refuse:

- a new booking request between them,
- **accepting** a request that was already waiting,
- a new conversation or a new message between them.

What was already under way carries on: an accepted booking can still be handed over, returned and reviewed.

In the app:

- **Browse and Map** leave out the listings of users I blocked (`Listing.visibleTo`), and show them again as soon as I unblock, without reloading.
- **In a conversation** with someone I blocked, the message box gives way to a notice with **Unblock**.
- **If they blocked me**, my app can't know: it can't read their blocks. When the rules refuse a message, a conversation or a booking request and nothing else explains it, the app shows `AppError.BLOCKED`, a neutral message that never says which of the two blocked the other.

Unblocking deletes the document. It needs no verified email, since it only lets the other user reach you again.

## Reporting

A report goes to `reports/{id}`:

| Field | |
|---|---|
| `reporterUid` | the writer |
| `reportedUid` | an existing user, not the reporter |
| `reason` | `SPAM`, `HARASSMENT`, `SCAM`, `INAPPROPRIATE` or `OTHER` |
| `details` | optional, at most 1000 characters once trimmed; **required** for `OTHER` |
| `conversationId` **or** `listingId` | optional: where it happened. The rules check it's a conversation between the two users, or a listing of the reported user. |
| `createdAt`, `status` | server time, and `OPEN` |

- **No client can read, change or delete a report**, the reporter included. Moderators read them in the Firebase console.
- The dialog has **"Also block"** ticked by default. The report is sent first, then the block. If the block fails, the report stays sent and the user is told (`SENT_BLOCK_FAILED`).
- A report refused later by the server reopens the dialog with the text sent and the reason.
- A user may report the same person more than once, each time with its own reason.

The `details` limit is shared with chat messages: both use `boundedText` in the rules (#661).

## Known limits

- **Moderation is by hand.** Nothing alerts the moderators to a new report, and nothing acts on it automatically.
- **A block doesn't stop what's already under way.** An accepted booking between two users who later block each other still has to be finished, and they can't message each other about it.

## Where to start when changing this

- Tests: `FirebaseSafetyRepositoryTest`, `BlockUserViewModelTest`, `BlockedUsersViewModelTest`, `ReportViewModelTest`, `ReportRulesTest`; the block and report cases in `rules-tests/firestore.test.js`.
- `ReportRules` and `validReport` must list the same reasons and limits.
- Rules are deployed by hand; see [Firestore and Storage rules](Firestore-and-Storage-rules).

Related PRs and issues: #37 (block), #642 / #655 (block rules), #643 / #656 (report rules), #644, #648, #661, #662, #663, #684, #685, #686.
