# SF-10073: Email templates in Salesforce for Termination Team — Test Cases

Source: Requirements (SF-10073-1 Solution Architect Delivery Template, SF-10073-2 Additional Functional Requirements — From UAT, SF-10073-3 Additional Functional Requirements — From UAT (Commuter Non-Payment)). Test input is limited to the Functional Requirements (FR), Business Acceptance Criteria (AC) and Testing Strategy scenarios. The Testing Strategy bullets are labeled TS-1 to TS-10 in feature.md (in order: AC-01, AC-02, AC-03, AC-04/05, AC-06, AC-07/08, AC-09, AC-10, AC-11, AC-12). Other sections and the Description are context only.
Scope: Covered: FR-01 to FR-09, FR-16 to FR-45, FR-49 to FR-51 (FR-28 as superseded by FR-35, see Assumptions), AC-01 to AC-12 and TS-1 to TS-10. Out of scope: background, risks, dependencies, success metrics, change management and deployment sections as test input; the Knowledge article update; Legal/Compliance sign-off of script wording (FR-05 checks only that wording matches the source scripts).
Generated: 2026-12-15

Assumptions:
- Names taken from the Requirements and used in steps: Project object SFL5_Project__c (Terminations record type), the fields Termination_Actual_Date__c, Termination_Request_Date__c, Run_Out_Date__c, Commuter_Termination_Date__c, Grace_Spend_Down_Period_Date__c, Two_Weeks_After_Termination_Date__c, Day_After_Termination_Date__c, Card_End_Date__c, Claims_End_Date__c, the label "Last Order Deadline", the "Termination Project Create from Case" component, "Commuter Being Terminated", the HQY Admin profile, the Termination Team permission set, the report SOX_SREV-509_Complink Term Projects, and the template and folder names in the Requirements. Verify all of them in the QA sandbox. The record page and merge-field picker labels were not given.
- Folder conflict: FR-01 and the first requirement list seven family folders (including COBRA Termination Templates and Commuter Termination Templates), while FR-25 and FR-26 merge them into "Complink/COBRA Termination Templates" and "v5 Termination Templates". Cases follow the final state (FR-25, FR-26). FR-26 is marked "pending confirmation" in the source; confirm whether the Commuter folder is deleted.
- FR-28 appears twice. The first row (2 Weeks After Term Date = Run Out Date + 14 days, relabel to "2 Weeks After Runout Date") is marked superseded by FR-35. The second row (use Run Out Date in the CLASSIC Termination Acknowledgement Script and the Classic (RA) Final Termination Processed Script) is treated as active. Whether the relabel and the updated description and help text remain required is not stated; the observed label is recorded in the FR-35 case.
- FR-30 conflict: the rule is described for the Run Out Date field, but the error text and acceptance criteria say "Cutoff Dates" and "Cut Off Date field". Cases test Run Out Date as written and record whether Commuter Cut-off Date is also enforced. A rule limiting Run Out Date to the 1st to 10th may conflict with FSA/HRA run-out dates and with FR-35; the business should confirm.
- FR-02 mapping conflicts with later requirements: AC-09 maps the Client template to the Contact name merge field, while FR-29 changes the salutation to "Greetings," and removes Recipient.Name. FR-27 and FR-44 change Commuter date merge fields that the first mapping assigned to Termination Actual Date and Grace/Spend Down Period Date. Later requirements are treated as final.
- Field counts differ: the Requirements say 9 and 10 new fields in different places. The inventory lists 10 (nine new fields and the Products Terminating picklist update). Cases use the 10 listed. FR-17 does not name Day Orders Processed, Card End Date, Claims End Date or 1st Day After Run Out Date; FLS for them is observed only.
- The FR-17 row and the FR-18 row run together in the source table and the FR-17 Notes cell is empty. FR-17 is read as written in the Business Acceptance Criteria (AC-11).
- FR-46, FR-47 and FR-48 do not appear in the Requirements. Numbering is read as intentionally skipped; confirm no requirement is missing.
- Names of Org-Wide Email Addresses per family are not given. FR-04 cases compare the observed From address with the address the business assigned to each family.
- The names of the templates renamed in FR-31 are not given beyond replacing "Final Termination Processed" with "Acknowledgment". The exact new names must be confirmed.
- The format used to show several Products Terminating values in a template (FR-32), the result of selecting several or unmapped products (FR-19, Table 1) and the display of blank date values in templates are not defined. Cases record the observed behavior.
- "Template Used" (FR-08) is described as an indicator "on the Project (or equivalent)". The field name and type are not given. Whether the audit report is extended or a new one built is open (OQ-10). Case on FR-09 is Not Applicable for any part not delivered.
- FR-42 is a UI-level check, not a backend validation rule. The UI component that enforces it is not named; steps use the Project record page and the Commuter termination screen generically. The API/data load case documents a known gap.
- FR-19 depends on the "Termination Project Create from Case" component choices in Table 1. The component's field labels are not given.
- Legal/Compliance review of script wording is open (R-01), and the Termination Questionnaire fillable-PDF compatibility is open (OQ-09). Cases FR-05 and AC-10 compare against source scripts and check that the PDF opens; they do not confirm sign-off.
- Linked QA bugs and UAT issues in Aha! (create Project from Case, send errors, platform showing COBRA instead of Complink, wrong Commuter date in the greeting) are regression areas for these cases, but their text is not used as test input.
- UAT is stated to be required in Staging. Cases are written for the QA sandbox; the same cases are to be repeated in Staging as needed.
- Test data is synthetic only (Test Project 0001, Test Case 0001, Test Account 0001, Test Contact 0001 and test mailboxes). No member or client data is used. The Aha! description of this feature contains no member data.

---

Test Case Title: SF-10073.1 — Positive (FR-01, AC-01, TS-1): Template library exists in the confirmed folders under the Termination Team parent folder

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Go to Setup > Email Templates and open the Lightning Email Template folders
3  Locate the top-level folder "Termination Team"
4  Check the child folders under it and compare each name character by character with the confirmed names (Classic Termination Templates, Client Termination Templates, Complink/COBRA Termination Templates, FSA V5 Non-Payment Templates, v5 Termination Templates)
5  Open each folder and list the templates it holds
6  Confirm each family has its templates: Classic initial/final confirmation variants, All Client Terminations, Complink and COBRA variants, FSA v5 non-payment variants, v5 initial/final variants and the Commuter variants
7  Confirm the templates are Lightning Email Templates and not Classic email templates

Expected
The parent folder "Termination Team" exists and all family folders sit under it with the exact names.
Each folder holds the templates for its family and no family is missing.
Any difference between the final folder list and FR-01 is recorded (see FR-25 and FR-26 consolidation).

---

Test Case Title: SF-10073.2 — Positive (FR-03, AC-01, TS-1): Filtering by product family and scenario returns exactly one matching template

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0001 (Terminations record type, Test Account 0001, Test Contact 0001) created from Test Case 0001
3  On the Project, click Send Email and open the Insert Template picker
4  Browse to the Termination Team folder for the product family of the Project (for example the Complink/COBRA folder)
5  Search or filter by scenario, one scenario at a time: Initial Receipt (Acknowledgement), Final Processed, Non-Payment, Short Notice, Run-out, No Run-out, HSA-specific
6  For each family and scenario that exists, note the number of templates returned
7  Open the returned template and confirm the name and body match the scenario

Expected
Each product family and scenario filter returns exactly one approved template from the correct folder.
Template names identify the family and scenario clearly enough to select the right one.
Any scenario that returns zero or more than one template is recorded as a defect.

---

Test Case Title: SF-10073.3 — Negative (FR-03, AC-01): No duplicate templates and no template filed in the wrong family folder

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Go to Setup > Email Templates and export or list all templates under the Termination Team folder with their folder names
3  Sort by template name and look for duplicate names or near-duplicate names across folders
4  For each template, confirm the product family in the name matches the folder it is stored in
5  Search the picker as a Termination Team test user for a template name from another family (for example a COBRA name while browsing the v5 folder)

Expected
No template appears in two folders and no template sits in a folder of a different family.
A search inside one family folder does not return templates of another family.
The count of templates matches the 29 variants stated in FR-03 less any removed under FR-38, or the difference is recorded.

---

Test Case Title: SF-10073.4 — Positive (FR-02, AC-02, TS-2): Classic template merge fields populate from the Project

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open a Classic Test Project 0001 with Termination Actual Date, Termination Request Date, Account, Products Terminating and Termination Received Date filled in with synthetic data
3  On the Project, click Send Email, select Test Contact 0001 in To and insert the template
4  Select a Classic Initial/Final Termination Confirmation template in the Classic Termination Templates folder
5  Check the Approved Term Date, Client Name, Products Terminating, Term Date Requested and Term Received Date
6  Compare each value with the Project field values
7  Check that the body has no raw merge syntax and no empty brackets

Expected
Approved Term Date = Termination Actual Date, Client Name = Account, Products Terminating = the selected value, Term Date Requested = Termination Request Date, Term Received Date = Termination Received Date.
All values populate without manual entry and are formatted as dates.
No unresolved merge field text such as {{{ or {! is shown.

---

Test Case Title: SF-10073.5 — Positive (FR-02, AC-02, TS-2): Complink template merge fields populate from the Project

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open a Complink Test Project 0002 with Termination Actual Date, Termination Request Date, Account, Products Terminating (COBRA Services or Direct Bill Services) and Termination Received Date filled in
3  On the Project, click Send Email, select Test Contact 0001 in To and insert the template
4  Select a Complink Initial/Final Termination Confirmation template in the Complink/COBRA Termination Templates folder
5  Check Approved Term Date (MM-DD-YYYY), Client Name, the COBRA/Direct Bill product text, Term Date Requested and Term Received Date
6  Compare each value with the Project

Expected
Approved Term Date = Termination Actual Date, Client Name = Account, product text = Products Terminating, Term Date Requested = Termination Request Date, Term Received Date = Termination Received Date.
No manual entry is needed and no merge syntax is left unresolved.

---

Test Case Title: SF-10073.6 — Positive (FR-02, AC-02, TS-2): v5 template merge fields populate from the Project including the new formula and manual date fields

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open a v5 Test Project 0003 with Termination Actual Date, Termination Request Date, Run Out Date, Grace/Spend Down Period Date, Account and Products Terminating filled in
3  On the Project, click Send Email, select Test Contact 0001 in To and insert the template
4  Select a v5 Run-out template in the v5 Termination Templates folder
5  Check Approved/Term Date, Client Name, product text, Term Date Requested, Term Received Date, 2 Weeks After Term Date, Next Day (1st Day After Term/Run Out), Run Out Date and Grace Period Date
6  Compare each value with the Project, using the formula logic for the calculated fields

Expected
Every v5 merge field populates from the Project value listed for v5 in the mapping.
Calculated dates match the formula results on the Project.
Manual Run Out Date and Grace Period Date show the entered values.

---

Test Case Title: SF-10073.7 — Positive (FR-02, AC-02, TS-2): Commuter template merge fields populate from the Project

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open a Commuter Test Project 0004 with Commuter Termination Date, Termination Actual Date, Termination Request Date, Commuter Cut-off Date, X Day of Previous Month (Last Order Deadline), Last Benefit Month/Year, Grace/Spend Down Period Date and Account filled in
3  On the Project, click Send Email, select Test Contact 0001 in To and insert the template
4  Select a Commuter Termination Acknowledgement template
5  Check Commuter Termination Date, Client Name, Termination Actual Date, Term Date Requested, Term Received Date, 1st Day After Last Run Out Date, Cutoff Date, X Day of Previous Month, Month and Year of Term and Spend-Down Period
6  Compare each value with the Project

Expected
Each Commuter merge field populates from its mapped Project field without manual entry.
Month and Year of Term shows the format of Last Benefit Month, Year of Term (for example 10/2026).
Differences caused by later requirements (FR-24, FR-27, FR-44, FR-51) are recorded against those requirements.

---

Test Case Title: SF-10073.8 — Positive (FR-02, AC-02, TS-2): COBRA Non-Payment and FSA V5 Non-Payment template merge fields populate from the Project

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open a Complink Test Project 0005 and an FSA v5 Test Project 0006 with Termination Actual Date, Account and Products Terminating filled in
3  On Test Project 0005 click Send Email and insert the COBRA Non-Payment notice
4  Check Client Name, COBRA/Direct Bill text and Term Date
5  On Test Project 0006 click Send Email and insert the FSA v5 Non-Payment notice
6  Check Client Name, FSA/HRA text, Term Date, Next Day After Term Date and 2 Weeks After Term Date

Expected
All merge fields in both notices populate from the mapped Project fields.
Next Day After Term Date and 2 Weeks After Term Date show the formula values from the Project.

---

Test Case Title: SF-10073.9 — Positive (FR-02, AC-09, TS-7): Client Termination template populates the Contact name, Term Questionnaire Due Date and first name and shows no Reply Email or Title

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0007 related to Test Contact 0001 (Authorized HIPAA Contact) and note today's date
3  On the Project, click Send Email, select Test Contact 0001 in To and insert the template
4  Select the All Client Terminations Email Template in the Client Termination Templates folder
5  Check the Authorized HIPAA Contact Name merge field
6  Check Term Questionnaire Due Date
7  Check the closing name merge field
8  Search the body for a Reply Email field and a Title field
9  Send the email and open the sent copy

Expected
Authorized HIPAA Contact Name shows Test Contact 0001 as mapped to the Contact name field.
Term Questionnaire Due Date = today plus 7 days.
The closing shows the sending user's first name only.
No Reply Email and no Title field or label appears in the composed or sent email.
Any conflict with the "Greetings," salutation of FR-29 is recorded there.

---

Test Case Title: SF-10073.10 — Boundary (FR-02, AC-02): Optional manual date fields left blank do not leave raw merge text in the email

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0008 with Termination Actual Date filled in and Run Out Date, Grace/Spend Down Period Date, Commuter Cut-off Date and Last Order Deadline left blank
3  On the Project, click Send Email, select Test Contact 0001 in To and insert the template
4  Insert one v5 Run-out template and one Commuter template in turn
5  Review the composed body for the fields mapped to the blank manual dates

Expected
Blank manual date fields render as empty values and no merge syntax (such as {{{ or {!) is shown.
The agent can see which values must be completed before sending.
Behavior for blank values is not defined in the Requirements; the observed result is recorded.

---

Test Case Title: SF-10073.11 — Positive (FR-04, AC-03, TS-3): Commuter notice sends from the Commuter Org-Wide Email Address

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Commuter Test Project 0004
3  Click Send Email and open the From picklist
4  Insert the Commuter Termination Acknowledgement template
5  Check the From address after the template is inserted
6  Select the Org-Wide Email Address configured for the Commuter product family if it is not preselected
7  Send to Test Contact 0001 (test mailbox) and open the received message
8  Check the From display name and address in the received message

Expected
The Commuter Org-Wide Email Address is available in From and is the address used for the Commuter notice.
The received email shows the Commuter From address.
The send completes without error.

---

Test Case Title: SF-10073.12 — Positive (FR-04): Each product family sends from its own pre-configured Org-Wide Email Address

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  For each family (Classic, Client, Complink/COBRA, FSA V5 Non-Payment, v5) open a matching test Project
3  Click Send Email and insert one template from that family
4  Check the From picklist and the address used
5  Send to a test mailbox and open the received message
6  Compare the From address with the Org-Wide Email Address the business assigned to that family

Expected
Each family sends from its own existing Org-Wide Email Address and no new Org-Wide Email Address is needed.
The Org-Wide Email Address names for each family are not listed in the Requirements; the observed values are recorded for business confirmation.

---

Test Case Title: SF-10073.13 — Negative (FR-04, AC-03): A Commuter notice cannot go out from another family's address by default

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Commuter Test Project 0004 and click Send Email
3  Insert the Commuter template and read the default From value
4  Open the From picklist and check which addresses are available to this user
5  Send once using a non-Commuter family address if it is selectable
6  Record the From address of the received message

Expected
The default From for a Commuter template is the Commuter address.
If a user can pick another family's address, this is recorded for the business, because FR-04 requires the correct address per family.

---

Test Case Title: SF-10073.14 — Positive (FR-05): Required legal language, fee disclosures and formatting are preserved from the source scripts

Test Steps
1  Obtain the current source scripts for two families from the Product Owner (for example Classic and Commuter) and the template text in the QA sandbox
2  Login to the QA sandbox as a Termination Team test user
3  Open each template through the Insert Template picker
4  Compare the legal and contractual paragraphs, fee disclosures, headings, bullet lists, bold text and links with the source script, line by line
5  Note differences that are not caused by an approved later requirement (FR-21 to FR-37, FR-44, FR-51)

Expected
Legal and contractual language, fee disclosures and formatting match the source scripts except for the approved changes.
Bracketed placeholders and red instructional text from the Word scripts are not carried into the templates.
Legal/Compliance sign-off is still open per the Requirements; a match to the script does not confirm sign-off.

---

Test Case Title: SF-10073.15 — Negative (FR-06, AC-06, TS-5): User without the Termination Team permission set cannot edit a master template

Test Steps
1  Login to the QA sandbox as a test user who does not have the Termination Team permission set
2  Go to the Email Templates list for the Termination Team folder
3  Open a master template and try to edit the body and subject
4  Try to rename the template and to move it to another folder
5  Try to delete the template
6  Try to create a new template in the Termination Team folder

Expected
The edit, rename, move, delete and create actions are blocked and no template changes.
The Edit action is not available or shows a clear message.

---

Test Case Title: SF-10073.16 — Positive (FR-06): Authorized administrator can edit a master template and agents can use but not modify it

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator or Business Owner test user
2  Open a master template, make a small edit to the subject and save
3  Restore the original subject
4  Login as a Termination Team agent test user
5  Open a Project and insert the same template in Send Email
6  Change text in the composed email body and send to a test mailbox
7  Return to Email Templates and open the master template

Expected
The authorized user can edit and save the master template.
The agent can insert and send the template and edits in the composed email affect only that email.
The agent's edits do not change the master template.

---

Test Case Title: SF-10073.17 — Positive (FR-07): Template selection is manual from the Salesforce template list

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0001 after saving it with different product and scenario values
3  Check whether any template is inserted, suggested or sent automatically on save
4  Click Send Email and check that the body is empty
5  Open the Insert Template picker and choose a template manually

Expected
No template is selected or sent automatically.
The agent chooses the template from the list in the picker.
No flow-guided selection is present in this release.

---

Test Case Title: SF-10073.18 — Positive (AC-04/AC-05, FR-03, TS-4): Short Notice variants show the correct conditional language and no unedited placeholders

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open a test Project for each family that has a Short Notice variant (Commuter, LSA, FSA/HRA)
3  Click Send Email and insert the standard Acknowledgement template, then read it
4  Insert the Short Notice variant, then read it
5  Compare the wording of both variants for the short-notice sentences
6  Search the Short Notice body for square brackets, red-font text and instruction text

Expected
The Short Notice variant shows the short-notice language and the standard variant does not.
No bracketed placeholder text or instructional text remains in either variant.

---

Test Case Title: SF-10073.19 — Positive (AC-04/AC-05, FR-03, TS-4): Run-out and No Run-out variants show the correct conditional language

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open a test Project for FSA/HRA and one for LSA
3  Insert the "with Run-Out" template and read it
4  Insert the "NO Run-Out" template and read it
5  Insert the "with Run-Out and/or Grace Period" template and read it
6  Search each body for square brackets and instruction text

Expected
With Run-Out variants mention the run-out period and dates; NO Run-Out variants do not.
No bracketed placeholder text is left to edit.
Each variant is the single correct choice for its scenario (see AC-01).

---

Test Case Title: SF-10073.20 — Negative (AC-04/AC-05): No template in the library contains leftover bracketed placeholders or instruction text

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Open each template under the Termination Team folder in the HTML view or preview
3  Search each for "[", "]", "INSERT", "enter", "delete this", red-font styling and the word "Script" used as an instruction
4  Record every template with a match
5  Re-check any template changed by a later requirement (FR-23, FR-29, FR-31, FR-32, FR-44, FR-51)

Expected
No template contains a bracketed placeholder or instruction text meant for the agent.
Square brackets that appear intentionally (for example in the Account Activity Report sentence) are listed and agreed with the business.

---

Test Case Title: SF-10073.21 — Positive (FR-08, AC-07/AC-08, TS-6): "Template Used" indicator is set and shows which template was used

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0009 and check the Template Used indicator before sending
3  Send an email using an approved template from the Project
4  Refresh the Project and check the Template Used indicator and the template name
5  Send a second email using a different approved template and check again

Expected
Template Used is empty or No before the first send.
After the send it shows that an approved template was used and which one.
The indicator is available to reporting.

---

Test Case Title: SF-10073.22 — Negative (FR-08, AC-07/AC-08): Project with no template used is not flagged as using a template

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0010 and click Send Email
3  Type a free-text email without inserting a template and send
4  Refresh the Project and check Template Used
5  Run the Termination audit report and find Test Project 0010

Expected
Template Used stays empty or No for the Project.
The report shows the Project as not using an approved template.

---

Test Case Title: SF-10073.23 — Positive (FR-09, AC-07/AC-08, TS-6): Termination audit report shows template usage and non-usage

Test Steps
1  Create three test Projects: one with an approved template sent, one with free text only, one with no email
2  Login to the QA sandbox as a Termination Team test user
3  Open the existing report SOX_SREV-509_Complink Term Projects (or the extended report named by the business)
4  Find the three Projects
5  Check the columns for whether a template was used and which one
6  Open the dashboard, if one was delivered, and check the usage versus non-use view and the error/escalation trend
7  Compare counts with the three test Projects

Expected
The report shows, for each completed Project, whether an approved template was used and which one.
The usage and non-use counts match the test Projects.
Report and dashboard names, and whether the existing report is extended or a new one is built (open question OQ-10), are recorded.

---

Test Case Title: SF-10073.24 — Positive (FR-16): New formula fields calculate as specified

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Terminations Test Project 0011 with Termination Actual Date = 10/15/2026 and the Case created on a known date
3  Open the Project in Setup > Object Manager > Project > Fields and view each formula
4  Check 1st Day After Term/Run Out Date, Term Questionnaire Due Date, Termination Received Date, Last Benefit Month, Year of Term and 2 Weeks After Term Date
5  Compare each value with the specified logic

Expected
1st Day After Term/Run Out Date = Termination Actual Date + 1 day = 10/16/2026.
Term Questionnaire Due Date = 1 week from today.
Termination Received Date = date only of the CreatedDate of the associated Case.
Last Benefit Month, Year of Term = "10/2026".
2 Weeks After Term Date follows the current logic of FR-35 (see that requirement) and not the original Termination Actual Date + 14 days.

---

Test Case Title: SF-10073.25 — Positive (FR-16): New manual date fields exist and appear on the Termination Page Layout at the specified positions

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open the Terminations Project record page
3  In Termination Details, check the position of Termination Received Date (above Termination Request Date)
4  Check Run Out Date and Grace/Spend Down Period Date below Termination Actual Date
5  In the Commuter Termination section check Commuter Cut-off Date (above Commuter Termination Date) and X Day of Previous Month (below Commuter Cut-off Date)
6  Enter a date in each manual field and save

Expected
Each field appears in the stated section and position.
Run Out Date and Grace/Spend Down Period Date stack under Termination Actual Date in either order.
Manual date fields accept and save values.
Last Order Deadline label for X Day of Previous Month is covered in FR-41.

---

Test Case Title: SF-10073.26 — Negative (FR-16): Merge-field-only formula fields are not on the page layout

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Open the Terminations Project page layout in Setup
3  Search the layout for 1st Day After Term/Run Out Date, Term Questionnaire Due Date, Last Benefit Month, Year of Term and 2 Weeks After Term Date
4  Open a Project record page and confirm none of the four fields is shown

Expected
The four merge-field-only fields are not on the layout and are not visible on the record page.
The fields remain available in the merge-field picker for templates.

---

Test Case Title: SF-10073.27 — Boundary (FR-16): Date formulas at month-end, year-end and leap-year dates

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Create Terminations Test Projects with Termination Actual Date = 12/31/2026, 02/28/2028, 02/29/2028 and 01/31/2027
3  For each Project read 1st Day After Term/Run Out Date, Last Benefit Month, Year of Term and 2 Weeks After Term Date
4  Check Termination Received Date for a Case created close to midnight in the user's time zone

Expected
12/31/2026 + 1 day = 01/01/2027 and Last Benefit Month, Year of Term = "12/2026".
02/28/2028 + 1 = 02/29/2028 and 02/29/2028 + 1 = 03/01/2028.
Termination Received Date shows the date part of CreatedDate; any time zone difference is recorded.

---

Test Case Title: SF-10073.28 — Positive (FR-17, AC-11, TS-9): HQY Admin profile has View and Edit on every new termination field

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Open Setup > Profiles > HQY Admin > Object Settings > Project
3  Check Visible and Edit for each new field: 1st Day After Term/Run Out Date, Term Questionnaire Due Date, Termination Received Date, Commuter Cut-off Date, X Day of Previous Month, Last Benefit Month, Year of Term, Grace/Spend Down Period Date, Run Out Date, 2 Weeks After Term Date
4  Check the fields added later (Day Orders Processed, Card End Date, Claims End Date, 1st Day After Run Out Date)
5  Login as an HQY Admin test user and open a Terminations Project to confirm the fields can be viewed and, for editable fields, edited

Expected
All 10 new fields show Visible and Edit for the HQY Admin profile (formula fields are read-only by type).
No new field is hidden because of a missed update.
FLS for the later fields is not required by FR-17; the results are recorded as an observation.

---

Test Case Title: SF-10073.29 — Positive (FR-17, AC-11, TS-9): Permission sets and profiles granting Termination Project access show the new fields

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  List the profiles and permission sets that give access to the Terminations Project (including the Termination Team permission set)
3  For each, open Field Permissions on Project and check the 10 new fields
4  Login as a Termination Team test user and open a Terminations Project
5  Login as a test user with Project access through a different permission set and open the same Project

Expected
Every profile and permission set that grants Termination Project access shows Visible and Edit on all new fields.
Users in each group see the new fields on the record and in the merge-field picker.
Any role that cannot see a new field is raised as a defect against FR-17.

---

Test Case Title: SF-10073.30 — Negative (FR-17, AC-11): User with no Termination Project access does not see the new fields

Test Steps
1  Login to the QA sandbox as a test user with no Terminations Project access
2  Try to open a Terminations Project and open Project reports
3  Check whether any of the new fields is visible in the report field list

Expected
The user cannot view the Terminations Project or the new fields.
No new field is exposed beyond the profiles and permission sets named in FR-17.

---

Test Case Title: SF-10073.31 — Positive (FR-18): Products Terminating picklist holds the new value set

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Open Setup > Object Manager > Project > Fields > Products Terminating
3  List the active values and compare them with the required list (15 values from COBRA Services to Infertility/Surrogacy)
4  List the inactive values
5  Open the picklist on a new Terminations Project and compare the values offered with the active list

Expected
The 15 new values are active, spelled as in the Requirements.
The earlier values are deactivated.
The Project page offers only the active values and the picklist is on the Termination Page Layout.

---

Test Case Title: SF-10073.32 — Negative (FR-18): Deactivated Products Terminating values cannot be selected on a new Project

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Create a new Terminations Test Project 0012 and open the Products Terminating picklist
3  Look for any of the earlier (deactivated) values
4  Try to enter a deactivated value by API or data import if the sandbox allows it (Salesforce administrator)

Expected
Deactivated values are not offered in the picklist.
No record is created or changed by the picklist update, and any API result is recorded.

---

Test Case Title: SF-10073.33 — Regression (AC-12, FR-18, TS-10): Legacy Project with a deactivated Products Terminating value is unchanged

Test Steps
1  Identify a legacy Project in the QA sandbox that carries a now-deactivated Products Terminating value (record its Project number, not member data) and note the stored value before deployment
2  Login to the QA sandbox as a Termination Team test user
3  Open the legacy Project and read Products Terminating
4  Check for any flag, task, validation message or list view entry that asks for remediation
5  Edit another field on the legacy Project and save
6  Re-open the Project and read Products Terminating

Expected
The legacy value is unchanged after the deployment and after the save.
The Project is not flagged for remediation.
The save is not blocked by the picklist change.

---

Test Case Title: SF-10073.34 — Positive (AC-10, TS-8): Termination Questionnaire attaches automatically for a template designated to include it

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0007 related to Test Contact 0001
3  Click Send Email and insert the template that is designated to include the Termination Questionnaire
4  Check the attachment area of the composer before sending
5  Send to a test mailbox and open the received email
6  Open the attachment and check the file opens and shows the questionnaire form

Expected
The questionnaire is attached without the agent adding it.
The received email carries the attachment and it opens correctly (fillable PDF format open question OQ-09 is checked here).
A template not designated to include it does not carry the attachment (checked in the FR-33 case).

---

Test Case Title: SF-10073.35 — Positive (FR-19): v5 Case products map one-to-one to Products Terminating

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Case 0001 for a v5 Test Account 0001
3  In the Termination Project Create from Case component select Commuter and create the Project
4  Open the Project and read Products Terminating
5  Repeat on new Cases for Healthcare FSA, Dependent Care FSA, HRA, HSA and Limited Purpose FSA, one product per Case

Expected
Commuter gives Commuter.
Healthcare FSA gives Health Care Flexible Spending Account (HFSA).
Dependent Care FSA gives Dependent Care Flexible Spending Account (DFSA).
HRA gives Health Reimbursement Arrangement (HRA).
HSA gives Health Savings Account (HSA).
Limited Purpose FSA gives Limited-Purpose Flexible Spending Account (LFSA).

---

Test Case Title: SF-10073.36 — Positive (FR-19): v5 ESP selection adds five Products Terminating values

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Case 0002 for a v5 Test Account 0002
3  In the Termination Project Create from Case component select ESP and create the Project
4  Open the Project and read Products Terminating

Expected
Products Terminating contains all five values: Tuition, Health & Wellness, Health Payment Account (HPA), Adoption, Infertility/Surrogacy.
No other value is added.

---

Test Case Title: SF-10073.37 — Positive (FR-19): Complink COBRA adds three values and Direct Bill maps to one

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Case 0003 for a Complink Test Account 0003 and select COBRA in the component, then create the Project
3  Read Products Terminating
4  Open Test Case 0004 for a Complink Test Account 0004 and select Direct Bill, then create the Project
5  Read Products Terminating

Expected
COBRA gives COBRA Services, State Continuation and Premium Only Plan (POP).
Direct Bill gives Direct Bill Services only.

---

Test Case Title: SF-10073.38 — Positive (FR-19): Classic products map to a single matching value

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open a Classic Test Case 0005
3  In the component select HSA and create the Project, then read Products Terminating
4  Repeat for HRA, Healthcare FSA and Limited Purpose FSA on new Cases

Expected
HSA gives Health Savings Account (HSA).
HRA gives Health Reimbursement Arrangement (HRA).
Healthcare FSA gives Health Care Flexible Spending Account (HFSA).
Limited Purpose FSA gives Limited-Purpose Flexible Spending Account (LFSA).
Each Project has one value.

---

Test Case Title: SF-10073.39 — Boundary (FR-19, FR-43): Several products selected on one Case set all the matching values

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open a v5 Test Case 0006
3  In the component select Commuter, Healthcare FSA and HRA together and create the Project
4  Read Products Terminating
5  Repeat on another v5 Case selecting ESP and HSA together
6  Check that no value is duplicated or lost

Expected
Products Terminating holds Commuter, HFSA and HRA for the first Case.
Products Terminating holds the five ESP values plus HSA for the second Case.
Behavior for several selections is not described in Table 1; the observed result is recorded.

---

Test Case Title: SF-10073.40 — Negative (FR-19): Creating a Project with no product selected or a product not in Table 1 for the platform

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Case 0007 and try to create a Project without selecting a product
3  Check the message or the Products Terminating value
4  Open Test Case 0008 for a platform and product pair that is not in Table 1 (for example Commuter on a Classic Case, if the component allows it)
5  Create the Project and read Products Terminating

Expected
No incorrect value is set for an unmapped selection.
The result for no selection and for an unmapped pair is recorded as the observed behavior, because Table 1 does not define it.

---

Test Case Title: SF-10073.41 — Regression (FR-20): Project Checklists are still created when a Project is created from a Case

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Create a Project from Test Case 0009 using the Termination Project Create from Case component with a product from Table 1
3  Open the Project and check the Project Checklists related list
4  Compare the checklist items with those created before the change (same item names and count)
5  Repeat for a Case with several products

Expected
Project Checklists are created exactly as before for each product combination.
No unhandled fault or error appears when the Project is saved.

---

Test Case Title: SF-10073.42 — Regression (FR-20): Case and Project cross-reference fields still update

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Create a Project from Test Case 0010 using the component
3  Open the Case and read the field that holds the Project name
4  Open the Project and read the field that holds the Case number

Expected
The Case shows the Project name.
The Project shows the Case number.

---

Test Case Title: SF-10073.43 — Regression (FR-20): Account Name and Project Name still populate on the new Project

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Create a Project from Test Case 0011 that is related to Test Account 0001
3  Open the Project and read Account Name and Project Name

Expected
Account Name is populated from the Case account.
Project Name is populated automatically as before.

---

Test Case Title: SF-10073.44 — Positive (FR-21): Every merge field resolves from the Project when a template is opened from the Project record

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0013 with all Project date fields filled in
3  Click Send Email on the Project and insert each template in turn, one per family
4  For each template read every merged value
5  Compare each value with the Project field named in the mapping

Expected
All merge fields resolve to the corresponding Project field values.
No merge field shows blank because it still points to a Case field.
No unresolved merge syntax is shown.

---

Test Case Title: SF-10073.45 — Regression (FR-21): Case-based merge syntax is replaced by the Project field in migrated templates

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Open each template in the Termination Team folders in the HTML source view
3  Search for "Case." in merge fields, including Case.Project_Commuter_Cutoff_Date__c
4  For each found, record the template and the field
5  For the templates changed by FR-24 check the replacement field

Expected
No template merges a field from Case that has an equivalent Project field.
Each previously Case-based merge now references the equivalent Project field.

---

Test Case Title: SF-10073.46 — Negative (FR-22): No Client ID in Commuter, COBRA, Complink and v5 templates

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0014 and insert each Commuter template, each COBRA template, each Complink template and each v5 template in turn
3  Search each composed body for a Client ID label and merge field
4  Check the HTML source of each template for Client ID or Project_Classic_ID__c

Expected
No Client ID label or merge field is present in any Commuter, COBRA, Complink or v5 template.

---

Test Case Title: SF-10073.47 — Positive (FR-22): Classic templates still show Client ID populated

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Classic Test Project 0015 with a synthetic Client ID value
3  Click Send Email and insert each Classic Termination template in turn
4  Check the Client ID label and value

Expected
Client ID is present and populated from the Project in every Classic Termination template.

---

Test Case Title: SF-10073.48 — Positive (FR-23): The AST client termination mailbox address no longer shows on the 10 listed templates and the ClientTermination address is used

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0016
3  Insert each of the 10 listed templates in turn: the three Commuter templates, the three LSA templates and the four FSA_HRA templates
4  In the preview search the body and footer for the AST client termination address
5  Check that the ClientTermination address appears where the contact address is shown
6  Insert two templates not on the list and check their contact address

Expected
The AST client termination address does not appear on any of the 10 templates.
The ClientTermination address is shown in its place.
Templates not on the list are unchanged.

---

Test Case Title: SF-10073.49 — Boundary (FR-24): Day Orders Processed returns the ordinal day for 1st through 10th

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Create Commuter Test Projects with Commuter Cut-off Date set to the 1st, 2nd, 3rd, 4th, 5th, 6th, 7th, 8th, 9th and 10th of the month (for example 10/01/2026 to 10/10/2026)
3  Read the Day Orders Processed formula value for each
4  Check 10/10/2026 specifically

Expected
Values are 1st, 2nd, 3rd, 4th, 5th, 6th, 7th, 8th, 9th and 10th with the correct suffix.
10/10/2026 returns "10th.".

---

Test Case Title: SF-10073.50 — Positive (FR-24): Both Commuter Acknowledgement templates show the Day Orders Processed sentence

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Commuter Test Project 0017 with Commuter Cut-off Date = 10/10/2026
3  On the Project, click Send Email, select Test Contact 0001 in To and insert the template
4  Insert the Commuter Termination Acknowledgement Script and read the orders sentence
5  Insert the Commuter Termination Acknowledgement Script – Short Notice and read the orders sentence
6  Check the HTML source for the legacy Case.Project_Commuter_Cutoff_Date__c reference

Expected
The sentence reads "The date your company's orders are processed is the 10th of each month" in both templates.
The legacy Case merge field is gone.

---

Test Case Title: SF-10073.51 — Negative (FR-24): Day Orders Processed is blank for a blank cut-off date and is not on any page layout

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Commuter Test Project 0018 with Commuter Cut-off Date blank and read Day Orders Processed
3  Login as a Salesforce Administrator and check every Project page layout and the record page for Day Orders Processed
4  Check the merge-field picker for the field

Expected
The formula returns blank and does not show an error for a blank date.
The field is on no page layout and is available as a merge field.
Values beyond the 10th are not supported by the formula and the observed result is recorded.

---

Test Case Title: SF-10073.52 — Positive (FR-25): Complink and COBRA templates are consolidated in one folder

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Go to Setup > Email Templates folders
3  Check for the folder "Complink/COBRA Termination Templates"
4  Open it and list the templates (Complink variants and the two moved COBRA templates)
5  Search for the folder "COBRA Termination Templates"

Expected
One folder named "Complink/COBRA Termination Templates" holds all Complink and COBRA templates.
The "COBRA Termination Templates" folder no longer exists.
The two moved templates still open and send correctly.

---

Test Case Title: SF-10073.53 — Positive (FR-26): Commuter templates are consolidated into the v5 Termination Templates folder

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Open the "v5 Termination Templates" folder and list the templates
3  Confirm all original v5 templates and all Commuter templates are present
4  Search for the folder "Commuter Termination Templates"
5  As a Termination Team test user, insert one moved Commuter template on a Project

Expected
"v5 Termination Templates" holds the original v5 templates plus all Commuter templates.
The "Commuter Termination Templates" folder no longer exists (the Requirements say this is pending confirmation; the observed state is recorded).
The moved templates work.

---

Test Case Title: SF-10073.54 — Positive (FR-27): Commuter templates show Commuter_Termination_Date__c for the termination date

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Commuter Test Project 0019 with Commuter_Termination_Date__c = 10/31/2026 and Termination Actual Date = 10/15/2026
3  Insert each of the three Commuter templates in turn
4  Read the termination-date value in each template

Expected
Each of the three Commuter templates shows 10/31/2026 (Commuter_Termination_Date__c).
None shows 10/15/2026.
The date shown in the greeting section also follows Commuter_Termination_Date__c (see the linked UAT bug on this field).

---

Test Case Title: SF-10073.55 — Negative (FR-27): The termination-date merge field does not fall back to Termination Actual Date

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Commuter Test Project 0020 with Commuter_Termination_Date__c blank and Termination Actual Date = 10/15/2026
3  Insert each of the three Commuter templates and read the termination date
4  Then set Commuter_Termination_Date__c = 10/31/2026 and re-insert the templates

Expected
With the Commuter date blank, the templates do not show the Termination Actual Date as the Commuter termination date.
After the Commuter date is entered the templates show it.

---

Test Case Title: SF-10073.56 — Positive (FR-28): CLASSIC Termination Acknowledgement Script shows the Run Out Date

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Classic Test Project 0021 with Run Out Date = 11/10/2026 and Termination Actual Date = 10/31/2026
3  On the Project, click Send Email, select Test Contact 0001 in To and insert the template
4  Insert the CLASSIC Termination Acknowledgement Script
5  Read the sentence "This runout will be complete on ..." and the 30-45 days sentence

Expected
The runout sentence shows 11/10/2026 (Run Out Date) and not 10/31/2026.
The rest of the sentence "Any funds remaining in the account(s) will be returned to you within 30-45 days after this runout date is complete." is unchanged.

---

Test Case Title: SF-10073.57 — Positive (FR-28, FR-36): Classic (RA) Final Termination Processed Script shows the Run Out Date

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Classic Test Project 0021 with Run Out Date = 11/10/2026 and Termination Actual Date = 10/31/2026
3  Insert the Classic (RA) Final Termination Processed Script
4  Read the runout sentence
5  Check the merge field behind the date in the HTML source

Expected
The sentence shows 11/10/2026 from SFL5_Project__c.Run_Out_Date__c and not the termination date.
The sentence text matches the Requirement wording.

---

Test Case Title: SF-10073.58 — Positive (FR-37): Classic Termination Acknowledgement Script (Short Notice) shows the Run Out Date

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Classic Test Project 0021 with Run Out Date = 11/10/2026 and Termination Actual Date = 10/31/2026
3  Insert the Classic Termination Acknowledgement Script (Short Notice)
4  Read the runout sentence and check the merge field in the HTML source

Expected
The runout sentence shows 11/10/2026 from Run_Out_Date__c and not the termination date.
The 30-45 days sentence is unchanged.

---

Test Case Title: SF-10073.59 — Negative (FR-28, FR-36, FR-37): Classic runout templates with a blank Run Out Date

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Classic Test Project 0022 with Termination Actual Date filled in and Run Out Date blank
3  Insert the CLASSIC Termination Acknowledgement Script, the Classic (RA) Final Termination Processed Script and the Short Notice script in turn
4  Read the runout sentence in each

Expected
No termination date is shown in place of the runout date.
The way a blank date is shown is not defined in the Requirements and is recorded for the business.

---

Test Case Title: SF-10073.60 — Positive (FR-29): Client Terminations template salutation is "Greetings,"

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0023 and click Send Email
3  Select Test Contact 0001 in To and insert the Client Terminations Email Template
4  Read the first line of the body
5  Check the HTML source for Recipient.Name

Expected
The salutation is "Greetings,".
"Dear" and the Recipient.Name merge field are gone.

---

Test Case Title: SF-10073.61 — Negative (FR-29): Salutation does not depend on the recipient chosen or changed in To

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0023 related to Test Contact 0001 and click Send Email
3  Insert the Client Terminations Email Template with To empty and read the salutation
4  Change To to Test Contact 0002 and read the salutation
5  Re-insert the template and read it again

Expected
The salutation stays "Greetings," in every case.
No contact name from the Case or the Project shows in the salutation.

---

Test Case Title: SF-10073.62 — Positive (FR-30): Run Out Date accepts dates on the 1st through the 10th

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Terminations Test Project 0024 and edit Run Out Date
3  Enter 11/01/2026 and save
4  Enter 11/05/2026 and save
5  Enter 11/10/2026 and save

Expected
Each date is saved without an error.

---

Test Case Title: SF-10073.63 — Negative (FR-30): Run Out Date rejects dates after the 10th with the specified message

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Terminations Test Project 0024 and edit Run Out Date
3  Enter 11/11/2026 and save
4  Enter 11/15/2026 and save
5  Enter 11/30/2026 and save
6  Read the error message each time and check the old value is kept

Expected
Each save is blocked with the error: "Cutoff Dates can only be the 1st through 10th. Please pick a valid date."
The record is not saved with the invalid date.

---

Test Case Title: SF-10073.64 — Boundary (FR-30): Month-end, month-start and blank values for the day-of-month rule

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Terminations Test Project 0025
3  Enter 12/31/2026 and save, then 01/01/2027 and save
4  Enter 02/28/2027 and save
5  Clear Run Out Date and save
6  Check whether the rule also applies to Commuter Cut-off Date by entering 10/11/2026 there and saving

Expected
12/31/2026 and 02/28/2027 are blocked; 01/01/2027 is accepted; a blank value saves.
The Requirement text names both the Run Out Date field and the Cut Off Date field; the field that actually enforces the rule is recorded for the Product Owner.
The effect on templates that need a Run Out Date later than the 10th (FR-35) is recorded.

---

Test Case Title: SF-10073.65 — Positive (FR-31): Complink Final Termination Processed templates are relabeled Acknowledgment

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Open the Complink/COBRA Termination Templates folder
3  Find the templates formerly named Complink Final Termination Processed Script – With Active Participants and – No Active Participants
4  Check their new names
5  Insert each on a Complink Test Project 0026 and read the heading and body for the words "final termination"

Expected
Both templates use "Acknowledgment" in place of "Final Termination Processed" in the name.
The exact new names are recorded (not given in the Requirements).
The body content still sends correctly.

---

Test Case Title: SF-10073.66 — Positive (FR-32): Final Termination Processed – FSA/HRA shows Products Terminating instead of hard-coded (FSA/HRA)

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0027 with Products Terminating = Health Care Flexible Spending Account (HFSA)
3  On the Project, click Send Email, select Test Contact 0001 in To and insert the template
4  Insert Final Termination Processed – FSA/HRA
5  Read the sentence "We have processed your ... termination"
6  Repeat with Products Terminating = Health Reimbursement Arrangement (HRA)
7  Repeat with two values selected

Expected
The sentence shows the Products Terminating value and not the literal "(FSA/HRA)".
With two values both are shown; the separator is recorded.

---

Test Case Title: SF-10073.67 — Positive (FR-33, AC-10, TS-8): Client Terminations Email Template sends the questionnaire attachment each time

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0028 related to Test Contact 0001 and click Send Email
3  Insert the Client Terminations Email Template and check the attachment area
4  Send to a test mailbox and open the received email
5  Open the attached Client_Termination_Questionnaire_2025.pdf
6  Repeat on a second Project to confirm it attaches each time
7  Insert a different template (for example a v5 template) and check its attachments

Expected
The questionnaire PDF is attached automatically and arrives with each send.
The file opens correctly.
A template without this requirement does not carry the file.

---

Test Case Title: SF-10073.68 — Positive (FR-34): v5 Runout templates show Two_Weeks_After_Termination_Date__c in the Account Activity Report sentence

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open v5 Test Project 0029 with Run Out Date = 11/10/2026 and Termination Actual Date = 10/31/2026
3  List the v5 templates with "Runout" in the title
4  Insert each in turn and read the Account Activity Report sentence
5  Compare the sentence word for word with the Requirement and check the date
6  Insert a v5 template that does not have "Runout" in its title and check for this sentence

Expected
Each Runout template reads exactly: If your new vendor needs final balances for carryover, after [date] you can download the Account Activity Report. Refer to Column AK, "Available Balance".
[date] equals Two Weeks After Termination Date from the Project.
Templates without "Runout" in the title are not changed by this requirement.

---

Test Case Title: SF-10073.69 — Positive (FR-35, FR-28): Two_Weeks_After_Termination_Date__c uses Run Out Date plus 14 days when Run Out Date is set

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Terminations Test Project 0030 with Run Out Date = 11/10/2026 and Termination Actual Date = 10/31/2026
3  Read the field Two_Weeks_After_Termination_Date__c
4  Read its field label, description and help text in Setup > Object Manager

Expected
The field returns 11/24/2026 (Run Out Date + 14 days).
The label, description and help text are recorded: FR-28 asks for the label "2 Weeks After Runout Date" but is superseded by FR-35.

---

Test Case Title: SF-10073.70 — Positive (FR-35): Two_Weeks_After_Termination_Date__c uses Termination Actual Date plus 14 days when Run Out Date is blank

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Terminations Test Project 0031 with Run Out Date blank and Termination Actual Date = 10/31/2026
3  Read Two_Weeks_After_Termination_Date__c
4  Add Run Out Date = 11/10/2026, save and read the field again
5  Clear Run Out Date, save and read the field again

Expected
Blank Run Out Date returns 11/14/2026 (Termination Actual Date + 14 days).
After the Run Out Date is entered it returns 11/24/2026 and after it is cleared it returns 11/14/2026 again.

---

Test Case Title: SF-10073.71 — Boundary (FR-35): Two_Weeks_After_Termination_Date__c across month-end, year-end and leap-year dates

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Create Terminations Test Projects with Run Out Date = 12/25/2026, 02/20/2028 and Run Out Date blank with Termination Actual Date = 01/25/2027
3  Read Two_Weeks_After_Termination_Date__c for each
4  Check the Run Out Date value of 12/25/2026 against the FR-30 rule

Expected
12/25/2026 + 14 = 01/08/2027.
02/20/2028 + 14 = 03/05/2028 (leap year).
01/25/2027 + 14 = 02/08/2027.
If FR-30 blocks the 12/25/2026 value, the conflict is recorded.

---

Test Case Title: SF-10073.72 — Positive (FR-38): FSA v5 Non-Payment Final Termination Processed Script is deleted and the standard template remains

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Open the v5 Termination Templates folder and the FSA V5 Non-Payment Templates folder
3  Search for "FSA v5 Non-Payment Final Termination Processed Script"
4  Confirm the FSA v5 Non-Payment Final Termination Acknowledgement Script exists
5  As a Termination Team test user, insert the standard Termination Processed (Completed) template from the v5 folder on a Project

Expected
The deleted template no longer appears in any folder or in the picker.
The Acknowledgement Script and the standard Termination Processed (Completed) template remain and send correctly.

---

Test Case Title: SF-10073.73 — Positive (FR-39): Card End Date field stores a date and is available as a Commuter merge field

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Commuter Test Project 0032
3  Enter Card End Date = 11/30/2026 and save
4  Re-open the Project and read the value
5  On the Project click Send Email and open the merge-field picker or insert a Commuter template
6  Check that Card End Date can be merged
7  Check the field on the page layout and for the logged-in user

Expected
Card End Date saves and shows 11/30/2026.
The field is available as a merge field in Commuter email templates.
The user can see and edit the field.

---

Test Case Title: SF-10073.74 — Positive (FR-40): Claims End Date field stores a date and is available as a Commuter merge field

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Commuter Test Project 0032
3  Enter Claims End Date = 12/31/2026 and save
4  Re-open the Project and read the value
5  Check that Claims End Date can be merged in a Commuter email template
6  Check the field on the page layout and for the logged-in user

Expected
Claims End Date saves and shows 12/31/2026.
The field is available as a merge field in Commuter email templates.
The user can see and edit the field.

---

Test Case Title: SF-10073.75 — Positive (FR-41): X Day of Previous Month is relabeled Last Order Deadline without breaking merge fields

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open the Termination Page Layout view of Commuter Test Project 0033
3  Read the label of the field in the Commuter Termination section
4  Open Setup > Object Manager > Project > Fields and search for the field by its new label
5  Insert a Commuter template that uses this field and read the merged value
6  Check Project reports and list views that use the field

Expected
The label is "Last Order Deadline" on the layout and in Setup.
The merged value in the template is unchanged.
No formula, template merge field or report using the field is broken.

---

Test Case Title: SF-10073.76 — Positive (FR-42): Project created by the Case automation with Commuter Being Terminated and blank dates saves

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Case 0034 and select Commuter in the Termination Project Create from Case component so that Commuter Being Terminated is checked
3  Create the Project with the five Commuter dates blank
4  Open the created Project and check it exists

Expected
The Project is created and saved without the five dates.
The automated creation is not blocked by the date check.

---

Test Case Title: SF-10073.77 — Negative (FR-42): Saving the Project is blocked when any one of the five Commuter dates is missing

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Commuter Test Project 0035 with Commuter Being Terminated checked
3  Populate all five dates: Commuter Cut-off Date, Commuter Termination Date, Last Order Deadline, Card End Date, Claims End Date
4  Clear one date, change another field and save; repeat clearing each of the five dates in turn
5  Clear two dates and save
6  Clear all five and save
7  Read the message each time

Expected
Each save is blocked and the message identifies the missing date(s).
Clearing two or all five dates identifies all missing dates.
No change is saved when blocked.

---

Test Case Title: SF-10073.78 — Positive (FR-42): Save proceeds when all five Commuter dates are populated

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Commuter Test Project 0035 with Commuter Being Terminated checked
3  Enter all five dates (for example Commuter Cut-off Date 10/10/2026, Commuter Termination Date 10/31/2026, Last Order Deadline, Card End Date 11/30/2026, Claims End Date 12/31/2026)
4  Change another field and save

Expected
The save proceeds with no error.

---

Test Case Title: SF-10073.79 — Negative (FR-42): Save is not blocked when Commuter Being Terminated is not checked

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Project Test Project 0036 with Commuter Being Terminated not checked and the five Commuter dates blank
3  Change another field and save
4  Check Commuter Being Terminated, leave the dates blank and save

Expected
The first save succeeds because the check applies only when Commuter Being Terminated is checked.
The second save is blocked and lists the missing dates.

---

Test Case Title: SF-10073.80 — Negative (FR-42): Updates through API, data load or Apex are not blocked by the UI check

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator with data tool access
2  Update Commuter Test Project 0035 through the data loader or Workbench with Commuter Being Terminated checked and one of the five dates blank
3  Check whether the update succeeds
4  Report the result to the Product Owner

Expected
The update succeeds because the check is UI-level, as the Requirements state.
The gap is recorded so the business can decide whether separate coverage is needed.

---

Test Case Title: SF-10073.81 — Regression (FR-43): Multi-product termination still works with Commuter, FSA and HRA on one Project

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Create a Project from Test Case 0037 selecting Commuter, Healthcare FSA and HRA
3  Populate all five Commuter dates and the FSA/HRA dates (Run Out Date, Grace/Spend Down Period Date)
4  Save the Project
5  Insert a Commuter template and an FSA/HRA template in turn and check the merged values
6  Check Project Checklists and the Products Terminating values

Expected
The Project holds all three products and saves with the new Commuter date check.
Templates for each product merge their own dates correctly.
Behavior matches the behavior before FR-39 to FR-42.

---

Test Case Title: SF-10073.82 — Positive (FR-44): Commuter Acknowledgement templates use Card End Date and Claims End Date

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Commuter Test Project 0038 with Card End Date = 11/30/2026, Claims End Date = 12/31/2026 and Grace/Spend Down Period Date = 10/15/2026
3  On the Project, click Send Email, select Test Contact 0001 in To and insert the template
4  Insert the Commuter Termination Acknowledgement Script and read the Commuter Card balances sentence and the Pay Me Back balances sentence
5  Insert the Commuter Termination Acknowledgement Script-Short Notice and read the same two sentences
6  Compare the rest of each template with the version before the change

Expected
Card balances sentence reads "The run-out period for spending down Commuter Card balances will be 11/30/2026".
Pay Me Back sentence reads "The run-out period for claiming Pay Me Back balances will be 12/31/2026".
Grace/Spend Down Period Date does not appear in either sentence.
No other merge fields or sentences changed.

---

Test Case Title: SF-10073.83 — Positive (FR-45): Commuter Non-Pay Term Notice template exists in the FSA V5 Non-Payment Templates folder and follows conventions

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Open the FSA V5 Non-Payment Templates folder
3  Find "Commuter Non-Pay Term Notice"
4  Open it and compare its text with the supplied source document
5  Login to the QA sandbox as a Termination Team test user
6  Insert it on Commuter Test Project 0038 and check merge fields, From address and branding against another in-scope Commuter template

Expected
The template appears in the FSA V5 Non-Payment Templates folder under that name.
Its text matches the source document.
It uses the same merge-field and branding conventions as the other in-scope templates and sends without error.

---

Test Case Title: SF-10073.84 — Positive (FR-49): Day_After_Termination_Date__c is relabeled and its API name and formula are unchanged

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Open Setup > Object Manager > Project > Fields and open Day_After_Termination_Date__c
3  Read the label, API name and formula
4  Open Commuter Test Project 0039 with Termination Actual Date = 10/31/2026 and read the value
5  Insert a template that already merges this field and check the value

Expected
The label is "1st Day After Termination Date" and the API name is Day_After_Termination_Date__c.
The formula is Termination_Actual_Date__c + 1 and returns 11/01/2026.
Existing merge fields still resolve.

---

Test Case Title: SF-10073.85 — Positive (FR-50): 1st Day After Run Out Date returns Run Out Date plus one day

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator
2  Open Setup > Object Manager > Project > Fields and find "1st Day After Run Out Date"
3  Read the API name and formula
4  Login to the QA sandbox as a Termination Team test user
5  Open Test Project 0040 with Run Out Date = 11/10/2026 and read the field
6  Set Run Out Date = 11/30/2026 and 12/31/2026 on other Projects and read the field
7  Check the merge-field picker for the field

Expected
The field returns 11/11/2026, 12/01/2026 and 01/01/2027.
The API name is recorded (assumed Day_After_Run_Out_Date__c).
The field is available as a merge field for termination templates.

---

Test Case Title: SF-10073.86 — Negative (FR-50): 1st Day After Run Out Date is blank when Run Out Date is blank

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Test Project 0041 with Run Out Date blank
3  Read 1st Day After Run Out Date
4  Insert a Commuter template that uses the field and read the sentence

Expected
The field is blank and not an erroneous date such as 01/01/1970 or Termination Actual Date + 1.
The template does not show an invalid date.

---

Test Case Title: SF-10073.87 — Positive (FR-51): Commuter templates use 1st Day After Run Out Date in the Applied Credit Report sentence and change nothing else

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open Commuter Test Project 0042 with Termination Actual Date = 10/31/2026 and Run Out Date = 11/10/2026
3  Insert the Commuter Termination Acknowledgement Script and read the Applied Credit Report sentence
4  Insert the Commuter Termination Acknowledgement Script-Short Notice and read the same sentence
5  Compare every other merge field and sentence with the version before the change
6  Check the HTML source for Day_After_Termination_Date__c

Expected
Both templates show 11/11/2026 (1st Day After Run Out Date) in the sentence "... after [date] you can download the Applied Credit Report. You must generate the Applied Credits report for up to three months after the last benefit month."
Day_After_Termination_Date__c is no longer in that sentence.
No other merge field or sentence changed, including "up to three months after the last benefit month".

---
