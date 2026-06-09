# Manual Testing Project

Manual testing documentation for a Django-based web application completed during my internship at Palle Technologies, Bangalore.
Includes test plan, test cases, and bug reports covering core functional modules.

---

## What This Project Covers

- Test planning and test case design for a web application
- Functional testing of login, registration, and user management modules
- Bug identification, reporting, and tracking
- Boundary value analysis and equivalence partitioning techniques
- Regression testing after bug fixes

---

## Modules Tested

- User Login
- User Registration
- Form Validation
- User Authentication
- Database Integration (MySQL)
- Error Message Validation

---

## Test Case Sample

| TC ID | Test Scenario | Steps | Expected Output | Actual Output | Status | Result |
|---|---|---|---|---|---|---|
| TC001 | Verify homepage loads without error | 1. Open Chrome and go to https://tutorialsninja.com/demo 2. Press Enter and observe | Homepage should load properly without crash | Homepage loaded successfully without any crash | Pass | Working as Expected |
| TC002 | Verify all navigation menu links are clickable | 1. Open homepage 2. Hover Desktop menu and click Show All Desktops 3. Repeat for other menus | Each menu should open correct category page without errors | All menu links navigated to correct pages without any crash | Pass | Working as Expected |
| TC003 | Verify website logo redirects to homepage | 1. Open any product page 2. Click website logo at top left | User should be redirected back to homepage | Clicking logo successfully redirected to homepage | Pass | Working as Expected |
| TC004 | Verify successful user registration with valid credentials | 1. Click My Account and click Register 2. Enter First Name: Sanjeev, Last Name: R, Email: sanjeev@gmail.com, Phone: 9876543210 3. Enter password and confirm password 4. Check Privacy Policy and click Continue | Account should be created successfully and user lands on success page | Account created successfully and success page displayed with welcome message | Pass | Working as Expected |
| TC005 | Verify registration fails with already registered email | 1. Go to Registration page 2. Enter same email used in TC004 3. Fill other fields correctly 4. Click Continue | Warning message: E-Mail Address is already registered | Warning message displayed as expected | Pass | Working as Expected |
| TC006 | Verify name fields reject invalid inputs | 1. Go to Registration page 2. Enter First Name: 1234!abc, Last Name: 4321cba 3. Fill valid email, phone and password 4. Click Continue | System should restrict numeric and special character inputs in name fields and show validation error | System accepted numeric and special characters — registration completed without any warning | Fail | Bug Raised |

---

## Bug Report Sample

| Bug ID | Summary | Severity | Status |
|---|---|---|---|
| BUG_001 | Login accepts empty password | Critical | Fixed |
| BUG_002 | Registration allows duplicate email | Major | Fixed |
| BUG_003 | Error message not shown for invalid input | Minor | Fixed |

---

## Testing Techniques Used

- Boundary Value Analysis
- Equivalence Partitioning
- Smoke Testing
- Sanity Testing
- Regression Testing
- Exploratory Testing

---

## Tools Used

- Microsoft Excel (Test cases and bug tracking)
- Jira (Bug lifecycle management)
- MySQL (Database validation)
- Chrome DevTools (UI inspection)

---

## About Me

QA Tester | Python | Selenium | Manual & Automation Testing
Internship: Palle Technologies, Bangalore (July 2025 – Jan 2026)
