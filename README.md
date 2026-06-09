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
| TC007 | Verify telephone field rejects alphabets and accepts only numbers | 1. Go to Registration page 2. Fill valid name and email 3. Enter aerfghyf12 in Telephone field 4. Enter valid password and click Continue | System should show validation error that only numbers are allowed in telephone field | System accepted alphabets in telephone field and completed registration without any error | Fail | Bug Raised |
| TC008 | Verify email field rejects weak or invalid domain format | 1. Go to Registration page 2. Enter email as test@h.in 3. Fill other fields with valid data 4. Click Continue | System should reject email with single character domain as invalid email format | System accepted it as valid email and registration completed without any error or warning | Fail | Bug Raised |
| TC009 | Verify wishlist toggle works on product listing page | 1. Click any menu and select a product 2. Click wishlist heart icon 3. Observe wishlist count increases to 1 4. Click same heart icon again on same product | Clicking wishlist icon again should remove product from wishlist and count should go back to 0 | Clicking heart icon again did not remove product — count stayed at 1. User must navigate to wishlist page separately to remove | Fail | Bug Raised |

---

## Bug Report

| Bug ID | Summary | Severity | Priority | Steps to Reproduce | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|---|
| BUG_001 | Name fields accept numeric and special characters without validation | Major | High | 1. Go to Registration page 2. Enter 1234!abc in First Name and 4321cba in Last Name 3. Fill valid email and password 4. Click Continue | System should show validation error and restrict invalid characters | System accepted invalid input and completed registration without any error | Open |
| BUG_002 | Telephone field accepts alphabets without validation | Major | High | 1. Go to Registration page 2. Enter aerfghyf12 in Telephone field 3. Fill valid name, email and password 4. Click Continue | System should restrict alphabets and show validation error | System accepted alphabets and completed registration without any error | Open |
| BUG_003 | Email field accepts weak domain format | Minor | Medium | 1. Go to Registration page 2. Enter test@h.in as email 3. Fill other fields valid 4. Click Continue | System should reject single character domain as invalid email format | System accepted weak domain format and completed registration successfully | Open |
| BUG_004 | Wishlist toggle does not remove product on second click | Major | Medium | 1. Open any product listing page 2. Click wishlist heart icon — count goes to 1 3. Click same heart icon again on same product | Product should be removed from wishlist and count should go back to 0 | Product not removed — count stayed at 1. Separate navigation to wishlist page required to remove | Open |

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
