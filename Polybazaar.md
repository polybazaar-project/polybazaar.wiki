Welcome to the **PolyBazaar** wiki!

PolyBazaar is a peer-to-peer marketplace where EPFL students rent out items and offer skills. This wiki is for anyone joining the project, human or agent: how the team works, and how the trickiest parts of the app work. For the code map, the data and the wiring, start with [ARCHITECTURE.md](https://github.com/polybazaar-project/polybazaar/blob/main/ARCHITECTURE.md); for setup and commands, the [README](https://github.com/polybazaar-project/polybazaar#readme); for the rules every contributor and agent follows, [AGENTS.md](https://github.com/polybazaar-project/polybazaar/blob/main/AGENTS.md).

## Start here
* [Contributing: your first PR](Contributing): from a fresh clone to a merged pull request.
* [Agentic workflow](Agentic-workflow): how we build with AI agents, what they read, and the checks every change passes.
* [Design decisions](Design-decisions): choices that may look unusual, and why we made them.

## Milestones
* [M1: Figma and architecture](M1-Figma-and-architecture)
* [M2: Figma and architecture](M2-Figma-and-architecture)
* [M3: Figma and architecture](M3-Figma-and-architecture)

## How the hard parts work
One page per part of the app that is hard to understand from the code alone: what it does, the classes involved, and why it is built that way.

* [Offline listing drafts](Offline-listing-drafts): creating, editing, pausing and deleting listings offline, publishing on reconnect, and the conflict rule for offline edits.
* [Photo queues](Photo-queues): how chat and listing photos taken offline are kept, sent, retried and given up on.
* [Booking lifecycle](Booking-lifecycle): request, accept or decline, cancel, handover and return; who can do what and what the rules enforce.
* [Firestore and Storage rules](Firestore-and-Storage-rules): the rules model, running `rules-tests/`, and deploying by hand.
* [Notifications](Notifications): device registration, the Cloud Functions that send pushes, and how to test and deploy them.
* [USDC escrow and wallet](USDC-escrow-and-wallet): connecting a wallet, paying into the escrow, the `syncEscrow` mirror, settling and disputes.
* [Reviews and trust summaries](Reviews-and-trust-summaries): who can review and when, why reviews stay hidden for a while, and how average ratings are kept.
* [Safety](Safety): blocking and reporting users, and what the rules refuse between blocked users.

## Team process
* [Code review process](Code-review-process): the review checklist and how to open a PR.
* [Naming conventions](Naming-conventions): branches, commits, PR titles and descriptions.
* [Planning](Planning): meetings, and the Scrum Master and Product Owner of each sprint.
* [User feedback](User-feedback): how we collect feedback from early users.
* [Risks and limitations](Risks-and-limitations): what can go wrong, and the limits we accept.
