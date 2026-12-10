# Reviews and trust summaries

After a booking, the renter and the lender rate each other: 1 to 5 stars and an optional comment. A review stays **hidden** until the other party has reviewed back, or for 7 days, so nobody writes theirs in reaction to the other's. Each user's profile shows their average rating **as a lender** and **as a renter**, kept by Cloud Functions in a "trust summary".

[← Back to the wiki home](Polybazaar)

## The classes involved

| Class | Where | Role |
|---|---|---|
| `Review`, `ReviewRole` | `review/model` | One rating and comment, tagged with the subject's role in that booking (`LENDER` or `RENTER`). |
| `ReviewRules` | `review/model` | The limits (1–5 stars, 500 characters), who may review (`canReview`) and when a review shows (`isVisible`). Same rules as `firestore.rules`. |
| `ReviewRepository` / `FirebaseReviewRepository` | `review/model` | Writes a review; lists the visible reviews about a user in one role, newest first. |
| `TrustSummary`, `TrustSummaryRepository` / `FirebaseTrustSummaryRepository` | `review/model` | Observes a user's two average ratings. |
| `WriteReviewViewModel`, `WriteReviewScreen` | `review/` | Either party reviews the other ("Rate lender" / "Rate renter"). |
| `ReviewsViewModel`, `ReviewsScreen` | `review/` | The reviews about a user, per role, filtered by grade; opened from the averages on their profile. |
| `onReviewCreated` → `tagReview` | `functions/src/tagReview.js`, `review.js` | Tags a new review with `subjectRole` and `visible`. |
| `revealReviewsAfterDelay` → `revealOldReviews` | `functions/src/revealReviews.js` | Hourly: shows reviews written at least 7 days ago. |
| `onReviewUpdated` → `updateTrustSummary` | `functions/src/updateTrustSummary.js`, `trustSummary.js` | Recomputes the subject's trust summary when a review becomes visible. |

## 1. Who can review, and when

- **Both parties**, once the lender has confirmed the return of a `CONFIRMED` booking (`isCompleted`). Reporting damage counts as confirming the return.
- **The renter only**, from 7 days after the last booked day, even if the lender never confirmed the return (`isReturnOverdue`, #549). Otherwise a lender who never confirms could stop the renter from ever reviewing. A cancelled or declined booking never qualifies.

A review's id is `{bookingId}_{authorUid}`, so each party writes **one review per booking**. It is **final**: the rules refuse any update or delete.

The rules check the same things as the app: the author is one party and the subject is the other one, the rating is a whole number from 1 to 5, the comment is at most 500 UTF-16 units (an emoji counts as 2), and `createdAt` is the server time. `subjectRole` and `visible` can't be written by a client.

A review written **offline** is queued by Firestore like any other write. The screen shows it as sent, and goes back to an error if the server refuses it later. Since the Cloud Function only tags a review when it reaches the server, a review written offline gets its role and visibility when it syncs.

## 2. Hidden until both reviewed, or 7 days

```
 A reviews B ──► onReviewCreated: subjectRole = role of B, visible = false
                          │
     B reviews A ─────────┤──► both reviews visible = true
                          │
     7 days pass ─────────┘──► revealReviewsAfterDelay (hourly): visible = true
```

- `tagReview` runs in a **transaction**, because both parties can review at the same moment and the two triggers may run in parallel. It reads everything again and retries if the other trigger wrote in between. A review once visible is never hidden again.
- `revealReviewsAfterDelay` runs every hour and only ever writes `visible: true`, so it can't fight with the tagging trigger. Lists can therefore be up to an hour late; a read by id already follows the exact 7-day rule in `firestore.rules`.
- The **author always sees** their own review.

### Who can read a review

A verified user can read a review if they wrote it, if it is marked `visible`, if the other party has reviewed back, or if 7 days have passed (`shownByTime`). The Reviews screen's query (`subjectUid == x && subjectRole == r && visible == true`) depends on the `visible` flag: rules are not filters, so a query without `visible == true` fails.

## 3. Trust summaries

`trustSummaries/{uid}` holds a count and an **unrounded** average for each role (`asLender`, `asRenter`). The average is null when the count is 0, and the UI rounds it for display. Only the Cloud Functions write it; any verified user can read it.

`onReviewUpdated` fires when a review goes from hidden to visible, and **recomputes** the subject's numbers from all their visible reviews instead of adding one. A trigger can run twice for the same change, and two reviews about the same user can become visible at once. The recount runs in a transaction, and `mergeSummary` never lowers a count, so a run that read before another review was shown can't overwrite a newer result.

The average needs the composite index on `subjectRole`, `subjectUid`, `visible` and `rating` in `firestore.indexes.json`. The emulator doesn't check indexes, so the tests can't catch it missing.

## One-off scripts

After the **first** deploy of these functions, two backfills fixed the data written before them. They use your own Google account (`gcloud auth application-default login`), accept `--dry-run`, and are safe to run again. Commands are in the README's **Cloud Functions** section:

- `backfillReviews.js` tags the reviews written before `onReviewCreated` and `revealReviewsAfterDelay`,
- `backfillTrustSummaries.js` writes the summaries of users whose reviews were already visible. `force` lets it fix a summary left too high.

## Where to start when changing this

- Tests: `ReviewRulesTest`, `FirebaseReviewRepositoryTest`, `WriteReviewViewModelTest`, `ReviewsViewModelTest`; `functions/test/` for `review`, `tagReview`, `revealReviews`, `trustSummary` and `updateTrustSummary`; the `reviews` cases in `rules-tests/firestore.test.js`.
- `ReviewRules` and the `reviews` rules must agree. A change to one is a change to both.
- Functions are deployed by hand; see [Notifications](Notifications#deploying) for the command.

Related PRs and issues: #38, #39 (reviews), #214 (trust summaries), #522 (review screen), #549 / #585 (renter reviews after 7 days), #577, #611–#613 (tagging and visibility), #630, #631, #651, #653, #654, #659 (reviews screen and averages).
