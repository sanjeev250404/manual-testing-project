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

| Test Case ID | Test Scenario | Expected Result | Status |
|---|---|---|---|
| TC_001 | Login with valid credentials | User redirected to dashboard | Pass |
| TC_002 | Login with wrong password | Error message displayed | Pass |
| TC_003 | Login with empty fields | Validation error shown | Pass |
| TC_004 | Register with duplicate email | Error message displayed | Pass |
| TC_005 | Register with empty password | Validation error shown | Pass |
| TC_006 | Form field with special characters | Input rejected or sanitized | Pass |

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
