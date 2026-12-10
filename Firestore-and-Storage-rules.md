<!-- Co-authored-by: Claude Code (Claude Opus 5.5) -->
# Firestore and Storage rules

The app talks to Firestore and Storage directly from the phone, with no server in between. So the security rules are the only thing standing between a modified client and the data: **every check that matters is done twice**, once in the app (for a nice error message) and once in the rules (so it can't be skipped).

[← Back to the wiki home](Polybazaar)

## Files

| File | What |
|---|---|
| `firestore.rules` | Rules for every Firestore collection. |
| `storage.rules` | Rules for every Storage path (profile, listing and chat photos). |
| `firestore.indexes.json` | Composite indexes the app's queries need. |
| `firebase.json` | Ties them together for the Firebase CLI and the emulators. |
| `rules-tests/firestore.test.js`, `rules-tests/storage.test.js` | Tests of both rule files on the emulators. |
| `.github/workflows/rules.yml` | CI job that runs those tests when a rule file or its tests change. |

## The model

There are three ideas, and almost every rule is a mix of them.

### 1. Verified users

- `isEpfl()`: signed in with an `@epfl.ch` email. The app checks the domain at sign-up, but anyone can create a Firebase Auth account through the REST API, so the rules check it again.
- `isVerified()`: `isEpfl()` and the email is verified.

Almost everything needs `isVerified()`: reading listings, bookings, conversations, other profiles and any Storage file, and creating listings, bookings, conversations, messages, reviews and reports. The only exceptions are creating the account itself (`usernames` and your own `users/{uid}`, written at sign-up before the email is verified) and checking whether a username is free (works signed out).

### 2. Owners

`isOwner(uid)`: the writer is the user the document is about. Used for:

- your own profile (`users/{uid}`), your devices (`users/{uid}/devices`) and your blocks (`users/{uid}/blocked`),
- your listings (`ownerUid`). Only the owner edits, pauses or deletes them,
- your Storage files: `users/{uid}/profile.jpg` and `listings/{uid}/{listingId}/images/{0..4}`.

The ids that appear in a path are checked against the writer, so a user can never write under another user's uid.

### 3. Participants

A booking or a conversation has exactly two parties, the renter and the lender:

- **bookings**: only the `renterUid` and the `lenderUid` can read one, and each transition is reserved to one of them (see [Booking lifecycle](Booking-lifecycle)),
- **conversations**: the id is `listingId_renterUid`, and `participants` lists the two users so the inbox can query with `array-contains`. Only a participant can read the conversation and its messages, or send a message,
- **chat photos** in Storage: readable by the conversation's participants; uploadable only by the sender of the message that names that path, and only once (`resource == null`). The Storage rules read Firestore (`firestore.get`) to check this.

### Other patterns worth knowing

- **Blocks** (`blockedBetween`): while either user has blocked the other, new conversations, messages, booking requests and accepts between them are refused. What's already under way carries on.
- **Server time, not the phone's clock**: "today" in a rule is `request.time.toMillis() / 86400000` (an epoch day). Timestamps like `sentAt` or `blockedAt` must equal `request.time`.
- **Fields only the server writes**: `payment` on bookings, `subjectRole` and `visible` on reviews, all of `trustSummaries` and `admins`. Clients can't write them (`hasOnly` on the keys, or `allow write: if false`); the Cloud Functions use the Admin SDK, which bypasses the rules.
- **Shape checks**: `keys().hasAll([...])` + `keys().hasOnly([...])` on every create, so no extra field can sneak in. Limits match the app's `*Rules` objects (`ListingRules`, `ChatRules`, `ReportRules`, …); a comment says which.
- **Rules can't loop over a list.** For example only the first booked day is checked against today (#346). When a check is partial like this, the comment says why.
- **`getAfter`** is used when several documents are written in one batch (account + username, conversation + first message, booking accept + listing days).
- Anything not matched is refused. Storage ends with a catch-all `allow read, write: if false`.

## Running the tests

You need **Java 21** (the emulators run on the JVM), **Node 22**, and ports **8080** (Firestore) and **9199** (Storage) free.

```sh
cd rules-tests
npm ci
npm test
```

`npm test` downloads a pinned Firebase CLI (`firebase-tools@13.35.1`) if needed, starts the Firestore and Storage emulators with the fake project `demo-polybazaar`, runs both test files one after the other, and stops the emulators. Nothing touches the real project.

Tests use `@firebase/rules-unit-testing`: each one builds a context for a user (verified or not, owner or not), seeds data with the rules turned off, then asserts that a read or write succeeds (`assertSucceeds`) or fails (`assertFails`). When you add a rule, add both: the allowed case and every way it should be refused.

CI (`rules.yml`) runs the same command on every PR that touches `firestore.rules`, `storage.rules`, `firebase.json` or `rules-tests/`.

## Deploying: by hand

**CI never deploys the rules.** Merging a PR that changes them does **not** change the live project. Someone with owner access to the Firebase project has to deploy them from an up-to-date `main`:

```sh
git switch main && git pull
npx firebase-tools@15.37.0 deploy --only firestore:rules,firestore:indexes,storage --project polybazaar-63962
```

If you are signed in to the Firebase CLI with several Google accounts, add `--account <your account>` with the one that has access.

Things to keep in mind:

- **Deploy after the merge, before people use the feature.** An app version that writes a new field will be refused by the old rules until they are deployed.
- **Deploy from `main`**, not from your branch, or you may roll back someone else's rule that was merged but not on your branch.
- **Say it in the PR**: write in the PR description that the rules need a deploy, and post in the team chat once it's done.
- A new composite index can take a few minutes to build; check that it shows **Enabled** in the Firebase console before relying on it.

## Checklist for a new collection or Storage path

1. Add a `match` block with explicit `allow` lines (and `allow ... : if false` for what is never allowed).
2. Add tests for the allowed case and each refused case in `rules-tests/`.
3. Add the collection or path to the **Data** tables in [ARCHITECTURE.md](https://github.com/polybazaar-project/polybazaar/blob/main/ARCHITECTURE.md#data). AGENTS.md requires a rule for every collection and path the app uses.
4. After the merge, deploy.

Related PRs and issues: #157 (rules tests), #346 (past days), #613 (reviews), #642 / #643 (blocks and reports).
