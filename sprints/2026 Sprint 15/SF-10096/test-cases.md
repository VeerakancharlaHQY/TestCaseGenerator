# SF-10096: CLIENT WEB PORTAL NEW CASE CATEGORY — Test Cases

Source: Requirements (SF-10096-1 Solution Architect Delivery Template: Functional Requirements and Business Acceptance Criteria FR-1 to FR-11, and the Testing Strategy scenarios T1 to T17). The Description / Business Requirement and all other Requirement sections are context only.
Scope: The new "Client ACH Credit Authorization Form" value in the "How would you categorize your question?" list (COBRA and Direct Bill), case field mapping, routing to the COBRA FinOps - Client/Carrier Credit ACH queue, the required attachment rule and file limits, file storage and ACH team access, client confirmation, regression of other categories and email-to-case, security (second client, member user), and removal of "Reimbursement Account". Out of scope: FR-4 (instruction text) and FR-10 (reporting and dashboard) and scenarios T13 and T14, which are struck through in the Requirements.
Generated: 2026-12-15

Assumptions:
- Acceptance criteria (AC) are not numbered in the Requirements. In case titles, ACn.m means the m-th Business Acceptance Criterion listed for FR-n, in the order written. Examples: AC1.1 = new value shown after "Address Change, Name Change"; AC1.2 = other categories unchanged; AC2.1 = four case values set at creation; AC2.2 = General Request keeps General Inquiry; AC3.1 = first owner is the ACH queue; AC3.2 = no Assignment Pending or Complink team and no earlier rule entry; AC5.1 = no file blocks submission; AC5.2 = files within limits create the case with all files; AC5.3 = file over the limit gives a clear error and no incomplete case; AC6.1 = named ACH team members can open the case and view files; AC6.2 = a needed profile or permission set change is raised before UAT; AC7.1 = confirmation with case number; AC7.2 = no internal notification email; AC8.1 = existing categories match today; AC8.2 = email-to-case addresses unchanged; AC8.3 = new option appears on platform URLs; AC9.1 = second client cannot see first client's cases; AC9.2 = member user cannot see or submit client ACH data; AC9.3 = Compliance/Security sign-off recorded before release; AC11.1 = Reimbursement Account not listed, COBRA and Direct Bill listed; AC11.2 = COBRA and Direct Bill category list and case creation work as today.
- Names used as written in the Requirements: the portal list "How would you categorize your question?" and "What can we help you with today?", the pick list value "Client ACH Credit Authorization Form", Primary Category "COBRA/DB Client Premiums", Secondary Category "Client/Carrier ACH Form", Record Type "Client Case", Origin "Web - Client", the queue "COBRA FinOps - Client/Carrier Credit ACH", the Case Assignment Rule entry 85, the Assignment Pending owner, the SUBMIT REQUEST button and the profiles "Supporting Departments" (role Fin-Ops Member) and "Relationship Management User - COBRA". Verify each in the QA sandbox.
- Record Type name: the data mapping says "Client Case", while rule entry 85 is described as matching "WageWorks, Client Case". Confirm whether these are the same record type and use the exact label from the sandbox.
- Queue name punctuation: the Requirements note en dash versus hyphen differences across notes and state that the org value uses a hyphen. Compare the queue name character by character.
- File size limit conflict: the Requirements state 10 MB per file (Visualforce maximum) and an Apex heap limit of about 6 MB, with the developer to confirm. A QA comment on 2026-12-08 reports the validation message appears above 12 MB. The expected limit is not confirmed. Cases SF-10096.10 to SF-10096.13 record the observed limit and raise any difference from the developer's confirmed value.
- The behavior of a file near 6 MB is stated as "clear error or successful upload per developer finding". Confirm the developer finding before execution.
- Allowed file types are not stated (the developer is to confirm). Steps use PDF files only.
- T2 says the new value appears for Direct Bill "(or per business decision)". A comment on 2026-12-07 states the value must display for both COBRA and Direct Bill. SF-10096.2 and SF-10096.6 expect it for both. Related bugs raised in Aha!: SF-10530 (case created without files), SF-10532 (multiple files cannot be selected), SF-10533 (value not available for Direct Bill). Retest them with these cases.
- A Delete option for an attached file was requested in a comment but is not in the Requirements. No case requires it. If it is added, add cases.
- Per a 2026-12-14 comment the business confirmed that other categories can be submitted without an attachment. Cases SF-10096.18 to SF-10096.21 treat that as expected behavior.
- The Requirements do not describe the text of the "clear message" shown when no file is attached or a file is too large. Steps check that a clear message is shown and record the wording.
- The existing confirmation response is described as reusing existing behavior ([Assumption] in the Requirements). The delivery method is not stated. Steps check the client's email address on the test contact. Confirm the channel.
- The Requirements name the ACH team by person. Steps use test users that carry the same profiles and permission sets and are in the queue. Do not use real user credentials or real member data.
- FR-9 AC9.3 (Compliance/Security sign-off) is a process record, not a system behavior. SF-10096.26 checks the record. Execution depends on the review being scheduled (open item in the Requirements).
- Platform URLs for T15 (5 platforms through 4 URLs) are not listed in the Requirements. Obtain them from the developer or Product Owner.
- The three email-to-case addresses are not repeated here. Use the addresses from the sandbox email-to-case settings (placeholders <email-to-case address 1> to <email-to-case address 3>). The Requirements show them on production domains; confirm the sandbox routing addresses.
- Baseline owners and field values for existing categories (T7, T8) are taken from before the change. If no baseline exists, record observed values and compare with the developer.
- Approval status in the Requirements still reads "Pending" and "In Solution Design". The Aha! status is Business Testing. UAT is required in Staging (comment 2026-12-08).
- Test data is synthetic only: test client accounts ("Test Client 0001"), test contacts, and test ACH forms with fake bank values (for example routing and account numbers shown as XXXX-1234). Do not use real banking forms. Do not store the QA sandbox portal link in this file.

---

Test Case Title: SF-10096.1 — Positive (FR-1, AC1.1, T1): New value is shown in the category list for COBRA, after "Address Change, Name Change"

Test Steps
1  Open the Client Web Portal in the QA sandbox using the portal link supplied for QA and log in as the test client user (Test Client 0001)
2  Click Cases and then Create a New Case
3  In "What can we help you with today?" select COBRA
4  Open the "How would you categorize your question?" list
5  Check that "Client ACH Credit Authorization Form" is shown and note its position
6  Compare the other values in the list with the existing values: Address Change, Name Change; Eligibility; File Transfer – Status, Technical Inquiry; General Request; Open Enrollment; Participant Qualifying Event Question; Plan/Rate; Profile Change Request; Reports, Client Setup; Statement, Carrier Remittance; Website Navigation
7  Check the spelling of the new value character by character

Expected
"Client ACH Credit Authorization Form" is shown directly after "Address Change, Name Change".
All existing values are still present and in the same order.
The new value is spelled exactly as in the Requirements.

---

Test Case Title: SF-10096.2 — Positive (FR-1, AC1.1, T2): New value is shown in the category list for Direct Bill

Test Steps
1  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
2  Click Cases and then Create a New Case
3  In "What can we help you with today?" select Direct Bill
4  Open the "How would you categorize your question?" list
5  Check that "Client ACH Credit Authorization Form" is shown and note its position
6  Switch the first list to COBRA and back to Direct Bill and check that the new value is still shown each time

Expected
The new value is shown for Direct Bill, directly after "Address Change, Name Change", as it is for COBRA.
The value is not lost when the first list selection is changed.
If the value is missing for Direct Bill, raise it against SF-10533.

---

Test Case Title: SF-10096.3 — Positive (FR-2, AC2.1, T3): Case is created with the four specified field values (COBRA path)

Test Steps
1  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
2  Click Cases and then Create a New Case
3  Select COBRA for "What can we help you with today?"
4  Select "Client ACH Credit Authorization Form" for "How would you categorize your question?"
5  Enter "Test Case 0001 ACH form" in Request Details (no SSN or medical information)
6  Click Proceed
7  Attach one test PDF file (Test ACH Form 0001.pdf, under 1 MB, fake bank values)
8  Click SUBMIT REQUEST
9  Note the case number shown or sent to the client
10 Login to the QA sandbox as a System Administrator and open the case
11 Check Record Type, Origin, Primary Category and Secondary Category
12 Open Case History and check whether any of these four fields was changed after creation

Expected
The case is created successfully.
Record Type = Client Case, Origin = Web - Client, Primary Category = COBRA/DB Client Premiums, Secondary Category = Client/Carrier ACH Form.
All four values are set at creation and Case History shows no later change to them.

---

Test Case Title: SF-10096.4 — Positive (FR-3, AC3.1, AC3.2, T3): Case is assigned directly to the ACH queue and is not routed through Assignment Pending or a Complink team

Test Steps
1  Use the case created in SF-10096.3, or create a new one the same way (Subject or Request Details "Test Case 0002 ACH form", one test PDF)
2  Login to the QA sandbox as a System Administrator and open the case
3  Check the Case Owner
4  Open Case History and list every owner value from creation, with timestamps
5  Check that the owner was never "Assignment Pending" and never a Complink client services team
6  Check that the Case Owner has not been changed manually

Expected
The first owner of the case is the queue "COBRA FinOps - Client/Carrier Credit ACH".
Case History shows a single owner entry at creation, with no Assignment Pending and no Complink client services team owner.
No manual reassignment is needed.

---

Test Case Title: SF-10096.5 — Positive (FR-5, FR-6, AC5.2, T3): Single file is attached as a Salesforce File linked to the case

Test Steps
1  Create a case with the new category as in SF-10096.3 with one test PDF named "Test ACH Form 0003.pdf"
2  Login to the QA sandbox as a System Administrator and open the case
3  Open the Files related list (or Files card) of the case
4  Check the file name and the number of files
5  Open the file preview and confirm the content is the test file
6  Check that the file is a Salesforce File linked to the case (not an Attachment related list item) as it is for an existing portal category

Expected
The case has exactly one file and its name and content match the file uploaded in the portal.
The file is stored as a Salesforce File linked to the case, as for existing portal cases.

---

Test Case Title: SF-10096.6 — Positive (FR-2, FR-3, AC2.1, AC3.1, T2, T3): Direct Bill submission creates the same field values and routes to the ACH queue

Test Steps
1  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
2  Click Cases and then Create a New Case
3  Select Direct Bill for "What can we help you with today?"
4  Select "Client ACH Credit Authorization Form" for "How would you categorize your question?"
5  Enter "Test Case 0004 ACH form" in Request Details
6  Click Proceed, attach one test PDF (Test ACH Form 0004.pdf) and click SUBMIT REQUEST
7  Login to the QA sandbox as a System Administrator and open the case
8  Check Record Type, Origin, Primary Category, Secondary Category and Case Owner
9  Check Case History for owner changes and check the Files related list

Expected
The case is created with Record Type = Client Case, Origin = Web - Client, Primary Category = COBRA/DB Client Premiums and Secondary Category = Client/Carrier ACH Form.
The first owner is the queue "COBRA FinOps - Client/Carrier Credit ACH", with no Assignment Pending or Complink team owner.
The file is attached to the case.

---

Test Case Title: SF-10096.7 — Positive (FR-5, AC5.2, T3, T4): Multiple files are selected and all are attached to the case

Test Steps
1  Prepare four test PDF files: "Test ACH Form 0005.pdf" (about 3.6 MB, the largest known form size), "Test Voided Check 0005.pdf", "Test Bank Letter 0005.pdf" and "Test Page 0005.pdf" (small files, together no more than 5 pages)
2  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
3  Create a New Case with COBRA and "Client ACH Credit Authorization Form"
4  Click Proceed
5  In the file picker select two files at the same time (multi-select) and confirm both are listed
6  Add the remaining two files, either together or one at a time
7  Check that all four file names are listed before submit
8  Click SUBMIT REQUEST
9  Login as a System Administrator and open the case
10 Check the Files related list for the number of files and the file names

Expected
The portal accepts more than one file in one selection and across several selections.
The case is created and all four files are attached, with matching names.
If multi-select does not work, raise it against SF-10532.

---

Test Case Title: SF-10096.8 — Negative (FR-5, AC5.1, T5): Submission is blocked when no file is attached (COBRA)

Test Steps
1  Note the time and the latest case number created by the test client user before the test
2  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
3  Create a New Case with COBRA and "Client ACH Credit Authorization Form"
4  Enter "Test Case 0006 no file" in Request Details and click Proceed
5  Do not attach a file
6  Click SUBMIT REQUEST
7  Read the message displayed
8  Login to the QA sandbox as a System Administrator and search for a case with Request Details or description "Test Case 0006 no file" and for new cases created by the portal guest user after the noted time

Expected
Submission is blocked on the portal page with a clear message that a file is required.
No case is created, not even a case without files.
If a case is created without a file, raise it against SF-10530.

---

Test Case Title: SF-10096.9 — Negative (FR-5, AC5.1, T5): Submission is blocked when no file is attached (Direct Bill)

Test Steps
1  Note the latest case number created by the test client user before the test
2  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
3  Create a New Case with Direct Bill and "Client ACH Credit Authorization Form"
4  Enter "Test Case 0007 no file" in Request Details and click Proceed
5  Click SUBMIT REQUEST without attaching a file
6  Read the message displayed
7  Login as a System Administrator and search for a case with "Test Case 0007 no file" and for new portal cases after the noted time

Expected
Submission is blocked with a clear message and no case is created.

---

Test Case Title: SF-10096.10 — Boundary (FR-5, AC5.3, T6): File above the size limit gives a clear error and no incomplete case

Test Steps
1  Prepare two test files: "Test Large Form 0008.pdf" of 10.5 MB (above the stated 10 MB maximum) and "Test Large Form 0009.pdf" of 12.5 MB (above the 12 MB limit reported by QA)
2  Note the latest case number created by the test client user before the test
3  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
4  Create a New Case with COBRA and "Client ACH Credit Authorization Form"
5  Click Proceed and attach the 10.5 MB file
6  Record whether an error is shown and read the message
7  Click SUBMIT REQUEST (if the page allows it) and record the result
8  Repeat steps 4 to 7 with the 12.5 MB file
9  Login as a System Administrator and check for any new case or any partial case without the file

Expected
A clear error is shown for each oversize file and the file is not accepted.
No incomplete case is created.
Record at which size the error first appears. If the limit differs from the developer's confirmed value, raise it as an open question or defect.

---

Test Case Title: SF-10096.11 — Boundary (FR-5, AC5.2, AC5.3, T4, T6): Files near the Apex heap limit (about 6 MB) and the largest known form size

Test Steps
1  Prepare "Test Form 0010.pdf" of about 3.6 MB, "Test Form 0011.pdf" of about 5.9 MB and "Test Form 0012.pdf" of about 6.1 MB
2  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
3  Create a New Case with COBRA and "Client ACH Credit Authorization Form"
4  Click Proceed, attach the 3.6 MB file and click SUBMIT REQUEST
5  Open the case as a System Administrator and check that the file is attached
6  Repeat steps 3 to 5 with the 5.9 MB file
7  Repeat steps 3 to 5 with the 6.1 MB file and record the result (success, or a clear error)
8  For any failed submission, check that no incomplete case was created

Expected
The 3.6 MB file is submitted and attached.
For about 6 MB the result follows the developer's finding: either the case is created with the file attached, or a clear error is shown.
No incomplete case (case without the file, or a partial case) is created in any step.

---

Test Case Title: SF-10096.12 — Boundary (FR-5, AC5.2, T6): File just under the 10 MB maximum

Test Steps
1  Prepare "Test Form 0013.pdf" of 9.8 MB
2  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
3  Create a New Case with COBRA and "Client ACH Credit Authorization Form"
4  Click Proceed, attach the file and click SUBMIT REQUEST
5  Record whether the case is created or a clear error is shown
6  If a case is created, open it as a System Administrator and check the file name and size
7  If an error is shown, check that no incomplete case was created

Expected
A file under the stated maximum is either accepted, with the case created and the file attached, or rejected with a clear error and no incomplete case.
Record the outcome and compare it with the developer's confirmed limit and the heap limit finding.

---

Test Case Title: SF-10096.13 — Negative (FR-5, AC5.2, AC5.3, T4, T6): One oversize file among valid files does not create a partial case

Test Steps
1  Prepare "Test Form 0014.pdf" (small, valid) and "Test Large Form 0015.pdf" (12.5 MB)
2  Note the latest case number created by the test client user before the test
3  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
4  Create a New Case with COBRA and "Client ACH Credit Authorization Form"
5  Click Proceed and attach both files
6  Click SUBMIT REQUEST
7  Record the message displayed
8  Login as a System Administrator and check for any new case, and for any case with only one of the two files

Expected
A clear error is shown for the oversize file.
No case is created with only the valid file (no incomplete or partial case).

---

Test Case Title: SF-10096.14 — Positive (FR-6, AC6.1, AC6.2, T11): ACH team profiles can open the case and view the files

Test Steps
1  Create a case with the new category and one test PDF (Test ACH Form 0016.pdf), and note the case number
2  Login to the QA sandbox as an ACH team test user with the profile "Supporting Departments" (role Fin-Ops Member) who is a member of the queue "COBRA FinOps - Client/Carrier Credit ACH"
3  Open the queue list view and open the case
4  Open the Files card and preview the file
5  Log out and login as an ACH team test user with the profile "Relationship Management User - COBRA" who is a member of the same queue
6  Open the case and preview the file
7  Repeat steps 2 to 4 and 5 to 6 with a second test user per profile, to cover the four ACH team members named in the Requirements
8  Record any access error and the profile or permission set involved

Expected
Every ACH team test user can open the case and view and preview the file with the existing profiles and permission sets.
If a profile or permission set change is needed, it is recorded and raised before UAT.

---

Test Case Title: SF-10096.15 — Security (FR-6, AC6.1, T11): No extra access is granted to the case or its files

Test Steps
1  Use the case created in SF-10096.14
2  Login to the QA sandbox as a Salesforce test user who is not a member of the queue "COBRA FinOps - Client/Carrier Credit ACH" and who does not hold the ACH team profiles or the permission sets listed in the Requirements (Lightning Enabled, Participant Service Management, Customer Operations Participant Cases, External Non DIS user)
3  Search for the case by case number and try to open it and its file
4  Check whether any permission set or profile was changed for the ACH team in the sandbox after this feature (compare with the baseline, if available)

Expected
The user without the ACH team access cannot open the case or file beyond what sharing already allowed before this feature.
No new permission set or profile access was granted because of this feature.

---

Test Case Title: SF-10096.16 — Positive (FR-7, AC7.1, T10): Client receives the confirmation with the case number

Test Steps
1  Make sure the test client contact has an email address that the tester can open (a test mailbox, not a real client address)
2  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
3  Create a case with COBRA, "Client ACH Credit Authorization Form" and one test PDF, and click SUBMIT REQUEST
4  Note any message shown in the portal
5  Open the test mailbox and look for the confirmation message for this submission
6  Compare the case number in the message with the case number in Salesforce
7  Repeat for a Direct Bill submission

Expected
The client receives the existing confirmation with the case number after each submission.
The case number matches the case in Salesforce.

---

Test Case Title: SF-10096.17 — Negative (FR-7, AC7.2, T10): No internal notification email is sent when the case is created

Test Steps
1  Make sure test mailboxes are available for the test users who are members of the queue "COBRA FinOps - Client/Carrier Credit ACH" and for the Case Owner notification
2  Create a case with the new category and one test PDF (Test Case 0017)
3  Wait five minutes
4  Check the test mailboxes of the queue members for any email about the new case
5  As a System Administrator check Setup > Email Log Files, or the email deliverability log, for emails sent about the case other than the client confirmation
6  Check the Activity or Emails related list on the case

Expected
Only the client confirmation is sent.
No internal notification email is sent to the queue or to any queue member.

---

Test Case Title: SF-10096.18 — Regression (FR-1, FR-2, FR-8, AC1.2, AC2.2, AC8.1, T7): General Request on the COBRA path keeps its current behavior

Test Steps
1  Take the baseline from a case created through the same path before the change, or from the developer: Primary Category, Secondary Category, Record Type, Origin and first owner
2  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
3  Create a New Case with COBRA and "General Request"
4  Enter "Test Case 0018 general request" in Request Details and click Proceed
5  Submit without a file
6  Login as a System Administrator and open the case
7  Check Primary Category, Secondary Category, Record Type, Origin and Case Owner
8  Compare with the baseline

Expected
The case is created without needing a file (confirmed as expected by the business).
Primary Category = COBRA/DB Client Services and Secondary Category = General Inquiry, as before. The case is not set to Client/Carrier ACH Form.
All values and the first owner match the baseline.

---

Test Case Title: SF-10096.19 — Regression (FR-2, FR-8, AC2.2, AC8.1, T7): General Request on the Direct Bill path keeps its current behavior

Test Steps
1  Take the baseline for a Direct Bill General Request case from before the change or from the developer
2  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
3  Create a New Case with Direct Bill and "General Request"
4  Enter "Test Case 0019 general request" in Request Details, click Proceed and submit without a file
5  Login as a System Administrator and open the case
6  Check Primary Category, Secondary Category, Record Type, Origin and Case Owner
7  Compare with the baseline

Expected
The case is created and Secondary Category = General Inquiry.
All values and the first owner match the baseline.

---

Test Case Title: SF-10096.20 — Regression (FR-1, FR-8, AC1.2, AC8.1, T8): Every other category on the COBRA path keeps its fields and routing

Test Steps
1  Take the baseline Primary Category, Secondary Category, Record Type, Origin and first owner for each existing category from before the change or from the developer
2  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
3  Select COBRA and create a case for each of these categories in turn, with Request Details "Test Case 0020 <category name>": Address Change, Name Change; Eligibility; File Transfer – Status, Technical Inquiry; Open Enrollment; Participant Qualifying Event Question; Plan/Rate; Profile Change Request; Reports, Client Setup; Statement, Carrier Remittance; Website Navigation
4  Submit each without a file
5  Login as a System Administrator and open each case
6  Check Primary Category, Secondary Category, Record Type, Origin and Case Owner
7  Compare each with the baseline

Expected
Each case is created and its fields and first owner match the baseline.
No case is assigned to the queue "COBRA FinOps - Client/Carrier Credit ACH" unless the baseline shows it.
No attachment is required for these categories.

---

Test Case Title: SF-10096.21 — Regression (FR-1, FR-8, AC1.2, AC8.1, T8): Every other category on the Direct Bill path keeps its fields and routing

Test Steps
1  Take the baseline values for each existing category on the Direct Bill path from before the change or from the developer
2  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
3  Select Direct Bill and create a case for each category in the list, other than the new value, with Request Details "Test Case 0021 <category name>"
4  Submit each without a file
5  Login as a System Administrator and open each case
6  Check Primary Category, Secondary Category, Record Type, Origin and Case Owner and compare with the baseline

Expected
Each case is created and its fields and first owner match the baseline.
No existing category is routed to the ACH queue by the change.

---

Test Case Title: SF-10096.22 — Regression (FR-8, AC8.2, T9): The three email-to-case addresses create and route cases as today

Test Steps
1  Take the baseline for each address from the developer or from an earlier case: Record Type, Origin, categories and first owner
2  Open Outlook as a test sender and send an email with subject "Test Case 0022 email 1" and body "Test Case 0022 email 1" to <email-to-case address 1> (COBRA ACH address)
3  Repeat with subject "Test Case 0022 email 2" to <email-to-case address 2> and "Test Case 0022 email 3" to <email-to-case address 3>
4  Wait two minutes and check the test mailbox for the automatic response for each email and note the case numbers
5  Login to the QA sandbox as a System Administrator and search each case number
6  Check Origin, Record Type, categories and Case Owner of each case
7  Compare with the baseline

Expected
A case is created for each of the three addresses.
Origin, categories and first owner match the baseline and the existing automatic responses are sent.
The portal change has no effect on email-to-case.

---

Test Case Title: SF-10096.23 — Regression (FR-8, AC8.3, T15): New option appears on every platform URL that serves the portal page

Test Steps
1  Obtain from the developer or Product Owner the list of platform URLs in use (5 platforms, 4 URLs) for the QA sandbox or Staging
2  Open the first URL and log in as a test client user for that platform
3  Click Cases and Create a New Case, select COBRA and open the category list
4  Check that "Client ACH Credit Authorization Form" is listed after "Address Change, Name Change"
5  Select Direct Bill and check the list again
6  Repeat steps 2 to 5 for each of the other URLs
7  Check that no URL needed a separate build or setting for the new value

Expected
The new option appears on every URL where the existing portal page is served, for COBRA and Direct Bill.
No URL-specific work is needed. Any URL without the option is reported (spot check only).

---

Test Case Title: SF-10096.24 — Security (FR-9, AC9.1, T12): A second client cannot see the first client's cases or ACH forms

Test Steps
1  Create a case with the new category and a test PDF as the first test client user (Test Client 0001) and note the case number
2  Log out of the portal
3  Login to the portal in the QA sandbox as a test user of a different client (Test Client 0002)
4  Open Cases and check the list of cases
5  Search for the case number of the first client
6  Try to open the case by its record link from the first client session (test link, not stored)
7  Try to find the uploaded file

Expected
The second client sees only its own cases.
The first client's case and ACH form are not visible and cannot be opened.

---

Test Case Title: SF-10096.25 — Security (FR-9, AC9.2, T16): A member user cannot see or submit client ACH data

Test Steps
1  Login to the QA sandbox portal as a member test user (not a client user)
2  Open Create a New Case
3  Check the category list for "Client ACH Credit Authorization Form" and check whether any client ACH submission is shown in the cases list
4  Try to submit a case with the new category and a test PDF if the option is available
5  Search for a case number of an earlier client ACH test case
6  Login as a System Administrator and check whether a case was created under the member user

Expected
The member user cannot see client ACH submissions or forms.
Client banking information cannot be submitted under a member account. If the option is shown, the submission is blocked or not created under the member account.

---

Test Case Title: SF-10096.26 — Process check (FR-9, AC9.3): Compliance/Security sign-off is recorded before release

Test Steps
1  Open the sign-off record kept by the Product Owner or Solution Architect (Aha! record, note or ticket)
2  Check that a Compliance/Security review of the banking forms stored as case files is recorded, with the reviewer, the date and the outcome
3  Check that the date is before the production release of this feature
4  Check that the review covers visibility and retention of the case files, or note open points
5  Check that no real banking data or member data appears in the test evidence

Expected
A Compliance/Security sign-off is recorded before release.
If it is missing, release is flagged as blocked for this criterion and the Product Owner is informed.

---

Test Case Title: SF-10096.27 — Positive (FR-11, AC11.1, T17): Reimbursement Account is removed from "What can we help you with today?"

Test Steps
1  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
2  Click Cases and then Create a New Case
3  Open the "What can we help you with today?" list
4  Check every value in the list
5  Repeat after a page refresh and in a new browser session

Expected
"Reimbursement Account" is not listed.
COBRA and Direct Bill are still listed.

---

Test Case Title: SF-10096.28 — Regression (FR-11, AC11.2, T1, T2, T7, T8): COBRA and Direct Bill paths work as before after the removal

Test Steps
1  Open the Client Web Portal in the QA sandbox and log in as the test client user (Test Client 0001)
2  Create a New Case, select COBRA and check that the category list loads
3  Create a case with COBRA, "General Request" and Request Details "Test Case 0028 COBRA"
4  Create a New Case, select Direct Bill and check that the category list loads
5  Create a case with Direct Bill, "General Request" and Request Details "Test Case 0028 Direct Bill"
6  Login as a System Administrator and open both cases
7  Check Primary Category, Secondary Category, Record Type, Origin and Case Owner against the baseline

Expected
The category list loads for both COBRA and Direct Bill and case creation works as before.
Both cases have the values and first owner of the baseline.
No error appears related to the removed value.

---

Test Case Title: SF-10096.29 — Salesforce-specific (FR-3, AC3.2, T3): Case Assignment Rule entry 85 matches the new case and no earlier entry captures it

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Case Assignment Rules and open the active rule
3  List the entries in order and open entry 85
4  Check the criteria: Case Record Type, Assign Using Account Owners = False, Primary Category = COBRA/DB Client Premiums, Secondary Category = Client/Carrier ACH Form, and the assigned queue
5  Review every entry above entry 85 and check whether its criteria could match a case with Record Type = Client Case, Origin = Web - Client, Primary Category = COBRA/DB Client Premiums and Secondary Category = Client/Carrier ACH Form
6  Compare the review with the routing results of SF-10096.4 and SF-10096.6
7  Check that no change was made to the rule for this feature, using the baseline or deployment components list (the Aha! deployment components list no assignment rule)

Expected
Entry 85 has the criteria in the Requirements and assigns to the queue "COBRA FinOps - Client/Carrier Credit ACH".
No earlier entry matches the new category cases.
The review agrees with the routing tests. Any broad earlier entry that captures the case is raised as a defect.
