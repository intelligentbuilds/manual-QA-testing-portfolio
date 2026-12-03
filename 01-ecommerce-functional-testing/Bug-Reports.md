# Bug Reports — SauceDemo E-Commerce Functional Testing

## 1. Document Information

| Field | Details |
|---|---|
| Project Name | SauceDemo E-Commerce Functional Testing |
| Application | Swag Labs (SauceDemo) |
| Application URL | https://www.saucedemo.com/ |
| Prepared By | Michael Upshaw |
| Role | Manual QA Tester (Portfolio Project) |
| Document Version | 1.1 |
| Date Created | November 30, 2026 |
| Last Updated | December 2, 2026 |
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
| BUG-001 | Authentication | Authentication error message text is clipped within the error banner at multiple browser zoom levels | Low | P3 - Medium | New | TC-AUTH-002, TC-AUTH-003 |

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
| Related Test Cases | TC-AUTH-002, TC-AUTH-003 |
| Assigned To | Unassigned |
| Resolution | Unresolved |
| Root Cause | Not established |

#### 4.1.2 Defect Description

When a user attempts to log in to the SauceDemo application using a valid username and an invalid password, the application correctly rejects the authentication attempt and displays an error message.

However, portions of the error message text are vertically clipped at the top and bottom of the red error banner, reducing the readability of the displayed message.

The issue was initially discovered during the execution of TC-AUTH-002 and was subsequently reproduced through controlled testing involving different browser window configurations, browser zoom levels, and minimum font size settings.

Authentication functionality continues to operate as expected. The defect affects the visual presentation and readability of the authentication error message.

On December 2, 2026, BUG-001 was reproduced during the execution of TC-AUTH-003 using an invalid username and a valid password. This additional occurrence confirms that the observed visual defect is not limited to the original invalid-password authentication scenario. Authentication functionality continued to operate as expected.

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
#### 4.1.14 Related Test Case Status

| Test Case ID | Test Case Title | Functional Result | Associated Defect |
|---|---|---|---|
| TC-AUTH-002 | Verify login with an invalid password | Pass | BUG-001 |
| TC-AUTH-003 | Verify login with an invalid username | Pass | BUG-001 |

Both functional test cases remain marked as Pass because the expected authentication behavior was satisfied.

The visual defect is documented separately as BUG-001.

Multiple test cases are associated with the same defect to maintain traceability and prevent duplicate defect reporting.

---

## 5. Defect Investigation and Reproduction Results

### 5.1 Investigation Overview

| Field | Details |
|---|---|
| Investigation ID | INV-001 |
| Associated Defect | BUG-001 |
| Related Test Case | TC-AUTH-002 |
| Investigated By | Michael Upshaw |
| Investigation Date | November 30, 2026 |
| Investigation Method | Manual Defect Reproduction and Environmental Isolation |
| Investigation Status | Completed |
| Defect Reproducibility | Confirmed |
| Technical Root Cause | Not established |

The purpose of this investigation was to determine whether the authentication error message clipping was reproducible and identify environmental conditions that influenced its occurrence.

The investigation included repeated execution of the invalid-password authentication scenario while comparing browser window configurations, zoom levels, and minimum font size settings.

### 5.2 Investigation Objectives

- Determine whether the observed visual defect is consistently reproducible.
- Evaluate whether browser window size influences the defect.
- Identify the browser zoom levels at which clipping occurs.
- Investigate whether minimum font size settings contribute to the issue.
- Identify a potential workaround.
- Collect supporting evidence for defect documentation.
- Distinguish confirmed observations from unverified technical hypotheses.

### 5.3 Controlled Testing Variables

| Variable | Configuration |
|---|---|
| Application | SauceDemo |
| Operating System | macOS |
| Browser | Microsoft Edge |
| Username | standard_user |
| Password | invalid_password |
| Authentication Scenario | Valid username with invalid password |
| Browser Window | Resized and maximized |
| Browser Zoom Levels | 80%, 90%, 100%, 125%, and 150% |
| Minimum Font Size | Custom and Medium (Recommended) |
| Browser Profile | Existing profile |
| Execution Method | Manual |

The application, browser, operating system, and authentication test data remained consistent throughout the investigation.

Environmental variables were adjusted individually where practical to evaluate their relationship with the observed defect.

### 5.4 Investigation Result Definitions

| Result | Definition |
|---|---|
| Reproduced | Authentication error message text is visibly clipped. |
| Not Reproduced | Authentication error message text is fully visible and readable. |
| Blocked | Environmental or application conditions prevent completion of the investigation attempt. |

These results describe defect reproducibility and are separate from the functional Pass or Fail status of TC-AUTH-002.

### 5.5 Detailed Investigation Execution Log

| Attempt ID | Investigation Phase | Window State | Browser Zoom | Minimum Font Size | Result |
|---|---|---|---|---|---|
| INV-001-01 | Original Environment | Resized | 100% | Custom | Reproduced |
| INV-001-02 | Original Environment | Resized | 100% | Custom | Reproduced |
| INV-001-03 | Original Environment | Resized | 100% | Custom | Reproduced |
| INV-001-04 | Window Comparison | Maximized | 100% | Custom | Reproduced |
| INV-001-05 | Window Comparison | Maximized | 100% | Custom | Reproduced |
| INV-001-06 | Window Comparison | Maximized | 100% | Custom | Reproduced |
| INV-001-07 | Zoom Comparison | Maximized | 80% | Custom | Reproduced |
| INV-001-08 | Zoom Comparison | Maximized | 90% | Custom | Reproduced |
| INV-001-09 | Zoom Comparison | Maximized | 125% | Custom | Reproduced |
| INV-001-10 | Additional Zoom Observation | Maximized | 150% | Custom | Not Reproduced |
| INV-001-11 | Controlled Confirmation | Maximized | 100% | Custom | Reproduced |
| INV-001-12 | Controlled Confirmation | Maximized | 150% | Custom | Not Reproduced |
| INV-001-13 | Controlled Confirmation | Maximized | 100% | Custom | Reproduced |
| INV-001-14 | Controlled Confirmation | Maximized | 150% | Custom | Not Reproduced |
| INV-001-15 | Controlled Confirmation | Maximized | 100% | Custom | Reproduced |
| INV-001-16 | Font Size Comparison | Maximized | 100% | Medium | Reproduced |
| INV-001-17 | Font Size Comparison | Maximized | 100% | Medium | Reproduced |
| INV-001-18 | Font Size Comparison | Maximized | 100% | Medium | Reproduced |

The initial observation at 150% zoom is included as one investigation attempt. The Custom minimum font size was identified during the subsequent browser settings inspection; its exact numerical value was not recorded.

### 5.6 Investigation Metrics

| Metric | Result |
|---|---:|
| Total Investigation Attempts | 18 |
| Completed Attempts | 18 |
| Reproduced | 15 |
| Not Reproduced | 3 |
| Blocked | 0 |
| Overall Reproduction Rate | 83.3% |
| Reproduction Rate at 100% Zoom | 100% |
| Reproduction Rate at 150% Zoom | 0% |

#### Reproduction Rate Formula

Reproduction Rate = Reproduced Attempts / Completed Unblocked Attempts x 100

Overall Reproduction Rate = (15 / 18) x 100 = 83.3%

The overall reproduction rate represents the combined results across the tested environmental configurations. It does not represent the probability of encountering the defect in general application usage.

### 5.7 Browser Zoom Comparison

| Browser Zoom | Attempts | Reproduced | Not Reproduced | Reproduction Rate |
|---|---:|---:|---:|---:|
| 80% | 1 | 1 | 0 | 100% |
| 90% | 1 | 1 | 0 | 100% |
| 100% | 12 | 12 | 0 | 100% |
| 125% | 1 | 1 | 0 | 100% |
| 150% | 3 | 0 | 3 | 0% |
| Total | 18 | 15 | 3 | 83.3% |

The defect was reproduced at 80%, 90%, 100%, and 125% browser zoom.

At 150% browser zoom, the authentication error message was reported as fully visible, and the clipping was not reproduced.

The results indicate a relationship between browser zoom and the observed rendering behavior.

However, the exact zoom threshold at which the clipping disappears has not been established.

### 5.8 Browser Window Size Comparison

| Window Configuration | Browser Zoom | Minimum Font Size | Attempts | Reproduced |
|---|---|---|---:|---:|
| Resized | 100% | Custom | 3 | 3 |
| Maximized | 100% | Custom | 6 | 6 |

The defect persisted in both resized and maximized browser window configurations.

Maximizing the browser window did not eliminate the clipping under the tested conditions.

Exact viewport dimensions were not recorded. Therefore, the investigation does not establish that viewport dimensions have no influence on the defect.

### 5.9 Controlled Zoom Confirmation

An alternating A-B-A-B-A testing sequence was performed to evaluate whether the defect consistently appeared and disappeared when switching between 100% and 150% browser zoom.

| Sequence | Browser Zoom | Observation | Result |
|---|---|---|---|
| A1 | 100% | Error message text clipped | Reproduced |
| B1 | 150% | Error message fully visible | Not Reproduced |
| A2 | 100% | Error message text clipped | Reproduced |
| B2 | 150% | Error message fully visible | Not Reproduced |
| A3 | 100% | Error message text clipped | Reproduced |

The defect consistently returned when the browser zoom was restored to 100%.

The defect was not reproduced when the browser zoom was increased to 150%.

This controlled comparison provides evidence that browser zoom influences the reproducibility of the visual issue under the tested conditions.

### 5.10 Minimum Font Size Investigation

During the browser appearance settings inspection, the minimum font size was identified as Custom.

A hypothesis was established that the custom minimum font size could contribute to the authentication error message clipping.

The minimum font size was changed to Medium (Recommended) within the existing Microsoft Edge profile.

The browser remained maximized at 100% zoom.

| Minimum Font Size | Browser Zoom | Window State | Attempts | Reproduced |
|---|---|---|---:|---:|
| Custom | 100% | Maximized | 6 | 6 |
| Medium (Recommended) | 100% | Maximized | 3 | 3 |

Changing the minimum font size from Custom to Medium (Recommended) did not resolve the defect.

The investigation establishes that the original custom minimum font size was not required for the issue to occur.

The influence of other font sizes, browser preferences, extensions, or rendering settings remains unverified.

### 5.11 Investigation Findings

| Investigation Area | Finding |
|---|---|
| Defect Reproducibility | Confirmed |
| Original Environment | Defect reproduced consistently |
| Maximized Window | Defect persisted |
| Reduced Browser Zoom | Defect reproduced at 80% and 90% |
| Standard Browser Zoom | Defect reproduced at 100% |
| Increased Browser Zoom | Defect reproduced at 125% |
| 150% Browser Zoom | Defect not reproduced |
| Minimum Font Size Adjustment | Did not resolve the defect |
| Authentication Functionality | Operated as expected |
| Potential Workaround | Increase browser zoom to 150% |
| Technical Root Cause | Not established |

### 5.12 Technical Hypothesis

The observed behavior may be associated with the rendering, sizing, text wrapping, or overflow handling of the authentication error banner.

Browser zoom can influence effective viewport dimensions and the presentation of page elements.

However, no source code inspection, CSS analysis, or browser developer tools investigation was performed to establish the underlying technical cause.

These possibilities are hypotheses and must not be interpreted as confirmed root cause findings.

### 5.13 Investigation Conclusion

BUG-001 is a reproducible visual defect affecting the readability of the authentication error message displayed after an unsuccessful login attempt.

The defect was reproduced in 15 of 18 investigation attempts across multiple browser configurations.

At 100% browser zoom, the defect was reproduced in all 12 reported investigation attempts.

At 150% browser zoom, the defect was not reproduced in any of the three reported observations.

Changing the browser minimum font size did not eliminate the issue.

The investigation provides sufficient evidence to document BUG-001 as a confirmed, environment-dependent visual defect within the tested Microsoft Edge and macOS environment.

The defect remains unresolved, and further technical investigation would be required to determine the underlying cause and implement a permanent correction.

The original functional test case, TC-AUTH-002, remains marked as Pass because the application correctly rejected invalid credentials and displayed an authentication error message.

Investigation attempts are recorded separately from formal functional test case execution metrics.

---

## 6. Supporting Evidence

### 6.1 Evidence Overview

Supporting visual evidence was collected during manual functional testing, defect investigation, and follow-up validation of the SauceDemo authentication workflow.

The evidence documents successful authentication, unsuccessful authentication, authentication error message clipping, browser configuration settings, and the observed difference in error message rendering at 100% and 150% browser zoom.

Each evidence file has been assigned a unique evidence identifier to maintain traceability between test cases, defect reports, and investigation results.

All published screenshots are stored in the Screenshots directory within this project.

### 6.2 Evidence Register

| Evidence ID | Related Test Case | Related Defect | Description | Evidence Link |
|---|---|---|---|---|
| EVD-001 | TC-AUTH-001 | N/A | Login page before valid authentication | [View Screenshot](Screenshots/TC-AUTH-001_01_Before-Login.png) |
| EVD-002 | TC-AUTH-001 | N/A | Product inventory page after successful authentication | [View Screenshot](Screenshots/TC-AUTH-001_02_After-Login.png) |
| EVD-003 | TC-AUTH-002 | N/A | Login form before invalid authentication submission | [View Screenshot](Screenshots/TC-AUTH-002_01_Before-Login.png) |
| EVD-004 | TC-AUTH-002 | BUG-001 | Authentication error message with visible text clipping | [View Screenshot](Screenshots/TC-AUTH-002_02_After-Login.png) |
| EVD-005 | TC-AUTH-002 | BUG-001 | Original Microsoft Edge font configuration | [View Screenshot](Screenshots/AUTH-UI_07_Original-Font-Settings.png) |
| EVD-006 | TC-AUTH-002 | BUG-001 | Defect persists after minimum font size adjustment | [View Screenshot](Screenshots/AUTH-UI_08_Medium-Font_100-Zoom.png) |
| EVD-007 | TC-AUTH-002 | BUG-001 | Follow-up defect reproduction at 100% browser zoom | [View Screenshot](Screenshots/BUG-001_Follow-Up_01_100-Zoom.png) |
| EVD-008 | TC-AUTH-002 | BUG-001 | Follow-up workaround confirmation at 150% browser zoom | [View Screenshot](Screenshots/BUG-001_Follow-Up_02_150-Zoom.png) |
| EVD-009 | TC-AUTH-003 | N/A | Login form containing an invalid username before authentication submission | [View Screenshot](Screenshots/TC-AUTH-003_01_Before-Login.png) |
| EVD-010 | TC-AUTH-003 | BUG-001 | Authentication error message clipping reproduced using an invalid username | [View Screenshot](Screenshots/TC-AUTH-003_02_After-Login.png) |

### 6.3 Functional Testing Evidence

#### 6.3.1 TC-AUTH-001 — Valid Authentication

**Before Authentication — EVD-001**

![Login page before valid authentication](Screenshots/TC-AUTH-001_01_Before-Login.png)

The application login page is displayed before authentication.

**After Authentication — EVD-002**

![Product inventory after successful authentication](Screenshots/TC-AUTH-001_02_After-Login.png)

The application successfully authenticates the user and displays the product inventory page.

**Functional Test Result:** Pass

#### 6.3.2 TC-AUTH-002 — Invalid Authentication

**Before Authentication — EVD-003**

![Login form before invalid authentication](Screenshots/TC-AUTH-002_01_Before-Login.png)

The login form contains the test username and a masked password before submission.

**After Authentication — EVD-004**

![Authentication error message with clipped text](Screenshots/TC-AUTH-002_02_After-Login.png)

The application rejects the invalid credentials and displays an authentication error message.

A visual defect involving clipped error message text is also observed.

**Functional Test Result:** Pass

**Associated Defect:** BUG-001

#### 6.3.3 TC-AUTH-003 — Invalid Username Authentication

**Execution Date:** December 2, 2026

**Test Data:**

- Username: `invalid_user`
- Password: `secret_sauce`

**Before Authentication — EVD-009**

![Login form before invalid username authentication](Screenshots/TC-AUTH-003_01_Before-Login.png)

The login form contains an invalid username and a masked password before submission.

**After Authentication — EVD-010**

![BUG-001 reproduced during invalid username authentication](Screenshots/TC-AUTH-003_02_After-Login.png)

The application correctly rejects the invalid username and displays an authentication error message.

Red error indicators appear beside both credential fields. The user remains on the login page and is not redirected to the product inventory page.

The authentication error message exhibits the same vertical text clipping previously documented under BUG-001.

**Reported Browser Configuration:**

- Browser: Microsoft Edge
- Operating System: macOS
- Browser Zoom: 100%
- Window State: Maximized

**Functional Test Result:** Pass

**Defect Reproduction Result:** Reproduced

**Associated Defect:** BUG-001

**New Confirmed Defects:** None

This occurrence was identified during formal functional test execution and is recorded separately from the original controlled defect investigation and follow-up validation.

The technical root cause remains unconfirmed.

### 6.4 Original Defect Investigation Evidence

#### 6.4.1 Original Browser Font Settings — EVD-005

![Original Microsoft Edge font settings](Screenshots/AUTH-UI_07_Original-Font-Settings.png)

The original browser configuration identifies the minimum font size setting as Custom.

The exact numerical value of the custom setting was not recorded.

#### 6.4.2 Minimum Font Size Adjustment — EVD-006

![Authentication error clipping after minimum font size adjustment](Screenshots/AUTH-UI_08_Medium-Font_100-Zoom.png)

The authentication error message clipping remains present after the minimum font size is changed to Medium (Recommended).

The browser was maximized and configured at 100% zoom during the reported observation.

The adjustment did not resolve BUG-001.

### 6.5 Follow-Up Defect Validation

| Field | Details |
|---|---|
| Follow-Up Investigation ID | INV-001-FU |
| Associated Defect | BUG-001 |
| Related Test Case | TC-AUTH-002 |
| Tested By | Michael Upshaw |
| Date | November 30, 2026 |
| Browser | Microsoft Edge |
| Window State | Maximized |
| Minimum Font Size | Medium (Recommended) |
| Browser Zoom Levels | 100% and 150% |
| Validation Method | Manual Visual Comparison |
| Follow-Up Observations | 2 |

Follow-up validation was performed to collect additional visual evidence and confirm whether the previously observed relationship between browser zoom and error message clipping remained reproducible.

These observations were collected after the original investigation and are documented separately to preserve the integrity of the original investigation record.

#### 6.5.1 Follow-Up Observation 01 — 100% Browser Zoom

**Evidence ID:** EVD-007

![BUG-001 reproduced at 100 percent browser zoom](Screenshots/BUG-001_Follow-Up_01_100-Zoom.png)

**Expected Behavior:**

The entire authentication error message should be visible and readable within the error banner.

**Actual Behavior:**

The authentication error message is vertically clipped at the top and bottom of the error banner.

**Defect Reproduction Result:** Reproduced

#### 6.5.2 Follow-Up Observation 02 — 150% Browser Zoom

**Evidence ID:** EVD-008

![BUG-001 not reproduced at 150 percent browser zoom](Screenshots/BUG-001_Follow-Up_02_150-Zoom.png)

**Expected Behavior:**

The entire authentication error message should be visible and readable within the error banner.

**Actual Behavior:**

The complete authentication error message is visible and readable without the previously observed vertical clipping.

**Defect Reproduction Result:** Not Reproduced

#### 6.5.3 Side-by-Side Evidence Comparison

| 100% Browser Zoom | 150% Browser Zoom |
|---|---|
| ![Defect reproduced](Screenshots/BUG-001_Follow-Up_01_100-Zoom.png) | ![Defect not reproduced](Screenshots/BUG-001_Follow-Up_02_150-Zoom.png) |
| Defect reproduced | Defect not reproduced |
| Error message text vertically clipped | Entire error message visible |

The visual comparison demonstrates that the error message presentation differs between the two reported browser zoom configurations.

The exact zoom percentages were recorded by the tester but are not independently displayed within the screenshots.

### 6.6 Combined Investigation Metrics

| Metric | Original Investigation | Follow-Up Validation | Combined |
|---|---:|---:|---:|
| Total Observations | 18 | 2 | 20 |
| Defect Reproduced | 15 | 1 | 16 |
| Defect Not Reproduced | 3 | 1 | 4 |
| Reproduction Rate | 83.3% | 50% | 80% |

#### 6.6.1 Combined Results by Browser Zoom

| Browser Zoom | Observations | Reproduced | Not Reproduced | Reproduction Rate |
|---|---:|---:|---:|---:|
| 80% | 1 | 1 | 0 | 100% |
| 90% | 1 | 1 | 0 | 100% |
| 100% | 13 | 13 | 0 | 100% |
| 125% | 1 | 1 | 0 | 100% |
| 150% | 4 | 0 | 4 | 0% |
| Total | 20 | 16 | 4 | 80% |

The follow-up observations support the original investigation findings.

BUG-001 was reproduced in all 13 recorded observations at 100% browser zoom and was not reproduced in any of the four recorded observations at 150% browser zoom.

The combined reproduction rate represents the sampled testing configurations and does not establish the likelihood of encountering the defect across all users or environments.

These observations are not additional formal functional test case executions.

### 6.7 Evidence Coverage Summary

| Evidence Category | Screenshot Count |
|---|---:|
| Positive Authentication Testing | 2 |
| Negative Authentication Testing | 4 |
| Original Defect Investigation | 2 |
| Follow-Up Defect Validation | 2 |
| Total Published Screenshots | 10 |

Representative screenshots were retained to demonstrate relevant application behavior.

Individual screenshots are not available for every original investigation attempt.

The original investigation execution log documents the tester's reported observations, while the available screenshots provide supporting visual evidence for selected conditions.

### 6.8 Evidence Integrity and Privacy

Original screenshots are retained separately in local storage.

Published screenshots have been sanitized to remove unrelated personal browser information, including bookmarks and account-related interface elements.

Sanitization was limited to information unrelated to the application behavior being tested.

Relevant application interfaces, authentication results, error messages, and defect behavior were preserved.

No application defects were artificially introduced or modified for the purpose of evidence collection.

Follow-up screenshots are identified separately from original investigation evidence.

### 6.9 Evidence Conclusion

The collected evidence supports the successful execution of positive and negative authentication test cases and the reproducibility of BUG-001 within the tested environment.

The follow-up screenshots demonstrate the difference in authentication error message rendering between the reported 100% and 150% browser zoom configurations.

The available evidence supports the observed workaround but does not establish the underlying technical root cause or confirm a permanent resolution.

BUG-001 remains open and unresolved.

---

## 7. Investigation Limitations

### 7.1 Purpose

This section identifies the environmental, technical, procedural, and evidence-related limitations associated with the investigation of BUG-001.

Documenting these limitations ensures that investigation findings are interpreted accurately and that conclusions remain supported by the available testing evidence.

### 7.2 Environmental Limitations

| Limitation ID | Limitation | Potential Impact |
|---|---|---|
| LIM-001 | Testing was performed on a single MacBook Air. | Behavior on other hardware configurations remains unverified. |
| LIM-002 | Testing was limited to macOS. | Behavior on Windows, Linux, and other operating systems remains unknown. |
| LIM-003 | Microsoft Edge was the only browser tested. | Cross-browser reproducibility has not been established. |
| LIM-004 | Testing used an existing browser profile. | Other browser preferences or extensions may influence rendering behavior. |
| LIM-005 | Exact viewport dimensions were not recorded. | The relationship between viewport dimensions and text clipping cannot be precisely established. |
| LIM-006 | The original custom minimum font size value was not recorded. | The exact original browser configuration cannot be fully reconstructed from the available documentation. |

### 7.3 Technical Limitations

| Limitation ID | Limitation | Potential Impact |
|---|---|---|
| LIM-007 | Application build version was not confirmed. | Findings cannot be associated with a specific application release. |
| LIM-008 | Application source code was not inspected. | The underlying implementation responsible for the defect remains unknown. |
| LIM-009 | CSS properties and computed element dimensions were not analyzed. | Potential layout and overflow causes remain unverified. |
| LIM-010 | Browser developer tools were not used for technical diagnosis. | Rendering behavior was evaluated through visual observation rather than internal diagnostics. |
| LIM-011 | Backend and API testing were outside the investigation scope. | Internal application behavior was not independently validated. |
| LIM-012 | No application correction was implemented or provided for retesting. | Defect resolution cannot be confirmed. |

### 7.4 Testing Coverage Limitations

The original controlled investigation focused on authentication error message clipping when a valid username and invalid password were submitted.

Subsequent functional testing on December 2, 2026, confirmed that the defect also occurs when an invalid username and valid password are submitted.
The following scenarios were not evaluated as part of this specific defect investigation:

- Authentication error messages generated by credential combinations other than the two confirmed invalid authentication scenarios.
- - Authentication behavior associated with other SauceDemo user accounts.
- Browser zoom levels outside the selected investigation configurations.
- Exact zoom thresholds between 125% and 150%.
- Mobile and tablet browser configurations.
- Comprehensive responsive design testing.
- Cross-browser compatibility testing.
- Formal accessibility compliance testing.
- Automated visual regression testing.

These scenarios may be considered during future testing but are not included in the confirmed findings for BUG-001.

### 7.5 Evidence Limitations

| Limitation ID | Limitation | Potential Impact |
|---|---|---|
| LIM-013 | Individual screenshots are not available for every original investigation attempt. | Some observations are supported by the tester's recorded results rather than individual visual artifacts. |
| LIM-014 | The original investigation execution log was reconstructed from reported observations. | The log is not an independently generated execution record. |
| LIM-015 | Browser zoom percentages are not independently visible in the follow-up screenshots. | Exact zoom configurations rely on the tester's recorded settings. |
| LIM-016 | Published screenshots contain privacy-related redactions. | Unrelated browser information is excluded from public evidence. |
| LIM-017 | Testing was conducted by a single tester. | Independent reproduction by another tester has not been established. |

Ten representative screenshots were retained and published to support functional testing, defect investigation, and follow-up validation.

The absence of individual screenshots for every observation is acknowledged to maintain transparency and evidence integrity.

### 7.6 Investigation Metrics Limitations

The original investigation consisted of 18 recorded attempts, including 15 reproductions and three observations in which the defect was not reproduced.

Two additional follow-up observations were subsequently recorded.

The combined investigation contains 20 observations, including 16 reproductions and four observations in which the defect was not reproduced.

| Metric | Recorded Result |
|---|---:|
| Original Investigation Reproduction Rate | 83.3% |
| Combined Reproduction Rate | 80% |
| Recorded Reproduction Rate at 100% Zoom | 100% (13/13) |
| Recorded Reproduction Rate at 150% Zoom | 0% (0/4) |

These metrics represent the specific environmental configurations evaluated during this investigation.

The sample sizes differ between browser zoom levels, and the observations were not collected through randomized or statistically representative sampling.

Therefore, the reproduction rates must not be interpreted as:

- The percentage of SauceDemo users affected by the defect.
- The probability of encountering the defect across all environments.
- A measure of overall application quality.
- A statistically representative estimate of defect frequency.
- Additional formal functional test case execution results.

### 7.7 Confirmed Findings vs. Unverified Findings

| Finding | Classification |
|---|---|
| Authentication error message text is vertically clipped under the tested conditions. | Confirmed |
| The application correctly rejects the tested invalid credentials. | Confirmed |
| The defect occurs at 100% browser zoom within the tested environment. | Confirmed |
| The defect persists after maximizing the browser window. | Confirmed |
| The defect persists after changing the minimum font size to Medium. | Confirmed |
| The defect was not reproduced at 150% browser zoom. | Confirmed within tested conditions |
| Increasing browser zoom to 150% provides an observed workaround. | Confirmed within tested conditions |
| Browser zoom influences the observed rendering behavior. | Supported by comparative observations |
| A specific CSS property causes the clipping. | Unverified |
| The defect occurs in other browsers or operating systems. | Unverified |
| The defect violates a specific accessibility standard. | Unverified |
| The defect affects all SauceDemo users. | Unverified |
| The defect has been permanently resolved. | Unverified |

### 7.8 Recommended Future Investigation

The following activities are recommended if additional investigation is performed:

1. Reproduce the defect using Google Chrome, Mozilla Firefox, and Safari.
2. Compare behavior across additional operating systems.
3. Record exact browser viewport dimensions.
4. Repeat the investigation using a clean browser profile.
5. Evaluate browser zoom levels between 125% and 150%.
6. Inspect the error banner using browser developer tools.
7. Analyze computed element dimensions, font properties, line height, text wrapping, and overflow behavior.
8. Evaluate authentication error messages generated by additional invalid credential scenarios.
9. Request independent defect reproduction by another tester.
10. Perform confirmation testing after a correction becomes available.
11. Conduct targeted regression testing of the authentication workflow following a verified correction.

These activities are recommendations only and have not been completed as part of the current investigation.

### 7.9 Investigation Limitation Conclusion

The available testing results and supporting evidence establish BUG-001 as a reproducible visual defect within the tested Microsoft Edge and macOS environment.

Although the investigation identified environmental conditions that influence defect reproducibility, the underlying technical root cause remains unconfirmed.

The documented limitations do not invalidate the observed defect. They define the boundaries within which the investigation findings can be accurately interpreted.

BUG-001 remains open and unresolved pending further technical investigation, correction, and confirmation testing.

---

## 8. Revision History

### 8.1 Document Revision Record

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0 | November 30, 2026 | Michael Upshaw | Initial document creation, defect identification, detailed defect reporting, investigation results, supporting evidence, follow-up validation, and investigation limitations. |
| 1.1 | December 2, 2026 | Michael Upshaw | Expanded BUG-001 coverage to include TC-AUTH-003, added supporting evidence EVD-009 and EVD-010, and updated defect traceability and testing coverage limitations. |

### 8.2 Document Maintenance

This document will be maintained throughout the SauceDemo E-Commerce Functional Testing project.

Future revisions may include:

- Additional confirmed software defects.
- Updated defect investigation results.
- Additional supporting evidence.
- Changes to defect severity or priority.
- Defect lifecycle status updates.
- Confirmation testing results.
- Regression testing results.
- Verified defect resolutions.

All significant revisions will be recorded in the document revision history.

GitHub commit history provides additional traceability for individual documentation changes.

### 8.3 Defect Status at Initial Publication

| Field | Details |
|---|---|
| Defect ID | BUG-001 |
| Severity | Low |
| Priority | P3 - Medium |
| Defect Status | New |
| Resolution Status | Unresolved |
| Related Test Case | TC-AUTH-002 |
| Original Investigation Attempts | 18 |
| Follow-Up Observations | 2 |
| Combined Observations | 20 |
| Combined Reproductions | 16 |
| Combined Reproduction Rate | 80% |
| Published Evidence Files | 8 |
| Technical Root Cause | Not established |
| Confirmation Testing | Not performed - no correction available |

### 8.4 Document Review

The initial document review will evaluate:

- Defect identification and traceability.
- Accuracy of reproduction steps.
- Expected and actual result documentation.
- Severity and priority justification.
- Investigation results and metric calculations.
- Supporting evidence availability.
- Evidence link functionality.
- Investigation limitations.
- Documentation consistency and readability.

Completion of the document review does not indicate that the reported defect has been resolved.

---

**Prepared By:** Michael Upshaw

**Role:** Manual QA Tester (Portfolio Project)

**Project:** SauceDemo E-Commerce Functional Testing

**Document Version:** 1.0

---

*End of Document*
