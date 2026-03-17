# Scenario
You are testing the login functionality of a web application. The login page contains:
- Username field
- Password field  
- Login button
- An error message displayed for invalid login attempts
- A "Remember Me" checkbox
- A "Forgot Password" link

# Task
Write 5-10 test cases for the login functionality, covering both positive and negative scenarios.

Use the following template for each test case:

## Test Case Template
- **Test Case ID:** A unique identifier for the test case
- **Title:** A brief description of the test case
- **Pre-conditions:** Any setup required before running the test
- **Test Steps:** Step-by-step instructions to execute the test
- **Expected Result:** The expected outcome for the test
- **Actual Result:** Leave this blank (to be filled during actual execution)
- **Priority:** Assign a priority (High/Medium/Low)
- **Remarks:** Any additional comments

# Solution
TODO: Your solution goes below
<!-- <Write your solution here> -->


### Test Case 1 

- **Test Case ID:** test-case-1
- **Title:** Verify that the login is successful
- **Pre-conditions:** The user provides valid login credentials. The user is on the login screen.
- **Test Steps:** 
  - 1. Open the login page
  - 2. Verify that the username field is displayed and populate the username field with a valid username
  - 3. Verify that the password field is displayed and populate with a valid password
  - 4. Verify that the login button is displayed and click on the login button.
  - 5. Verify that the "Remember Me" checkbox is displayed
  - 6. Verify that the "Forgot Password" link is displayed
- **Expected Result:** The user is redirected to the dasboard/home screen and logged in successfully.
- **Actual Result:** User is redirected to dashboard/home screen.
- **Priority:** High
- **Remarks:** This is a critical test case that verifies tuser is able to login

### Test Case 2 

- **Test Case ID:** test-case-2
- **Title:** Verify that provided credential is remembered on next login attempt
- **Pre-conditions:** The user provides valid login credentials. The user is on the login screen. User has previously logged in with valid crednetials and checked the box for "Remember Me"
- **Test Steps:** 
  - 1. Open the login page
  - 2. Verify that the username field is displayed and prepulated with the username of the user.
  - 3. Verify that the password field is displayed and user populate with a valid password
  - 4. Verify that the login button is displayed and click on the login button.
  - 5. Verify that the "Remember Me" checkbox is displayed and checked
  - 6. Verify that the "Forgot Password" link is displayed
- **Expected Result:** The user is redirected to the dasboard/home screen and logged in successfully.
- **Actual Result:** User is redirected to dashboard/home screen.
- **Priority:** High
- **Remarks:** This is a critical test case that verifies tuser is able to login

### Test Case 3

- **Test Case ID:** test-case-3
- **Title:** Verify that the login is fails using wrong username and correct passsword
- **Pre-conditions:** The user provides wrong username and valid password. The user is on the login screen.
- **Test Steps:** 
  - 1. Open the login page
  - 2. Verify that the username field is displayed and populate the username field with a wrong username
  - 3. Verify that the password field is displayed and populate with a valid password
  - 4. Verify that the login button is displayed and click on the login button.
  - 5. Verify that the "Remember Me" checkbox is displayed
  - 6. Verify that the "Forgot Password" link is displayed
- **Expected Result:** The user sees a message stating that the provided credentials is wrong.
- **Actual Result:** User sees a warning message about invalid credentials.
- **Priority:** High
- **Remarks:** This is a critical test case that verifies user is not able to login with wrong credential

### Test Case 4

- **Test Case ID:** test-case-4
- **Title:** Verify that the login is fails using wrong username and wrong passsword
- **Pre-conditions:** The user provides wrong username and wrong password. The user is on the login screen.
- **Test Steps:** 
  - 1. Open the login page
  - 2. Verify that the username field is displayed and populate the username field with a wrong username
  - 3. Verify that the password field is displayed and populate with a wrong password
  - 4. Verify that the login button is displayed and click on the login button.
  - 5. Verify that the "Remember Me" checkbox is displayed
  - 6. Verify that the "Forgot Password" link is displayed
- **Expected Result:** The user sees a message stating that the provided credentials is wrong.
- **Actual Result:** User sees a warning message about invalid credentials.
- **Priority:** High
- **Remarks:** This is a critical test case that verifies user is not able to login with wrong credential

### Test Case 5

- **Test Case ID:** test-case-5
- **Title:** Verify that the login is fails using empty username and correct passsword
- **Pre-conditions:** The user provides wrong empty and valid password. The user is on the login screen.
- **Test Steps:** 
  - 1. Open the login page
  - 2. Verify that the username field is displayed and does not populate the username field
  - 3. Verify that the password field is displayed and populate with a valid password
  - 4. Verify that the login button is displayed and click on the login button.
  - 5. Verify that the "Remember Me" checkbox is displayed
  - 6. Verify that the "Forgot Password" link is displayed
- **Expected Result:** The user sees a message stating that the empty field is required.
- **Actual Result:** User sees a warning message about empty field being required.
- **Priority:** High
- **Remarks:** This is a critical test case that verifies user is not able to login with one of the credential field being empty

### Test Case 6

- **Test Case ID:** test-case-6
- **Title:** Verify that the login is fails using wrong username and correct passsword
- **Pre-conditions:** The user provides wrong username and valid password. The user is on the login screen.
- **Test Steps:** 
  - 1. Open the login page
  - 2. Verify that the username field is displayed and populate the username field with a wrong username
  - 3. Verify that the password field is displayed and populate with a valid password
  - 4. Verify that the login button is displayed and click on the login button.
  - 5. Verify that the "Remember Me" checkbox is displayed
  - 6. Verify that the "Forgot Password" link is displayed
- **Expected Result:** The user sees a message stating that the provided credentials is wrong.
- **Actual Result:** User sees a warning message about invalid credentials.
- **Priority:** High
- **Remarks:** This is a critical test case that verifies user is not able to login with wrong credential

### Test Case 7

- **Test Case ID:** test-case-7
- **Title:** Verify that the login is fails using valid username and empty passsword
- **Pre-conditions:** The user provides valid username and empty password. The user is on the login screen.
- **Test Steps:** 
  - 1. Open the login page
  - 2. Verify that the username field is displayed and populate the username field with a valid username
  - 3. Verify that the password field is displayed and does not populate with a password
  - 4. Verify that the login button is displayed and click on the login button.
  - 5. Verify that the "Remember Me" checkbox is displayed
  - 6. Verify that the "Forgot Password" link is displayed
- **Expected Result:** The user sees a message stating that the provided credentials is wrong.
- **Actual Result:** User sees a warning message about invalid credentials.
- **Priority:** High
- **Remarks:** This is a critical test case that verifies user is not able to login with wrong credential

### Test Case 

- **Test Case ID:** test-case-8
- **Title:** Verify that the login is fails using empty username and empty passsword
- **Pre-conditions:** The user does not provide a username and password. The user is on the login screen.
- **Test Steps:** 
  - 1. Open the login page
  - 2. Verify that the username field is displayed and does not provide username
  - 3. Verify that the password field is displayed and does not populate with a password
  - 4. Verify that the login button is displayed and click on the login button.
  - 5. Verify that the "Remember Me" checkbox is displayed
  - 6. Verify that the "Forgot Password" link is displayed
- **Expected Result:** The user sees a message stating that the missing/empty fields are required.
- **Actual Result:** User sees a warning message about missing/empty fields being required.
- **Priority:** High
- **Remarks:** This is a critical test case that verifies user is not able to login with empty credential
