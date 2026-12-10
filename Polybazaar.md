Welcome to the **PolyBazaar** wiki!

PolyBazaar is a peer-to-peer marketplace where EPFL students rent out items and offer skills. This wiki is for anyone joining the project, human or agent: how the team works, and how the trickiest parts of the app work. For the code map, the data and the wiring, start with [ARCHITECTURE.md](https://github.com/polybazaar-project/polybazaar/blob/main/ARCHITECTURE.md); for setup and commands, the [README](https://github.com/polybazaar-project/polybazaar#readme); for the rules every contributor and agent follows, [AGENTS.md](https://github.com/polybazaar-project/polybazaar/blob/main/AGENTS.md).

The sidebar on every page lists the same links.

## Milestones
* [M1: Figma and architecture](M1-Figma-and-architecture)
* [M2: Figma and architecture](M2-Figma-and-architecture)

## How the hard parts work
One page per part of the app that is hard to understand from the code alone: what it does, the classes involved, and why it is built that way.

* [Offline listing drafts](Offline-listing-drafts): creating, editing, pausing and deleting listings offline, publishing on reconnect, and the conflict rule for offline edits.
* [Photo queues](Photo-queues): how chat and listing photos taken offline are kept, sent, retried and given up on.
* [Booking lifecycle](Booking-lifecycle): request, accept or decline, cancel, handover and return; who can do what and what the rules enforce.
* [Firestore and Storage rules](Firestore-and-Storage-rules): the rules model, running `rules-tests/`, and deploying by hand.
* [Notifications](Notifications): device registration, the Cloud Functions that send pushes, and how to test and deploy them.

## Team process
* [Code review process](Code-review-process): the review checklist and how to open a PR.
* [Naming conventions](Naming-conventions): branches, commits, PR titles and descriptions.
* [Planning](Planning): meetings, and the Scrum Master and Product Owner of each sprint.
* [User feedback](User-feedback): how we collect feedback from early users.
* [Risks and limitations](Risks-and-limitations)
