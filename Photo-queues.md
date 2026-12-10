<!-- Co-authored-by: Claude Code (Claude Opus 5.5) -->
# Photo queues

Photos are the one thing Firestore's offline cache can't help with: they go to Cloud Storage, which needs a connection, and a Storage upload is not queued for later. So every place where a user can take a photo offline keeps a copy on the device until it is uploaded. This page covers the two queues for **chat photos** and **listing photos**.

[← Back to the wiki home](Polybazaar)

## Shared rules

- Photos are compressed to JPEG before upload (`photo/JpegPhotoCompressor`). The Storage rules only accept images up to 10 MB (`photo.PhotoStorage` holds the shared limits).
- Copies are kept in **app storage**, not the cache: Android may clear the cache before the photo is sent.
- A file is written aside and then renamed, and the small JSON entry describing it is written **last**. At start, a folder without its entry is a save that was cut short, and it is deleted.
- Every queue has a fixed id per item, chosen on the device. Retrying with the same id is what guarantees an item is never sent twice.

## Chat photos: `PhotoOutbox`

### Classes

| Class | Package | Role |
|---|---|---|
| `PhotoOutbox` / `FilePhotoOutbox` | `chat/model` | The queue on disk: one `QueuedPhoto` per photo, under `photo_outbox/<messageId>/` (`entry.json` + `photo.jpg`). |
| `PhotoOutboxSenderViewModel` | `chat/viewmodel` | Sends the signed-in user's queued photos, from any screen. |
| `ChatRepository.sendPhoto(conversation, messageId, photo, caption)` | `chat/model` | Writes the message, then uploads the photo. Safe to call again with the same `messageId`. |
| `photoUploadScope` | `chat/viewmodel` | A process-wide coroutine scope, so leaving a conversation doesn't cancel an upload. |
| `ConversationViewModel` | `chat/viewmodel` | Shows queued photos in the conversation, with *Retry* and *Remove* when one failed. |

`FilePhotoOutbox` is created once for the whole process (`MainActivity`'s companion). The sender is hosted by `SendQueuedPhotosWhenOnline` in `AppNavHost`.

### Sending a photo online

The Storage rules only accept a chat photo once its message is on the server (they check that the message names the photo's path and that the uploader is its sender). So `sendPhoto` works in this order:

1. write the message with `photoPending = true`, and update the conversation preview,
2. upload the photo to `conversations/{conversationId}/{messageId}.jpg`,
3. mark the message `photoPending = false`.

Until step 3 the other user sees the message with its photo still loading. The Cloud Function waits for step 3 before sending the push notification, so nobody gets notified of a photo they can't open.

### Sending a photo offline

If the device is offline, the photo goes to the outbox instead: a compressed copy (a few hundred KB instead of a several-MB camera photo), the caption and the message id given by `newMessageId()`. The conversation shows it right away as waiting.

`PhotoOutboxSenderViewModel` sends the queue when the app starts online, when the connection returns, when a user signs in, and when a photo is queued while online:

- only the **signed-in user's** photos are sent; another account's stay until it signs in,
- **oldest first, one at a time**, so the order of the conversation is kept,
- `claim(messageId)` marks a photo as being sent, so it can't be sent twice at once or removed during the send,
- a sent photo is removed from the outbox.

### Retrying and giving up

| Failure | What happens |
|---|---|
| No connection (`NETWORK`) | tried again after 2 s, 5 s and 15 s (`RETRY_DELAYS_MS`, about 20 s in all), because Firestore may still be reconnecting just after the network comes back. Still failing, it stays queued and is tried again at the next reconnect or sign-in, **never in a loop** while online. |
| Signed out during the send (`UNAUTHENTICATED`) | stays queued for later, same as above. |
| Anything else (listing paused or deleted, conversation gone, unreadable photo, rules refused) | marked **failed** with its `AppError` (saved on disk) and not retried on its own. The conversation shows it as not sent; the user can **Retry** (`clearFailure`, which sends it again at once) or **Remove** it. |

Each photo is tried once per session (online + signed-in user); a retry clears it from that set so it is sent again.

Why it's never sent twice: every try reuses the same `messageId`. `sendPhoto` doesn't write a message that already exists (it waits for a write still queued on the device instead), uploads the photo only if it isn't stored yet, and then marks it uploaded. So a send cut short at any step is simply finished by the next try.

## Listing photos

Listing photos taken offline don't have their own queue: they travel with the listing.

- **While the form is open**, `PhotoStorage` / `FilePhotoStorage` (`listing/model`) keeps photos taken with the camera in app storage, one folder per form (`CREATE_FORM`, `EDIT_FORM`, and the conversation composer), so opening one form never deletes another form's photos. Gallery photos belong to the user and are never deleted.
- **When the listing is saved offline**, the photos are **copied** into the listing outbox, next to the draft or the edit (`pending_listings/<id>/photo_<n>.jpg` or `change_photo_<n>.jpg`). They are uploaded when the draft is published or the edit saved. See [Offline listing drafts](Offline-listing-drafts) for the retry rules.
- Listing photo paths are fixed by the listing id and the index (`listings/{uid}/{listingId}/images/{0..4}`), so a retry overwrites the same files rather than adding new ones. The repository keeps uploaded photos if publishing a draft fails, because a write cut short may still reach the server and point to them.

## Where to start when changing this

- Tests: `FilePhotoOutboxTest`, `PhotoOutboxSenderViewModelTest`, `FilePhotoStorageTest`, and the `FirebaseChatRepository` tests for `sendPhoto`.
- Storage paths and their rules are in `storage.rules`; see [Firestore and Storage rules](Firestore-and-Storage-rules).
- Update the **Offline** section of [ARCHITECTURE.md](https://github.com/polybazaar-project/polybazaar/blob/main/ARCHITECTURE.md#offline) when the behaviour changes.

Related PRs and issues: #279, #280 (photo messages), #372 / #431 / #432 (outbox), #471 / #658 (retry a failed photo).
