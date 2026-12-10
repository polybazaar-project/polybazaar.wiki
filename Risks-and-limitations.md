Known risks and limits of PolyBazaar, and what we do about them. Feature-specific limits are on each feature's page.

### Payments
Cash, settled outside the app, is the default. USDC payments go through the `RentalEscrow` smart contract, on **Arc testnet only** with test USDC. Disputes are settled by an admin running a script with the escrow's single admin key. See [USDC escrow and wallet](USDC-escrow-and-wallet#known-limits).

### Deploys by hand
CI tests the Firestore/Storage rules and the Cloud Functions but never deploys them. A merged change does nothing until someone with owner access deploys it from `main`, so the live project can fall behind the code. See [Firestore and Storage rules](Firestore-and-Storage-rules#deploying-by-hand) and [Notifications](Notifications#deploying).

### What the rules can't check
Security rules can't loop over a list, so only the first day of a booking is checked against today (#346). The app always sends sorted days, but a modified client could slip a past day in the middle.

### Reporting and moderation
Reports are read by the moderators in the Firebase console, by hand. Nothing alerts them to a new report. Analysing reports automatically (for example with an LLM for damaged items) is an idea, not built. See [Safety](Safety).

### Token limits
Manage the Google services credit (Maps, Firebase on the Blaze plan) and the agents' token budgets.

### Test data
Listings saved before the 500 m location grid still use the old 0.02° grid, so their real spot can be up to about 1.4 km from what the map shows. They are test data.
