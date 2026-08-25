HisabDo Mobile App – SQA Testing Report
📌 Project Overview
This repository contains the Software Quality Assurance (SQA) Testing Report for the HisabDo Mobile Application.
The testing was performed as part of an SQA internship task and focused on manually validating the application's authentication, account management, navigation, Guest Mode, and password recovery functionality.
Testing Date: 24 August 2026
Testing Type: Manual Functional, Negative, Boundary, Security & Navigation Testing
Project: HisabDo Mobile Application
🎯 Testing Objectives
The main objectives of this testing activity were to:
Verify the application's core functionality
Test the launch and navigation experience
Validate Guest Mode functionality
Test Create Account functionality
Test Login and authentication
Test Logout and session behavior
Test Forgot Password functionality
Perform negative and boundary testing
Identify security-related issues
Document defects and recommendations
🧪 Test Execution Summary
Metric	Result
Total Test Cases	44
Passed	34
Failed	10
Pass Rate	77.3%
Open Bugs	9
High Severity Bugs	8
Medium Severity Bugs	1
The report identifies password security, duplicate account creation, email verification, authentication consistency, and password recovery as the major areas requiring attention.
📊 Test Coverage
Module / Area	Test Cases
Splash Screen	2
Guest Mode	5
Create Account	22
Login	10
Forgot Password	1
Authentication	4
Testing Approaches
Positive Testing – 13
Navigation Testing – 4
Negative Testing – 20
Boundary Testing – 3
Security Testing – 4
🐞 Key Defects Identified
APP-BUG-001 – Create Account Navigation
The Create Account button from Guest Mode redirects to the Main/Welcome screen instead of opening the Create Account page directly.
Severity: Medium
Priority: Medium
Status: Open
APP-BUG-002 – Weak Password Accepted
The application accepts a weak password such as 123456.
Severity: High
Priority: High
Status: Open
APP-BUG-003 – Numeric-Only Password Accepted
Numeric-only passwords are accepted without sufficient password complexity enforcement.
Severity: High
Priority: High
Status: Open
APP-BUG-004 – Duplicate Account Creation
A duplicate account can be created using the same email address.
Severity: High
Priority: High
Status: Open
APP-BUG-005 – Email Ownership Not Verified
An arbitrary Gmail address can be accepted during registration without ownership verification.
Severity: High
Priority: High
Status: Open
APP-BUG-006 – Email Verification Not Required
An account can become active without completing email verification.
Severity: High
Priority: High
Status: Open
APP-BUG-007 – Multiple Account Creation
Rapidly clicking the Create Account button can result in multiple accounts being created.
Severity: High
Priority: High
Status: Open
APP-BUG-008 – Registration/Login Inconsistency
An account created with an arbitrary Gmail address can be created and logged out successfully, but the same credentials subsequently return a login error.
Severity: High
Priority: High
Status: Open
APP-BUG-009 – Forgot Password Failure
The Forgot Password flow does not complete successfully.
Severity: High
Priority: High
Status: Open
🔐 Security Testing Findings
Security-related testing identified several areas requiring improvement:
Weak passwords can be accepted.
Numeric-only passwords can be accepted.
Duplicate registration is possible.
Email ownership verification is not enforced.
Email verification is not required before activation.
Multiple account creation is possible through rapid repeated submissions.
These findings should be prioritized because they affect account security and authentication integrity.
✅ Working Functionality
Several important application flows were successfully tested, including:
Splash screen
Guest Mode
Sign In navigation
Basic field validation
Valid account creation
Valid login
Wrong credential rejection
Empty-field validation
Logout
Protected screen access after logout
Re-login after logout
Session persistence behavior
💡 Recommendations
Based on the testing results, the following improvements are recommended:
Enforce a strong password policy on both client and server sides.
Prevent duplicate account creation using unique email constraints.
Disable or debounce the Create Account button after successful submission.
Implement email verification through OTP or verification links where required.
Ensure registration and login use consistent account records and authentication identifiers.
Fix and verify the complete Forgot Password flow.
Perform regression testing after fixing the reported defects.
Update defect status only after successful verification.
📁 Project Structure
HisabDo-Mobile-App-SQA/
│
├── README.md
│
└── HisabDo_Mobile_App_SQA_Testing_Report.docx
🛠️ Testing Skills Demonstrated
This project demonstrates practical experience with:
Manual Software Testing
Functional Testing
Negative Testing
Boundary Testing
Security Testing
Navigation Testing
Authentication Testing
Test Case Design
Defect Identification
Bug Reporting
Regression Testing
QA Documentation
📎 Project Documentation
The complete HisabDo Mobile App SQA Testing Report contains:
Executive Summary
Test Execution Summary
Test Coverage
Key Findings
Priority Defects
Detailed Test Case Execution
Detailed Bug Report
Recommendations
Conclusion
Testing Sign-off
Screenshot Evidence
The report contains screenshot evidence from the manual SQA execution as supporting evidence for the documented test results and defects.
👤 Author
Esha Tur Razia
SQA Intern
Project: HisabDo Mobile Application
Testing Date: 24 August 2026
