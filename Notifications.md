<!-- Co-authored-by: Claude Code (Claude Opus 5.5) -->
# Notifications

Users get a push notification for a new message or photo, and for every booking request, accept, decline, cancel and withdrawal. Admins are also notified of USDC escrow disputes. The phone never sends notifications to another phone: it writes to Firestore, a **Cloud Function** reacts to the write, and **Firebase Cloud Messaging (FCM)** delivers the push.

[← Back to the wiki home](Polybazaar)

## The flow

```
 phone A writes a message / booking ─► Firestore ─► Cloud Function trigger
                                                      │ reads users/{B}/devices
                                                      ▼
                                   FCM data message to B's devices
                                                      │
                                                      ▼
            phone B: PushMessagingService ─► PushNotification.parse ─► PushNotifier.show
```

## 1. Device registration ("tokens")

We don't store FCM registration tokens. Each device is identified by its **Firebase Installation ID (FID)**, which FCM can send to directly (#458). Installation ids are turned on in the manifest, so FCM calls `PushMessagingService.onRegistered(fid)` instead of the old `onNewToken`. Lint still asks for `onNewToken`, which is why it's suppressed.

| Class | Package | Role |
|---|---|---|
| `PushDeviceRepository` / `FirebasePushDeviceRepository` | `notification/model` | Stores this device as `users/{uid}/devices/{fid}` (with `updatedAt`), or removes it. |
| `AuthViewModel` | `auth/viewmodel` | Registers the device when a user signs in and unregisters it **before** signing out (only the user can remove their own device). |
| `PushMessagingService` | `notification/model` | Receives FCM events: stores a new FID, and turns each data message into a notification. |

Details worth knowing:

- `register` doesn't wait for the server. Offline, Firestore sends the write when the connection returns. A refused write is logged, since nothing else would show why a device gets no notifications.
- `unregister` **does** wait (with a timeout), because Firestore would otherwise keep the pending delete until the same user signs in again.
- The rules only let a verified user create their own device documents, with nothing but `updatedAt == request.time`. Deleting one only needs to be its owner.

## 2. The Cloud Functions

All in `functions/` (Node 22, `firebase-functions` v2), region **`europe-west1`** because the Firestore database is in `eur3` (#464), with `maxInstances: 10` to cap the cost if something loops.

| Function | Trigger | Sends |
|---|---|---|
| `onMessageCreated` | a message is created | "new message" to the other participant. Skipped while `photoPending` is true. |
| `onMessagePhotoUploaded` | a message goes from `photoPending: true` to `false` | the photo message, now that it can be downloaded. |
| `onBookingCreated` | a booking is created | "new request" to the lender. |
| `onBookingUpdated` | a booking changes | accepted / declined to the renter, cancelled to the party who **didn't** cancel (read from the trigger's auth context, since a booking has no "cancelled by" field). Also tells the admins about an escrow dispute. |
| `onBookingDeleted` | a request is withdrawn (deleted) | "request withdrawn" to the lender. |
| `checkEscrowDeadlines` | daily, 09:00 Zurich | admins: USDC escrows still funded after their deadline. |

Handover and return steps keep the same status, so they send nothing.

Code layout: `index.js` only wires the triggers. The decisions are pure functions with no Firebase in them, so they can be tested without an emulator:

- `src/booking.js`: `bookingNotice(before, after, writerUid)` decides **who** gets **which** booking notification, and `bookingPayload` builds it,
- `src/payload.js`: the message payload, the preview (cut at 100 characters and 1000 bytes, without splitting an emoji, because FCM refuses payloads over 4 KB), and which FCM errors mean a device is gone,
- `src/notify.js`: `sendToUser` reads the user's 10 most recent devices, sends one multicast, and **deletes the devices FCM reports as unregistered** (app uninstalled or data cleared).

### Why data-only messages

The functions send **data-only**, high-priority messages: just facts like `type`, `listingTitle`, `senderName`, `preview`, `recipientUid`. The app writes the actual text (#453). This keeps every user-visible word in `strings.xml`, and lets the app decide what a tap opens.

## 3. Showing a notification in the app

| Class | Package | Role |
|---|---|---|
| `PushNotification` | `notification/model` | Parses the data message; unknown types are ignored. |
| `PushNotifier` | `notification/model` | Builds and shows it on the **Messages** or **Booking updates** channel: one per conversation, one per booking. |
| `OpenConversation` | `notification/model` | The conversation open on screen right now. Its messages aren't notified. |
| `NotificationTarget`, `NotificationTap` | `notification/model` | What a tap opens, and for which user. |
| `OpenNotificationTarget` | `notification/ui` | Opens a tapped target once the session is checked, only if it's for the signed-in user. |
| `SignedInUserNotificationsEffect` | `notification/ui` | Clears the notifications of a user who signed out. |
| `NotificationPermissionPrompt` | `notification/ui` | Asks for the permission on Browse (Android 13+), once per device. |

A notification is dropped when its `recipientUid` isn't the signed-in user. Two accounts can use the same phone one after the other, and one must not see the other's messages. Channels are created at app start in `PolyBazaarApplication`, so the user can mute either one in the system settings.

## Testing

**Unit and emulator tests** (Java 21, Node 22, port 8080 free):

```sh
(cd functions && npm ci && npm test)        # all tests, starts the Firestore emulator
(cd functions && npm ci && npm run test:unit)  # only the pure ones, no emulator
```

`npm test` runs the functions against the Firestore emulator with the fake project `demo-polybazaar`, with FCM replaced by a fake. CI runs it in `.github/workflows/functions.yml`.

**App side**: `PushNotificationTest`, `PushNotifierTest` and the notification UI tests run with `./gradlew check`.

**By hand, end to end**: you need the functions deployed, and two accounts on two devices or emulators (the emulators need a Google Play image). Allow notifications on the receiving one, put the app in the background, then from the other account send a message, request a booking, accept it, and so on. If nothing arrives, check:

1. that `users/{uid}/devices` has a document for the receiving device in the Firebase console,
2. the function logs: `npx firebase-tools@15.37.0 functions:log --project polybazaar-63962` (they log failure codes, never uids or message text),
3. that the notification channel isn't muted on the phone.

## Deploying

**CI runs the tests but never deploys.** After merging a change to `functions/`, someone with owner access deploys from an up-to-date `main`, from the repo root:

```sh
(cd functions && npm ci) && npx firebase-tools@15.37.0 deploy --only functions --project polybazaar-63962
```

- The project must be on the Blaze plan.
- Use this `firebase-tools` version: the older one pinned by `rules-tests/` can't load `firebase-functions` v7.
- To deploy one function only: `--only functions:onBookingUpdated`.
- The first deploy asks for a cleanup policy for old container images; accept it.
- If you're signed in with several Google accounts, add `--account <your account>`.

The README has the other functions (reviews, trust summaries, `syncEscrow`) and the one-off backfill scripts.

Related PRs and issues: #453 (data-only), #458 (installation ids), #464 (region), #400 (withdraw), #561 (admin notifications).
