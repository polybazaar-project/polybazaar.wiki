# Agentic workflow

How PolyBazaar is built with AI coding agents: what the agent reads, what it does, what a human does, and the checks every change passes, whoever wrote it. Most PRs are written with help from **Claude Code (Claude Opus 5.5)**; some files were also written with GitHub Copilot.

[← Back to the wiki home](Polybazaar)

## The pipeline

```
 issue / task ──► author agrees the design ──► agent: code + tests + checks ──► author reviews the diff
                                                                                      │
   merge ◄── teammate approves ◄── review (code-review skill) ◄── CI + Sonar ◄── draft PR (open-pull-request skill)
                                                                                      │
                                                               rules / functions deployed by hand, if touched
```

1. **Task.** Every PR starts from a GitHub issue (or says "No issue"). The issue holds the acceptance criteria.
2. **Design.** The author decides how it should work before the agent writes code, often together with the agent, and checks it against `ARCHITECTURE.md` and the wiki page for that part of the app.
3. **Implementation.** The agent writes the change **and its tests** in the same PR, then runs `./gradlew ktfmtCheck` and `./gradlew check` (and `rules-tests` / `functions` tests when those change).
4. **Author review.** The author reads the whole diff before it's committed, and must be able to explain every line.
5. **Pull request.** The agent opens a **draft** PR with the `open-pull-request` skill: Conventional Commit title, template filled in, `AI use` saying what the agent did.
6. **Gates.** CI must be green and SonarCloud must have no open issue on new code.
7. **Human review.** At least one teammate reviews with the `code-review` skill and approves. Agents may help a reviewer read a diff, but approving is a human's call.
8. **After merge.** Changes to `firestore.rules`, `storage.rules` or `functions/` must be deployed by hand (see [Firestore and Storage rules](Firestore-and-Storage-rules#deploying-by-hand) and [Notifications](Notifications#deploying)).

## What the agent reads

The repo is written so that an agent starting cold can work without asking anyone:

| File | What it gives the agent |
|---|---|
| [`AGENTS.md`](https://github.com/polybazaar-project/polybazaar/blob/main/AGENTS.md) | The rules: architecture (MVVM by feature, no Firebase in ViewModels, string resources, theme colours), the exact build and test commands, the definition of done, git and PR conventions, security, and how to acknowledge AI. Read before acting. |
| [`ARCHITECTURE.md`](https://github.com/polybazaar-project/polybazaar/blob/main/ARCHITECTURE.md) | The code map, wiring, every Firestore collection and Storage path, the offline mechanisms, the tests, a glossary and past decisions. The agent looks up the package or data its task touches. |
| [`.github/skills/`](https://github.com/polybazaar-project/polybazaar/tree/main/.github/skills) | Two reusable skills: `code-review` (the review checklist) and `open-pull-request` (how to open a PR). |
| [`.github/pull_request_template.md`](https://github.com/polybazaar-project/polybazaar/blob/main/.github/pull_request_template.md) | The PR description, including **AI use**. |
| This wiki | How the hard parts work and why, for changes that cross several files. |

Keeping these up to date is part of the work, not an extra: a PR that makes `ARCHITECTURE.md` wrong must update it (definition of done), and the review checklist checks it.

## Guardrails

Agents get things wrong in predictable ways, so the checks don't depend on trusting them:

- **Formatting:** the pre-commit hook runs `ktfmtCheck` (`git config core.hooksPath .githooks`), and CI runs it again.
- **Tests and coverage:** CI runs the unit and Robolectric tests, the instrumented tests on an emulator, JaCoCo coverage, and SonarCloud. Rules, functions and contracts have their own workflows.
- **Security rules** are the real backend: a check that matters is in `firestore.rules` and tested in `rules-tests/`, so a mistake in the app can't leak data.
- **"Never claim a check passed unless it ran."** The PR's Validation section lists what ran and what couldn't. Agents never force-push or merge.
- **Review points agents often miss** are in the checklist on purpose: a late result overwriting newer state (*Overlap*), leaving a screen mid-operation (*Leaving early*), hard-coded text or colours (*Theme and text*), and stale docs.

## Acknowledging AI

The course treats unacknowledged AI use as plagiarism, so:

- every file an agent creates or changes carries `Co-authored-by: <agent and model>` in its header comment, one line per agent,
- commits an agent wrote end with a `Co-Authored-By:` trailer,
- the PR's **AI use** section names the agent and what it did, for example: *"Claude Code (Claude Opus 5.5) wrote the ViewModel, the dialog and the tests, and ran the checks. I agreed the design beforehand and reviewed the changes."*

You own every line you submit. "The agent wrote it" is not a defence.

## Tips

- **Give the agent the issue and the wiki page** for the part of the app you're changing, not just a one-line task.
- **Agree the design first**, then let the agent implement. Asking it to change direction halfway produces messy diffs.
- **Keep PRs to one task.** Smaller PRs are easier for the agent to get right and for a teammate to review.
- **Ask the agent to explain** anything in its diff you couldn't explain in a demo or a retrospective. Ownership is graded.
- **Write the review comments yourself**, prefixed `Important`, `Question` or `Nitpick`.
