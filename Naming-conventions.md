The source of truth is [AGENTS.md](https://github.com/polybazaar-project/polybazaar/blob/main/AGENTS.md) and the [PR template](https://github.com/polybazaar-project/polybazaar/blob/main/.github/pull_request_template.md). This page sums them up.

### Branches
A lowercase category prefix, then a short hyphen-separated description: `feature/<name>`, `fix/<name>`, `chore/<name>`, `ci/<name>` or `docs/<name>`. Never push to `main`.

### Commits and pull request titles

Both follow [Conventional Commits](https://www.conventionalcommits.org): a lowercase **type** (`feat`, `fix`, `test`, `docs`, `ci`, `chore`, `refactor`), an **optional scope**, and a short imperative **description**.
(Example: `feat(auth): add email login`, `fix(booking): handle a declined request`)

Keep commits small and frequent. Stage only the files you changed; never `git add .` or `git add -A`.

### Pull requests

One task per PR. Open it as a **draft** early, **assign yourself**, and mark it ready when the checks pass. At least one teammate must approve it.

The description follows the template:
* **Summary**: start with the issue, `Closes #n.`, `Part of #n.` or `No issue.`, then one or two sentences on what the PR does, readable in ten seconds.
* **What**: what changed.
* **Why**: the problem this solves and why it matters.
* **Validation**: checks you ran and their result, and any you could not run.
* **Screenshots**: UI changes only, a screenshot or a short screen recording. Delete it otherwise.
* **Follow-ups** (optional): work or known gaps left out, each with its issue link or "no issue yet".
* **AI use**: which agent or tool helped and what it did, or "None".
