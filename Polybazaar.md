Welcome to the **PolyBazaar** wiki!

# Table Of Content
* [M1](#m1)
  * [Figma](#figma-m1)
  * [Architecture diagram](#architecture-diagram-m1)
* [M2](#m2)
  * [Figma](#figma-m2)
  * [Architecture diagram](#architecture-diagram-m2)
* How the hard parts work
  * [Offline listing drafts](Offline-listing-drafts)
  * [Photo queues](Photo-queues)
  * [Booking lifecycle](Booking-lifecycle)
  * [Firestore and Storage rules](Firestore-and-Storage-rules)
  * [Notifications](Notifications)
* [Code Review Process](#code-review-process)
* [Naming Conventions](#naming-conventions)
* [User Feedback](#user-feedback)
* [Risks & Limitations](#risks-&-limitations)
* [Planning](#planning)

---

# M1
### Figma M1

Figma UI/UX mockups, with navigation.

M1 [Figma Prototype Link](https://www.figma.com/proto/n2uYvGwZPH1DcGlWzU0j0U/M1?t=hBsnvWR492aclupt-1)

M1 [Figma Link](https://www.figma.com/design/n2uYvGwZPH1DcGlWzU0j0U/M1?m=auto&t=U1ElBwWrih9IaiAg-6)

### Architecture diagram M1

<img width="100%" alt="M1 architecture diagram" src="https://github.com/user-attachments/assets/4d059022-fa3a-4a7f-a655-12861f336057" />

---

# M2
APK: https://github.com/polybazaar-project/polybazaar/actions/runs/43383325715/artifacts/14018011078
### Figma M2

Figma UI/UX mockups, with navigation.

M2 [Figma Prototype Link](https://www.figma.com/proto/x4Ov8GOcMBanRtQl7FrSkA/M2?node-id=0-1&t=FrmBMwmjq9YrS9rc-1)

M2 [Figma Link](https://www.figma.com/design/x4Ov8GOcMBanRtQl7FrSkA/M2?m=auto&t=5xJutdZ05A0lpDZe-6)

### Architecture diagram M2

<img width="2500" height="600" alt="image" src="https://github.com/user-attachments/assets/f0208c5e-2a50-4b2e-8314-ef8a657fb2ff" />

Check the [Excalidraw Link](https://excalidraw.com/#json=PcPmjaRD6t9vXnksWoft8,wVEM3ogARCXJ05P9QIM3Jw) for clearer view.

--- 

# How the hard parts work

One page per part of the app that is hard to understand from the code alone: what it does, the classes involved, and why it is built that way. Start with [ARCHITECTURE.md](https://github.com/polybazaar-project/polybazaar/blob/main/ARCHITECTURE.md) for the overall map.

* [Offline listing drafts](Offline-listing-drafts): creating, editing, pausing and deleting listings offline, publishing on reconnect, and the conflict rule for offline edits.
* [Photo queues](Photo-queues): how chat and listing photos taken offline are kept, sent, retried and given up on.
* [Booking lifecycle](Booking-lifecycle): request, accept or decline, cancel, handover and return; who can do what and what the rules enforce.
* [Firestore and Storage rules](Firestore-and-Storage-rules): the rules model, running `rules-tests/`, and deploying by hand.
* [Notifications](Notifications): device registration, the Cloud Functions that send pushes, and how to test and deploy them.

---

# Code Review Process

Team checklist for reviewing a pull request in PolyBazaar, whether written by a teammate or an AI agent

Read the whole diff and the surrounding code, then review against AGENTS.md and these points. Report each as OK or ISSUE, and do not approve what you cannot review.

- Scope: the PR does one task; unrelated changes are split out.
- Tests: new behavior has tests that assert behavior (not just that code runs), including edge cases and failures; CI is green.
- Architecture: MVVM holds; ViewModels do not import Firebase or repository implementations.
- Offline: the feature still works, or degrades cleanly, without a connection.
- Security: no secrets or `google-services.json`; Firestore/Storage rules cover new data.
- Clarity: names and commit messages explain the change; no dead code or over-engineering.
- AI acknowledgement: files an agent wrote carry the header note, commits have `Co-Authored-By`, and the PR names the agent.

Open a PolyBazaar pull request with the team's conventions, as a draft, with a filled-in description

1. Check `git status` and read the full diff against `main`. Stop if unrelated changes are mixed in.
2. Run `./gradlew ktfmtCheck` and `./gradlew check`. Record what passed and what could not run.
3. Check that no PR already exists for the branch: `gh pr list --head <branch>`.
4. Open a **draft** PR with `gh pr create --draft`. The title is a Conventional Commit, such as `feat(listings): add item form`. Fill in `.github/pull_request_template.md`.
5. Never claim a check passed unless it ran. Never force-push or merge.

--- 

# Naming Conventions

### Branches
The structure is: lowercase category prefix (like `feature/` or `fix/`), followed by a short, hyphen-separated description.

### Commit & Pull Request

Both share the same naming conventions:

lowercase **type** (like feat or fix), an **optional scope**, and a short imperative **description** of the change.
(Example: feat(auth): add email login)

For PR Description : 
* What : What changed. 
* Why : The task or issue this solves (Closes #n). 
* Validation : Checks you ran and their result, and any you could not run. 
* AI use : Which agent or tool helped and what it did, or "None". 

--- 

# User feedback 

How we collect and use feedback from early users of PolyBazaar.

### S5 feedback
For now no feedback could be collected, some features still needed wiring, will start collecting in S6 !

- **Survey:** [link](https://docs.google.com/forms/d/e/1FAIpQLSedx5iVEqN_cCcVkCIGM_4YDNz7vXKWK86hysvMfp199vSpug/viewform?usp=sharing&ouid=102789734235778956168), 5–10 min, covers first impressions, ease of use, bugs, and value
- **Results:** Collected into the [Google sheet](https://docs.google.com/spreadsheets/d/1QUH0d72AlZkyv6OSh0QqOO5GcfP76KaUYCo0Me4trN4/edit?usp=sharing)
- **Follow-up:** The most relevant issues will become GitHub issues at the end of the sprint


---

# Risks & Limitations

### Payments
We want to try to use blockchain for payments, which will come later in the developpment. Else we might use Stripe API.

### Token Limits 
Manage Google Services credit, agent tokens.

### Reporting System 
Using LLMs to analyse broken item, so the reporting system does not need human review.

---

# Planning
## Daily Meetings
Monday 1pm
Wednesday 3:30pm 

### Scrum Master & Product Owner planning 

| Sprint| Start Date | SM| PO|
|-------|-----|------|------------|
| 1 | 02.10 |Antoine | Alex |
| 2 | 09.10 |Tarek| Adri |
| 3 | 16.10 |Joshua| Lucas |
| 4 | 30.10 |Jules| Antoine |
| 5 | 06.11 |Alex | Joshua |
| 6 | 13.11 |Lucas| Tarek |
| 7 | 20.11 |Adri | Jules |
| 8 | 27.11 |Joshua |Lucas|
| 9 | 04.12 |Antoine | Adri|
| 10| 11.12 |Tarek | Alex|

