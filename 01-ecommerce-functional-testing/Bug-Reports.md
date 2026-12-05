# Bug Reports — SauceDemo E-Commerce Functional Testing

## 1. Document Information

| Field | Details |
|---|---|
| Project Name | SauceDemo E-Commerce Functional Testing |
| Application | Swag Labs (SauceDemo) |
| Application URL | https://www.saucedemo.com/ |
| Prepared By | Michael Upshaw |
| Role | Manual QA Tester (Portfolio Project) |
| Document Version | 1.2 |
| Date Created | November 30, 2026 |
| Last Updated | December 4, 2026 |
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
Following completion of all eight planned Authentication test cases on December 4, 2026, BUG-001 remains the only confirmed application defect identified within the executed testing scope.

No additional distinct defects were confirmed during the remaining authentication test cases. BUG-001 remains open and unresolved. The completion of functional testing does not establish that the existing visual defect has been corrected.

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

On December 4, 2026, additional authentication testing was completed using empty username, empty password, empty credential, and locked-out account scenarios.

BUG-001 was not reproduced during the execution of TC-AUTH-004, TC-AUTH-005, TC-AUTH-006, or TC-AUTH-007 at the reported 100% browser zoom. The corresponding authentication error messages were fully visible and readable within the error banner.

These observations indicate that the clipping behavior was not present across all tested authentication error messages. Differences in message length, text wrapping, and error banner sizing may contribute to the observed behavior.

The underlying technical cause remains unconfirmed. The absence of clipping in these additional scenarios does not establish that BUG-001 has been resolved.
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

Additional negative authentication test cases were executed to evaluate other authentication scenarios. BUG-001 was not reproduced during TC-AUTH-004, TC-AUTH-005, TC-AUTH-006, or TC-AUTH-007.

These additional test cases are documented separately as comparative observations and are not classified as affected test cases.

BUG-001 remains open and unresolved.


#### 4.1.15 Authentication Scenario Coverage

| Test Case ID | Authentication Scenario | Functional Result | BUG-001 Observation |
|---|---|---|---|
| TC-AUTH-001 | Valid credentials | Pass | Not Applicable |
| TC-AUTH-002 | Invalid password | Pass | Reproduced |
| TC-AUTH-003 | Invalid username | Pass | Reproduced |
| TC-AUTH-004 | Empty username | Pass | Not Reproduced |
| TC-AUTH-005 | Empty password | Pass | Not Reproduced |
| TC-AUTH-006 | Empty credentials | Pass | Not Reproduced |
| TC-AUTH-007 | Locked-out user | Pass | Not Reproduced |
| TC-AUTH-008 | User logout | Pass | Not Applicable |

All eight planned Authentication test cases satisfied their documented functional expected results.

BUG-001 was reproduced in two of the six negative authentication test cases and was not reproduced in the remaining four.

The valid login and logout scenarios are classified as Not Applicable to BUG-001 because they did not involve the relevant authentication error message.

These findings describe the observed defect behavior across the executed functional test cases and do not represent additional controlled defect investigation attempts.

The defect remains unresolved.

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

### 5.14 Comparative Authentication Testing

Following the original BUG-001 investigation, additional functional authentication testing was completed to evaluate whether the observed text clipping occurred across different authentication scenarios and error messages.

The comparative assessment includes six negative authentication test cases executed between November 30, 2026, and December 4, 2026.

These observations are derived from formal functional test executions and are maintained separately from the original controlled defect investigation.

#### 5.14.1 Comparative Testing Objectives

- Determine whether BUG-001 occurs across different authentication error messages.
- Compare error message length and visible text wrapping.
- Identify authentication scenarios associated with the clipping behavior.
- Document scenarios in which the defect was not reproduced.
- Maintain traceability between functional test cases, defect observations, and supporting evidence.
- Evaluate whether the additional observations support the existing defect hypothesis without establishing an unverified root cause.

#### 5.14.2 Comparative Testing Environment

| Environment Component | Configuration |
|---|---|
| Application | Swag Labs (SauceDemo) |
| Application URL | https://www.saucedemo.com/ |
| Device | MacBook Air 13-inch (2025) |
| Processor | Apple M4 |
| Memory | 16 GB RAM |
| Operating System | macOS 26.7.3 (25G342) |
| Browser | Microsoft Edge |
| Browser Version | 158.0.4370.33 (arm64) |
| Browser Zoom | 100% (reported) |
| Testing Method | Manual Black-Box Functional Testing |
| Tester | Michael Upshaw |

The environment information is based on the documented project configuration and reported execution conditions.

The comparative functional tests were not conducted as a fully controlled experiment. Exact viewport dimensions and internal application rendering properties were not independently measured.

#### 5.14.3 Comparative Observation Log

| Observation ID | Test Case ID | Scenario | Execution Date | Functional Result | BUG-001 Observation | Evidence |
|---|---|---|---|---|---|---|
| COMP-001 | TC-AUTH-002 | Invalid password | November 30, 2026 | Pass | Reproduced | EVD-004 |
| COMP-002 | TC-AUTH-003 | Invalid username | December 2, 2026 | Pass | Reproduced | EVD-010 |
| COMP-003 | TC-AUTH-004 | Empty username | December 4, 2026 | Pass | Not Reproduced | EVD-012 |
| COMP-004 | TC-AUTH-005 | Empty password | December 4, 2026 | Pass | Not Reproduced | EVD-014 |
| COMP-005 | TC-AUTH-006 | Empty credentials | December 4, 2026 | Pass | Not Reproduced | EVD-016 |
| COMP-006 | TC-AUTH-007 | Locked-out user | December 4, 2026 | Pass | Not Reproduced | EVD-018 |

The observation identifiers were assigned retrospectively during documentation revision 1.2.

These observations represent existing functional test executions and do not constitute six newly executed defect investigation attempts.

All six negative authentication test cases satisfied their documented functional expected results.

#### 5.14.4 Error Message Comparison

| Error Message | Character Count | Related Test Cases | Clipping Observed |
|---|---:|---|---|
| Epic sadface: Username is required | 34 | TC-AUTH-004, TC-AUTH-006 | No |
| Epic sadface: Password is required | 34 | TC-AUTH-005 | No |
| Epic sadface: Sorry, this user has been locked out. | 50 | TC-AUTH-007 | No |
| Epic sadface: Username and password do not match any user in this service | 73 | TC-AUTH-002, TC-AUTH-003 | Yes |

Character counts include spaces and punctuation as displayed in the message strings above.

The shorter required-field and locked-out account error messages were fully visible within the error banner under the tested conditions.

The longer invalid-credentials error message exhibited visible text clipping.

The observed relationship suggests that message length, text wrapping, or available banner space may contribute to the defect.

Character count alone does not establish rendered text dimensions or the underlying technical cause.

#### 5.14.5 Comparative Testing Metrics

| Metric | Result |
|---|---:|
| Negative Authentication Test Cases Evaluated | 6 |
| Functional Test Cases Passed | 6 |
| Functional Test Cases Failed | 0 |
| Functional Pass Rate | 100% |
| Test Cases Reproducing BUG-001 | 2 |
| Test Cases Not Reproducing BUG-001 | 4 |
| Observed Defect Reproduction Proportion | 33.3% |
| Observed Defect Non-Reproduction Proportion | 66.7% |
| Additional Distinct Defects Confirmed | 0 |

Calculation:

Observed Defect Reproduction Proportion = (2 / 6) × 100 = 33.3%

Observed Defect Non-Reproduction Proportion = (4 / 6) × 100 = 66.7%

These percentages describe the six selected negative authentication test cases only.

They do not represent the probability of encountering BUG-001 during general application usage.

These metrics must not be combined with the original investigation attempts because the comparative observations represent different testing objectives and include previously documented executions.

#### 5.14.6 Comparative Investigation Findings

The comparative authentication assessment identified the following findings:

1. BUG-001 was reproduced during invalid password and invalid username authentication testing.

2. Both affected scenarios displayed the same invalid-credentials error message.

3. BUG-001 was not reproduced during empty username, empty password, empty credential, or locked-out account testing.

4. The shorter authentication error messages were fully visible within the error banner under the tested conditions.

5. All six negative authentication test cases satisfied their documented functional expected results.

6. The visual defect did not prevent the application from rejecting invalid, incomplete, or restricted authentication attempts during the executed tests.

7. No additional distinct application defects were confirmed during the comparative assessment.

8. The findings support further investigation into error message length, text wrapping, container dimensions, and browser rendering behavior.

9. The technical root cause remains unconfirmed.

10. BUG-001 remains open and unresolved.

#### 5.14.7 Updated Defect Hypothesis

The comparative testing results provide additional support for the existing hypothesis that BUG-001 may be associated with the rendering of longer authentication error messages within the error banner.

Potential contributing factors include:

- Error message container dimensions.
- Text wrapping behavior.
- Font metrics and line height.
- Available horizontal and vertical space.
- CSS overflow behavior.
- Browser zoom and viewport-dependent rendering.

These potential contributing factors remain hypotheses rather than confirmed technical causes.

No source code inspection, CSS modification, browser developer tools investigation, or controlled message-length boundary testing was performed as part of this comparative assessment.

Further technical investigation would be required to isolate the underlying cause.

#### 5.14.8 Comparative Testing Conclusion

The comparative authentication assessment expanded the documented understanding of BUG-001 across multiple authentication scenarios.

The defect was reproduced in two of six negative authentication test cases and was not reproduced in the remaining four.

The results demonstrate that the observed clipping behavior was not present across every tested authentication error message.

All six negative authentication test cases passed their documented functional expectations despite the presence of the visual defect in two scenarios.

The original controlled investigation and subsequent follow-up observations remain unchanged as historical investigation records.

The comparative findings provide additional supporting evidence but do not establish a confirmed root cause or demonstrate that the defect has been resolved.

BUG-001 remains classified as a Low severity, P3 - Medium priority, open visual defect.

---

---

## 6. Supporting Evidence

### 6.1 Evidence Overview

Supporting evidence was collected throughout functional authentication testing and the investigation of BUG-001.

As of December 4, 2026, a total of 20 screenshots have been collected, reviewed, sanitized, and published within the project repository.

The evidence collection includes:

- Positive authentication testing.
- Negative authentication testing.
- Required-field validation.
- Locked-out account validation.
- User logout validation.
- Original defect investigation.
- Follow-up defect validation.
- Comparative authentication observations.

Each screenshot is assigned a unique evidence identifier to maintain traceability between functional test cases, defect reports, investigation observations, and supporting documentation.

Original screenshots are preserved locally, while sanitized copies are maintained within the GitHub repository.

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
| EVD-011 | TC-AUTH-004 | Before login with empty username | N/A | [View Evidence](Screenshots/TC-AUTH-004_01_Before-Login.png) |
| EVD-012 | TC-AUTH-004 | Username-required validation message | N/A | [View Evidence](Screenshots/TC-AUTH-004_02_After-Login.png) |
| EVD-013 | TC-AUTH-005 | Before login with empty password | N/A | [View Evidence](Screenshots/TC-AUTH-005_01_Before-Login.png) |
| EVD-014 | TC-AUTH-005 | Password-required validation message | N/A | [View Evidence](Screenshots/TC-AUTH-005_02_After-Login.png) |
| EVD-015 | TC-AUTH-006 | Before login with both credentials empty | N/A | [View Evidence](Screenshots/TC-AUTH-006_01_Before-Login.png) |
| EVD-016 | TC-AUTH-006 | Required-field validation with empty credentials | N/A | [View Evidence](Screenshots/TC-AUTH-006_02_After-Login.png) |
| EVD-017 | TC-AUTH-007 | Before login with locked-out account | N/A | [View Evidence](Screenshots/TC-AUTH-007_01_Before-Login.png) |
| EVD-018 | TC-AUTH-007 | Locked-out account error message | N/A | [View Evidence](Screenshots/TC-AUTH-007_02_After-Login.png) |
| EVD-019 | TC-AUTH-008 | Authenticated inventory interface before logout | N/A | [View Evidence](Screenshots/TC-AUTH-008_01_Before-Logout.png) |
| EVD-020 | TC-AUTH-008 | Login interface following successful logout | N/A | [View Evidence](Screenshots/TC-AUTH-008_02_After-Logout.png) |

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

#### 6.3.4 TC-AUTH-004 — Empty Username Validation

**Execution Date:** December 4, 2026

**Test Data:**

- Username: Empty
- Password: secret_sauce

**Before Execution — EVD-011**

![TC-AUTH-004 Before Login](Screenshots/TC-AUTH-004_01_Before-Login.png)

**After Execution — EVD-012**

![TC-AUTH-004 After Login](Screenshots/TC-AUTH-004_02_After-Login.png)

**Observed Result:**

The application prevented authentication and displayed the following validation message:

> Epic sadface: Username is required

The user remained on the login page. The validation message was fully visible without clipping.

| Assessment | Result |
|---|---|
| Functional Test Result | Pass |
| BUG-001 Observation | Not Reproduced |
| Comparative Observation | COMP-003 |
| Additional Distinct Defects Confirmed | None |

#### 6.3.5 TC-AUTH-005 — Empty Password Validation

**Execution Date:** December 4, 2026

**Test Data:**

- Username: standard_user
- Password: Empty

**Before Execution — EVD-013**

![TC-AUTH-005 Before Login](Screenshots/TC-AUTH-005_01_Before-Login.png)

**After Execution — EVD-014**

![TC-AUTH-005 After Login](Screenshots/TC-AUTH-005_02_After-Login.png)

**Observed Result:**

The application prevented authentication and displayed the following validation message:

> Epic sadface: Password is required

The user remained on the login page. The validation message was fully visible without clipping.

| Assessment | Result |
|---|---|
| Functional Test Result | Pass |
| BUG-001 Observation | Not Reproduced |
| Comparative Observation | COMP-004 |
| Additional Distinct Defects Confirmed | None |

#### 6.3.6 TC-AUTH-006 — Empty Credential Validation

**Execution Date:** December 4, 2026

**Test Data:**

- Username: Empty
- Password: Empty

**Before Execution — EVD-015**

![TC-AUTH-006 Before Login](Screenshots/TC-AUTH-006_01_Before-Login.png)

**After Execution — EVD-016**

![TC-AUTH-006 After Login](Screenshots/TC-AUTH-006_02_After-Login.png)

**Observed Result:**

The application prevented authentication and displayed the following validation message:

> Epic sadface: Username is required

Red error indicators appeared beside both empty credential fields. The user remained on the login page, and the validation message was fully visible without clipping.

The observed username-required message does not independently establish the application's internal validation order.

| Assessment | Result |
|---|---|
| Functional Test Result | Pass |
| BUG-001 Observation | Not Reproduced |
| Comparative Observation | COMP-005 |
| Additional Distinct Defects Confirmed | None |

#### 6.3.7 TC-AUTH-007 — Locked-Out Account Validation

**Execution Date:** December 4, 2026

**Test Data:**

- Username: locked_out_user
- Password: secret_sauce

**Before Execution — EVD-017**

![TC-AUTH-007 Before Login](Screenshots/TC-AUTH-007_01_Before-Login.png)

**After Execution — EVD-018**

![TC-AUTH-007 After Login](Screenshots/TC-AUTH-007_02_After-Login.png)

**Observed Result:**

The application prevented authentication and displayed the following error message:

> Epic sadface: Sorry, this user has been locked out.

The application enforced the existing account restriction. The user remained on the login page and was not redirected to the product inventory page.

The error message was fully visible without clipping.

| Assessment | Result |
|---|---|
| Functional Test Result | Pass |
| BUG-001 Observation | Not Reproduced |
| Comparative Observation | COMP-006 |
| Additional Distinct Defects Confirmed | None |

#### 6.3.8 TC-AUTH-008 — User Logout Validation

**Execution Date:** December 4, 2026

**Test Data:**

- Authenticated account: standard_user
- Navigation option: Logout

**Before Execution — EVD-019**

![TC-AUTH-008 Before Logout](Screenshots/TC-AUTH-008_01_Before-Logout.png)

**After Execution — EVD-020**

![TC-AUTH-008 After Logout](Screenshots/TC-AUTH-008_02_After-Logout.png)

**Observed Result:**

The application successfully logged the user out and redirected the user to the SauceDemo login page.

The username field, password field, and Login button were displayed. The authenticated product inventory interface was no longer visible.

No unexpected error messages were reported.

| Assessment | Result |
|---|---|
| Functional Test Result | Pass |
| BUG-001 Observation | Not Applicable |
| Additional Distinct Defects Reported | None |

This test evaluated the visible logout behavior and navigation transition.

Internal session invalidation, browser back-button behavior, and direct access to protected application pages were outside the scope of this test.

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
| Positive Authentication Testing | 4 |
| Negative Authentication Testing | 12 |
| Original Defect Investigation | 2 |
| Follow-Up Defect Validation | 2 |
| Total Supporting Evidence | 20 |

All eight planned Authentication test cases have two associated screenshots documenting before-and-after application behavior.

The original defect investigation and follow-up validation are supported by four additional screenshots.

Comparative authentication observations reference existing functional testing evidence and do not increase the total number of unique screenshots.

All 20 evidence files were verified during the Authentication module evidence traceability review.
### 6.8 Evidence Integrity and Privacy

Original screenshots are retained separately in local storage.

Published screenshots have been sanitized to remove unrelated personal browser information, including bookmarks and account-related interface elements.

Sanitization was limited to information unrelated to the application behavior being tested.

Relevant application interfaces, authentication results, error messages, and defect behavior were preserved.

No application defects were artificially introduced or modified for the purpose of evidence collection.

Follow-up screenshots are identified separately from original investigation evidence.

#### 6.8.1 Authentication Module Evidence Traceability Review

**Review Date:** December 4, 2026

A final evidence traceability review was completed following execution of all eight planned Authentication test cases.

| Verification Category | Checks Completed | Result |
|---|---:|---|
| Functional Testing Evidence | 16/16 | Verified |
| Defect Investigation Evidence | 4/4 | Verified |
| Logout Evidence Criteria | 6/6 | Verified |
| Evidence Integrity Checks | 10/10 | Verified |
| Total Verification Checks | 36/36 | Complete |

During the review, two TC-AUTH-007 screenshots were identified outside the designated Screenshots directory.

The screenshots were relocated to the correct directory, and the misplaced copies were removed.

The final review confirmed that all 20 screenshots were accessible within the designated directory and that the evidence filenames matched the documented test case references.

This correction was classified as a documentation organization issue rather than an application defect.

The original evidence files remain preserved locally.

### 6.9 Evidence Conclusion

The completed Authentication module evidence collection contains 20 uniquely identified screenshots supporting functional testing, defect investigation, follow-up validation, and comparative authentication observations.

The evidence provides traceability across all eight planned Authentication test cases and the confirmed visual defect BUG-001.

All eight functional test cases satisfied their documented expected results.

BUG-001 was reproduced during invalid password and invalid username testing but was not reproduced during the four remaining negative authentication scenarios.

The evidence traceability review confirmed that all 20 screenshots were accessible, correctly organized, and associated with their corresponding test cases or investigation activities.

Original evidence is preserved locally, while sanitized evidence is maintained within the public project repository.

The supporting evidence does not establish the technical root cause of BUG-001 or demonstrate that the defect has been resolved.

BUG-001 remains open and unresolved.

---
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

All eight planned Authentication test cases were executed and satisfied their documented functional expected results.

The completed authentication testing included:

- Successful authentication using valid credentials.
- Authentication rejection using an invalid password.
- Authentication rejection using an invalid username.
- Required username validation.
- Required password validation.
- Required-field validation when both credentials were empty.
- Locked-out account restriction validation.
- Successful user logout.

BUG-001 was reproduced during invalid password and invalid username testing but was not reproduced during the four remaining negative authentication scenarios.

Despite completion of the planned Authentication test cases, the following scenarios remain outside the executed testing coverage:

- Authentication using both an invalid username and an invalid password.
- Credential minimum and maximum length boundaries.
- Special characters and whitespace handling.
- Case sensitivity validation.
- Repeated unsuccessful authentication attempts.
- Session expiration and timeout behavior.
- Internal session invalidation following logout.
- Direct access to protected application pages following logout.
- Browser back-button behavior following logout.
- Comprehensive cross-browser testing.
- Mobile device and responsive layout testing.
- Comprehensive accessibility testing.
- Authentication behavior under different network conditions.

Completion of the planned Authentication test cases does not establish exhaustive authentication coverage.

Additional testing would be required to evaluate the remaining scenarios and determine whether BUG-001 occurs under other application conditions.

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

As of December 4, 2026, the supporting evidence collection contains 20 screenshots, including 16 functional testing screenshots and four defect investigation screenshots.

All eight planned Authentication test cases are supported by before-and-after screenshots.

Although the evidence documents visible application behavior, screenshots represent individual moments during test execution and do not independently establish continuous application behavior.

Certain execution conditions, including browser zoom percentages and masked password values, are supported by tester observations and documented execution records rather than independently visible screenshot information.

The evidence does not establish internal application state, server-side authentication behavior, session invalidation, or the technical root cause of BUG-001.

The final evidence traceability review confirmed that all 20 published screenshots were accessible and correctly associated with their documented testing activities.

The completed Authentication module produced the following functional testing results:

- Planned test cases: 8
- Executed test cases: 8
- Passed test cases: 8
- Failed test cases: 0
- Functional pass rate: 100%
- Planned test execution rate: 100%
- Confirmed unique application defects: 1

The 100% functional pass rate applies only to the documented expected results of the eight executed test cases.

It does not indicate that the application is defect-free or that every possible authentication scenario has been evaluated.

The comparative authentication assessment identified BUG-001 in two of six negative authentication test cases, representing an observed reproduction proportion of 33.3%.

The original investigation and follow-up validation produced a combined historical reproduction rate of 80%.

These percentages represent separate testing activities and must not be combined or interpreted as the probability of encountering BUG-001 during general application usage.

The comparative assessment references existing functional test executions and does not represent additional controlled investigation attempts.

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

### 7.7 Confirmed vs. Unverified Findings

| Finding | Verification Status |
|---|---|
| Successful authentication using valid credentials | Confirmed |
| Authentication rejection using an invalid password | Confirmed |
| Authentication rejection using an invalid username | Confirmed |
| Required username validation | Confirmed |
| Required password validation | Confirmed |
| Required-field validation when both credentials are empty | Confirmed |
| Locked-out account restriction enforcement | Confirmed |
| Successful visible logout behavior | Confirmed |
| BUG-001 reproduction during invalid password testing | Confirmed |
| BUG-001 reproduction during invalid username testing | Confirmed |
| BUG-001 non-reproduction during four additional negative authentication scenarios | Confirmed under tested conditions |
| BUG-001 reproduction at 100% zoom during the documented investigation | Confirmed under tested conditions |
| BUG-001 non-reproduction at 150% zoom during the documented investigation | Confirmed under tested conditions |
| Relationship between longer error messages and observed clipping | Observed association |
| Exact technical root cause of BUG-001 | Unverified |
| CSS overflow as the underlying cause | Unverified |
| Internal authentication validation order | Unverified |
| Internal session invalidation following logout | Unverified |
| Defect behavior across other browsers and devices | Unverified |
| Comprehensive accessibility impact | Unverified |
| Permanent resolution of BUG-001 | Unverified |

Confirmed findings are limited to the documented testing environment, executed test cases, tester observations, and supporting evidence.

Observed associations and technical hypotheses must not be represented as established root causes.

BUG-001 remains open and unresolved.

### 7.8 Recommended Future Investigation

The following activities are recommended to expand testing coverage and further investigate BUG-001.

#### 7.8.1 Defect-Specific Investigation

- Inspect the error banner using browser developer tools.
- Examine CSS height, width, padding, line-height, and overflow properties.
- Measure the rendered dimensions of the error message container.
- Evaluate text wrapping behavior at different viewport dimensions.
- Conduct controlled message-length testing if supported by the testing environment.
- Compare behavior across Microsoft Edge, Google Chrome, Safari, and Mozilla Firefox.
- Evaluate the impact of browser font settings and display scaling.
- Conduct accessibility-focused testing of authentication error messages.
- Perform defect confirmation testing if a corrective change becomes available.

#### 7.8.2 Additional Authentication Coverage

- Test authentication using both invalid credential values.
- Evaluate credential length boundaries.
- Test whitespace and special character handling.
- Evaluate username and password case sensitivity.
- Test repeated unsuccessful authentication attempts.
- Evaluate session expiration behavior.
- Test direct navigation to protected pages following logout.
- Evaluate browser back-button behavior following logout.

#### 7.8.3 Regression Testing

If BUG-001 is corrected in a future application update, regression testing should include:

- TC-AUTH-002 — Invalid password.
- TC-AUTH-003 — Invalid username.
- TC-AUTH-004 — Empty username.
- TC-AUTH-005 — Empty password.
- TC-AUTH-006 — Empty credentials.
- TC-AUTH-007 — Locked-out account.
- Additional authentication scenarios potentially affected by the corrective change.

Regression testing should verify that the corrective change does not introduce new authentication or visual rendering defects.

These activities are recommendations for future testing and have not been completed as part of the current investigation.


### 7.9 Limitations Conclusion

The completed Authentication module provides documented functional testing coverage across eight planned test cases, supported by 20 evidence screenshots and one confirmed application defect.

All eight planned functional test cases satisfied their documented expected results.

The original defect investigation, follow-up validation, and comparative authentication assessment expanded the documented understanding of BUG-001.

However, the results remain limited to the executed scenarios, documented environment, available evidence, and manual black-box testing methodology.

The investigation did not establish the technical root cause of BUG-001, exhaustive authentication coverage, comprehensive cross-browser compatibility, or internal application behavior.

The absence of defect reproduction in selected authentication scenarios does not establish that the defect has been corrected.

Further technical investigation and additional testing would be required to address the remaining limitations.

BUG-001 remains classified as a Low severity, P3 - Medium priority, open visual defect.

---

---

## 8. Revision History

### 8.1 Document Revision Record

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0 | November 30, 2026 | Michael Upshaw | Initial document creation, defect identification, detailed defect reporting, investigation results, supporting evidence, follow-up validation, and investigation limitations. |
| 1.1 | December 2, 2026 | Michael Upshaw | Expanded BUG-001 documentation to include reproduction during TC-AUTH-003 invalid username testing. Added evidence EVD-009 and EVD-010, updated test case traceability and testing coverage limitations, and preserved historical investigation metrics. |
| 1.2 | December 4, 2026 | Michael Upshaw | Completed Authentication module documentation. Added comparative authentication findings, expanded evidence register through EVD-020, documented evidence traceability verification, updated testing limitations and future investigation recommendations, and corrected duplicate subsection formatting. Preserved historical investigation metrics and existing BUG-001 classification. |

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

Following completion of the Authentication module, documentation updates were consolidated into revision 1.2 to maintain consistency across defect reporting, functional test results, comparative observations, supporting evidence, and testing limitations.

Future revisions will continue to preserve historical investigation records while incorporating newly confirmed defects, additional testing evidence, defect status changes, and corrective action verification when applicable.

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

#### 8.3.1 Defect Status at Version 1.2

**Review Date:** December 4, 2026

| Field | Current Status |
|---|---|
| Document Version | 1.2 |
| Defect ID | BUG-001 |
| Defect Status | New |
| Severity | Low |
| Priority | P3 - Medium |
| Resolution | Unresolved |
| Related Test Cases | TC-AUTH-002, TC-AUTH-003 |
| Confirmed Unique Defects | 1 |
| Open Defects | 1 |
| Closed Defects | 0 |
| Authentication Test Cases Executed | 8 |
| Authentication Test Cases Passed | 8 |
| Authentication Test Cases Failed | 0 |
| Functional Pass Rate | 100% |
| Historical Investigation Observations | 20 |
| Historical Defect Reproductions | 16 |
| Historical Reproduction Rate | 80% |
| Comparative Authentication Observations | 6 |
| Comparative Defect Reproductions | 2 |
| Comparative Reproduction Proportion | 33.3% |
| Supporting Evidence Files | 20 |
| Evidence Verification Checks | 36/36 |
| Technical Root Cause | Not Established |

Version 1.2 represents completion of the planned Authentication module testing and associated documentation review.

The comparative authentication observations are maintained separately from the historical defect investigation metrics.

No corrective application change was identified or verified during this revision.

BUG-001 remains open and unresolved.

The completion of Authentication module testing does not indicate completion of the overall SauceDemo E-Commerce Functional Testing project.

#### 8.4.1 Version 1.2 Review Summary

**Review Date:** December 4, 2026

**Reviewed By:** Michael Upshaw

The version 1.2 documentation review included:

- Verification of defect classification and status.
- Verification of functional test case traceability.
- Preservation of historical investigation records.
- Documentation of comparative authentication observations.
- Expansion of the evidence register through EVD-020.
- Verification of evidence identifiers and file references.
- Review of evidence organization and privacy protection.
- Verification of testing metrics and calculations.
- Review of confirmed findings and unverified hypotheses.
- Review of testing limitations and future recommendations.
- Correction of identified documentation formatting inconsistencies.
- Verification of document version and revision history consistency.

The revision consolidates the completed Authentication module findings without modifying historical investigation results or representing unverified technical conclusions as confirmed findings.

Final publication is subject to completion of the version 1.2 document quality review.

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

**Document Version:** 1.2

---

*End of Document*
