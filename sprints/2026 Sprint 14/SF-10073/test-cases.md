# SF-10073: Email templates in Salesforce for Termination Team — Test Cases

Source: Requirements (SF-10073-1: FR-01 to FR-09, FR-16 to FR-18, AC-01 to AC-12; SF-10073-2: FR-19 to FR-38 and Table 1; SF-10073-3: FR-39 to FR-45; SF-10073-4: FR-46 to FR-48 and Table 2). The Description and Notable Comments are background only.
Scope: Lightning Email Template library and folder structure (including the folder consolidation and template rename, delete and add changes), template access and edit rights, merge-field resolution when a template is sent from the Project record, the Org-Wide Email Address used per family, template content changes (salutation, Client ID, email address, ordinal day, run-out and Commuter date sentences, attachment), new and changed fields on the Project object (SFL5_Project__c, Terminations record type), formulas, validation and UI-level checks, the Products Terminating picklist and the Case-to-Project mapping, Field Level Security, the field rename cleanup, and the Template Used indicator and audit report. Not covered: Experience Cloud (confirmed out of scope), building new dashboards beyond the report extension, Agentforce or Einstein drafting (Won't Have), and production deployment (on hold, see Assumptions). Legal and Compliance approval of the script wording is not a QA activity; case SF-10073.28 only checks that wording matches the approved source.
Generated: 2026-11-23

Assumptions:
- All steps run in the QA sandbox. The Notable Comments say production deployment is on hold and changes stay in QA and Staging. AC-11 refers to "deployed to production." Case SF-10073.42 is written for the QA sandbox. Repeat it as a verification step in production after release, with a note that no production member data is to be used.
- Names that appear in feature.md and must be verified in the sandbox: SFL5_Project__c, Terminations record type, Termination Page Layout (sections "Termination Details" and "Commuter Termination"), Commuter Being Terminated, Termination Project Create from Case component, SOX_SREV-509_Complink Term Projects report, HQY Admin profile, KA-000383934, and all field API names in Table 2 and FR-35. Field API names that feature.md does not give are not invented. Examples: Template Used, Day Orders Processed, Client ID on Classic templates, Card End Date and Claims End Date (Card_End_Date__c and Claims_End_Date__c are named in FR-44 and Table 2).
- The Termination Team permission set, the Salesforce Administrator profile, the agent profile, the Termination Project permission set(s) and the Org-Wide Email Address names are not named. Steps say "the appropriate profile or permission set." Obtain the names from the developer.
- Template names are used as written in feature.md. Several are shown with different punctuation in different places (for example "FSA/HRA" and "FSA_HRA", "Acknowledgement" and "Acknowledgment"). Confirm exact names in the sandbox before execution.
- Template counts conflict: FR-01 says about 20 variants, while FR-03 and the Notable Comments say 29. Case SF-10073.4 asks the QA owner to record the actual count and compare it with the approved template inventory.
- Field and layout conflicts: (a) Section 5 lists "X Day of Previous Month" as a manual Date field, while FR-41 says "no change to the underlying formula logic." (b) Section 5 describes 2 Weeks After Term Date as Termination Actual Date + 14 days, which FR-35 supersedes with BLANKVALUE(Run_Out_Date__c, Termination_Actual_Date__c) + 14. FR-35 is followed. (c) The Section 5 field "1st Day After Term/Run Out Date" is defined as Termination Actual Date + 1, even though the label mentions Run Out Date. Table 2 names the API field Day_After_Termination_Date__c. Steps record the actual formula result. (d) Merge mappings use SFL5_Project__c.Account__c for Client Name, while Table 2 renames Project_Account_Name__c to Account_Name__c. Both fields may exist. Confirm which one the templates should use.
- FR-28 appears three times: a superseded entry (2 Weeks After Runout Date, replaced by FR-35), and a second FR-28 for the Classic templates (Run Out Date instead of Termination Actual Date). The superseded entry is removed scope and is not tested, including its proposed relabel to "2 Weeks After Runout Date." The label of the field after FR-35 is not stated and is checked in case SF-10073.31. The second FR-28 is tested in case SF-10073.12 with FR-36 and FR-37, which overlap with it.
- FR-30 is titled for the Run Out Date field, but the error message and acceptance criterion refer to "Cutoff Dates" and the "Cut Off Date field." It is unclear whether the rule applies to Run Out Date, Commuter Cut-off Date, or both. Case SF-10073.32 tests Run Out Date as written and records the Commuter Cut-off Date behavior. A Run Out Date restricted to the 1st to 10th also limits the dates that can be used to test FR-35. Confirm with the PO.
- FR-42 is a UI-level check (not a backend validation rule). The names of the screen or component that enforces it are not given. Steps say "the Commuter termination screen or component." The requirement asks QA to confirm whether API, data load and Apex updates need separate coverage. Case SF-10073.40 records the behavior. The five dates are Commuter Cut-off Date, Commuter Termination Date, Last Order Deadline, Card End Date and Claims End Date.
- The Products Terminating field type (single or multi-select picklist) is not stated. FR-19 says some products "add 5 values" and "add 3 values", so a multi-select picklist is assumed. LSA and ESP appear in template names and Table 1 (ESP only), but the new picklist has no LSA value. Confirm.
- Formula fields (for example Termination Received Date, 1st Day After Term/Run Out Date, Term Questionnaire Due Date, Last Benefit Month Year of Term, Two Weeks After Termination Date, Day Orders Processed) cannot be edited. FR-17 and AC-11 ask for "View/Edit" on all 10 fields. For formula fields the expected result is Visible and read-only. Confirm.
- FLS for Day Orders Processed, Card End Date and Claims End Date is not stated in FR-17 or AC-11 (they cover the original 10 fields). Case SF-10073.43 checks them and records the result.
- The Template Used indicator (FR-08) has no stated field name, logic or trigger ("Project or equivalent", may use a Flow or validation rule). OQ-10 (extend the SOX_SREV-509 report or build a new one) is open. Case SF-10073.53 assumes the indicator is set when a template is sent from the Project. Confirm the trigger and report approach.
- Open items from feature.md not testable now: OQ-05 and R-01 (Legal and Compliance review not complete), OQ-06 (volume), OQ-07 (CXWW or Anthem-branded templates and alternate signature), OQ-08 (Email-to-Case, treated as outbound only), OQ-09 (fillable PDF attachment compatibility, covered by observation in SF-10073.21), the Client Services content ownership handoff, and the FR-26 note "pending confirmation" for deleting the Commuter Termination Templates folder.
- AC-06 refers to "a user without the Termination Team permission set" being blocked from editing, while FR-06 says agents may use but not modify and only Administrators or Business Owners may edit. It is unclear if the Termination Team permission set grants template edit. Cases SF-10073.8 and SF-10073.9 test both agent and non-member behavior.
- The email addresses ASTClientTermination@HealthEquity.com and ClientTermination@HealthEquity.com are internal shared mailbox addresses quoted from FR-23. They are not member data.
- Test emails are sent only to synthetic recipients (for example test.recipient@example.com) or to a QA sandbox inbox. Confirm sandbox email deliverability is set to allow this. The QA owner should check how the sandbox handles the Org-Wide Email Address From value.
- The source scripts (Word documents) and the Client Termination Questionnaire PDF are on SharePoint (links masked) and are not in feature.md. Wording comparisons (FR-05, FR-45) depend on the QA owner obtaining the approved source.
- All data is synthetic: Test Account 0001, Test Case 0001, Test Project 0001, HRS-TEST-0001, test.contact@example.com, 555-XXX-1234. No production records, member data or secrets are used.

---

Test Case Title: SF-10073.1 — UI/Setup (FR-01, FR-03, Section 11 folder structure): Termination Team parent folder and family folders

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Lightning Email Templates (or the Email Templates folder view used by the org)
3  Find the "Termination Team" parent folder
4  List every folder nested under it
5  Compare the folder names, letter by letter, with the Section 11 structure after the FR-25 and FR-26 changes: Classic Termination Templates, Client Termination Templates, Complink/COBRA Termination Templates, FSA V5 Non-Payment Templates, v5 Termination Templates
6  Open each folder and list its templates
7  Check that no template sits outside the Termination Team parent folder

Expected
The Termination Team parent folder exists and contains the family folders named exactly as shown.
The COBRA Termination Templates and Commuter Termination Templates folders are not present (see SF-10073.2 and SF-10073.3).
Each template is in the folder that matches its product family and scenario.
No duplicate or misspelled folder exists.

---

Test Case Title: SF-10073.2 — Functional (FR-25): Complink and COBRA folders consolidated

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open Setup > Lightning Email Templates and browse the Termination Team folder
3  Confirm a folder named "Complink/COBRA Termination Templates" exists
4  Open it and list all templates
5  Confirm the Complink templates (for example the Complink Initial and Final scripts) and the two former COBRA templates (for example COBRA_Non-Payment_NOTICE variants) are all present
6  Search for a folder named "Complink Termination Templates" and a folder named "COBRA Termination Templates"
7  Open one moved COBRA template and one Complink template and preview them

Expected
A single "Complink/COBRA Termination Templates" folder contains all Complink and COBRA templates.
The "COBRA Termination Templates" folder no longer exists, and the old "Complink Termination Templates" name is gone.
Moved templates open and preview without error and keep their content.
No template was lost or duplicated by the move.

---

Test Case Title: SF-10073.3 — Functional (FR-26): Commuter templates moved into the v5 folder

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open the "v5 Termination Templates" folder
3  List all templates and confirm the original v5 templates are present
4  Confirm the three Commuter templates are present: Commuter Termination Acknowledgement Script, Commuter Final Termination Processed Script, Commuter Termination Acknowledgement Script – Short Notice
5  Search for a folder named "Commuter Termination Templates"
6  Open one moved Commuter template and preview it
7  Record whether the Commuter folder was deleted or kept, and compare this with the FR-26 note "pending confirmation"

Expected
"v5 Termination Templates" contains all original v5 templates and all Commuter templates.
The "Commuter Termination Templates" folder no longer exists, or the QA owner records the PO decision if it was kept.
Moved Commuter templates still open and preview correctly.

---

Test Case Title: SF-10073.4 — Functional (FR-03, AC-01, FR-07): Template list returns one matching template per family and scenario

Test Steps
1  Login to the QA sandbox as a Termination Team test user
2  Open "Test Project 0001" (Terminations record type) and start a new email
3  Open the template selector and browse the Termination Team folders
4  For each family (Classic, Client, Complink/COBRA, FSA V5 Non-Payment, v5, and Commuter in the v5 folder), filter or search by product family and scenario (Initial Receipt, Final Processed or Acknowledgement, Non-Payment, Short Notice, Run-out and No Run-out, HSA-specific)
5  For each combination, record the number of templates returned and the template name
6  Count the total templates and compare with the approved template inventory

Expected
Each family and scenario combination returns exactly one approved template from the correct folder, as AC-01 states.
Template names show the product family and scenario so an agent can choose without opening them.
The total count is recorded and compared with the approved inventory. The 20 versus 29 difference in the requirements is raised.
No template from another family appears in the wrong folder.

---

Test Case Title: SF-10073.5 — Functional (FR-31): Complink templates relabeled to Acknowledgment

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open the Complink/COBRA Termination Templates folder
3  Find the two templates previously named "Complink Final Termination Processed Script – With Active Participants" and "Complink Final Termination Processed Script – No Active Participants"
4  Check the new name of each one
5  Search all Termination Team folders for the old names
6  Open both renamed templates and compare the content with the content before the rename (from the approved source)

Expected
Both templates use "Acknowledgment" in place of "Final Termination" in the name.
No template with the old name remains.
Template content, merge fields and folder are unchanged by the rename.
Any difference in spelling between "Acknowledgment" and "Acknowledgement" used on other templates is recorded.

---

Test Case Title: SF-10073.6 — Functional (FR-38): FSA v5 Non-Payment Final Termination Processed Script deleted

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open the "v5 Termination Templates" folder and search for "FSA v5 Non-Payment Final Termination Processed Script"
3  Search all Termination Team folders for the same name
4  Confirm the "FSA v5 Non-Payment Final Termination Acknowledgement Script" still exists
5  Confirm the standard Termination Processed (Completed) template exists in the v5 folder
6  Open the standard Termination Processed (Completed) template from "Test Project 0001" and preview it

Expected
The deleted template no longer appears in any folder.
The Acknowledgement Script and the standard Termination Processed (Completed) template remain and preview correctly.
No functional gap: an agent can still send a final processed notice for an FSA v5 non-payment termination.

---

Test Case Title: SF-10073.7 — Functional (FR-45): New "Commuter Non-Pay Term Notice" template

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open the "FSA v5 Non-Payment Templates" folder
3  Find the template "Commuter Non-Pay Term Notice"
4  Open it and compare the wording with the approved source document (Commuter Non-Pay Term Notice.docx)
5  Review the merge fields and the signature or branding block
6  Compare the merge-field syntax and branding with another in-scope template (for example a Commuter Acknowledgement template)
7  Open "Test Project 0001" with Commuter as a terminating product and preview the template

Expected
"Commuter Non-Pay Term Notice" appears in the FSA v5 Non-Payment Templates folder.
Wording matches the approved source.
Merge fields use SFL5_Project__c syntax and resolve on the Project record, with the same branding conventions as the other in-scope templates.
No bracketed placeholder text remains.

---

Test Case Title: SF-10073.8 — Security (FR-06, AC-06): Agents and users without the permission set cannot edit master templates

Test Steps
1  Login to the QA sandbox as a Termination Team agent test user
2  Open Lightning Email Templates and open a master template (for example a Classic template)
3  Try to edit, rename, move and delete the template
4  Try to change the folder access settings
5  Login as a test user who does not have the Termination Team permission set
6  Repeat steps 2 to 4
7  Check whether this user can see the Termination Team folders at all

Expected
Both users are prevented from editing, renaming, moving or deleting master templates, and from changing folder access.
The system shows a permission message or hides the edit actions. Record the exact text.
The non-member user is also unable to edit. Visibility of the folders for this user is recorded and compared with the design.

---

Test Case Title: SF-10073.9 — Security (FR-06): Administrators can maintain templates and agents can use them

Test Steps
1  Login to the QA sandbox as a Salesforce Administrator or Business Owner test user (with template edit rights)
2  Open a template in the Classic Termination Templates folder and make a small test edit (for example add a test word), then save
3  Revert the edit
4  Login as a Termination Team agent test user
5  Open "Test Project 0001", start a new email and insert the same template
6  Check that the agent can insert and send but cannot save changes to the template itself

Expected
The Administrator or Business Owner can edit and save the template.
The agent can insert and use the template on the Project.
Edit rights are scoped by profile and permission set (per FR-06), and folder sharing matches this.
The template content is unchanged after the test.

---

Test Case Title: SF-10073.10 — Functional (FR-21, AC-02): Template opened from the Project record resolves every merge field

Test Steps
1  Login to the QA sandbox as a Termination Team agent test user
2  Create or open "Test Project 0001" (Terminations record type) linked to "Test Account 0001", "Test Case 0001" and a test Contact (test.contact@example.com), with all date fields populated
3  Click the email action on the Project record (not on the Case)
4  Insert each of the in-scope templates one at a time and preview them
5  Check each merge field for a populated value and the correct source field
6  In Setup, open each template and search the body and subject for any "Case." merge syntax, for example the legacy Case-based Commuter cut-off reference
7  Open "Test Case 0001" and confirm the template cannot be used there, or record the behavior if it can

Expected
Every merge field resolves to the corresponding Project field value, with no raw merge syntax, blank value or error text in the preview.
No template still references Case merge syntax. Each previously Case-based field now references the equivalent SFL5_Project__c field.
The email is sent from the Project record, as FR-21 requires.

---

Test Case Title: SF-10073.11 — Functional (AC-02, FR-22): Classic templates merge fields and Client ID

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Project 0001" with Products Terminating set (for example Health Savings Account (HSA)) and Termination Actual Date, Termination Request Date, Account and Classic ID populated
3  Insert Classic_Initial_Final_Termination_Confirmation_Script (HRA, DCRA, FSA, LPFSA and HSA variants) one variant at a time
4  Check Approved Term Date, Client Name, Products Terminating, Term Date Requested and Term Received Date
5  Check that Client ID is present and shows the Classic ID value of the Project
6  Compare each value with the Project record

Expected
All merge fields listed for Classic populate automatically with the matching Project values.
Client ID is still present on Classic templates and populates correctly (FR-22).
No bracketed placeholder or red instructional text is left in the preview.
Term Received Date shows the new field value in date-only format.

---

Test Case Title: SF-10073.12 — Functional (FR-28 Classic runout, FR-36, FR-37): Classic runout sentences use Run Out Date

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Project 0001" with Termination Actual Date = 2026-12-31 and Run Out Date = 2026-12-05 (two different dates)
3  Insert the Classic Termination Acknowledgement Script and preview it
4  Insert the Classic (RA) Final Termination Processed Script and preview it
5  Insert the Classic Termination Acknowledgement Script (Short Notice) and preview it
6  In each preview, find the sentence "This runout will be complete on [date]. Any funds remaining in the account(s) will be returned to you within 30-45 days after this runout date is complete."
7  Compare the date shown with Run Out Date and Termination Actual Date
8  Open each template in Setup and check the merge field reference

Expected
The date in the sentence equals the Run Out Date on all three templates, not the Termination Actual Date.
The rest of the sentence is unchanged.
The merge field references SFL5_Project__c.Run_Out_Date__c.
Note: Run Out Date is set between the 1st and 10th to stay compatible with the FR-30 rule.

---

Test Case Title: SF-10073.13 — Functional (AC-02, FR-22): Complink templates merge fields and Client ID removed

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Project 0001" with Products Terminating including COBRA Services and Direct Bill Services, and all date fields populated
3  Insert each Complink Initial and Final (Acknowledgment) template, including the With Active Participants and No Active Participants variants
4  Check Approved Term Date (MM-DD-YYYY), Client Name, COBRA/Direct Bill, Term Date Requested and Term Received Date
5  Search each preview and each template body for "Client ID" as a label or merge field

Expected
All merge fields listed for Complink populate with the matching Project values.
No Client ID label or merge field appears in any Complink template (FR-22).
No bracketed placeholder text remains.

---

Test Case Title: SF-10073.14 — Functional (AC-02, FR-22): v5 templates merge fields and Client ID removed

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Project 0001" with Products Terminating including Health Care Flexible Spending Account (HFSA) and Limited-Purpose Flexible Spending Account (LFSA), and Run Out Date and Grace/Spend Down Period Date populated
3  Insert each V5_Initial_Final_Termination_Confirmation_Script variant (HRA, DCRA, FSA, LPFSA and LSA variants) and preview it
4  Check Approved/Term Date, Client Name, the product list, Term Date Requested, Term Received Date, 2 Weeks After Term Date, Next Day (1st Day After Term/Run Out), Run Out Date and Grace Period Date
5  Search each preview and each template body for "Client ID"

Expected
All merge fields listed for v5 populate with the matching Project values.
No Client ID label or merge field is present in any v5 template.
The Run Out Date and Grace/Spend Down Period Date display as dates, not as raw syntax.

---

Test Case Title: SF-10073.15 — Functional (FR-34): v5 Runout templates show the Two Weeks After Termination Date in the Account Activity Report sentence

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Project 0001" with Run Out Date = 2026-12-05 and Termination Actual Date = 2026-12-31
3  Note the value of Two_Weeks_After_Termination_Date__c on the Project
4  Insert every v5 template with "Runout" in the title and preview it
5  Find the sentence "If your new vendor needs final balances for carryover, after [date] you can download the Account Activity Report. Refer to Column AK, "Available Balance"."
6  Compare the date in the sentence with the field value from step 3
7  Check one v5 template without "Runout" in the title

Expected
In every Runout v5 template the sentence reads exactly as shown, with the date equal to Two_Weeks_After_Termination_Date__c (2026-12-19 for this data).
The quotation marks around "Available Balance" and the Column AK reference are unchanged.
The v5 template without "Runout" in the title is not changed by this requirement.

---

Test Case Title: SF-10073.16 — Functional (AC-02, FR-22, FR-27): Commuter templates merge fields and Commuter-specific termination date

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Project 0001" with Commuter as a product, Termination Actual Date = 2026-11-30 and Commuter Termination Date = 2026-10-31 (different values), and Commuter Cut-off Date, Last Order Deadline, Grace/Spend Down Period Date populated
3  Insert the three Commuter templates one at a time: Commuter Termination Acknowledgement Script, Commuter Final Termination Processed Script, Commuter Termination Acknowledgement Script – Short Notice
4  Check the termination-date merge field in each, Client Name, Term Date Requested, Term Received Date, 1st Day After Last Run Out Date, Cutoff Date on ER Site, Last Order Deadline, Month Year of Term and Spend-Down Period
5  Open each template in Setup and check which field the termination-date merge references
6  Search each preview for Client ID

Expected
The termination date shown equals Commuter Termination Date (2026-10-31), not Termination Actual Date (2026-11-30), on all three templates (FR-27).
The merge reference is Commuter_Termination_Date__c.
All other listed merge fields populate with the matching Project values.
No Client ID is present (FR-22).

---

Test Case Title: SF-10073.17 — Boundary (FR-27): Commuter date equals, differs from, or is missing against Termination Actual Date

Test Steps
1  Login as a Termination Team agent test user
2  Prepare three test Projects with Commuter selected: (a) Commuter Termination Date equal to Termination Actual Date, (b) Commuter Termination Date earlier than Termination Actual Date, (c) Commuter Termination Date blank and Termination Actual Date populated
3  Preview a Commuter template on each Project
4  Record the termination date shown for each

Expected
(a) and (b) show the Commuter Termination Date value.
(c) shows a blank for the date or the template behavior defined by the developer. It must not fall back silently to Termination Actual Date. Record the actual behavior and raise it if the blank appears in text.

---

Test Case Title: SF-10073.18 — Functional (AC-02, FR-22): COBRA and FSA V5 Non-Payment templates merge fields

Test Steps
1  Login as a Termination Team agent test user
2  Open a test Project with Products Terminating = COBRA Services, State Continuation and Premium Only Plan (POP), and Termination Actual Date populated
3  Insert the COBRA_Non-Payment_NOTICE variants and preview each
4  Check Client Name, COBRA/Direct Bill product text and the MM/DD/YYYY term date, and check that no Client ID is shown
5  Open a second test Project with Products Terminating = Health Reimbursement Arrangement (HRA), Run Out Date and Termination Actual Date populated
6  Insert the FSA_v5_Non-Payment_NOTICE variants and preview each
7  Check Client Name, FSA/HRA product text, MM/DD/YYYY term date, Next Day After Term Date and 2 Weeks After Term Date

Expected
All merge fields listed for COBRA and for FSA V5 Non-Payment populate with the matching Project values.
The COBRA templates show no Client ID (FR-22).
Next Day After Term Date equals the 1st Day After Term/Run Out Date field value.
2 Weeks After Term Date equals the Two_Weeks_After_Termination_Date__c value (see SF-10073.31).

---

Test Case Title: SF-10073.19 — Functional (FR-32): Final Termination Processed – FSA/HRA renders Products Terminating

Test Steps
1  Login as a Termination Team agent test user
2  Open a test Project with Products Terminating = Health Care Flexible Spending Account (HFSA)
3  Insert the template "Final Termination Processed – FSA/HRA" and preview it
4  Find the sentence "We have processed your ... termination"
5  Change Products Terminating on the Project to Health Reimbursement Arrangement (HRA) and preview again
6  Select two products (HFSA and HRA) and preview again
7  Open the template in Setup and search for the hard-coded text "(FSA/HRA)"

Expected
The sentence renders the Products Terminating value from the Project, not the fixed text "(FSA/HRA)".
The value changes when the field value changes.
The multiple-product display is recorded and is readable.
No "(FSA/HRA)" text remains in the template.

---

Test Case Title: SF-10073.20 — Functional (AC-09, FR-29): Client Terminations template salutation and merge fields

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Project 0001" linked to a test Contact with a different name from the logged-in user
3  Insert the "All Client Terminations_Email Template" and preview it
4  Check the salutation line
5  Check the To value (Authorized HIPAA Contact Name), Your Name (first name of the logged-in user only) and Term Questionnaire Due Date
6  Search the preview for Reply email and Title fields
7  Open the template in Setup and search for "Recipient.Name"

Expected
The salutation is "Greetings," with no "Dear" and no Recipient.Name merge field (FR-29).
The Authorized HIPAA Contact Name, the first name of the logged-in user and the Term Questionnaire Due Date populate correctly.
No Reply Email or Title field is shown (AC-09).
The email does not show the Case contact name as the greeting.

---

Test Case Title: SF-10073.21 — Functional (FR-33, AC-10): Questionnaire PDF is attached automatically to the Client Terminations template

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open the "All Client Terminations_Email Template" and confirm the attachment Client_Termination_Questionnaire_2025.pdf is listed
3  Login as a Termination Team agent test user and open "Test Project 0001"
4  Insert the template in a new email and check the attachment list on the email
5  Send the email to test.recipient@example.com (or the QA sandbox test inbox)
6  Open the received email and the attachment
7  Insert a template without a questionnaire (for example a COBRA template) and check the attachment list

Expected
The questionnaire PDF is attached automatically each time the Client Terminations template is inserted and sent, without manual upload.
The attachment opens and the fillable fields display (OQ-09). Any rendering problem is recorded.
Templates not designated to include the questionnaire have no attachment.

---

Test Case Title: SF-10073.22 — Functional (AC-04, AC-05): Short Notice and Run-out variants show correct conditional language

Test Steps
1  Login as a Termination Team agent test user
2  Open a test Project with Run Out Date populated and one with Run Out Date blank, and one with a Grace/Spend Down Period Date
3  Insert each Short Notice variant (for example Termination Acknowledgement – LSA NO Run-Out (Short Notice), Termination Acknowledgement – LSA with Run-Out (Short Notice), Termination Acknowledgement - FSA_HRA with NO Run-Out (Short Notice))
4  Insert each Run-out and No Run-out variant
5  Read the full preview of each template and compare the conditional wording with the approved source
6  Search each preview for square brackets, angle brackets and red instructional text

Expected
Each variant shows the language that matches its scenario (Short Notice, with Run-out or No Run-out).
No bracketed placeholder text or instructional red text is left in any preview.
A Run-out variant and a No Run-out variant do not contain each other's wording.

---

Test Case Title: SF-10073.23 — Functional (FR-23): ASTClientTermination address replaced on the 10 listed templates

Test Steps
1  Login as a Termination Team agent test user
2  For each of the 10 templates, insert it on "Test Project 0001" and preview it: Commuter Termination Acknowledgement Script; Commuter Final Termination Processed Script; Commuter Termination Acknowledgement Script – Short Notice; Final Termination Processed – LSA; Termination Acknowledgement – LSA NO Run-Out (Short Notice); Termination Acknowledgement – LSA with Run-Out (Short Notice); Final Termination Processed – FSA_HRA; Termination Acknowledgement - FSA_HRA with Run-Out and/or GP (Short Notice); Termination Acknowledgement - FSA_HRA with Run-Out and/or Grace Period; Termination Acknowledgement - FSA_HRA with NO Run-Out (Short Notice)
3  Search each preview and the HTML or source view for ASTClientTermination@HealthEquity.com
4  Check that ClientTermination@HealthEquity.com appears where the old address was
5  Check the address is a working link or text as in the original
6  Search the other in-scope templates for the old address and record any matches

Expected
ASTClientTermination@HealthEquity.com does not appear in any of the 10 templates.
ClientTermination@HealthEquity.com appears in its place, with no other wording changed.
Any other template that still carries the old address is recorded for the PO, as FR-23 lists only 10 templates.

---

Test Case Title: SF-10073.24 — Functional (FR-04, AC-03): Correct Org-Wide Email Address per product family

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Project 0001" and start a new email with a Commuter template
3  Open the From selector and note the Org-Wide Email Addresses available
4  Select the address configured for the Commuter family and send to test.recipient@example.com (or the QA sandbox test inbox)
5  Check the From address on the received email
6  Repeat for one template from each other family (Classic, Client, Complink/COBRA, FSA V5 Non-Payment, v5)
7  Compare each From address with the address the developer lists for that family

Expected
A Commuter notice is sent from the Org-Wide Email Address configured for the Commuter product family (AC-03).
Each other family sends from its own pre-configured address.
No new Org-Wide Email Address was created (FR-04).
After the folder consolidation (SF-10073.2, SF-10073.3) the From address for Commuter, COBRA and Complink templates is still the address of the original family.

---

Test Case Title: SF-10073.25 — Functional (FR-24): Day Orders Processed ordinal display for 1st to 10th

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Project 0001" with Commuter Cut-off Date = 2026-10-10
3  Check the Day Orders Processed field value (read from a report or preview of the template, because the field is not on the layout)
4  Preview the Commuter Termination Acknowledgement Script and the Commuter Termination Acknowledgement Script – Short Notice
5  Find the sentence "The date your company's orders are processed is the [Day Orders Processed] of each month"
6  Change Commuter Cut-off Date in turn to the 1st, 2nd, 3rd, 4th, 5th, 6th, 7th, 8th, 9th and 10th of a month and preview again
7  Set a date outside the range (the 11th) and record the result
8  Clear the Commuter Cut-off Date and preview

Expected
The 10th returns "10th." and the sentence reads correctly in both templates.
The ten values show 1st, 2nd, 3rd, 4th, 5th, 6th, 7th, 8th, 9th, 10th with the right suffix and no extra characters.
The behavior for the 11th is recorded (only 1st to 10th are supported). A blank cut-off date gives a blank value without an error.
The legacy Case-based Commuter cut-off merge is no longer in these two templates.

---

Test Case Title: SF-10073.26 — Functional (FR-44): Commuter Acknowledgement templates use Card End Date and Claims End Date

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Project 0001" with Card End Date = 2026-11-10, Claims End Date = 2026-12-10 and Grace/Spend Down Period Date = 2026-11-25 (all different)
3  Preview the Commuter Termination Acknowledgement Script
4  Find "The run-out period for spending down Commuter Card balances will be [date]" and "The run-out period for claiming Pay Me Back balances will be [date]"
5  Compare the dates with the Project fields
6  Repeat for the Commuter Termination Acknowledgement Script-Short Notice
7  Compare the rest of each template with the content from before this change

Expected
The Commuter Card sentence shows the Card End Date value, not the Grace/Spend Down Period Date.
The Pay Me Back sentence shows the Claims End Date value.
No other merge field or sentence in either template was changed (FR-44).
Both templates show identical date values for the same Project.

---

Test Case Title: SF-10073.27 — Negative (FR-02, AC-02): Missing Project data when a template is previewed

Test Steps
1  Login as a Termination Team agent test user
2  Create a test Project that has only the required fields populated and leaves optional dates blank (Run Out Date, Grace/Spend Down Period Date, Commuter dates, Card End Date, Claims End Date)
3  Preview one template from each family
4  Note how a blank merge field appears in the text
5  Check whether the Termination Received Date is still populated from the Case
6  Create a Project with no related Case and preview a template that uses Term Received Date

Expected
Blank merge fields do not show raw merge syntax or an error. The visible result (blank or default text) is recorded for each template.
Any sentence that becomes unreadable with a blank value is listed for the developer (for example a date sentence with no date).
Formula fields that depend on blank dates return blank without an error.
A Project with no Case shows a blank Term Received Date without error.

---

Test Case Title: SF-10073.28 — Functional (FR-05): Legal and contractual wording and formatting preserved

Test Steps
1  Obtain the approved source scripts (Word documents) for the Classic, Complink, v5, Commuter, COBRA and FSA V5 Non-Payment families
2  Login to the QA sandbox as a System Administrator
3  For five templates per family, open the template in Setup and read it with the matching source script
4  Compare legal language, fee disclosures, headings, bullet lists, bold text and links (for example the Employer Portal hyperlink) line by line
5  Record any difference that is not an approved change in this feature (for example FR-23, FR-24, FR-29, FR-32, FR-34, FR-44)

Expected
Legal and contractual language and fee disclosures match the source exactly, apart from the approved changes.
Formatting (headings, lists, bold, links) is preserved and no instructional red text remains.
Any difference is raised. Note that Legal and Compliance review (OQ-05, R-01) is still open.

---

Test Case Title: SF-10073.29 — Salesforce-specific (FR-16, Section 5): Field definitions and layout placement on the Project object

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Project > Fields & Relationships
3  For each of the 10 fields (1st Day After Term/Run Out Date, Term Questionnaire Due Date, Termination Received Date, Commuter Cut-off Date, X Day of Previous Month or Last Order Deadline, Last Benefit Month Year of Term, Grace/Spend Down Period Date, Run Out Date, 2 Weeks After Term Date, Products Terminating), record the label, API name, data type, description and help text
4  Also review Day Orders Processed, Card End Date and Claims End Date
5  Open the Termination Page Layout for the Terminations record type
6  In the Termination Details section, check that Termination Received Date is above Termination Request Date, and that Grace/Spend Down Period Date and Run Out Date sit below Termination Actual Date
7  In the Commuter Termination section, check that Commuter Cut-off Date is above Commuter Termination Date, and the Last Order Deadline field is below Commuter Cut-off Date
8  Confirm that 1st Day After Term/Run Out Date, Term Questionnaire Due Date, Last Benefit Month Year of Term, 2 Weeks After Term Date and Day Orders Processed are not on any Project page layout
9  Open a Terminations Project in Lightning Experience and check the layout; check any other Project record type and layout

Expected
Formula fields are formulas and Date fields are Date fields, as listed in Section 5, and each field exists once.
The five layout fields appear in the stated positions (Grace/Spend Down Period Date and Run Out Date stack in either order).
The five merge-only fields are on no layout (FR-16, FR-24).
Labels are clear and not truncated. Differences from the Section 5 definitions are recorded (see Assumptions).

---

Test Case Title: SF-10073.30 — Data integrity (FR-16): Formula results for Received Date, Day After, Last Benefit Month and Questionnaire Due Date

Test Steps
1  Login as a Termination Team agent test user
2  Create "Test Case 0001" and note its Created Date, then create "Test Project 0001" linked to that Case with Termination Actual Date = 2026-10-31
3  Check Termination Received Date, 1st Day After Term/Run Out Date, Last Benefit Month Year of Term and Term Questionnaire Due Date (use a report or the template preview for fields that are not on the layout)
4  Change Termination Actual Date to 2026-12-31 and check the formulas again
5  Change it to 2028-02-29 and check again
6  Clear Termination Actual Date and check again
7  Check Term Questionnaire Due Date again on the next day, or with the system date changed in a test org if possible

Expected
Termination Received Date shows the date only (no time) of the Case Created Date.
1st Day After Term/Run Out Date equals Termination Actual Date + 1 day (2026-11-01, 2027-01-01, 2028-03-01). Record whether Run Out Date should also affect it (see Assumptions).
Last Benefit Month Year of Term shows month and year only, for example "10/2026", "12/2026", "02/2028".
Term Questionnaire Due Date equals TODAY + 7 days.
With a blank Termination Actual Date the dependent formulas return blank and do not cause an error.

---

Test Case Title: SF-10073.31 — Boundary (FR-35): Two Weeks After Termination Date uses Run Out Date, then Termination Actual Date

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Project 0001" with Run Out Date = 2026-12-05 and Termination Actual Date = 2026-12-31 and check Two_Weeks_After_Termination_Date__c
3  Clear Run Out Date, save, and check the field
4  Set Run Out Date to 2026-02-10 (non-leap year) and Termination Actual Date = 2026-02-28 and check the field
5  Set Run Out Date to 2028-02-10 (leap year) and check the field
6  Set Run Out Date to 2026-12-10 and check the field across the year end
7  Set both dates blank and check the field
8  Check the field label, description and help text in Setup
9  Preview a template that uses the field

Expected
With Run Out Date populated the result is Run Out Date + 14 days (2026-12-19; 2026-02-24; 2028-02-24; 2026-12-24).
With Run Out Date blank the result is Termination Actual Date + 14 days (2027-01-14).
With both blank the field is blank and no error appears.
The label, description and help text describe the current logic (the superseded relabel to 2 Weeks After Runout Date is not tested, see Assumptions).
The template shows the same value as the field.

---

Test Case Title: SF-10073.32 — Validation (FR-30): Run Out Date only accepts the 1st through 10th

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Project 0001" and click Edit
3  Enter Run Out Date = the 1st of a month and save
4  Enter the 10th and save
5  Enter the 11th and save and note the message
6  Enter the 31st (or last day of the month) and save
7  Leave Run Out Date blank and save
8  Edit another field only on a Project that already holds a valid Run Out Date and save
9  Repeat steps 3 to 6 with the Commuter Cut-off Date field and record the behavior
10 Try to enter the invalid date through the Project new record form and through the Termination screen or component, if different

Expected
The 1st and 10th save without error.
The 11th and the last day of the month are blocked with the message: "Cutoff Dates can only be the 1st through 10th. Please pick a valid date."
A blank Run Out Date saves, unless the developer states otherwise.
The message appears near the field and the record is not saved.
Whether the rule also applies to Commuter Cut-off Date is recorded and raised (see Assumptions).

---

Test Case Title: SF-10073.33 — Functional (FR-16, FR-18): Products Terminating picklist values updated

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open Setup > Object Manager > Project > Fields & Relationships > Products Terminating
3  Review the active and inactive values
4  Compare the active values with the 15 required values: COBRA Services, Direct Bill Services, State Continuation, Health Care Flexible Spending Account (HFSA), Dependent Care Flexible Spending Account (DFSA), Limited-Purpose Flexible Spending Account (LFSA), Health Reimbursement Arrangement (HRA), Health Savings Account (HSA), Tuition, Health & Wellness, Commuter, Premium Only Plan (POP), Health Payment Account (HPA), Adoption, Infertility/Surrogacy
5  Confirm the previous values are deactivated and not deleted
6  Login as a Termination Team agent test user, open a new Terminations Project and open the picklist
7  Check that the Termination Page Layout shows the field

Expected
Exactly the 15 listed values are active, spelled as shown, and no extra active value exists.
The previous values are inactive.
The agent sees only the new values when creating or editing a record, and the field is on the Termination Page Layout.

---

Test Case Title: SF-10073.34 — Data integrity (AC-12, FR-18): Legacy Project record keeps its deactivated Products Terminating value

Test Steps
1  Login as a Termination Team agent test user
2  Open a test Project created before the picklist update that holds a now-deactivated Products Terminating value (use sandbox data that existed before deployment, or a Project loaded before the update)
3  Record the stored value and the Last Modified date before deployment
4  After the picklist change, open the same Project and compare the value
5  Run a report on Products Terminating that includes this Project
6  Check that no task, flag, field update or Flow marks the record for remediation
7  Edit and save an unrelated field on the Project and check the picklist value again

Expected
The stored value is unchanged and still displayed (as an inactive value).
The record is not flagged for remediation and has no mass update or Last Modified change from the deployment.
An unrelated save does not wipe or change the legacy value. Record whether the save is blocked by the deactivated value.

---

Test Case Title: SF-10073.35 — Functional (FR-39, FR-40): Card End Date and Claims End Date fields

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open Setup > Object Manager > Project and review Card End Date (Card_End_Date__c) and Claims End Date (Claims_End_Date__c): label, API name, data type, description and help text
3  Login as a Termination Team agent test user and open a Commuter termination "Test Project 0001"
4  Enter Card End Date = 2026-11-10 and Claims End Date = 2026-12-10 and save
5  Open the Commuter email templates and the merge field picker and check both fields are available
6  Insert a Commuter template and preview it
7  Check the layout position for both fields

Expected
Both fields exist on SFL5_Project__c and accept dates.
Card End Date represents the last day the member can use the Commuter card, and Claims End Date the last day the member can submit Commuter claims or pay-me-back requests. The help text or description says so.
Both fields can be used as merge fields in Commuter email templates.
Their layout position is recorded (not stated in the requirements).

---

Test Case Title: SF-10073.36 — Functional (FR-41): X Day of Previous Month relabeled to Last Order Deadline

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open Setup > Object Manager > Project and find the field with API name X_Day_of_Previous_Month__c
3  Check the label, description and help text
4  Open the Termination Page Layout and check the label in the Commuter Termination section
5  Login as a Termination Team agent test user and open a Commuter "Test Project 0001" and check the label on the record and in edit mode
6  Check the field in a list view or report column picker
7  Check that every formula, template and validation that used the field still saves and returns the same value as before

Expected
The label is "Last Order Deadline" in Setup, on the layout, in edit mode and in the report column list. "X Day of Previous Month" no longer appears.
The API name has no "Project_" prefix, per FR-46, in the same release.
The relabel changes no formula logic, and no merge-field reference breaks.

---

Test Case Title: SF-10073.37 — Positive (FR-42): Automated Case-to-Project creation with the five Commuter dates blank is not blocked

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Case 0001" (linked to "Test Account 0001") on the Case and open the Termination Project Create from Case component
3  Select Commuter as a product so that the Project is created with Commuter Being Terminated checked
4  Leave the five Commuter dates blank (Commuter Cut-off Date, Commuter Termination Date, Last Order Deadline, Card End Date, Claims End Date)
5  Complete the creation
6  Open the new Project

Expected
The Project is created and saved. The system-generated save is not blocked and no error about the Commuter dates appears.
Commuter Being Terminated is checked and the five dates are blank.
Products Terminating includes Commuter (see SF-10073.44).

---

Test Case Title: SF-10073.38 — Negative (FR-42): User cannot save a Commuter Project with missing dates and the missing dates are identified

Test Steps
1  Login as a Termination Team agent test user
2  Open the Commuter Project from SF-10073.37 (Commuter Being Terminated checked, five dates blank)
3  Change an unrelated field and click Save
4  Note the message and which dates it names
5  Enter four of the five dates, leave one blank, and save; repeat so that each of the five dates is the blank one in turn
6  Check that nothing is saved after a blocked attempt (refresh the record)
7  Repeat from the Commuter termination screen or component and from the standard record edit page

Expected
Every save attempt with one or more of the five dates missing is blocked by the UI and the missing date(s) are named.
Each of the five dates is enforced separately (Commuter Cut-off Date, Commuter Termination Date, Last Order Deadline, Card End Date, Claims End Date).
No partial change is saved. Record whether the check applies on both the component and the standard edit page.

---

Test Case Title: SF-10073.39 — Positive (FR-42): Save proceeds when all five dates are populated or Commuter Being Terminated is not checked

Test Steps
1  Login as a Termination Team agent test user
2  Open the Commuter Project and enter all five dates (the Commuter Cut-off Date and Last Order Deadline within the FR-30 range if that rule applies), then save
3  Edit another field and save again
4  Open a non-Commuter test Project (Commuter Being Terminated unchecked) with the five dates blank and edit and save an unrelated field
5  Uncheck Commuter Being Terminated on the Commuter Project, clear a date and save

Expected
With all five dates populated, the save proceeds without a block.
A Project without Commuter Being Terminated checked saves with the dates blank.
The behavior in step 5 is recorded (unchecking the box should remove the requirement, per the wording "when Commuter Being Terminated is checked").

---

Test Case Title: SF-10073.40 — Negative (FR-42): Updates through API, data load or Apex are not blocked

Test Steps
1  Login to the QA sandbox as a System Administrator (or use the approved data tool for QA, for example Data Import Wizard or Workbench)
2  Select a test Commuter Project with Commuter Being Terminated checked and missing Commuter dates
3  Update an unrelated field through the API or the data load tool
4  Check the result and the record
5  If a Flow or Apex update on the Project exists in the sandbox, trigger it on the same record

Expected
The update succeeds because the check is UI-level only (as FR-42 states).
The result is recorded and given to the PO to decide if separate coverage (a backend validation rule) is needed.
No production data is used for this test.

---

Test Case Title: SF-10073.41 — Regression (FR-43): Multi-product termination in one Project

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Case 0001" and use the Termination Project Create from Case component to select Commuter, Healthcare FSA and HRA together
3  Create the Project and open it
4  Check Products Terminating, the Commuter fields and the checklists
5  Complete the five Commuter dates and save
6  Edit a non-Commuter field (for example the FSA-related details) and save
7  Preview a Commuter template and an FSA/HRA template on the same Project

Expected
One Project holds all three products, as before the change.
The new Commuter fields, the FR-42 UI check and the picklist change do not break the multi-product handling.
Templates for each product preview correctly from the same Project.

---

Test Case Title: SF-10073.42 — Security (FR-17, AC-11, R-02): HQY Admin profile has access to all 10 new fields

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open Setup > Profiles > HQY Admin > Field-Level Security for the Project object
3  Check the Visible and Edit settings for each of the 10 fields (1st Day After Term/Run Out Date, Term Questionnaire Due Date, Termination Received Date, Commuter Cut-off Date, Last Order Deadline, Last Benefit Month Year of Term, Grace/Spend Down Period Date, Run Out Date, 2 Weeks After Term Date, Products Terminating)
4  Use Setup > Object Manager > Project > Field > Set Field-Level Security to cross-check each field
5  Login as a test user with the HQY Admin profile and open "Test Project 0001"
6  Confirm the five layout fields display and can be edited, and use a report or template to confirm the five merge-only fields are readable
7  Record any field that is hidden or read-only

Expected
Every field is Visible on the HQY Admin profile. Editable fields (Date fields and Products Terminating) are also Edit. Formula fields are Visible and read-only (see Assumptions).
No field is hidden because of a missed profile update.
The result is signed off as a release gate item. Repeat this check in production after release as a verification step only.

---

Test Case Title: SF-10073.43 — Security (FR-17): Termination Project permission sets and profiles, and users without access

Test Steps
1  Login to the QA sandbox as a System Administrator
2  In Setup, find every permission set and profile that grants access to the Termination Project (the Project object with the Terminations record type)
3  For each one, check Visible and Edit on the 10 new fields and on Day Orders Processed, Card End Date and Claims End Date
4  Login as a Termination Team agent test user and open "Test Project 0001"; check the fields in the layout and in a template preview
5  Login as a test user whose profile has no access to the Termination Project and try to open the Project, the fields, and a report column with these fields
6  Remove a permission set from the test user and check the fields again, then re-add it

Expected
Every permission set or profile that grants Termination Project access shows Visible (and Edit for non-formula fields) on all new fields.
The agent can see and use the fields as designed.
A user without access cannot see the Project or the fields, and the fields do not appear in their reports.
Any gap for Day Orders Processed, Card End Date or Claims End Date is recorded (see Assumptions).

---

Test Case Title: SF-10073.44 — Positive (FR-19, Table 1): Single products map one to one

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Case 0001" on a v5 account and use the Termination Project Create from Case component
3  Select one product at a time from the v5 list (Commuter, Healthcare FSA, Dependent Care FSA, HRA, HSA, Limited Purpose FSA), creating a separate Project for each
4  Open each Project and check Products Terminating
5  Repeat on a Classic account with HSA, HRA, Healthcare FSA and Limited Purpose FSA
6  Compare each result with Table 1

Expected
Commuter gives Commuter. Healthcare FSA gives Health Care Flexible Spending Account (HFSA). Dependent Care FSA gives Dependent Care Flexible Spending Account (DFSA). HRA gives Health Reimbursement Arrangement (HRA). HSA gives Health Savings Account (HSA). Limited Purpose FSA gives Limited-Purpose Flexible Spending Account (LFSA).
The Classic products give the same single matching value.
No extra value is added.

---

Test Case Title: SF-10073.45 — Positive (FR-19, Table 1): ESP adds five values

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Case 0001" on a v5 account and open the Termination Project Create from Case component
3  Select ESP only and create the Project
4  Open the Project and check Products Terminating
5  Select ESP together with HSA on a second Project and check the result

Expected
Products Terminating includes all five values: Tuition, Health & Wellness, Health Payment Account (HPA), Adoption, Infertility/Surrogacy, and no other value.
With HSA added, the five ESP values plus Health Savings Account (HSA) are set, with no duplicate value.

---

Test Case Title: SF-10073.46 — Positive (FR-19, Table 1): COBRA adds three values and Direct Bill maps to one

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Case 0001" on a Complink account and open the Termination Project Create from Case component
3  Select COBRA only and create the Project, then check Products Terminating
4  Select Direct Bill only and create a second Project, then check Products Terminating
5  Select COBRA and Direct Bill together and check the result

Expected
COBRA gives COBRA Services, State Continuation and Premium Only Plan (POP).
Direct Bill gives Direct Bill Services only.
COBRA and Direct Bill together give the four values with no duplicate or missing value.

---

Test Case Title: SF-10073.47 — Boundary (FR-19): Mixed and repeated product selections, and platform differences

Test Steps
1  Login as a Termination Team agent test user
2  Select ESP, Commuter and HRA together on a v5 Case and create the Project
3  Check Products Terminating
4  Select every available product on one Case and create the Project
5  Create a Project without selecting any product and check the field
6  Use the Termination Project Create from Case component twice on the same Case with different products and compare the two Projects
7  Check that a platform with no mapping for a selected product (if the component allows it) behaves in a defined way

Expected
The mixed selection gives the union of the mapped values (Commuter, Health Reimbursement Arrangement (HRA), Tuition, Health & Wellness, Health Payment Account (HPA), Adoption, Infertility/Surrogacy) with no duplicates.
A selection of all products sets only values that exist in the active picklist, and the Project saves.
With no product selected Products Terminating is blank or the defined default, with no error.
Two Projects on one Case each keep their own selection.

---

Test Case Title: SF-10073.48 — Regression (FR-20): Case-to-Project creation behavior unchanged

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Case 0001" and create a Project with the Termination Project Create from Case component
3  Open the new Project and check the Project Checklists created for it, and compare them with a Project created before the change (same product)
4  Open the Case and check that it shows the Project name
5  On the Project check that the Case number is populated
6  Check that Account Name and Project Name are populated on the Project
7  Check for Flow errors or fault emails after the creation

Expected
Project Checklists are created exactly as before (same items and count).
The Case is updated with the Project name and the Project with the Case number.
Account Name and Project Name auto-populate.
There is no Flow fault, error message or duplicate record.

---

Test Case Title: SF-10073.49 — Functional (FR-46, Table 2): Project_ prefix removed from API names and labels

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open Setup > Object Manager > Project > Fields & Relationships
3  For each Table 2 row, check the new API name and the label: Account_Name__c, Classic_ID__c, Products_Terminating__c, Termination_Actual_Date__c, Termination_Received_Date__c, Termination_Request_Date__c, Commuter_Cutoff_Date__c, Commuter_Termination_Date__c, Day_After_Termination_Date__c, Grace_Spend_Down_Period_Date__c, Last_Benefit_Month_Year__c, Run_Out_Date__c, Two_Weeks_After_Termination_Date__c, X_Day_of_Previous_Month__c
4  Check that no field still has the "Project_" prefix in its API name or label
5  Check Term_Questionnaire_Due_Date__c, Card_End_Date__c and Claims_End_Date__c are unchanged
6  Check X_Day_of_Previous_Month__c: the API name is without prefix and the label is "Last Order Deadline"
7  Open an existing Project record and check the values of the renamed fields against the values recorded before the rename

Expected
All 14 renamed fields use the Table 2 API names and labels without the "Project_" prefix.
The three unchanged fields are unchanged.
The X Day field shows both changes together (FR-41 and FR-46).
Stored values on existing Projects are unchanged (rename only, no data migration).

---

Test Case Title: SF-10073.50 — Functional (FR-47): Templates, formulas, validation rules and Flows reference the new field names

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open every in-scope Lightning Email Template and search for "Project_" in merge fields, including {{{Case.Project_...}}} and {{{SFL5_Project__c.Project_...}}}
3  Open each formula field on Project and each validation rule on Project and check the field references
4  Open each Flow that touches the Project or the Termination Project Create from Case component and check the field references
5  Use Setup > Where is this used (or the field Dependencies) for each renamed field
6  Preview a template from each family on "Test Project 0001"
7  Check the Commuter cut-off reference now uses {{{SFL5_Project__c.Commuter_Cutoff_Date__c}}}

Expected
No template, formula, validation rule or Flow references an old "Project_"-prefixed name.
Each reference uses {{{SFL5_Project__c.X__c}}} with the renamed field.
No "field not found" or broken-reference message appears in Setup, and all previews render values.

---

Test Case Title: SF-10073.51 — Regression (FR-47): Formulas and reports return the same values after the rename

Test Steps
1  Before the rename deployment (or from QA baseline notes), record the formula results on a set of test Projects: Two Weeks After Termination Date, 1st Day After Term/Run Out Date, Last Benefit Month Year of Term, Term Questionnaire Due Date, Day Orders Processed
2  After the deployment, open the same Projects and trigger a recalculation by editing and saving an unrelated field
3  Compare the results with step 1
4  Run the SOX_SREV-509_Complink Term Projects report and any other report that uses the renamed fields
5  Check the report column and filter references, and the totals
6  Check list views and page layouts that use the renamed fields

Expected
All formulas return the same values as before the rename, including Two_Weeks_After_Termination_Date__c using Run_Out_Date__c.
Reports, list views and layouts run without a broken-reference error, and results match the baseline.

---

Test Case Title: SF-10073.52 — Regression (FR-48): No duplicate or orphaned Project_ fields on Case or Project

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open Setup > Object Manager > Case > Fields & Relationships and search for "Project_"
3  Open Setup > Object Manager > Project > Fields & Relationships and search for "Project_"
4  Compare the results with Table 2 and note any field that still has the old name or a duplicate of a renamed field
5  Run a field-usage or dependency check (or Salesforce Optimizer) for each old API name
6  Check that Case has no leftover copy of a renamed termination field

Expected
No "Project_"-prefixed duplicate of a renamed field remains on Case or Project.
No unused "Project_"-prefixed field is left behind.
The field-usage check shows zero references to the old API names.

---

Test Case Title: SF-10073.53 — Reports/Dashboards (FR-08, FR-09, AC-07, AC-08): Template Used indicator and audit report

Test Steps
1  Login as a Termination Team agent test user
2  Open a completed test Project and send an approved template from the Project
3  Open the Project and check the Template Used indicator
4  Complete another test Project without using a template and check the indicator
5  Login as a Business Owner test user and run SOX_SREV-509_Complink Term Projects (or the extended or new report agreed under OQ-10)
6  Check that both Projects appear, whether an approved template was used and which one
7  Group or filter the report by product family and check the count of Projects without the indicator
8  Check any dashboard built for template usage versus non-use (FR-09)

Expected
The indicator is set only when an approved template is used, and not set for the Project without a template.
The report shows whether an approved template was used and which one, and can be grouped by the seven product families (or the consolidated folders).
The existing columns and results of the report are unchanged.
The dashboard or report approach (extend the existing report or build a new one) is recorded because OQ-10 is open.

---

Test Case Title: SF-10073.54 — Functional (FR-07, Change Management): Manual template selection and Knowledge article update

Test Steps
1  Login as a Termination Team agent test user
2  Open "Test Project 0001" and start a new email
3  Check that no template is inserted automatically and that the agent chooses from the template list
4  Check that no Flow-guided selection is presented
5  Login as a Salesforce Administrator and open Knowledge article KA-000383934
6  Check that the article describes the Lightning Email Template library and folder structure (including the Client Termination Templates and the FR-25 and FR-26 consolidation), the new and changed Project fields and their purpose, and no longer points to the legacy Word documents
7  Check the article is published and visible to the Termination Team

Expected
Template selection is manual (FR-07) and no guided selection is offered.
KA-000383934 is updated as Section 13 requires and is readable by the Termination Team.
Gaps in the article (for example the new folder names, the Client Termination ownership note) are recorded.
