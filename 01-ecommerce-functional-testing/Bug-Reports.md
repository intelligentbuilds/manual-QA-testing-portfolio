# Bug Reports — SauceDemo E-Commerce Functional Testing

## 1. Document Information

| Field | Details |
|---|---|
| Project Name | SauceDemo E-Commerce Functional Testing |
| Application | Swag Labs (SauceDemo) |
| Application URL | https://www.saucedemo.com/ |
| Prepared By | Michael Upshaw |
| Role | Manual QA Tester (Portfolio Project) |
| Document Version | 1.0 |
| Date Created | November 30, 2026 |
| Last Updated | November 30, 2026 |
| Document Status | In Progress |
| Testing Method | Manual Software Testing |

---

## 2. Purpose

This document records software defects identified during manual testing of the SauceDemo e-commerce application.

Each defect report includes a unique identifier, description, testing environment, reproduction steps, expected and actual results, severity, priority, supporting evidence, and current status.

Defects are documented based on observed application behavior and reproducible testing results. Potential issues are investigated before being classified as confirmed defects.

The objective of this document is to provide clear, accurate, and actionable information that supports defect investigation, development review, and future retesting.

---

## 3. Defect Summary

| Defect ID | Module | Defect Title | Severity | Priority | Status | Related Test Case |
|---|---|---|---|---|---|---|
| BUG-001 | Authentication | Authentication error message text is clipped within the error banner at multiple browser zoom levels | Low | P3 - Medium | New | TC-AUTH-002 |

### 3.1 Defect Metrics

| Metric | Count |
|---|---:|
| Total Confirmed Defects | 1 |
| Critical Severity | 0 |
| High Severity | 0 |
| Medium Severity | 0 |
| Low Severity | 1 |
| Open Defects | 1 |
| Closed Defects | 0 |

---

## 4. Detailed Bug Reports

### 4.1 BUG-001 — Authentication Error Message Text Clipping

#### 4.1.1 Defect Information

| Field | Details |
|---|---|
| Defect ID | BUG-001 |
| Defect Title | Authentication error message text is clipped within the error banner at multiple browser zoom levels |
| Application | Swag Labs (SauceDemo) |
| Module | Authentication |
| Component | Login Page - Authentication Error Banner |
| Defect Category | UI / Visual |
| Severity | Low |
| Priority | P3 - Medium |
| Status | New |
| Reported By | Michael Upshaw |
| Date Identified | November 30, 2026 |
| Date Reported | November 30, 2026 |
| Related Test Case | TC-AUTH-002 |
| Assigned To | Unassigned |
| Resolution | Unresolved |
| Root Cause | Not established |

#### 4.1.2 Defect Description

When a user attempts to log in to the SauceDemo application using a valid username and an invalid password, the application correctly rejects the authentication attempt and displays an error message.

However, portions of the error message text are vertically clipped at the top and bottom of the red error banner, reducing the readability of the displayed message.

The issue was initially discovered during the execution of TC-AUTH-002 and was subsequently reproduced through controlled testing involving different browser window configurations, browser zoom levels, and minimum font size settings.

Authentication functionality continues to operate as expected. The defect affects the visual presentation and readability of the authentication error message.

#### 4.1.3 Test Environment

| Environment Component | Details |
|---|---|
| Device | MacBook Air 13-inch (M4, 2025) |
| Processor | Apple M4 |
| Memory | 16 GB RAM |
| Operating System | macOS 26.7.3 (25G342) |
| Browser | Microsoft Edge |
| Browser Version | 158.0.4370.33 (ARM64), recorded in test plan |
| Application URL | https://www.saucedemo.com/ |
| Application Environment | Public demonstration environment |
| Application Build Version | Not confirmed |
| Baseline Browser Zoom | 100% |
| Browser Window State | Resized and maximized |
| Browser Font Size | Medium (Recommended) |
| Minimum Font Size | Custom and Medium (Recommended) |
| Testing Method | Manual UI Testing |

#### 4.1.4 Preconditions

- Microsoft Edge is open.
- The SauceDemo login page is accessible.
- The user is not currently authenticated.
- Browser zoom is set to 100%.
- Username and Password fields are available.
- The application is ready to accept login credentials.

#### 4.1.5 Test Data

| Field | Test Value |
|---|---|
| Username | standard_user |
| Password | invalid_password |
| Username Classification | Valid |
| Password Classification | Invalid |

#### 4.1.6 Steps to Reproduce

1. Open Microsoft Edge.
2. Set the browser zoom level to 100%.
3. Navigate to https://www.saucedemo.com/.
4. Ensure the user is logged out.
5. Refresh the login page.
6. Enter `standard_user` in the Username field.
7. Enter `invalid_password` in the Password field.
8. Click the Login button.
9. Observe the authentication error banner.
10. Inspect the visibility of the text at the top and bottom of the error banner.

#### 4.1.7 Expected Result

- The application rejects the invalid password.
- An appropriate authentication error message is displayed.
- The entire error message is visible and readable.
- Text fits within the error banner without clipping or overflow.
- The user remains on the login page.
- Access to the product inventory page is not granted.

#### 4.1.8 Actual Result

- The application correctly rejects the invalid password.
- Red error indicators appear beside the Username and Password fields.
- The authentication error banner is displayed.
- Portions of the first and last lines of the error message are vertically clipped.
- The user remains on the login page.
- The user is not redirected to the product inventory page.

Observed authentication error message:

> Epic sadface: Username and password do not match any user in this service

#### 4.1.9 Expected vs. Actual Behavior

| Validation Point | Expected Behavior | Actual Behavior | Result |
|---|---|---|---|
| Authentication | Invalid credentials rejected | Invalid credentials rejected | Pass |
| Error Message | Authentication error displayed | Authentication error displayed | Pass |
| Error Text Visibility | Entire message visible | Text partially clipped | Fail |
| Error Banner Layout | Text contained without clipping | Vertical text clipping observed | Fail |
| Navigation | User remains on login page | User remains on login page | Pass |
| Inventory Access | Access denied | No inventory access observed | Pass |

#### 4.1.10 User and Business Impact

The defect reduces the readability of authentication feedback and may make it more difficult for users to understand why a login attempt was unsuccessful.

Potential impacts include:

- Reduced clarity of authentication error messages.
- Degraded user experience during unsuccessful login attempts.
- Potential accessibility and readability concerns.
- Reduced visual consistency of the login interface.

The issue does not prevent users from entering credentials, submitting the login form, or successfully authenticating with valid credentials under the conditions previously tested.

No authentication bypass was observed during this test.

#### 4.1.11 Severity Justification

**Severity: Low**

The defect affects the visual presentation and readability of an authentication error message. Core authentication functionality remains operational, and invalid credentials are correctly rejected.

The defect does not prevent completion of the primary login workflow.

#### 4.1.12 Priority Justification

**Priority: P3 - Medium**

The login page is a primary entry point into the application. Authentication feedback should be clearly presented and readable.

Although the issue does not prevent authentication, correcting the visual presentation would improve usability and consistency.

Severity and priority are proposed classifications for this portfolio project and have not been assigned by the application development team.

#### 4.1.13 Observed Workaround

Increasing the Microsoft Edge browser zoom level to 150% resulted in the authentication error message becoming fully visible during the reported investigation attempts.

Returning the browser zoom level to 100% caused the clipping to reappear.

This is an observed environment-specific workaround and not a permanent resolution.

#### 4.1.14 Related Test Case Status

| Field | Details |
|---|---|
| Test Case ID | TC-AUTH-002 |
| Test Case Title | Verify login with an invalid password |
| Functional Test Result | Pass |
| Associated Defect | BUG-001 |
| Defect Category | UI / Visual |

TC-AUTH-002 remains marked as Pass because the original functional authentication expectations were satisfied.

The additional visual validation failure is documented separately as BUG-001 to maintain accurate test execution results and defect traceability.

---
