How we review and open pull requests in PolyBazaar, whether written by a teammate or an AI agent. The checklists themselves live in the repo, so humans and agents use the same text:

* [Code review checklist](https://github.com/polybazaar-project/polybazaar/blob/main/.github/skills/code-review/SKILL.md) (`.github/skills/code-review/SKILL.md`)
* [Opening a pull request](https://github.com/polybazaar-project/polybazaar/blob/main/.github/skills/open-pull-request/SKILL.md) (`.github/skills/open-pull-request/SKILL.md`)

If this page and those files disagree, the files win. Update them through a PR, not here.

### Reviewing a PR

Read the whole diff and the surrounding code, then review it against AGENTS.md and the checklist. Report each point as OK or ISSUE, and don't approve what you can't review. The points are:

Scope · Tests · Architecture (MVVM) · Offline · Overlap (late results, concurrent edits) · Leaving early (no half-written data) · Theme and text (string resources, theme colours and typography) · Sonar · Security · Docs (`ARCHITECTURE.md` still matches the code) · Clarity · AI acknowledgement

- An approval only covers the commits it saw. On a re-review, read every commit since your last approval before approving again.
- Comment on the code, not the author. Start each comment with `Important`, `Question` or `Nitpick`, and include something positive when it applies. Write in English.

### Opening a PR

1. Check `git status` and read the full diff against `main`. Stop if unrelated changes are mixed in.
2. Run `./gradlew ktfmtCheck` and `./gradlew check`, and record what passed and what couldn't run.
3. Check no PR exists for the branch yet: `gh pr list --head <branch>`.
4. Open a **draft**: `gh pr create --draft --assignee @me`, with a Conventional Commit title and the [template](Naming-conventions#pull-requests) filled in. For a UI change, the author adds the screenshots.
5. Check that every file an agent touched has its `Co-authored-by` header sign-off.
6. Never claim a check passed unless it ran. Never force-push or merge.

Before it's done: CI is green, `ARCHITECTURE.md` is updated if needed, and every SonarCloud issue on new code is fixed or justified.
