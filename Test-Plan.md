# Test Cases

**Test Case ID:** TC_SIGNUP

**Reference to requirement:** 1.1.1, 1.2.1

**Module Name:** Registration

**Priority:** 2

**Title:** Creating a user account

**Designed by:** Kemal Berk Kocabagli

**Tested by:** Elif Guler

**Design date:** 05/05/2017

**Test date:**

**Preconditions:**
- User shall not be signed in.

| Test Case ID        | Test Scenario        | Test Steps           | Test input | Expected output | Actual output | Pass/Fail
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|
| TC_SIGNUP_V     | Check user signup with valid data  | <ul><li>Go to sign-up page</li><li>Enter name</li><li>Enter email</li><li>Click submit</li></ul> |  <ul><li>Name = John Smith</li><li>email= jsmith@gmail.com</li><li>password = musicl0ve</li> | User shall be registered to the application | --- | --- |
| TC_SIGNUP_I     | Check user signup with invalid data  | <ul><li>Go to sign-up page</li><li>Enter name</li><li>Enter email</li><li>Click submit</li></ul> | <ul><li>Name = John Smith</li><li>email= aaaa</li><li>password = musicl0ve</li> | User shall not be registered to the application | --- | --- |

