# Contributing: your first PR

Everything a newcomer, human or agent, needs to go from a fresh clone to a merged pull request. Each step links to the file that has the details.

[← Back to the wiki home](Polybazaar)

## 1. Set up (once)

Follow **Setup and run** in the [README](https://github.com/polybazaar-project/polybazaar#setup-and-run). In short:

1. JDK 21, a recent Android Studio, Node 22 (for the rules and functions tests).
2. Get `app/google-services.json` and the `MAPS_API_KEY` / `GEOCODING_API_KEY` lines for `local.properties` from a teammate. **Never commit them.**
3. Turn on the pre-commit hook, which runs `ktfmtCheck`:
   ```sh
   git config core.hooksPath .githooks
   ```
4. Run the app on an emulator or a phone (API 28+). Sign up with an `@epfl.ch` address and verify it.

## 2. Find your way around

- [`ARCHITECTURE.md`](https://github.com/polybazaar-project/polybazaar/blob/main/ARCHITECTURE.md): the packages, the data, the offline mechanisms and a glossary. Read **Overview** and **Code map** first.
- [`AGENTS.md`](https://github.com/polybazaar-project/polybazaar/blob/main/AGENTS.md): the rules every change follows, for humans as well as agents.
- **How the hard parts work** on the [wiki home](Polybazaar): read the page for the part of the app you're about to change.
- [Design decisions](Design-decisions): why some things are built in a way that may look odd.

The app in one line per layer: **`ui/`** composables → **`viewmodel/`** state and actions → **`model/`** repository interfaces → their Firebase implementations. ViewModels never import Firebase. `MainActivity` builds the repositories by hand (no DI framework) and `AppNavHost` connects the screens.

## 3. Pick a task

Take an issue from the sprint, or open one: the PR will say `Closes #n`. Agree with the sprint's PO if it isn't planned yet (see [Planning](Planning)). Keep it to **one task**.

## 4. Branch, code, test

```sh
git switch main && git pull
git switch -c feature/<short-name>      # or fix/, chore/, ci/, docs/
```

- New behaviour comes with **tests in the same PR**: unit tests in `app/src/test/` (JUnit, Robolectric, Compose), shared fakes in `app/src/sharedTest/` (`FakeListingRepository`, `InMemoryBackend`, …), emulator tests in `app/src/androidTest/` (Kaspresso).
- A new Firestore collection or Storage path needs a rule and its tests: see the checklist in [Firestore and Storage rules](Firestore-and-Storage-rules#checklist-for-a-new-collection-or-storage-path).
- User-visible text goes in `res/values/strings.xml`; colours and text styles come from the theme.
- Commit small and often, as Conventional Commits (`feat(booking): …`). Stage only your own files.
- If you used an agent, follow [Agentic workflow](Agentic-workflow): header sign-off, `Co-Authored-By` trailer, AI use in the PR.

Before you push:

```sh
./gradlew ktfmtFormat          # then ktfmtCheck passes
./gradlew check                # unit tests and checks
./gradlew connectedCheck       # if you touched UI flows; needs an emulator
(cd rules-tests && npm ci && npm test)   # if you touched the rules
(cd functions && npm ci && npm test)     # if you touched functions/
```

## 5. Open the PR

Follow [Code review process → Opening a PR](Code-review-process#opening-a-pr): a **draft**, assigned to you, with the template filled in ([Naming conventions](Naming-conventions#pull-requests)). Add screenshots for UI changes.

CI then runs:

| Workflow | When | What |
|---|---|---|
| `ci.yml` | every PR and push to `main` | ktfmt, build, debug APK upload, unit tests, instrumented tests on an emulator, JaCoCo coverage, SonarCloud |
| `rules.yml` | rules or `rules-tests/` changed | security rules tests on the emulators |
| `functions.yml` | `functions/` changed | Cloud Functions tests |
| `contracts.yml` | `contracts/` changed | the escrow contract's Foundry tests |

Fix every SonarCloud issue on new code, or mark it Accepted / False positive with a comment saying why. Keep coverage up: the course asks for at least 95% line coverage on `main`.

## 6. Review and merge

Mark the PR **ready** once the checks pass. A teammate reviews it with the [checklist](Code-review-process#reviewing-a-pr) and at least one must approve. Answer every comment, push fixes as new commits so the reviewer can see what changed, and merge once approved and green. PRs are due ready for review at least 24 hours before the sprint ends.

## 7. After the merge

- Rules or functions changed? Someone with owner access **deploys them by hand** from `main` (see [Firestore and Storage rules](Firestore-and-Storage-rules#deploying-by-hand) and [Notifications](Notifications#deploying)), then tells the team.
- Made a doc wrong? `ARCHITECTURE.md` should already be updated in the PR; update the wiki page for that part of the app too.

## Reviewing someone else's PR

Every team member reviews at least two meaningful PRs per sprint. Use the [checklist](Code-review-process#reviewing-a-pr), check the PR out and run it if it changes the UI, and review within 24 hours of it being marked ready.
