# Test Cases

**Test Case ID:** TC_SIGNUP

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


**Test Case ID:** TC_CREATE_CONCERT

**Reference to requirement:** 2.2.1 (direk create a concert page diye req bulamadim! eklesek mi?)

**Module Name:** Concert

**Priority:** High

**Title:** Creating a concert

**Designed by:** Kemal Berk Kocabagli

**Tested by:** Furkan Senharputlu

**Design date:** 05/05/2017

**Test date:**

**Preconditions:**
- User shall be signed in.

| Case ID | Test Scenario | Steps of testing | Test input | Expected output | Actual output | Pass/Fail
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|
| TC_CREATE_CONCERT_V | Create concert with valid data  | <ul><li>Go to concert creation page</li><li>Enter required info</li><li>Click submit</li></ul> |  <ul><li>Concert name = The Search for Everything World Tour </li><li>Date= 11 May 2017 </li><li>Time = 20:00 </li> <li>Location =London</li> <li>Venue = O2 Arena </li> <li>Artist = John Mayer </li> <li>Price range (optional) = musicl0ve</li> <li>General info (description) = Don’t miss this unique John Mayer tour! </li> | A new concert page shall be created in the system. | --- | --- |
| TC_CREATE_CONCERT_I | Create concert with invalid data  | <ul><li>Go to concert creation page</li><li>Enter required info</li><li>Click submit</li></ul> |  <ul><li>Concert name = </li><li>Date= jsmith@gmail.com</li><li>Venue = musicl0ve</li> | The user shall be prompted to enter valid data. | --- | --- |

