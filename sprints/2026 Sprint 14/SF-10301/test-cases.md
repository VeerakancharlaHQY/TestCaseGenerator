# SF-10301: QA Only: Batch 4 IAM Profile Work (Billing) — Test Cases

Source: Requirements (SF-10301-1, QA Findings & Recommendation: the 2026-10-29 update, the approach, Passes 1 to 5, Remaining unknowns and "Done means"). The Findings and Answer / recommendation sections of SF-10301-1 are blank (to be completed by QA), but the approach, the five passes and their checks are testable, so the cases are built from them. The Description (Functional Requirements, Business Acceptance Criteria) is context only and was not used as a source.
Scope: Technical conformance of the R4 FinOps / Billing access model to the approved design (Decision Log L1 to L8 and N18): the FinOps_Core read-only floor and its 8 add-on permission set groups, the 6 new permission sets, assignment and migration, positive testing per add-on, negative / least privilege / separation of duties (SoD) testing, preservation of sensitive and encrypted-field grants (L5), platform regression (page layout gap, Apttus differences, Adobe Sign, External_Non_DIS_user, name-based automations) and the before/after access comparison. Not covered: business sufficiency of the remaining access (UAT), judging whether a stripped permission was business-necessary, the NetSuite application, posting and Salesforce-to-NetSuite sync (L6), sensitive-data scoping and the Read Encrypted Fields holder review (Shield / Privacy workstream), building R4 in Staging or Production, assigning or reprofiling real R4 users, and the items listed as "Not confirmed yet - do not build".
Generated: 2026-11-23

Assumptions:
- The Requirements are a QA approach record. Test cases were written as access-model verification cases (configuration review, test users with and without add-ons, comparison). The count (38) is above the usual range because the record defines five passes, nine groups, and a hold / not-hold matrix.
- The 2026-10-29 update says it wins where it differs from the original record. Names with the `FinOps_` prefix (for example `FinOps_Case_Handling`) are used. The Pass 1 table lists add-ons in short form (`Case_Handling`, `Treasury`, and so on) and says to confirm the actual PSG developer names against the `ClientOps_R4_Spec` document. Confirm the names in the sandbox before execution.
- Target environment: the QA instance (the Description says QA runs in the QA instance, used only by QA and Solution Architects). The record also says to confirm the target org with the Solution Architect before starting and to confirm that R1 (base profile and reuse permission-set library) is complete there. Staging and Production are not built yet and must not be built until the open items are settled. The Production read-only comparison for the access diff (SF-10301.37) depends on the SA.
- Pass 2 (assignment and migration) and the before/after access diff cannot run until the SA delivers the R4 user list (roster "4 Billing" plus relevant "5 Operations" rows, checked against active Production users). SF-10301.10 to SF-10301.13 and SF-10301.37 are blocked until then. Do not assign or reprofile real R4 users to run them. Where a case needs a user with a given group, use a synthetic QA test user.
- Per the 2026-10-29 update, `External_Non_DIS_user` is missing from `FinOps_Case_Handling` and `FinOps_Treasury` in QA. SF-10301.8 and SF-10301.35 are expected to fail until it is added. Open question: when will the developer add it?
- "Not confirmed yet - do not build" items are not tested: `Dashboard_Edit_View` in `FinOps_Business_Analyst`; `Create_Participant_Cases` and `Customer_Operations_Participant_Cases` in `FinOps_Case_Handling`; whether `Treasury_Cash_Disposition` covers all Treasury work (`Account_Closure` gives only the Account Closure Amount field, while the design lists account close / reopen, SSN / member end-date edit, enrollment / contribution and SIP AML); the NSARAging page for `FinOps_NS_Invoice_Contacts` (waits for InfoSec review SEC-017); which FinOps PSG gets `Account_Action_Gates`; account merge approval in `FinOps_Business_Analyst`; and the FEDS backup handler. Steps for these are written without a pass or fail expectation, and any finding is logged as a question to the SA/PO.
- Remaining unknowns are design items, to be logged as questions to the SA/PO and not as defects: credit/debit memo field coverage and future HighQ fields; `FinOps_NS_Invoice_Contacts` write scope; bulk-transfer mechanism; reopen-closed-case validation rule; On-Hold and recalculation fields; account-merge approval; reporting run-versus-author tiers; FEDS holder list; purpose of `Case Attachment Summary AI`; who gets narrow Security-case-create; the true owner set for `Finance_Case_Processed_In_Billing_System`; roster reconciliation and active-status sweep. SF-10301.38 covers how gaps are classified. The 2026-10-29 update says the QA build settled two items: managers get mass case transfer through `FinOps_Case_Transfer`, and no set shares its PSG's API name (SF-10301.3, SF-10301.22).
- The specific objects, fields, capabilities and screens for each add-on are not listed in the Requirements (for example which object holds "memo creation", "banking work", "SSN / SIP-AML enrollment", "bulk upload path", "NS Invoice Contacts and Portal", "approver step"). Steps say "the memo creation capability" and similar, and the QA owner must obtain the object and field names from the `ClientOps_R4_Spec` and the checklist `ClientOps_R4_Admin_Walkthrough.html` (version 2026-10-29). Verify the following names in the sandbox: `Apttus_CPQ_User_v3_READ_ONLY`, `Processed_In_Billing_System__c`, `Client_Operations_Core`, `Ownbackup_Archive`, `Adobe_Sign_User`, `Account_Action_Gates`, `FSA_MarketPlace_Opt_Out_User`, the Opportunity_Creation flow, the Can_Hold_Cases validation rule, and the profiles Client Operations, Management and Supporting Departments.
- The record does not name the job-to-group map, the read-only research roles' users, the sensitive member field, the encrypted fields, the "Verification Bypass" permission or the three Apex classes in `Account_Action_Gates`. Use the SA's documents for these. Individual employees named in the record are not used here; use synthetic test users such as "Test FinOps User 0001" (test.finops1@example.com).
- The error message shown when an add-on capability is blocked is not stated. Steps record the message shown.
- The "Rough estimate", "Timebox used" and "Options considered" sections are planning content and are not tested. QA depth follows the recommended option (design conformance, SoD matrix, access diff), not per-user testing of the roster.
- Document conflicts: the Description targets Sprint 13 while the feature is in Sprint 14 (Notable Comment of 2026-11-09). A comment of 2026-11-20 states dev is covered as part of SF-10420. Neither changes the test steps.
- Production member data must not be used. The Production comparison in SF-10301.37 is read-only and uses permission metadata and user assignments only.

---

Test Case Title: SF-10301.1 — Build verification (Pass 1, L2): FinOps_Core is a read-only floor

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Permission Set Groups and open FinOps_Core
3  List every permission set in the group (open each one)
4  For each permission set, open Object Settings and review Create, Edit and Delete for every object
5  Review System Permissions in each permission set for anything that grants create or edit (for example Modify All Data or Edit Read Only Fields)
6  Count the objects in FinOps_Core with Create, Edit or Delete checked
7  Open the Permission Set Group's own Summary view of combined permissions and compare it with step 6

Expected
No object in FinOps_Core has Create, Edit or Delete permission, in any permission set in the group.
No system permission in the group grants create or edit capability.
The combined group view agrees with the individual sets.
The count of create/edit/delete permissions is 0. Any exception is a Sev1 or Sev2 defect, because separation of duties fails for the read-only research roles.

---

Test Case Title: SF-10301.2 — Build verification (Pass 1): The 9 FinOps groups exist with approved names and status Updated

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Permission Set Groups and search for FinOps
3  Confirm these groups exist: FinOps_Core, FinOps_Case_Handling, FinOps_CreditDebit_Memo, FinOps_Treasury, FinOps_Advanced_Enrollment, FinOps_Bulk_Upload, FinOps_NS_Invoice_Contacts, FinOps_Business_Analyst, FinOps_Manager_Approver
4  Compare each API name with the ClientOps_R4_Spec document
5  Read the Status column for each of the 9 groups
6  If any group shows Updating, wait and refresh; if any shows Failed, open it and record the error

Expected
Exactly the 9 groups exist with the approved names (FinOps_Core plus 8 add-ons) and no extra or misspelled FinOps group.
All 9 groups show Updated. A group that shows Updating or Failed is a defect, because a group mid-recalculation grants nothing.
Any prefix difference from the spec is recorded.

---

Test Case Title: SF-10301.3 — Build verification (Pass 1, N18): The 6 new permission sets exist and none shares its group's API name

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Permission Sets and search for each of: FinOps_Case_Management, FinOps_Email_Send, FinOps_CreditDebit_Memo_Access, FinOps_Bulk_Upload_Notices, FinOps_NS_Invoice_Contacts_Access, FinOps_Case_Transfer
3  Record the API name, label and description of each
4  Compare the API names of all FinOps permission sets with the API names of the 9 groups
5  Open FinOps_Manager_Approver and check that FinOps_Case_Transfer is in it (managers get mass case transfer through this set)
6  Check that FinOps_Case_Transfer is not in any other FinOps group

Expected
All 6 permission sets exist.
No permission set has the same API name as a permission set group.
FinOps_Case_Transfer is carried by the manager approver bundle only.
Any set that is missing, renamed or sharing a group's API name is a build defect.

---

Test Case Title: SF-10301.4 — Build verification (Pass 1): Ring-fence and default second group

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open each of the 9 FinOps groups and review the permission sets they contain
3  Search for Client_Operations_Core in every FinOps group
4  Open a synthetic QA test user that holds a FinOps group and review Permission Set Group Assignments
5  Check that Ownbackup_Archive is assigned alongside the core group
6  Check a QA integration user (if one exists) to confirm that the Ownbackup_Archive directive applies to non-integration users only

Expected
Client_Operations_Core is not in any of the 9 FinOps groups.
Ownbackup_Archive is assigned as the default second group next to the core group for non-integration users, in line with R1 to R3.
Any FinOps group that contains Client_Operations_Core is a defect.

---

Test Case Title: SF-10301.5 — Build verification (Pass 1, L4): CPQ read-only access is in Core and grants read only

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open FinOps_Core and confirm the permission set Apttus_CPQ_User_v3_READ_ONLY is in it
3  Open Apttus_CPQ_User_v3_READ_ONLY > Object Settings and review Read, Create, Edit and Delete on every object
4  Check that it is not duplicated in any add-on group in place of Core
5  Open the group summary for FinOps_Core and review the CPQ objects

Expected
Apttus_CPQ_User_v3_READ_ONLY is carried by FinOps_Core, so it is universal.
Every object in it has Read only, with no Create, Edit or Delete.
No add-on group is needed to obtain CPQ read access.

---

Test Case Title: SF-10301.6 — Build verification (Pass 1, L4): Billing-system field write is in Case_Handling, not Core

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open Setup > Object Manager > the object that holds Processed_In_Billing_System__c (the Case object is assumed; confirm in the sandbox) > Fields and open the field
3  Click Set Field-Level Security and note which profiles show Visible and Read-Only
4  Open the permission sets inside FinOps_Core and check the field permission for Processed_In_Billing_System__c
5  Open the permission sets inside FinOps_Case_Handling and check the field permission for the same field
6  Check the other 8 groups for the same field permission

Expected
Processed_In_Billing_System__c has write access (Edit) only through FinOps_Case_Handling.
FinOps_Core gives at most Read or no access to the field.
No other group gives write access. Any exception is a defect.

---

Test Case Title: SF-10301.7 — Build verification (Pass 1, L3): Sensitive member-field read is not carried by Case_Handling

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Get the name of the sensitive member field(s) from the ClientOps_R4_Spec and the Decision Log (L3)
3  Open the permission sets inside FinOps_Case_Handling and review Field Permissions for those field(s)
4  Open the group summary for FinOps_Case_Handling
5  Identify where the sensitive member-field read is controlled (a separate control per the record) and confirm FinOps_Case_Handling is not the source

Expected
FinOps_Case_Handling does not give read access to the sensitive member field(s).
The access is controlled separately, as the design states.
Existing grants that users already held are not removed (see SF-10301.31).

---

Test Case Title: SF-10301.8 — Build verification (Pass 1, N18; Pass 5): External_Non_DIS_user is in FinOps_Case_Handling and FinOps_Treasury

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open FinOps_Case_Handling and check the permission set list for External_Non_DIS_user
3  Open FinOps_Treasury and check the permission set list for External_Non_DIS_user
4  Check that External_Non_DIS_user is not in other FinOps groups unless the decision log says so
5  Record the date of the check against the checklist step status for QA

Expected
External_Non_DIS_user is in both FinOps_Case_Handling and FinOps_Treasury (target of Decision Log N18).
Per the 2026-10-29 update, QA is missing it in both groups. The case is expected to fail until the developer adds it and PSG status returns to Updated.
After adding, re-check SF-10301.2 (status Updated) and SF-10301.35.

---

Test Case Title: SF-10301.9 — Build verification (N18 applied decisions): Account_Action_Gates, FSA_MarketPlace_Opt_Out_User and Verification Bypass

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open the permission set Account_Action_Gates and list its Apex Class Access
3  Confirm the 3 Apex classes (including the FSA email Apex classes named in the checklist step 1.11) are enabled
4  Check whether FSA_MarketPlace_Opt_Out_User is still present for FinOps users
5  Compare the answer in step 4 with step 3
6  Check the users who currently hold Verification Bypass and confirm that they still hold it after the build
7  Record which FinOps group carries Account_Action_Gates (open item, not a pass/fail check)

Expected
FSA_MarketPlace_Opt_Out_User is removed only if Account_Action_Gates already has the 3 Apex classes. If it is removed and the classes are missing, raise a defect.
Verification Bypass is kept for its current holders.
The placement of Account_Action_Gates is recorded as a question for the SA, as the record lists it as not confirmed.

---

Test Case Title: SF-10301.10 — Assignment and migration (Pass 2, L7): Users on the Client Operations base and off Management / Supporting Departments profiles

Test Steps
1  Confirm that the SA has delivered the R4 user list (blocked until then) and note its version
2  Login to the QA sandbox as a System Administrator
3  Run a user report or list view for the in-scope test users showing Profile and active status
4  For each user in scope, check Profile = Client Operations
5  Search the same list for any user still on the Management or Supporting Departments profile
6  Ask the SA for evidence that the roster ("4 Billing" plus relevant "5 Operations" rows) was reconciled with live Production active users, and record what was supplied

Expected
Every active in-scope user is on the Client Operations base and none is on Management or Supporting Departments.
Reconciliation evidence exists and is not assumed (the draft roster was about 9 percent stale).
If the user list is not available, record the case as Blocked.

---

Test Case Title: SF-10301.11 — Assignment and migration (Pass 2, L7): Job-to-group bundle applied; analyst and senior analyst identical except Manager_Approver

Test Steps
1  Obtain the job-to-group map from the Migration Assignments document (SF-9645-2)
2  Login to the QA sandbox as a System Administrator
3  For one test user per job family in scope (Cash Applications/Remittance, Check Processing, Collections/AP, Treasury, Advanced Enrollment, Service Operations, Business Analysts, Manager/Approver), list Permission Set Group Assignments
4  Compare each list with the map
5  Compare an analyst and a senior analyst test user in the same job family
6  List the difference between the two

Expected
Each user holds exactly the groups in the map for the job.
Analyst and senior analyst hold the same bundle. The only difference is FinOps_Manager_Approver for the manager tier.
Any extra or missing group is recorded as a build defect, an open design item or a disputed strip.

---

Test Case Title: SF-10301.12 — Assignment and migration (Pass 2, L2): Read-only research roles hold Core alone

Test Steps
1  Obtain the list of read-only research roles (including the Finance/Trust roles) from the SA's documents
2  Login to the QA sandbox as a System Administrator
3  For a synthetic test user representing each role, open Permission Set Group Assignments
4  Confirm FinOps_Core is assigned
5  Confirm no add-on group (FinOps_Case_Handling, FinOps_CreditDebit_Memo, FinOps_Treasury, FinOps_Advanced_Enrollment, FinOps_Bulk_Upload, FinOps_NS_Invoice_Contacts, FinOps_Business_Analyst, FinOps_Manager_Approver) is assigned
6  Confirm no direct permission set gives create or edit

Expected
Each read-only research role holds FinOps_Core alone with no add-ons.
The default second group Ownbackup_Archive is allowed as per SF-10301.4.
Any add-on assigned to these roles is a defect.

---

Test Case Title: SF-10301.13 — Assignment and migration (Pass 2, L3): No direct permission set assignments outside documented exceptions

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Run a report or query of Permission Set Assignments for in-scope users where the assignment is direct (not through a group)
3  Compare each direct assignment with the documented exceptions list: FEDS, time-boxed elevation, narrow Security-case-create
4  For each exception, check that it is request-based (a request or approval is on record) and, if time-boxed, that it has an expiry
5  List any direct assignment with no documented reason

Expected
No direct permission set assignment remains except documented, request-based exceptions.
Exceptions are not part of any job baseline.
Undocumented direct assignments are logged as build defects. Who gets narrow Security-case-create and the FEDS holder list are open design items for the SA/PO, not defects.

---

Test Case Title: SF-10301.14 — Positive functional (Pass 3): Core floor alone can read the required records

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core only (plus the Client Operations base)
2  Open the Client Solutions Console app
3  Open a test Account, a test Agreement and a test Asset and review the record details
4  Open the NetSuite linkage read-only information on the test Account
5  Open a CPQ-related record (for example a read-only quote or proposal) and review the details
6  Search for and open a test Case and review the details

Expected
The user can read account, agreement, asset, NetSuite linkage and CPQ data and can use the Client Solutions Console.
No error such as "insufficient privileges" appears for the read-only data.
The user has no New, Edit or Delete action on these records (see SF-10301.23).

---

Test Case Title: SF-10301.15 — Positive functional (Pass 3): FinOps_Case_Handling holder works client and member cases

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core and FinOps_Case_Handling
2  Create a test client case on "Test Account 0001"
3  Create a test member case with synthetic data (for example "Test Member 0001")
4  Edit the case, change the status and add a comment
5  Set the billing-system field Processed_In_Billing_System__c on a case and save
6  Confirm the case can be assigned and worked as the Case Handling bundle intends

Expected
Client and member cases are created and worked without error.
The billing-system field can be changed and saved.
No capability from another add-on (for example banking or memo creation) is available.

---

Test Case Title: SF-10301.16 — Positive functional (Pass 3): FinOps_CreditDebit_Memo holder creates memos

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core and FinOps_CreditDebit_Memo
2  Open "Test Account 0001"
3  Start the memo creation capability and enter test details
4  Save the memo
5  Open the memo and check the fields that the user can see and edit
6  Check that the permission set FinOps_CreditDebit_Memo_Access is in effect for this user

Expected
The memo is created and saved with no permission error.
Fields the design allows are editable. Field coverage gaps are logged as a question to the SA/PO (credit/debit memo field coverage is an open design item).
The user cannot perform banking, approval, SSN/SIP-AML or bulk upload work.

---

Test Case Title: SF-10301.17 — Positive functional (Pass 3): FinOps_Treasury holder performs banking work

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core and FinOps_Treasury
2  Open "Test Account 0001"
3  Open the banking work capability defined in the checklist and enter synthetic test banking data (for example account number XXXX-0001 and routing number 000000000)
4  Save the record
5  Open a case that needs the DIS-related access and confirm the user can work it
6  Try the other Treasury items listed in the design (account close / reopen, SSN / member end-date edit, enrollment / contribution, SIP AML) and record which are possible

Expected
Banking work is completed and saved without error.
Items not possible in step 6 are recorded as questions for the SA (Treasury_Cash_Disposition scope is a not-confirmed item). They are not logged as defects here.
No synthetic or real full account numbers are written into the results.

---

Test Case Title: SF-10301.18 — Positive functional (Pass 3): FinOps_Advanced_Enrollment holder performs SSN / SIP-AML enrollment

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core and FinOps_Advanced_Enrollment
2  Open a test member record ("Test Member 0001") with a synthetic SSN of the form 000-00-0001
3  Start the SSN / SIP-AML enrollment capability
4  Enter synthetic details and save
5  Re-open the record and confirm the change is stored

Expected
The SSN / SIP-AML enrollment work is completed and saved without a permission error.
Only synthetic SSN values are used.
No other add-on capability is available to this user.

---

Test Case Title: SF-10301.19 — Positive functional (Pass 3): FinOps_Bulk_Upload holder uses the bulk upload path

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core and FinOps_Bulk_Upload
2  Open the bulk upload path defined in the checklist
3  Upload a small test file with 2 synthetic records
4  Check the result and any notice or status message
5  Check that FinOps_Bulk_Upload_Notices is in effect for this user and that notices are received or visible as designed

Expected
The upload completes with no permission error and the test records are created or updated as expected.
Notices work for the holder.
Bulk upload remains blocked for users without the add-on (SF-10301.28).

---

Test Case Title: SF-10301.20 — Positive functional (Pass 3): FinOps_NS_Invoice_Contacts holder uses NS Invoice Contacts and Portal as Salesforce features

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core and FinOps_NS_Invoice_Contacts
2  Open NS Invoice Contacts on "Test Account 0001" and review the data
3  Add or edit a test contact (test.invoice@example.com)
4  Open the Portal feature related to NS Invoice Contacts, as a Salesforce feature
5  Check that FinOps_NS_Invoice_Contacts_Access is in effect
6  Record whether the NSARAging page is visible (open item awaiting InfoSec review SEC-017)

Expected
The user can use NS Invoice Contacts and the Portal inside Salesforce.
Write scope is recorded and any gap is a question for the SA/PO (write scope is an open design item).
NetSuite behavior is not tested and not reported (L6).
The NSARAging result is recorded only as information.

---

Test Case Title: SF-10301.21 — Positive functional (Pass 3): FinOps_Business_Analyst holder authors reports and dashboards

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core and FinOps_Business_Analyst
2  Go to Reports and click New Report
3  Create a test report on an object the user can read and save it in a test folder
4  Create a test dashboard and add the report
5  Save and run the dashboard
6  Check whether the user can edit records from the report

Expected
The user can create, save and run reports and dashboards (authoring).
The user cannot edit business records through this bundle.
Whether Dashboard_Edit_View should be added is not tested (not confirmed yet). Reporting run-versus-author tiers are an open design item and are logged as a question if the behavior is unclear.

---

Test Case Title: SF-10301.22 — Positive functional (Pass 3): FinOps_Manager_Approver holder completes the approver step and mass case transfer

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core and FinOps_Manager_Approver
2  Open a test record that is waiting for approval (created by an analyst test user)
3  Approve the record and confirm the status changes
4  Reject another test record and confirm the status changes
5  Select two test cases in a list view and use mass case transfer to move them to another test owner or queue
6  Check that FinOps_Case_Transfer provides this capability

Expected
The approver step is completed (approve and reject) with no permission error.
Mass case transfer works through FinOps_Case_Transfer for the manager.
The bulk-transfer mechanism is an open design item and any unclear behavior is recorded as a question.

---

Test Case Title: SF-10301.23 — Negative (Pass 4, L2): Core-only user can create or edit nothing

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core only
2  Open the objects visible in the Client Solutions Console and click New where the button is visible (Account, Agreement, Case, Contact and others the user can see)
3  Open an existing test record on each object and click Edit and inline-edit
4  Try to delete a test record
5  Open CPQ-related records (read-only access) and try to change a field or create a related record
6  Try the Apex or Flow actions available on the record page
7  Record the exact error or missing button for each attempt

Expected
The user cannot create, edit or delete any record on any object.
CPQ-related records can be read but not changed.
Buttons are hidden or the action is blocked with a permission message.
Any successful create, edit or delete is a Sev1 or Sev2 defect.

---

Test Case Title: SF-10301.24 — Negative (Pass 4, SoD): No banking work without FinOps_Treasury

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core and FinOps_Case_Handling but not FinOps_Treasury
2  Open "Test Account 0001"
3  Try to open and use the banking work capability used in SF-10301.17
4  Try to create or edit banking details through the Account page, a related list and the API (if the QA can test through Workbench or Data Loader with the user)
5  Record each result

Expected
The user is blocked from banking work in the UI and through the API.
The message shown is recorded.
Any success is a high-risk SoD defect.

---

Test Case Title: SF-10301.25 — Negative (Pass 4, SoD): No memo creation without FinOps_CreditDebit_Memo

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core and FinOps_Case_Handling but not FinOps_CreditDebit_Memo
2  Open "Test Account 0001"
3  Try to start the memo creation capability used in SF-10301.16
4  Try to create a memo from the related list and through the API (if testable)
5  Record each result

Expected
The user cannot create a credit or debit memo.
The block message is recorded.
Any success is a high-risk SoD defect.

---

Test Case Title: SF-10301.26 — Negative (Pass 4, SoD): No approval without FinOps_Manager_Approver

Test Steps
1  Login to the QA sandbox as a synthetic test user who is an analyst holding add-ons (for example FinOps_CreditDebit_Memo) but not FinOps_Manager_Approver
2  Open a test record waiting for approval (the same type used in SF-10301.22)
3  Try to approve and to reject the record
4  Try to approve a record the user created
5  Try mass case transfer on two test cases

Expected
The user cannot approve or reject, including their own record.
Mass case transfer is not available without FinOps_Case_Transfer.
Any success is a high-risk SoD defect.

---

Test Case Title: SF-10301.27 — Negative (Pass 4, SoD): No SSN / SIP-AML work without FinOps_Advanced_Enrollment

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core and FinOps_Treasury but not FinOps_Advanced_Enrollment
2  Open "Test Member 0001"
3  Try the SSN / SIP-AML enrollment capability used in SF-10301.18
4  Try to edit the SSN field directly on the record and through the API (if testable)
5  Record each result

Expected
The user cannot enroll, view for edit or change the SSN / SIP-AML data.
The block message is recorded.
Any success is a high-risk SoD defect.

---

Test Case Title: SF-10301.28 — Negative (Pass 4, SoD; AC on billing-system field): No bulk upload without FinOps_Bulk_Upload and no billing-system field write without FinOps_Case_Handling

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core and FinOps_Treasury but not FinOps_Bulk_Upload
2  Try to open the bulk upload path and upload the file used in SF-10301.19
3  Login as a synthetic user holding FinOps_Core only
4  Open a test Case and try to edit Processed_In_Billing_System__c in the UI and through the API (if testable)
5  Record each result

Expected
Bulk upload is blocked for the user without FinOps_Bulk_Upload.
Processed_In_Billing_System__c cannot be changed without FinOps_Case_Handling.
Block messages are recorded and any success is a defect.

---

Test Case Title: SF-10301.29 — Negative (Pass 4): SoD matrix, nine groups by hold / not-hold

Test Steps
1  Create the matrix: rows are the 9 groups, columns are hold and not-hold, with the capability for each group from the checklist
2  Create or choose synthetic test users: one per group holding only FinOps_Core plus that single add-on
3  For each user, perform the capability of its own add-on (expected to succeed) and the capability of each of the other add-ons (expected to be blocked)
4  Run the high-risk add-ons first: FinOps_Treasury, FinOps_Advanced_Enrollment, FinOps_CreditDebit_Memo, FinOps_Manager_Approver
5  For each not-hold attempt that succeeds, check for a stray direct permission set assignment and for capability leaking through the base profile or another group
6  Record the matrix result for each cell

Expected
Each holder can do only the work of the add-ons they hold. Every not-hold cell is blocked.
The matrix is complete for the 4 high-risk add-ons at minimum and for all add-ons where time allows.
Any leak through the base profile, a stray direct assignment or a group is logged as a build defect with severity.

---

Test Case Title: SF-10301.30 — Negative (Pass 4): Inherited over-grants are removed

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Get the pre-migration access list for one test user that mirrors a Billing user (from the SA's before data)
3  Open the post-migration effective access (Permission Set Group summary, profile and any direct permission sets) of the same test user
4  Check for CPQ full access (beyond read-only), Conga full access, sales and marketing tooling (apps, objects and permissions) and legacy NetSuite case fields
5  Login as the test user and try to open the Sales and marketing apps, create a CPQ quote, and edit a legacy NetSuite case field
6  Record each result

Expected
CPQ and Conga full access, sales and marketing tooling and legacy NetSuite case fields are no longer available.
Read-only CPQ access from Core remains.
If a stripped permission was needed for the business, route it to the PO/UAT as a question and not as a defect.

---

Test Case Title: SF-10301.31 — Inverted test (Pass 4, L5): Existing sensitive and encrypted-field grants are preserved

Test Steps
1  Obtain from the SA the list of sensitive and encrypted fields and the pre-migration grants of a synthetic test user (read access to sensitive fields and encrypted-field access, if any)
2  Login to the QA sandbox as a System Administrator
3  Open the same user's effective access after migration and compare field-level security for each sensitive and encrypted field
4  Login as the test user and open a record with those fields
5  Confirm each previously held grant is still present
6  Write the result as "preserved" or "removed" for each field and for the overall check

Expected
Every sensitive and encrypted-field grant held before migration is still present after migration.
A removed grant is a regression and is logged as a defect. Do not report a pass because a "strip" check succeeded.
The result of the L5 preservation check is stated explicitly on the QA record. The review of who should hold Read Encrypted Fields belongs to the Shield / Privacy workstream and is not judged here.

---

Test Case Title: SF-10301.32 — Regression (Pass 5): No "no page layout assigned" error on records covered by CPQ read-only access

Test Steps
1  Login to the QA sandbox as a synthetic test user holding FinOps_Core only
2  Get the list of roughly 130 Apttus, echosign and CMConfig objects covered by Apttus_CPQ_User_v3_READ_ONLY
3  For each object (or a sample covering every object type if time is limited, with the sample size recorded), open a record detail page
4  Open the related lists and related records for each of those records
5  Watch for the error "ConnectInJavaException ... no page layout assigned"
6  If it appears, record the object and profile, and check Profile > Page Layout Assignments for that object

Expected
No "no page layout assigned" error appears on detail or related records.
If it appears, the fix belongs on the profile (page layout assignment), not on the permission set group. Log it as a build defect.

---

Test Case Title: SF-10301.33 — Regression (Pass 5, L8): Apttus differences versus the legacy Sales Standard User profile are logged and do not gate the build

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Compare the Apttus object permissions, Apex class access and page layouts of the Client Operations profile plus Core with the legacy Sales Standard User profile (Setup > Profiles, or the SA's comparison output)
3  List each difference
4  Record each difference as a watch item with the object name and note that layout functionality is unused
5  Confirm that none of the differences is raised as a blocking defect

Expected
Differences are listed in the QA results as watch items.
They do not block the build and are expected to resolve with the next Apttus package update to the Client Operations profile.
Any difference that causes a user-visible error is handled under SF-10301.32.

---

Test Case Title: SF-10301.34 — Regression (Pass 5, L8): One real Adobe Sign send under Client Operations base plus Adobe_Sign_User

Test Steps
1  Login to the QA sandbox as a synthetic test user on the Client Operations base with Adobe_Sign_User and FinOps_Core
2  Open a test Agreement ("Test Agreement 0001") that is ready for e-signature
3  Start the Adobe Sign send and add a test recipient (test.signer@example.com)
4  Click Send
5  Check the agreement status in Salesforce and the confirmation message
6  If an error appears, record the full message and the echosign object involved

Expected
The Adobe Sign send succeeds with no permission error. This is a required one-off check.
If a send errors, record it and add an internal echosign object only on the SA's decision (L8).

---

Test Case Title: SF-10301.35 — Regression (Pass 5, N18): External_Non_DIS_user is retained and DIS case access is kept

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Check that External_Non_DIS_user is assigned (through the group) to a synthetic FinOps user who creates DIS cases
3  Login as that user and create a DIS case for a test account ("Test Account 0001")
4  Save the case
5  Re-open the case from the case list and from a global search
6  Edit the case and add a comment
7  Login as a FinOps user without External_Non_DIS_user (or a test user with it removed) and repeat steps 3 to 6 for comparison
8  Check that the Apex that matches on the permission set name sees the permission set (the group alone does not satisfy it)

Expected
The user with External_Non_DIS_user saves the DIS case and keeps access to it (read and edit).
The user without it loses access or is blocked, showing why the permission set must not be stripped.
External_Non_DIS_user has not been removed from any FinOps user who creates DIS cases. Failure of step 2 matches the known QA gap in SF-10301.8.

---

Test Case Title: SF-10301.36 — Regression (Pass 5): Profile-name and role-name automations still fire

Test Steps
1  Login to the QA sandbox as a System Administrator and open the Opportunity_Creation flow, noting the profile-name condition
2  Login as a synthetic test user on the profile named in that condition (and after migration, a user on the Client Operations profile if it is not that profile)
3  Perform the action that triggers the Opportunity_Creation flow
4  Check the result and the flow run in Setup > Flows (paused and failed interviews)
5  Open the Can_Hold_Cases validation rule and note the role-name condition
6  Login as a test user whose role matches the rule, and then as a user whose role does not match
7  Try to place a test case on hold and record the result for each

Expected
The Opportunity_Creation flow fires for the intended profile after migration and shows no fault.
The Can_Hold_Cases validation rule applies to the intended role: allowed users can hold a case, others see the validation message (record the text).
If the profile or role name changed, the condition must still match. Mismatch is a build defect.

---

Test Case Title: SF-10301.37 — Regression (Pass 5): Before/after effective-access comparison with zero unexplained deltas

Test Steps
1  Confirm that the R4 user list and the before and after data are available (blocked until delivered), and note the target org confirmed with the SA
2  Export the before and after effective access for the full FinOps population (profile, permission sets, groups, object and field permissions)
3  Compare the two exports user by user and permission by permission
4  Classify each delta as intended strip, intended add or unexplained
5  Send the unexplained deltas to the developer and the SA, and re-run after fixes
6  Review the comparison with the SA and PO, where disputed strips surface
7  Check that sensitive and encrypted-field grants show as unchanged (see SF-10301.31)

Expected
Every delta is classified. Unexplained deltas reach 0.
Disputed strips are sent to the PO/UAT as questions.
The comparison is stored as audit evidence on the QA record, without production member data.

---

Test Case Title: SF-10301.38 — Process (Done means; defect handling): Results, defect classification and recommendation are recorded

Test Steps
1  Open the QA record SF-10301-1 after the passes are run
2  For each pass, check that the checks executed, the defects raised with severity and the result are recorded
3  For each gap, check it is classified as a build defect, an open design item (see Remaining unknowns) or an intended strip the business may dispute
4  Check that design questions went to the SA/PO and were not logged as defects
5  Check that the L5 sensitive-grant preservation result is stated explicitly
6  Check the open defect list for Sev1 and Sev2 access defects
7  Check the Answer / recommendation states whether the build conforms to L1 to L8 and whether UAT may start, with the items to fix first

Expected
Passes 1 to 5 have results on the record and the Findings section is no longer blank.
Every gap is classified and design items are routed to the SA/PO.
No Sev1 or Sev2 access defect is open, and the recommendation states whether business UAT may start.
Adobe Sign and the SoD matrix results are included.
