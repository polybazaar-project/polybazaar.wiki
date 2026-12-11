How we collect and use feedback from early users of PolyBazaar.
 
## Process
 
* **Survey:** [link](https://docs.google.com/forms/d/e/1FAIpQLSedx5iVEqN_cCcVkCIGM_4YDNz7vXKWK86hysvMfp199vSpug/viewform?usp=sharing&ouid=102789734235778956168). It takes 5–10 min and covers first impressions, ease of use, bugs and value.
* **Results:** Collected in the [Google sheet](https://docs.google.com/spreadsheets/d/1QUH0d72AlZkyv6OSh0QqOO5GcfP76KaUYCo0Me4trN4/edit?usp=sharing).
* **Follow-up:** At the end of each sprint, the most relevant issues become GitHub issues and this page is updated.
 
---
 
## S5 feedback
 
No feedback was collected because some features still needed wiring. Collection started in S6.
 
---
 
## S6 feedback (First demo)
 
We collected **7 responses** between 16 and 19 Nov 2026.
 
### Scores (out of 5)
 
* **Creating an account and verifying email:** 4.1 on average (from 3 to 5)
* **Browsing listings and finding something:** 3.8 on average (from 2 to 5, 6 answers)
* **Creating a listing:** 4.7 on average (from 4 to 5)
* **Editing own profile:** 4.7 on average (from 4 to 5)
* **Look and feel:** 4.6 on average (from 4 to 5)
* **Speed:** 4.3 on average (from 3 to 5)
 
### What works
 
* **Sign-in:** It worked on the first try for all 7 testers. One tester also tried the password reset, and it worked.
* **Photos:** Upload worked for the 4 testers who tried it, from the camera, the gallery or both. The other 3 didn't add a photo.
* **No crashes:** No tester saw a crash or an error message they couldn't understand.
* **Overall:** Testers found the app clean and easy to use. One said it already does what it is meant to do.
 
### Main pain points
 
* **The verification email lands in spam or arrives late (4/7).** This was the most common frustration. The email went to spam with no hint to check there, and once it took about 2 minutes to arrive.
* **Browsing lacks filters and sorting (5/7).** Browsing got the lowest score. Testers asked to filter by price (5), distance (3), availability dates (2) and more precise categories (3). They also asked to sort by cheapest or nearest.
* **The "Refund value" field is unclear (3–4/7).** Testers didn't know what it means. They suggested adding an explanation or renaming it to "Deposit".
* **The listing page is missing information (5/7).** Testers wanted the item condition (3), the approximate location or distance (2), reviews, an availability calendar, more precise descriptions and the average price of similar items. Some listings have no photos.
* **Editing a listing isn't obvious (3/7).** Testers found the option, but not easily.
* **Saving is slow (4/7).** There is a delay when saving a listing (3) and when editing the profile (1).
* **Readability (1/7).** One tester found the toolbox too small, which made listings harder to read.
 
### Feature requests
 
* **User reviews, ratings and trust score (6/7).** This was the top request. Testers wanted to leave a review after a rental, see a rating or trust score on the profile, and have separate lender and renter scores. One tester said the app is built on trust and really needs this.
* **User stats on the profile (4/7).** Testers wanted the number of rentals and loans, how long the user has been a member and their response time.
* **Location (3/7).** Testers wanted the approximate location of other users and a map of nearby items.
* **Advanced browsing (3/7).** Testers wanted the filters listed above, plus suggested or recommended listings.
* **Availability calendar and date range (3/7).** Testers wanted to pick a date range for a rental and see when an item is free.
* **Chat with the owner (2/7).**
 
### Proposed GitHub issues
 
**High priority**
 
* Tell users to check their spam folder after sign-up, and look into why the email lands in spam (sender domain, SPF/DKIM). **TODO**
* Add browse filters for price (max per day), category and distance, and sorting by cheapest or nearest. **Done**
* "Refund value" add a short explanation. **Done**
* Add user reviews and a rating after a rental, shown on the profile. **Done**
 
**Medium priority**

* Show the approximate location or distance on listings. **Done**
* Make the "Edit listing" option easier to find. **Done**
* Find out why saving a listing or the profile is slow. **Done**
* In-app chat between users. **Done**
* Tell users to check their spam folder after sign-up, and look into why the email lands in spam (sender domain, SPF/DKIM). **TODO**
* Add an "Item condition" field to the listing form and the listing page. **TODO**
 
**Low priority**
 
* Make the categories more precise, including a split between items and services. **Done**
* Add an availability calendar and date range selection. **Done**
* Make the toolbox bigger and listings easier to read. **Done**
* In-app chat between users. **Done**
* Recommended listings. **TODO**
 
