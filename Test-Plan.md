# Test Cases

## Test Case ID: TC_SIGNUP

**Reference to requirement:** 1.1.1, 1.2.1

**Module Name:** Registration

**Priority:** High

**Title:** Creating a user account

**Designed by:** Kemal Berk Kocabagli

**Tested by:** Elif Guler

**Design date:** 05/05/2017

**Test date:**

**Preconditions:**
- User shall not be signed in.

| Case ID | Test Scenario | Steps of testing | Test input | Expected output | Actual output | Pass/Fail
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|
| TC_SIGNUP_V | Check user signup with valid data  | <ul><li>Go to sign-up page</li><li>Enter name</li><li>Enter email</li><li>Click submit</li></ul> |  <ul><li>Name = John Smith</li><li>email= jsmith@gmail.com</li><li>password = musicl0ve</li> | User shall be registered to the application | --- | --- |
| TC_SIGNUP_I | Check user signup with invalid data  | <ul><li>Go to sign-up page</li><li>Enter name</li><li>Enter email</li><li>Click submit</li></ul> | <ul><li>Name = John Smith</li><li>email= aaaa</li><li>password = musicl0ve</li> | User shall not be registered to the application | --- | --- |

## Test Case ID: TC_SIGNIN

**Reference to requirement:** 1.1.1.1, 1.1.1.2

**Module Name:** Registration

**Priority:** High

**Title:** Signing in to the user account

**Designed by:** Elif Güler

**Tested by:** Haluk Alper Karaevli

**Design date:** 08/05/2017

**Test date:**

**Preconditions:**
- User shall be registered

| Case ID | Test Scenario | Steps of testing | Test input | Expected output | Actual output | Pass/Fail
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|
| TC_SIGNIN_V | Check user signin with valid data  | <ul><li>Go to sign-in page</li><li>Enter email</li><li>Enter password</li><li>Click submit</li></ul> |  <ul><li>email= jsmith@gmail.com</li><li>password = musicl0ve</li> | User shall be logged into the system | --- | --- |
| TC_SIGNIN_I | Check user signin with invalid/wrong data  | <ul><li>Go to sign-in page</li><li>Enter email</li><li>Enter password</li><li>Click submit</li></ul> | <ul><li>email= jhonnyy@abc.com</li><li>password = xx12xx</li> | User shall not be able to reach their account  | --- | --- |

## Test Case ID: TC_CREATE_CONCERT

**Reference to requirement:** 2.2.1 (direk create a concert page diye req bulamadim! eklesek mi?)

**Module Name:** Concert

**Priority:** High

**Title:** Creating a concert

**Designed by:** Kemal Berk Kocabagli

**Tested by:** Furkan Şenharputlu

**Design date:** 05/05/2017

**Test date:**

**Preconditions:**
- User shall be signed in.

| Case ID | Test Scenario | Steps of testing | Test input | Expected output | Actual output | Pass/Fail
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|
| TC_CREATE_CONCERT_V | Create concert with valid data  | <ul><li>Go to concert creation page</li><li>Enter required info</li><li>Click submit</li></ul> |  <ul><li>Concert name = The Search for Everything World Tour </li><li>Date= 11 May 2017 </li><li>Time = 18:30 </li> <li>Location =London, UK </li> <li>Venue = O2 Arena </li> <li>Artist = John Mayer </li> <li>Price range (optional) = 100-300 TL ([link](https://www.viagogo.co.uk/Concert-Tickets/Rock-and-Pop/John-Mayer-Tickets/E-2032936?affiliateID=2178&PCID=AFFGBIAFF021788706CF6B7C-10)) </li> <li>General info (description) = Don’t miss this unique John Mayer tour! </li> | A new concert page with the entered info shall be created in the system. | --- | --- |
| TC_CREATE_CONCERT_I | Create concert with invalid data  | <ul><li>Go to concert creation page</li><li>Enter required info</li><li>Click submit</li></ul> |  <ul><li>Concert name = Hello </li><li>Date= World </li><li>Time = This </li> <li>Location =Is</li> <li>Venue = Some </li> <li>Artist = Invalid </li> <li>Price range (optional) = Data </li> <li>General info (description) = ! </li> | The user shall be prompted to enter valid data. | --- | --- |

## Test Case ID: TC_ATTEND_TO_CONCERT

**Reference to requirement:** 1.1.2.2.1

**Module Name:** Concert

**Priority:** High

**Title:** Attending to a Concert

**Designed by:** Enes Hecan

**Tested by:** Haluk Alper Karaevli

**Design date:** 07/05/2017

**Test date:**

**Preconditions:**
- User shall be signed in.

| Case ID | Test Scenario | Steps of testing | Test input | Expected output | Actual output | Pass/Fail
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|
| TC_ATTEND_TO_CONCERT | Attend to a Concert  | <ul><li>Go to concert page</li><li>Click on attend button</li></ul> | <ul><li>A single click on attend button on concert's page</li></ul> | <ul><li>User shall be added to the concert's will attend list</li></ul> | --- | --- |


## Test Case ID: TC_FOLLOW_USER

**Reference to requirement:** 1.1.3

**Module Name:** User

**Priority:** High

**Title:** Following a user

**Designed by:** Enes Hecan

**Tested by:** Oğuzhan Göller

**Design date:** 07/05/2017

**Test date:**

**Preconditions:**
- User shall be signed in.

| Case ID | Test Scenario | Steps of testing | Test input | Expected output | Actual output | Pass/Fail
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|
| TC_FOLLOW_USER | Follow a user  | <ul><li>Go to user's page</li><li>Click on follow button</li></ul> | <ul><li>A single click on follow button on user's page</li></ul> | <ul><li>User shall be added to the followed user's followed by list and followed user shall be added to the user's following list</li></ul> | --- | --- |

## Test Case ID: TC_SEARCH_ANOTHER_USER

**Reference to requirement:** 1.1.3 (condition)

**Module Name:** User

**Priority:** High

**Title:** Searching another user

**Designed by:** Furkan Şenharputlu

**Tested by:** Bekir Burak Aslan

**Design date:** 07/05/2017

**Test date:**

**Preconditions:**
- User shall search another user.

| Case ID | Test Scenario | Steps of testing | Test input | Expected output | Actual output | Pass/Fail
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|
| TC_SEARCH_ANOTHER_USER | Search another user  | <ul><li>Go to search page</li><li>Write some information about user</li><li>Click on search button</li></ul> | <ul><li>Information about user</li></ul> | <ul><li>List of other users related with user's input</li></ul> | --- | --- |

## Test Case ID: TC_SEARCH_CONCERT

**Reference to requirement:** 1.1.4

**Module Name:** Concert

**Priority:** High

**Title:** Searching a concert

**Designed by:** Furkan Şenharputlu

**Tested by:** Kemal Berk Kocabağlı

**Design date:** 07/05/2017

**Test date:** 

**Preconditions:**
- User shall search a concert.

| Case ID | Test Scenario | Steps of testing | Test input | Expected output | Actual output | Pass/Fail
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|
| TC_SEARCH_CONCERT | Search a concert  | <ul><li>Go to search page</li><li>Write some information about concert</li><li>Click on search button</li></ul> | <ul><li>Information about concert</li></ul> | <ul><li>List of concerts related with user's input</li></ul> | --- | --- |

## Test Case ID: TC_RECOMMENDATION

**Reference to requirement:** 2.4

**Module Name:** Recommendation

**Priority:** High

**Title:** Giving recommendations to a user

**Designed by:** Elif Guler

**Tested by:** Kemal Berk Kocabagli

**Design date:** 08/05/2017

**Test date:**

**Preconditions:**
- User shall be signed in.

| Case ID | Test Scenario | Steps of testing | Test input | Expected output | Actual output | Pass/Fail
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|
| TC_RECOMMENDATION | Check giving a recommendation to a user | <ul><li>Create recommendations according to user's concert history, users they follow, liked artists/genres and semantic tags.</li><li>See whether the new recommendation appears in the user's news feed</li></ul> |  <ul><li>User's concert history</li><li>Followed users</li><li>Liked artists</li><li>Liked genres</li><li>Semantic tags</li> | The new recommendation shall appear in user's news feed | --- | --- |

## Test Case ID: TC_ADD_COMMENT

**Reference to requirement:** 1.1.5.3

**Module Name:** Adding/Posting Comment

**Priority:** MEDIUM

**Title:** Posting A Comment to A Concert

**Designed by:** Haluk Alper Karaevli

**Tested by:** Enes Hecan

**Design date:** 08/05/2017

**Test date:**

**Preconditions:**
- User shall be signed in.
- Concert Page shall be open in site / app.

| Case ID | Test Scenario | Steps of testing | Test input | Expected output | Actual output | Pass/Fail
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|
| TC_ADD_COMMENT | Post a text that user writes about a concert he/she will attend or already attended. | <ul><li>Click on give a comment box.</li><li>Write a text which will be posted as a comment. </li><li>Click on post button.</li><li>See whether the new comment appears in the concerts comments or not.</li></ul> |  Comment text. For test case "Hello World!"| The new comment "Hello World!" shall appear in concert's comments.> | --- | --- |



## Test Case ID: TC_REPORT_CONCERT

**Reference to requirement:** 1.1.6 , 1.1.7.1

**Module Name:** Report 

**Priority:** HIGH

**Title:** Reporting a Concert

**Designed by:** Haluk Alper Karaevli

**Tested by:** Oğuzhan Göller

**Design date:** 08/05/2017

**Test date:**

**Preconditions:**
- User shall be signed in.
- Concert Page shall be open in site / app.

| Case ID | Test Scenario | Steps of testing | Test input | Expected output | Actual output | Pass/Fail
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|
| TC_REPORT_CONCERT | Post a report with a fix for a misdirecting concert information. | <ul><li>Click on report concert button.</li><li>Select a field from top down list. For this test case lets say Date is wrong. </li><li>Write correct date</li><li>Submit report by clicking report button. </li></ul> | <ul><li>Report field (topdown list selection). "Date" </li><li>Corrected information about selected field. "Correct date" </li></ul> | A report which requests a change in concert date should be seen in reports section of the concert.  | --- | --- |





## Test Case ID: TC_VIEW_CONCERT

**Reference to requirement:** 1.2.2

**Module Name:** View 

**Priority:** HIGH

**Title:** Viewing a Concert Page

**Designed by:** Oğuzhan Göller

**Tested by:** Oğuzhan Göller

**Design date:** 09/05/2017

**Test date:**

**Preconditions:**
- User shall click on a concert.

| Case ID | Test Scenario | Steps of testing | Test input | Expected output | Actual output | Pass/Fail
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|
| TC_VIEW_CONCERT | Click on a concert name to view information. | <ul><li>Click on a concert name.</li> | <ul><li> A sample concert having it's own name, artist, venue, date, tag, location and price </li></ul> | A page showing information about concert's name, artist, venue, date, tag, location and price.  | --- | --- |