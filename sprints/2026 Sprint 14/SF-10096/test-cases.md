# SF-10096: Client Web Portal New Case Category — Test Cases

Source: Requirements (SF-10096-1, Solution Architect Delivery Template: Solution Summary items 1, 2, 3, 5, 6 and 7, Functional Requirements FR-1 to FR-3, FR-5 to FR-9 and FR-11, Test Scenarios T1 to T12, T15 to T17, Data Mapping table, Business Rules and Risks R1 to R9). The Description is background only.
Scope: New pick list value "Client ACH Credit Authorization Form" on the Client Web Portal Visualforce page, mapping to Case fields on submit, direct routing to the ACH queue through the existing assignment rule, attachment-required rule on the VF page, files on the case, client confirmation, removal of "Reimbursement Account" from the first drop-down, security and visibility checks, and regression of General Request, other categories and email-to-case. Out of scope: instruction/help text (removed), the first-30-day report, dashboard and zero-count notification (removed), Complink keying, the ACH team's later work on the case, success-metric baselines, and the Compliance/Security review itself (verification of sign-off only).
Generated: 2026-11-23

Assumptions:
- The requirements document is marked Draft v0.2 with "Aha! status: In Solution Design" and Approval Status "Pending", while the feature in Aha! shows Grooming Complete. Confirm the requirements are final before execution.
- Removed scope (struck through, not tested): FR-4 and T14 (instruction/help text), the Business Rule help text, Solution Summary item 4, FR-10 and T13 (reporting for the first 30 days, dashboard, zero-count notification), and the word "Anthem" in the orgs assumption. The User Journey step 3 still says "Instruction text appears", which conflicts with the removal. Cases follow the removal and do not expect instruction text. Confirm with the PO. Case SF-10096.5 only records whether any text is shown.
- Direct Bill: Solution Summary item 1 says the value is shown for both COBRA and Direct Bill, but T2 says "New value appears (or per business decision)". Cases expect the value to appear for both. Confirm with the PO.
- Names are taken from the feature.md, which cites production. Verify each in the QA sandbox: pick list labels, the Case fields Primary_Category__c and Secondary_Category__c and their values (COBRA/DB Client Premiums, Client/Carrier ACH Form, COBRA/DB Client Services, General Inquiry), Record Types Client Case and WageWorks, Origin "Web - Client", queue "COBRA FinOps - Client/Carrier Credit ACH", assignment rule entry 85, profile "WWSites Site Guest User", profiles "Supporting Departments" and "Relationship Management User - COBRA", and the permission sets Lightning Enabled, Participant Service Management, Customer Operations Participant Cases and External Non DIS user. The Description labels the queue "COBRA FinOps - COBRA Client/Carrier Credit ACH"; the hyphenated name in the Data Mapping table is used here (Risk R3).
- The portal URL, the VF page name, the test client and member portal users, and the QA sandbox account setup are not given. Steps say "the Client Web Portal in the QA sandbox" and "the test client portal user". Obtain them from the developer.
- The full contents of the "What can we help you with today?" list (other than COBRA, Direct Bill and Reimbursement Account) and of the category list are not stated, and the category list may differ for COBRA and Direct Bill. The category values in the mockup are grouped with commas (for example "Address Change, Name Change"). Confirm which items are separate list entries. Steps compare against the list the tester captures before the build (baseline) and the mockup.
- Exact wording of error messages (no file attached, file too large) is not given beyond "clear message". Steps record the actual text. Confirm wording with the PO.
- File handling: the Visualforce upload maximum is 10 MB per file, the Apex synchronous heap limit is about 6 MB, and allowed file types and any limit on number of files are "to be confirmed by the developer". The 5-page figure is guidance and is not enforced. Expected results for the 6 MB, over-10 MB and unsupported-type cases depend on the developer finding. Cases record the actual behavior and require that no incomplete case is created.
- Whether the existing automatic confirmation email fires for portal-created cases is marked [Assumption] in the requirements. The QA sandbox may suppress or redirect email (deliverability setting). Use a test email address such as test.client@example.com that the sandbox can deliver to, and confirm the setting with the developer.
- The requirement says no earlier assignment rule entry should capture the case. The Setup criteria of entry 85 are quoted in the requirements (Record Type WageWorks or Client Case, Assign Using Account Owners = False, the two categories). Queue membership and other rule entries in the sandbox may differ from production.
- The three email-to-case addresses in the requirements are production addresses. Do not send test email to them. Steps use the sandbox equivalents, which the developer must supply. Any production verification is listed in the notes of the case and is a read-only check.
- The five platforms and four portal URLs are not listed. Obtain the list for the spot check in SF-10096.30.
- The four named ACH team users are production users. Steps use sandbox test users who hold the same profile and permission sets (Supporting Departments with role Fin-Ops Member, and Relationship Management User - COBRA). Confirm that the test users and roles match.
- How a "member user" reaches Create a New Case (T16) is not described. Steps say "the test member portal user" and record the actual behavior.
- Compliance/Security review (FR-9, Tyler Klarkowski proposed) is a process item. SF-10096.34 only verifies that sign-off is recorded. Retention and sharing rules for case files are not defined and are not tested.
- Silent failures (case never created), 30-day Apex/VF error monitoring and the success-metric baselines are post-release items and are not covered. SF-10096.28 checks for Apex/VF errors during QA testing only.
- Removing "Reimbursement Account" is expected to change the VF page only, with no change to existing cases. The developer must confirm no other portal logic depends on that value.
- Use synthetic data only: "Test Client Account 0001", test.client@example.com, HRS-TEST-0001, 555-XXX-1234. Test ACH forms must be dummy files with placeholder text and no real bank, routing, account or signature data. Mask any values in test evidence.

---

Test Case Title: SF-10096.1 — UI (FR-1, T1): New value appears in the category list on the COBRA path in the correct position

Test Steps
1  Before the build is deployed (or on an unchanged sandbox if available), note the current values and order of the "How would you categorize your question?" list on the COBRA path as a baseline
2  Login to the Client Web Portal in the QA sandbox as the test client portal user
3  Click Cases, then click Create a New Case
4  In "What can we help you with today?", select COBRA
5  Open the "How would you categorize your question?" drop-down
6  Locate "Client ACH Credit Authorization Form" and note the entry immediately before and after it
7  Compare every other value and the order with the baseline and with the Portal Workflow mockup

Expected
"Client ACH Credit Authorization Form" is listed once, with the exact spelling and capitalization.
It is placed alphabetically after "Address Change, Name Change".
All existing values are still listed in the same order, with no value removed or renamed.
The list opens without a page error.

---

Test Case Title: SF-10096.2 — UI (FR-1, T2): New value appears in the category list on the Direct Bill path

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user
2  Click Cases, then Create a New Case
3  In "What can we help you with today?", select Direct Bill
4  Open the "How would you categorize your question?" drop-down
5  Locate "Client ACH Credit Authorization Form" and note its position
6  Compare the other values with the baseline list for the Direct Bill path

Expected
"Client ACH Credit Authorization Form" is shown after "Address Change, Name Change", as on the COBRA path.
Existing values are unchanged.
If the value is not shown on Direct Bill, record it and confirm with the PO (T2 says "or per business decision").

---

Test Case Title: SF-10096.3 — UI (FR-1): Switching between COBRA and Direct Bill keeps the new value selectable

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user and open Create a New Case
2  Select COBRA, then select "Client ACH Credit Authorization Form" in the category list
3  Change the first drop-down to Direct Bill and check the category list and the selected value
4  Select "Client ACH Credit Authorization Form" again
5  Change the first drop-down back to COBRA and check the list again
6  Refresh the browser page and repeat steps 1 and 2
7  Repeat in a second supported browser

Expected
The value remains available after each change of the first drop-down.
The page does not show duplicate entries or a blank category list.
The selection behaves the same in each browser and the layout is not broken.

---

Test Case Title: SF-10096.4 — Regression (FR-1): Other category selections keep their current behavior on the page

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user and open Create a New Case
2  Select COBRA, then select General Request
3  Note which fields, buttons and messages are displayed (Request Details, Proceed, attachment area)
4  Repeat step 3 for two other categories, for example Eligibility and Plan/Rate
5  Select "Client ACH Credit Authorization Form" and note the same page elements
6  Switch back to General Request and confirm the page elements match step 3

Expected
Existing categories show the same fields and behavior as before the change.
Selecting the new value does not change what is shown for other categories after switching back.
No page error appears.

---

Test Case Title: SF-10096.5 — UI (FR-1, Scope check): Page elements shown when the new value is selected

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user and open Create a New Case
2  Select COBRA, then select "Client ACH Credit Authorization Form"
3  Record all text and fields that appear on the page (Request Details, Proceed, any help or instruction text)
4  Enter a short note in Request Details (no SSN or medical information) and click Proceed
5  Record the attachment area and the SUBMIT REQUEST button

Expected
Request Details, Proceed, the attachment area and SUBMIT REQUEST are available.
Instruction/help text was removed from scope. Record whether any text is shown and raise it with the PO if it is (the User Journey still mentions instruction text).
The existing portal note about avoiding SSN and medical information is still displayed as today.

---

Test Case Title: SF-10096.6 — UI (FR-11, T17): Reimbursement Account is removed from "What can we help you with today?"

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user
2  Click Cases, then Create a New Case
3  Open the "What can we help you with today?" drop-down
4  Review every value in the list
5  Refresh the page and repeat steps 3 and 4
6  Repeat with a second test client portal user from a different test account

Expected
"Reimbursement Account" is not listed.
COBRA and Direct Bill are both still listed.
No other value was added or removed.
The result is the same for both test users.

---

Test Case Title: SF-10096.7 — Regression (FR-11, T1, T2, T7, T8): COBRA and Direct Bill paths still work after Reimbursement Account is removed

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user
2  Select COBRA, select General Request, enter a note and click Proceed, then submit the request
3  Record the case number, open the case as an internal test user and record Record Type, Origin, Primary Category, Secondary Category and Owner
4  Repeat steps 1 to 3 selecting Direct Bill
5  As the test client portal user, open the list of existing cases and confirm that any test case created earlier with Reimbursement Account still opens and displays its data
6  Ask the developer to confirm no other portal logic references the Reimbursement Account value

Expected
Both paths create cases as they do today, with no error.
Case fields and routing match the pre-change behavior recorded for each path.
Existing cases created with Reimbursement Account are unchanged.
The developer confirms no dependency on the removed value, or the dependency is raised.

---

Test Case Title: SF-10096.8 — Positive (FR-2, FR-3, FR-5, T3): Submit the new category with one PDF creates the case with the mapped fields

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user for "Test Client Account 0001"
2  Click Cases, then Create a New Case
3  Select COBRA for "What can we help you with today?"
4  Select "Client ACH Credit Authorization Form" for "How would you categorize your question?"
5  Enter "Test ACH credit authorization HRS-TEST-0001" in Request Details and click Proceed
6  Attach one test PDF named Test_ACH_Form_0001.pdf (dummy content, under 1 MB)
7  Click SUBMIT REQUEST
8  Note the case number from the portal confirmation
9  Login to the QA sandbox as an internal test user, search for the case number and open the case
10 Review Record Type, Case Origin, Primary Category, Secondary Category, Owner, Status and Account

Expected
The case is created with no error.
Record Type = Client Case.
Case Origin = Web - Client.
Primary Category = COBRA/DB Client Premiums.
Secondary Category = Client/Carrier ACH Form.
The case is linked to "Test Client Account 0001".
The case holds Test_ACH_Form_0001.pdf (see SF-10096.20 for file checks).

---

Test Case Title: SF-10096.9 — Positive (FR-2, Data Mapping): Same mapping when the Direct Bill path is used

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user
2  Create a new case with Direct Bill and "Client ACH Credit Authorization Form"
3  Enter "Test Direct Bill ACH HRS-TEST-0002" in Request Details and click Proceed
4  Attach Test_ACH_Form_0002.pdf and click SUBMIT REQUEST
5  Open the case as an internal test user
6  Review Record Type, Origin, Primary Category, Secondary Category and Owner

Expected
The case has the same Record Type, Origin, Primary Category, Secondary Category and owner as the COBRA path case in SF-10096.8.
No field differs because of the first drop-down selection.

---

Test Case Title: SF-10096.10 — Data integrity (FR-2): Field values are set at creation with no later manual change

Test Steps
1  Using the case created in SF-10096.8, open the case as an internal test user
2  Open Case History (or the History related list)
3  Review all entries for Primary Category, Secondary Category, Record Type, Origin and Owner
4  Compare the creation time of the case with the time of any history entry
5  Do not edit the case

Expected
No history entry shows a change to Primary Category, Secondary Category, Record Type or Origin after creation.
The values were present at creation.
Owner shows the queue as the first owner with no later owner change entries caused by automation.

---

Test Case Title: SF-10096.11 — Flow/Automation (FR-3, T3): First owner is the ACH queue, not Assignment Pending or a Complink team

Test Steps
1  Create a case as in SF-10096.8 and record the case number
2  Login to the QA sandbox as an internal test user and open the case
3  Check the Owner field immediately after creation
4  Open Case History and review every Owner entry
5  Open the list view for the queue "COBRA FinOps - Client/Carrier Credit ACH" and confirm the case is listed
6  Open the queue lists for Assignment Pending and for a Complink client services team and confirm the case is not listed

Expected
The Owner is the queue "COBRA FinOps - Client/Carrier Credit ACH".
Case History shows no owner of Assignment Pending or a Complink client services team, and no manual reassignment.
The case appears in the ACH queue list only.

---

Test Case Title: SF-10096.12 — Flow/Automation (FR-3, Risk R2, Open Item 1): No earlier assignment rule entry captures the new-category case

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Case Assignment Rules, open the active rule and review the entries in order, including entry 85 and every entry that runs before it
3  Review the criteria of entry 85 (Record Type, Assign Using Account Owners, Primary Category, Secondary Category) and the queue it assigns to
4  Create three cases through the portal with the new category using three test accounts: one whose account owner is a regular user, one whose account owner is a queue, and one with no special setup
5  For each case, open the case and record the first owner
6  Create one case through the portal with the new category on the Direct Bill path and record the first owner

Expected
Entry 85 criteria match the requirement and the queue name matches the Data Mapping table.
All four cases are owned by "COBRA FinOps - Client/Carrier Credit ACH" at creation.
No earlier entry assigns any of the cases elsewhere.
If any case is routed elsewhere, record the entry that fired and raise it with the SA (Config change is needed only if this test fails).

---

Test Case Title: SF-10096.13 — Positive (FR-5, T4): Submit with multiple files attaches all files

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user
2  Create a new case with COBRA and "Client ACH Credit Authorization Form" and click Proceed
3  Attach three test files: a form PDF of about 3.6 MB (largest known form size), a voided check image and a bank letter PDF, with a combined size of up to 5 pages for the forms
4  Click SUBMIT REQUEST
5  Open the case as an internal test user and review the Files related list
6  Compare file names and sizes with the files that were uploaded

Expected
The case is created once.
All three files are attached to the case with the original names and sizes.
No file is missing or duplicated.
There is no error.

---

Test Case Title: SF-10096.14 — Negative (FR-5, T5): Submission is blocked when no file is attached

Test Steps
1  In the QA sandbox, note the current number of cases created by the portal site guest user for "Test Client Account 0001"
2  Login to the Client Web Portal as the test client portal user and create a new case with "Client ACH Credit Authorization Form"
3  Enter "Test no file HRS-TEST-0003" in Request Details and click Proceed
4  Do not attach a file
5  Click SUBMIT REQUEST
6  Record the message displayed
7  Check the case list in the portal and search Salesforce for a case with the note text from step 3

Expected
Submission is blocked on the VF page with a clear message that a file is required.
No case is created and no partial case or record exists.
The page remains usable and the entered note is kept or the behavior is recorded.
The client does not receive a confirmation email.

---

Test Case Title: SF-10096.15 — Negative (FR-5): Removing the only file or fixing a blocked submit

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user
2  Create a new case with "Client ACH Credit Authorization Form", enter a note and click Proceed
3  Attach one test PDF, then remove it (or clear the file selection) so no file remains
4  Click SUBMIT REQUEST and record the result
5  Attach a test PDF and click SUBMIT REQUEST
6  Search Salesforce for cases created with the note text

Expected
Submission with the removed file is blocked with the same clear message as SF-10096.14.
After attaching a file, the request is submitted successfully.
Exactly one case is created and it holds one file.

---

Test Case Title: SF-10096.16 — Boundary (FR-5): Double click on SUBMIT REQUEST does not create duplicate cases

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user
2  Create a new case with "Client ACH Credit Authorization Form", enter "Test double submit HRS-TEST-0004" and click Proceed
3  Attach one test PDF
4  Double-click SUBMIT REQUEST quickly (or click it twice before the page responds)
5  Search Salesforce for cases with the note text from step 2

Expected
One case is created, or the behavior is recorded. Duplicate cases or a case without its file are raised as a defect.
The confirmation shows a single case number.

---

Test Case Title: SF-10096.17 — Boundary (FR-5, T6): File larger than 10 MB

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user
2  Create a new case with "Client ACH Credit Authorization Form", enter a note and click Proceed
3  Attach a dummy test file of 10.5 MB
4  Click SUBMIT REQUEST and record the message
5  Search Salesforce for a case with the note text
6  Attach a dummy test file of just under 10 MB and click SUBMIT REQUEST
7  Record the outcome and check the case and file

Expected
The oversized file is rejected with a clear error message.
No incomplete case (a case without the required file) is created.
The just-under-10-MB file result matches the developer finding (accepted, or rejected because of the heap limit). Record the actual result.

---

Test Case Title: SF-10096.18 — Boundary (FR-5, T6): File near the Apex heap limit (about 6 MB)

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user
2  Create a new case with "Client ACH Credit Authorization Form", enter a note and click Proceed
3  Attach a dummy file of about 5.5 MB and click SUBMIT REQUEST, then record the result
4  Repeat with new cases using dummy files of about 6 MB and about 6.5 MB
5  For any success, open the case and check the file opens
6  For any failure, record the message and search Salesforce for a partial case

Expected
Each result is either a successful submission with the file attached and readable, or a clear error with no case created, as the developer confirmed.
No case is created without a file.
No unhandled Apex or Visualforce error page is shown to the client.

---

Test Case Title: SF-10096.19 — Negative (FR-5, Open Item 3): Unsupported file types and an empty file

Test Steps
1  Obtain the allowed and blocked file types from the developer
2  Login to the Client Web Portal in the QA sandbox as the test client portal user
3  Create a new case with "Client ACH Credit Authorization Form" and click Proceed
4  Attach a file type the developer lists as blocked (for example an executable or script file renamed with a test name) and click SUBMIT REQUEST
5  Record the result
6  Attach a 0 KB file and click SUBMIT REQUEST
7  Record the result and search Salesforce for partial cases

Expected
Blocked types are rejected with a clear message, or the rule found by the developer is followed.
A 0 KB file result is recorded (accepted or rejected) and matches the developer finding.
No incomplete case is created.

---

Test Case Title: SF-10096.20 — Data integrity (FR-6): Files are stored as Salesforce Files linked to the case

Test Steps
1  Open the case created in SF-10096.13 as an internal test user
2  Open the Files related list and review the file titles, types and sizes
3  Click a file to open the preview and download it
4  Compare the downloaded content with the uploaded dummy file
5  As a System Administrator, run a query or open the file record to confirm the file is a Salesforce File (ContentDocument) linked to the case (ContentDocumentLink)
6  Open the case created in SF-10096.8 and repeat steps 2 to 4

Expected
Each uploaded file appears under Files on the case as a Salesforce File.
The preview and download work and the content matches the upload.
Files are linked to the case as they are for existing portal cases.
No file is linked to a different case or account.

---

Test Case Title: SF-10096.21 — Role-based access (FR-6, T11): ACH team profiles can open the case and view files

Test Steps
1  Create a case with a file as in SF-10096.8
2  Login to the QA sandbox as a test user with the "Supporting Departments" profile and role Fin-Ops Member
3  Open the "COBRA FinOps - Client/Carrier Credit ACH" queue list, open the case and open the file from the Files list
4  Click Take ownership (or the equivalent action for the queue) only if the profile normally can, then check the Owner
5  Logout and login as a test user with the "Relationship Management User - COBRA" profile (role COBRA Support Services)
6  Open the case and the file
7  Repeat step 6 as a test user with the same profile and role Client Services
8  As a System Administrator, review the permission sets assigned to each test user

Expected
Each user can open the case and view and download its files using existing profiles and permission sets.
Each user holds Lightning Enabled, Participant Service Management, Customer Operations Participant Cases and External Non DIS user (as listed in the requirements).
No permission set change was needed. If one was needed, record it (FR-6 says it is raised before UAT).

---

Test Case Title: SF-10096.22 — Sharing (FR-6, Data Governance): Users outside the ACH team do not gain extra access

Test Steps
1  Create a case with a file as in SF-10096.8
2  Login to the QA sandbox as a test user who is not a member of the ACH queue and has a profile that does not normally see Client Case cases of this type
3  Search for the case number and try to open the case and the file
4  Compare the result with the access this user had to existing portal cases before the change
5  As a System Administrator, review the queue members and the sharing for the case

Expected
Access for users outside the ACH team is the same as for existing portal cases.
No profile or permission set gained access as a result of this feature.
The case is not visible to a user who could not see existing Client Case cases.

---

Test Case Title: SF-10096.23 — Positive (FR-7, T10): Client receives the confirmation with the case number

Test Steps
1  Login to the Client Web Portal in the QA sandbox as a test client portal user whose email is test.client@example.com (a mailbox the QA sandbox can deliver to)
2  Create a new case with "Client ACH Credit Authorization Form", attach a dummy PDF and click SUBMIT REQUEST
3  Note the case number shown in the portal
4  Check the test mailbox for the confirmation, allowing a few minutes
5  Compare the case number in the email with the case in Salesforce
6  Compare the email sender, subject and body with the confirmation sent for a General Request case

Expected
The client receives the existing confirmation containing the case number.
The case number matches the created case.
The email format matches the General Request confirmation.
The email does not contain attachment content or banking details.

---

Test Case Title: SF-10096.24 — Negative (FR-7): No internal notification email is sent when the case is created

Test Steps
1  Login to the QA sandbox as an ACH queue test user with a mailbox that the sandbox can deliver to, and confirm the user's email notification settings for queue cases
2  Create a case through the portal with the new category and a dummy PDF
3  Wait 10 minutes and check the ACH queue test user's mailbox and any queue email address
4  As a System Administrator, review Setup > Email > Email Log Files (or the equivalent) for emails sent at the time of creation

Expected
No internal notification email about the new case is sent to the ACH queue, its members or any other internal user.
Only the client confirmation is sent.

---

Test Case Title: SF-10096.25 — Regression (FR-8, T7): General Request behavior is unchanged

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user
2  Select COBRA, select General Request, enter "Test general request HRS-TEST-0005" and click Proceed
3  Submit the request (with and without a file, as the page currently allows)
4  Open each case as an internal test user
5  Review Record Type, Origin, Primary Category, Secondary Category and the first owner
6  Repeat with Direct Bill
7  Compare the results with the pre-change baseline

Expected
Primary Category = COBRA/DB Client Services and Secondary Category = General Inquiry, as today.
Record Type = Client Case and Origin = Web - Client, as today.
Routing goes through the assignment rule to the same team as before the change. It is not routed to the ACH queue.
The attachment requirement is not applied to General Request.

---

Test Case Title: SF-10096.26 — Regression (FR-8, T8): Every other portal category keeps its routing and fields

Test Steps
1  Capture the baseline: for each category in the list (except the new value), record the Primary Category, Secondary Category, Record Type, Origin and first owner from a case created before the change, or from the developer's baseline
2  Login to the Client Web Portal in the QA sandbox as the test client portal user
3  For each category on the COBRA path, create a case with the note "Test regression HRS-TEST-0006" (attach a file only if the page asks for one) and record the case number
4  Repeat for each category on the Direct Bill path
5  Open each case as an internal test user and compare the fields and owner with the baseline

Expected
Each category creates a case with the same fields and routing as the baseline.
No other category is routed to "COBRA FinOps - Client/Carrier Credit ACH".
No other category requires an attachment because of this change.

---

Test Case Title: SF-10096.27 — Regression (FR-8, T9): The three email-to-case addresses keep creating and routing cases as today

Test Steps
1  Obtain the QA sandbox equivalents of the three email-to-case addresses (Cobra_ACH, COBRA_Prem_ACH and Cobra_Support) from the developer. Do not send to the production addresses.
2  From a test mailbox such as test.client@example.com, send an email with subject "Test email to case HRS-TEST-0007" and a dummy attachment to the first address
3  Wait 5 minutes and search Salesforce for the case by subject
4  Record Record Type, Origin, categories, first owner and the auto-reply received
5  Repeat steps 2 to 4 for the second and third addresses with subjects ending HRS-TEST-0008 and HRS-TEST-0009
6  Compare each result with the result before the change

Expected
A case is created for each address, with the same Origin, fields, owner or queue and auto-reply as before the change.
The new portal category has no effect on email-to-case.
The three addresses remain active.

---

Test Case Title: SF-10096.28 — Flow/Automation (FR-2, FR-3, Risk R1): Existing Case automation runs without error for the new category

Test Steps
1  Login to the QA sandbox as a System Administrator and enable a debug log for the portal site guest user
2  Create a case through the portal with the new category and a dummy PDF
3  Review the debug log, and Setup > Apex Exception Email and Flow fault emails, for the time of submission
4  Open the case and check Status, Priority and any other defaulted fields, and compare them with a General Request case created at the same time
5  Check that Case Created Date, Case Number and the Account are populated
6  Repeat steps 2 to 5 for the Direct Bill path

Expected
No Apex, Visualforce or Flow error is logged for the portal submission.
Defaulted fields match those of a General Request case apart from the category fields and owner.
Existing Case triggers and flows complete without a fault.

---

Test Case Title: SF-10096.29 — Data integrity (Data Mapping): Request Details, Account and portal user are saved correctly

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user for "Test Client Account 0001"
2  Create a case with the new category and enter this text in Request Details: "Test note 0010 - special characters & < > ' ""
3  Attach a dummy PDF and submit
4  Open the case as an internal test user and compare Description (or the field that holds Request Details) with the text entered
5  Review the Account, Created By (site guest user) and any Contact field
6  Repeat with a blank Request Details if the page allows it, and with a long note near the maximum length the page accepts
7  Repeat steps 1 to 5 as a test client portal user for "Test Client Account 0002"

Expected
Request Details are saved exactly as entered, with no truncation of text within the allowed length and no loss of special characters.
The case is attached to the account of the logged-in client in each run.
Blank and long note behavior matches the General Request behavior today.
Created By is the portal site guest user, as for existing portal cases.

---

Test Case Title: SF-10096.30 — Regression (FR-8, T15): Option appears on every platform URL that serves the portal page

Test Steps
1  Obtain from the developer the list of the portal URLs and platforms in use for the QA sandbox (five platforms, four URLs)
2  Open the first URL, login as the test client portal user for that platform and open Create a New Case
3  Select COBRA and Direct Bill in turn and check the category list for "Client ACH Credit Authorization Form"
4  Check the "What can we help you with today?" list for the absence of Reimbursement Account
5  Repeat steps 2 to 4 for each remaining URL
6  Note any platform that uses a different template, for example CXA, and record the result

Expected
The new option appears wherever the existing VF page is served and Reimbursement Account is not listed.
No URL-specific build is needed.
This is a spot check only. Any URL that does not show the change is recorded and raised.

---

Test Case Title: SF-10096.31 — Security (FR-9, T12): A second client cannot see the first client's ACH cases or forms

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test client portal user for "Test Client Account 0001" and submit a case with the new category and a dummy PDF. Note the case number.
2  Logout and login as the test client portal user for "Test Client Account 0002" (a different client)
3  Open Cases and review the list of cases
4  Try to find or open the first client's case by case number and by changing identifiers in the page address, if the portal uses them in the address
5  Try to reach the first client's file
6  Submit a new ACH case as the second client and check that the first client's list does not show it

Expected
The second client sees only their own cases.
The first client's case, files and details are not visible or reachable by any route.
Access attempts are denied with the usual portal message and do not reveal that the record exists.

---

Test Case Title: SF-10096.32 — Security (FR-9, T16): A member user cannot see or submit client ACH data

Test Steps
1  Login to the Client Web Portal in the QA sandbox as the test member portal user (not a client user)
2  Open Create a New Case and review the "What can we help you with today?" and category lists
3  Try to select "Client ACH Credit Authorization Form" and submit it with a dummy PDF, if the page allows it
4  Check whether the member can see any client ACH submissions or files, or any case of a client account
5  Record the result and search Salesforce for any case created in steps 3

Expected
The member cannot see client ACH submissions or client ACH forms.
Client banking information cannot be submitted under a member account. If the page lets a member select the category, the submission is blocked or the behavior is recorded and raised to Security.
No case with the new category is created under a member account.

---

Test Case Title: SF-10096.33 — Security (FR-9, Guest user): Unauthenticated access and guest user permissions are unchanged

Test Steps
1  In a private browser window, open the portal Create a New Case page address without logging in
2  Try to open the attachment upload and the submit step without logging in
3  Login to the QA sandbox as a System Administrator and open the profile "WWSites Site Guest User"
4  Review object permissions, field-level security on Primary Category and Secondary Category, and Files access, and compare them with the pre-change profile (or the deployment package contents)
5  Review the deployment package for any profile or permission set change

Expected
An unauthenticated visitor cannot create a case or upload a file.
The guest user profile and permission sets are unchanged; the guest user continues to create cases using existing access (no new fields, categories or queues).
No profile or permission set change is in the package, or any change is documented and approved.

---

Test Case Title: SF-10096.34 — Process verification (FR-9): Compliance/Security sign-off is recorded before release

Test Steps
1  Ask the PO or SA for the Compliance/Security review record for the storage of banking forms as case files
2  Check that the review covers the visibility of files on the case and the retention and sharing of case files
3  Check that the sign-off is recorded in Aha! or the agreed location before the release date
4  Confirm that test evidence for this feature (screenshots, files) uses dummy forms and that any account values are masked to the last 4 digits

Expected
A sign-off from Compliance/Security is recorded before release.
If the review is not complete, it is recorded as an open item for the release owner.
No real banking data appears in test evidence.

---

Test Case Title: SF-10096.35 — Reports (Regression, Data Mapping): Existing reports and queue counts include the new cases correctly

Test Steps
1  Create three cases through the portal with the new category (COBRA path, Direct Bill path, and two files) and one General Request case
2  Login to the QA sandbox as an internal test user with report access
3  Create or open a Case report filtered on Primary Category = COBRA/DB Client Premiums, Secondary Category = Client/Carrier ACH Form, Case Origin = Web - Client and Created Date = Today
4  Group the report by Owner and by Created Date
5  Open an existing report or dashboard that groups cases by Primary Category, Secondary Category or by queue, if one exists, and refresh it
6  Compare the counts with the cases created in step 1

Expected
The filtered report returns the three new-category cases and not the General Request case.
All three cases are grouped under "COBRA FinOps - Client/Carrier Credit ACH".
Existing reports and queue counts show the new cases in the correct category and queue and no existing report errors.
Building the 30-day dashboard is out of scope.
