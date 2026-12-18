# SF-9873: CIS Salesforce ↔ Monday.com Integration — Test Cases

Source: Requirements (SF-9873-1: Functional Requirements 1 to 6, Non-Functional Requirements, Technical Details, Acceptance Criteria and Test Scenarios 1 to 6). The Description and Notable Comments are background only.
Scope: Field sync between the Monday.com Intake/Portfolio Board and Salesforce for six items: Stage to Phase, Completion Date to Transitioned date, No. of Eligible Employees to EE Count, Experience to Implementation Experience, Reselling Partner to Partner, and Re-Implementation Type. Also covered: sync direction, record linkage, record types, access for the Implementation User profile, sync timing, secure authentication, impact on existing Salesforce automation and reports. Not covered: Functional Requirement 7 (Performance Guarantees), which is TBD; building reports; custom integration work, checklist migration, clean-up of existing data, UI changes and field changes in Salesforce (all out of scope in the Description).
Generated: 2026-11-23

Assumptions:
- Feature status is Blocked in Aha! (testing failed on 2026-11-09, see the Notable Comments). The comments of 2026-11-20 say the integration was rebuilt with a changed approach. Cases are written against the Requirements and should be run only after the QA owner confirms the feature is unblocked and the build is deployed to the QA sandbox.
- Functional Requirement 7 (Performance Guarantees) is TBD and its Salesforce source location is not stated. No case covers it. Add cases once the PO defines the source field and the Monday.com target.
- The Monday.com environment for QA (test workspace or test Intake Board) is not named. Steps say "the Monday.com test Intake Board". The comments mention an emergency release on 11/24 with smoke testing. Whether any steps must run in production is not stated. Confirm the environment with the QA owner.
- Salesforce field API names are not given. Labels used in the requirement are: Phase, Transitioned date (Project Dates section), Implementation Experience, Re-Implementation Type (Project Record); No. of Eligible Employees (Account); Reselling Partner (Agreement). Verify these labels and API names in the sandbox before execution.
- The Monday.com field names used are Stage, Completion Date, EE Count, Experience, Partner and Re-Implementation Type. Which of them exist on the Intake Board and which on the Portfolio Board is not stated ("Intake/Portfolio Board" for EE Count, Partner and Re-Implementation Type). Steps say "the linked board item".
- Salesforce object and record types named in Technical Details: Project Record (CIS Client Project Management, Client Project Management - COBRA), Account (Client Account) and Agreement (Order, Order - Submitted, Order - Subsequent, Order - Subsequent Submitted). The profile is Implementation User and the apps are Client Solutions and Client Solutions Console. No permission sets are named in the Requirements.
- The Notable Comment of 2026-11-20 names a dedicated integration user (Minimum Access - Integration profile, an API-only permission set and a new permission set giving access to the Project object and required fields), the Monday.com package, and a page layout "Mondaydotcom_do_not_modify" assigned to that profile for all Project record types. These come from a comment, not the Requirements. They are used only in SF-9873.24 and SF-9873.25 and must be confirmed by the developer.
- The sync trigger and frequency are not stated ("Allow or trigger the integration sync"). The Description asks for "ideally real time, minimally near-real time" but gives no number. The Non-Functional Requirement says "acceptable response time" with no value. SF-9873.22 records the observed time and asks the PO for a threshold.
- The Description says bi-directional sync, while the Requirements fix a direction for each field (Monday to Salesforce for Stage, Completion Date and Experience; Salesforce to Monday for No. of Eligible Employees, Reselling Partner and Re-Implementation Type). The Requirements are followed. Cases SF-9873.19 and SF-9873.20 check what happens when the "wrong" side is edited. The expected result is not defined and is recorded for the PO to decide.
- How Monday.com items are linked to Salesforce records (key, ID field or connector setting) is not stated. For Account and Agreement fields, the path from the linked project to the Account and Agreement is not stated, and neither is which Agreement is used when an Account has several. SF-9873.16 and SF-9873.21 record the actual behavior.
- Behavior for blank values, values removed in the source, values not in the mapping list, and Monday.com Stage values not in the mapping table is not defined. Related cases record the actual behavior and do not assume a result.
- The date format and time zone handling for Completion Date to Transitioned date is not stated. Steps compare the date shown to the user and record any one-day difference.
- Error handling, retry and notification when a sync fails are not stated. SF-9873.23 records what is visible.
- The Description says "UI changes in Salesforce" and "Field changes in Salesforce" are out of scope. Layout and field visibility checks therefore confirm existing fields only.
- Success KPI (reduced manual updates) has no target and baseline. No case covers it.
- Use test records only (for example "Test Account 0001", "Test Project 0001", "Test Agreement 0001", "Test Reselling Partner 0001"). Do not use production clients, employers or members.

---

Test Case Title: SF-9873.1 — Setup (Technical Details): Linked test records exist in both systems

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Create "Test Account 0001" with Account record type Client Account and a known value in No. of Eligible Employees
3  Create "Test Project 0001" with record type CIS Client Project Management linked to Test Account 0001
4  Create "Test Agreement 0001" on Test Account 0001 with record type Order and a known Reselling Partner value
5  In the Monday.com test Intake Board, create or link the item that represents Test Project 0001
6  Wait for or trigger the integration sync
7  Open the Monday.com item and the Salesforce Project Record and confirm they are linked to each other
8  Repeat steps 3 to 7 for a Project with record type Client Project Management - COBRA ("Test Project 0002")

Expected
Both test projects are linked to their Monday.com items.
No error is shown in Salesforce or in Monday.com during linking.
The linkage method (key, ID or connector setting) is recorded for use in later cases.

---

Test Case Title: SF-9873.2 — Positive (FR 1, AC1, Scenario 1): Stage to Phase, "Implementation" mappings

Test Steps
1  Login to the QA sandbox as a user with the Implementation User profile
2  Open the linked Monday.com Intake Board item for Test Project 0001
3  Set Stage = In Progress
4  Allow or trigger the integration sync
5  Open Test Project 0001 in the Client Solutions app and read the Phase field
6  Set Stage = Waiting for Enrollments in Monday.com, sync, and read Phase again
7  Set Stage = Initial Build in Monday.com, sync, and read Phase again

Expected
Phase = Implementation after step 4.
Phase = Implementation after step 6.
Phase = Implementation after step 7.
Each sync completes without error and no manual edit in Salesforce is needed.

---

Test Case Title: SF-9873.3 — Positive (FR 1, AC1, Scenario 1): Stage to Phase, "Pre-Kickoff" mappings

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Open the linked Monday.com item for Test Project 0001
3  Set Stage = Scoping and sync
4  Open Test Project 0001 and read Phase
5  Set Stage = Not Started in Monday.com and sync
6  Read Phase in Salesforce again

Expected
Phase = Pre-Kickoff after step 3.
Phase = Pre-Kickoff after step 5.
No error appears and no manual edit is needed.

---

Test Case Title: SF-9873.4 — Positive (FR 1, AC1, Scenario 1): Stage to Phase, "Transition Complete" mappings

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Open the linked Monday.com item for Test Project 0001
3  Set Stage = Completed and sync
4  Open Test Project 0001 and read Phase
5  Set Stage = Transitioned - HSA Only in Monday.com and sync
6  Read Phase in Salesforce again

Expected
Phase = Transition Complete after step 3.
Phase = Transition Complete after step 5.
No error appears on either sync.

---

Test Case Title: SF-9873.5 — Positive (FR 1, AC1, Scenario 1): Stage to Phase, "Terminated" and "On Hold" mappings

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Open the linked Monday.com item for Test Project 0001
3  Set Stage = Terminated and sync, then read Phase in Salesforce
4  Set Stage = Cancelled in Monday.com and sync, then read Phase in Salesforce
5  Set Stage = On Hold in Monday.com and sync, then read Phase in Salesforce

Expected
Phase = Terminated after step 3.
Phase = Terminated after step 4 (Cancelled maps to Terminated).
Phase = On Hold after step 5.
Together with SF-9873.2 to SF-9873.4, all 10 Stage values in the mapping matrix have been checked.

---

Test Case Title: SF-9873.6 — Positive (FR 1, AC1): Stage to Phase mapping on the COBRA project record type

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Open the linked Monday.com item for Test Project 0002 (record type Client Project Management - COBRA)
3  Set Stage to each of the 10 mapped values in turn: In Progress, Completed, Terminated, Waiting for Enrollments, Scoping, Cancelled, Initial Build, Not Started, On Hold, Transitioned - HSA Only
4  After each change, sync and read Phase on Test Project 0002
5  Compare each result with the mapping matrix in the requirement

Expected
Every Stage value produces the Phase value in the matrix, on the COBRA record type as on CIS Client Project Management.
Any value that does not map, or any record type where the Phase picklist lacks the target value, is recorded as a defect.

---

Test Case Title: SF-9873.7 — Positive (FR 1, AC1): Repeated Stage changes keep Phase in step

Test Steps
1  Login to the QA sandbox as an Implementation User
2  In Monday.com set Stage = Not Started and sync; note Phase
3  Set Stage = In Progress and sync; note Phase
4  Set Stage = On Hold and sync; note Phase
5  Set Stage = In Progress again and sync; note Phase
6  Set Stage = Completed and sync; note Phase
7  Check the Salesforce record History or the field audit available for Phase

Expected
Phase follows the latest Stage each time: Pre-Kickoff, Implementation, On Hold, Implementation, Transition Complete.
No stale value remains after any sync.
The history shows one update per change made by the integration, with no unexpected extra updates.

---

Test Case Title: SF-9873.8 — Negative (FR 1): Stage value that is cleared or not in the mapping list

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Set the Monday.com Stage on Test Project 0001 to In Progress, sync and confirm Phase = Implementation
3  Clear the Stage value in Monday.com (if the board allows) and sync
4  Read Phase in Salesforce
5  If the Intake Board has any Stage value not in the mapping matrix, select it, sync and read Phase
6  Review any sync error shown in Monday.com or in the Salesforce integration log, if one is available

Expected
The result is recorded for each case, because the requirement does not define it.
Phase must not be set to a value outside the Phase picklist and the record must not be corrupted.
Any silent change of Phase to a wrong value is raised as a defect.
Raise with the PO whether Phase should stay unchanged, clear, or log an error.

---

Test Case Title: SF-9873.9 — Positive (FR 2, AC2, Scenario 2): Completion Date syncs to Transitioned date

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Open the linked Monday.com item for Test Project 0001
3  Set Completion Date to a known test date (for example 2026-12-01)
4  Allow or trigger the integration sync
5  Open Test Project 0001 and go to the Project Dates section
6  Read the Transitioned date field and compare it with the Monday.com Completion Date

Expected
Transitioned date matches the Monday.com Completion Date exactly (same day, month and year).
The sync needs no manual action and shows no error.

---

Test Case Title: SF-9873.10 — Boundary (FR 2, AC2): Completion Date edge cases and updates

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Set Completion Date in Monday.com to 2026-12-31, sync and read Transitioned date
3  Set Completion Date to 2026-03-01 (day after a month with 28 days) and 2028-02-29 (leap day), sync after each and read Transitioned date
4  Change Completion Date to a different date, sync and read Transitioned date
5  Clear Completion Date in Monday.com, sync and read Transitioned date
6  Repeat step 2 with the Monday.com user and the Salesforce user set to different time zones, if the QA environment allows

Expected
Transitioned date equals the Completion Date for every date tested, with no one-day shift in either time zone.
A changed date replaces the earlier one.
The result of clearing the date is recorded (value cleared or kept). Raise with the PO, as the requirement does not define it.

---

Test Case Title: SF-9873.11 — Positive (FR 3, AC3, Scenario 3): No. of Eligible Employees syncs to EE Count

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Open Test Account 0001 and confirm No. of Eligible Employees contains a known value (for example 250)
3  Allow or trigger the integration sync
4  Open the linked Monday.com Intake or Portfolio Board item for Test Project 0001
5  Read the EE Count field and compare it with No. of Eligible Employees

Expected
EE Count equals the Salesforce No. of Eligible Employees (250).
EE Count is populated without any manual entry in Monday.com.

---

Test Case Title: SF-9873.12 — Boundary (FR 3, AC3): EE Count with zero, large, changed and blank values

Test Steps
1  Login to the QA sandbox as an Implementation User
2  On Test Account 0001 set No. of Eligible Employees = 0, sync and read EE Count in Monday.com
3  Set No. of Eligible Employees = 1, sync and read EE Count
4  Set a large value (for example 999999), sync and read EE Count
5  Change the value to 300, sync and read EE Count
6  Clear No. of Eligible Employees, sync and read EE Count
7  Try a value with decimals, if the Salesforce field allows it, and read EE Count

Expected
EE Count equals the Salesforce value after each sync with no rounding or truncation.
The updated value replaces the old one.
The result for a blank value is recorded (blank or old value kept). The requirement does not define it. Raise with the PO.

---

Test Case Title: SF-9873.13 — Positive (FR 4, AC4, Scenario 4): Experience syncs to Implementation Experience

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Confirm Implementation Experience is visible on Test Project 0001 in the Client Solutions app
3  Open the linked Monday.com item and set Experience to a known test value
4  Allow or trigger the integration sync
5  Open Test Project 0001 and read Implementation Experience
6  Change Experience to a second value in Monday.com, sync and read Implementation Experience again

Expected
Implementation Experience matches the Monday.com Experience value after each sync.
The field is visible to the Implementation User profile and shows the same text or picklist label as Monday.com.

---

Test Case Title: SF-9873.14 — Negative (FR 4, AC4): Experience value not available in Salesforce or cleared

Test Steps
1  Login to the QA sandbox as an Implementation User
2  List the values allowed in Monday.com Experience and in Salesforce Implementation Experience (Setup > Object Manager > Project > Fields)
3  Select a Monday.com value that does not exist in the Salesforce field (if any) and sync
4  Clear the Experience value in Monday.com and sync
5  Read Implementation Experience and review any error message or log entry

Expected
No invalid value is stored and no record is corrupted.
Behavior for a missing value and for a cleared value is recorded and raised with the PO.
Any mismatch between the two value lists is reported.

---

Test Case Title: SF-9873.15 — Positive (FR 5, AC5, Scenario 5): Reselling Partner syncs to Partner

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Open Test Agreement 0001 (record type Order) and confirm Reselling Partner has a known value
3  Allow or trigger the integration sync
4  Open the linked Monday.com Intake or Portfolio Board item
5  Read the Partner field and compare it with Reselling Partner
6  Change Reselling Partner on the Agreement to a second test partner, sync and read Partner again

Expected
Partner equals Reselling Partner after each sync.
The Partner field is populated without manual entry in Monday.com.

---

Test Case Title: SF-9873.16 — Boundary (FR 5, AC5): Reselling Partner across Agreement record types and blank values

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Create Agreements for Test Account 0001 with record types Order - Submitted, Order - Subsequent and Order - Subsequent Submitted, each with a different Reselling Partner value
3  Sync and read Partner on the Monday.com item after creating each Agreement
4  Clear Reselling Partner on one Agreement, sync and read Partner
5  Create an Agreement with no Reselling Partner and sync

Expected
The result for each Agreement record type is recorded, including which Agreement supplies the Partner value when an Account has several Agreements. The requirement does not state the rule. Raise with the PO.
Partner never shows a partner from another Account.
The result for a blank Reselling Partner is recorded (blank or old value kept) and raised with the PO.

---

Test Case Title: SF-9873.17 — Positive (FR 6, AC6, Scenario 6): Re-Implementation Type syncs to Monday.com

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Open Test Project 0001 and set Re-Implementation Type to a known value
3  Click Save
4  Allow or trigger the integration sync
5  Open the linked Monday.com Intake Board item
6  Read Re-Implementation Type and compare it with Salesforce
7  Change the Salesforce value to a second value, sync and read the Monday.com field again

Expected
Monday.com Re-Implementation Type matches the Salesforce Project Record value after each sync.
The save in Salesforce shows no error.

---

Test Case Title: SF-9873.18 — Boundary (FR 6, AC6): Re-Implementation Type blank or value missing in Monday.com

Test Steps
1  Login to the QA sandbox as an Implementation User
2  List the Re-Implementation Type values in Salesforce and in Monday.com
3  Clear Re-Implementation Type on Test Project 0002, save, sync and read the Monday.com field
4  Select any Salesforce value that is not available in Monday.com (if any), sync and read the Monday.com field
5  Repeat step 3 on Test Project 0001 (record type CIS Client Project Management)

Expected
Behavior for a blank value and a value not available in Monday.com is recorded and raised with the PO.
No error appears on save in Salesforce.
Any mismatch between the value lists is reported.

---

Test Case Title: SF-9873.19 — Negative (FR 1, 2, 4): Monday.com to Salesforce fields edited in Salesforce

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Sync Test Project 0001 with Stage = In Progress, Completion Date = 2026-12-01 and Experience = a known value
3  In Salesforce edit Phase, Transitioned date and Implementation Experience to different values and save
4  Check Monday.com Stage, Completion Date and Experience after the sync
5  Make a new change on the Monday.com item (for example change Stage) and sync
6  Read the three Salesforce fields again

Expected
The Requirements define Monday.com to Salesforce as the direction for these fields. Monday.com values must not be overwritten by Salesforce edits unless the PO confirms two-way behavior.
Whether the Salesforce edit is kept, reverted at the next sync, or blocked is recorded and raised with the PO.
No loop of repeated updates occurs between the two systems.

---

Test Case Title: SF-9873.20 — Negative (FR 3, 5, 6): Salesforce to Monday.com fields edited in Monday.com

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Sync Test Project 0001 so that EE Count, Partner and Re-Implementation Type hold the Salesforce values
3  In Monday.com edit EE Count, Partner and Re-Implementation Type to different values
4  Allow or trigger the integration sync
5  Read No. of Eligible Employees on the Account, Reselling Partner on the Agreement and Re-Implementation Type on the Project Record in Salesforce
6  Make a new change on the Salesforce side and sync again, then read the three Monday.com fields

Expected
Salesforce values are unchanged by the Monday.com edits, because Salesforce is the source for these fields. The Description states Salesforce is the system of record.
Whether the Monday.com edit is kept or overwritten at the next sync is recorded and raised with the PO.
No loop of repeated updates occurs.

---

Test Case Title: SF-9873.21 — Data integrity (Scenario preconditions): Updates reach only the linked records

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Create "Test Project 0003" on a second account "Test Account 0002" with a different No. of Eligible Employees, and link it to a second Monday.com item
3  Sync both projects
4  Change Stage, Completion Date and Experience on the first Monday.com item only, and sync
5  Change No. of Eligible Employees on Test Account 0001 only, and sync
6  Compare all synced fields on both Salesforce projects and both Monday.com items
7  Create a Monday.com Intake Board item with no linked Salesforce Project and change its fields, then sync

Expected
Only the first project and its linked Monday.com item change.
The second project and its item keep their earlier values.
The unlinked Monday.com item causes no new Salesforce record, no error visible to Implementation Users, and no change to any other record.

---

Test Case Title: SF-9873.22 — Non-functional (NFR Performance and Usability): Sync time and no manual steps

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Change Stage in Monday.com and record the time of the change
3  Without any manual action in Salesforce, refresh Test Project 0001 every minute until Phase updates and record the time
4  Repeat for a Salesforce to Monday.com change (No. of Eligible Employees on the Account) and record the time until EE Count updates
5  Update the six synced fields on one record in the same minute and record the time until all are in sync
6  Check that no step required a user to copy, import or click an action in either system

Expected
Fields update without manual intervention (NFR Usability).
The elapsed times are recorded for each direction. The requirement gives no threshold ("acceptable response time"), so the PO must confirm that the times are acceptable (NFR Performance). The Description asks for near-real time.
All six fields are in sync after the combined change.

---

Test Case Title: SF-9873.23 — Error handling (NFR): Sync failure is visible and does not corrupt data

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Make the sync fail in a controlled way in the QA environment (for example, temporarily revoke the integration user's access to the Project object, or use a Monday.com value that cannot be stored), with the developer's approval
3  Change a mapped field in Monday.com and wait for the sync
4  Look for an error message, log, notification or failed-sync indicator in Monday.com and in Salesforce
5  Restore the access or the value, trigger or wait for the next sync
6  Check that the change from step 3 now reaches Salesforce and that no duplicate or partial updates exist

Expected
The failure does not change other fields and creates no duplicate records.
Where the failure is visible is recorded. Retry and alert behavior are not defined in the requirement. Raise with the PO.
After the cause is fixed, the data syncs correctly.

---

Test Case Title: SF-9873.24 — Security (NFR Security): Integration authenticates with a dedicated, least-privilege user

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Identify the integration user used by the Monday.com connection (confirm the name with the developer)
3  Open the user, its profile and the permission sets assigned to it
4  Confirm the user has access to the Project object and the synced fields and no unneeded access (for example, no access to unrelated objects, no View All Data or Modify All Data)
5  Confirm the connection from Monday.com to Salesforce uses an authorized connection (for example OAuth or a connected app) and that no password or token is shown in clear text in the configuration screens
6  Try to login to Salesforce through the Lightning login page with the integration user
7  Revoke the connection or deactivate the integration user in the QA sandbox and change a Monday.com field
8  Restore the connection

Expected
The integration uses a separate user and not an Implementation User or personal account.
Permissions are limited to what the sync needs.
Credentials are not visible in clear text.
Interactive login is blocked or the user is API-only, as the developer designed it.
With the connection revoked, the sync does not run and no data is changed. After restoring, the sync runs again.

---

Test Case Title: SF-9873.25 — Page layout and field access (Technical Details, User Profile): Implementation User sees synced fields; integration layout is isolated

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Open Test Project 0001 in the Client Solutions app and in the Client Solutions Console app
3  Check that Phase, Transitioned date (Project Dates section) and Implementation Experience are visible, and Re-Implementation Type is visible
4  Repeat on a project with the Client Project Management - COBRA record type
5  Open Test Account 0001 (Client Account) and Test Agreement 0001 and check that No. of Eligible Employees and Reselling Partner are visible
6  Login as a System Administrator and check Field-Level Security for the synced fields for the Implementation User profile
7  Check which page layout is assigned to the integration profile for each Project record type, and which layout is assigned to the Implementation User profile

Expected
All synced fields are visible in both apps for every record type in scope, and the values match those synced.
Implementation Users keep their existing layouts. The integration layout (per the 2026-11-20 comment, confirm the name) is assigned only to the integration profile and does not change what Implementation Users see.
Field-Level Security allows the Implementation User profile to read the fields. Whether edit access is allowed is recorded.

---

Test Case Title: SF-9873.26 — Role-based access (Technical Details): Users without the Implementation User profile

Test Steps
1  Login to the QA sandbox as a test user with a profile other than Implementation User (for example a Support Services user) that has access to the Project object
2  Open Test Project 0001 and check the synced fields
3  Try to edit Phase, Transitioned date and Implementation Experience and save
4  Change a synced field in Monday.com and sync
5  Reopen the Project as the same user

Expected
Access follows the existing profile and sharing settings. The integration changes values regardless of the viewing user.
A user without access to the object or field cannot see the field.
The sync result is the same whichever user views the record.

---

Test Case Title: SF-9873.27 — Regression (Description: existing flows do not break): Automation on Project, Account and Agreement

Test Steps
1  Login to the QA sandbox as a System Administrator
2  List the active flows, triggers and validation rules on Project, Account and Agreement (ask the developer which run on Phase, Transitioned date, Implementation Experience, Re-Implementation Type, No. of Eligible Employees and Reselling Partner)
3  Change Stage in Monday.com so that Phase changes, then sync
4  Change Completion Date and Experience in Monday.com and sync
5  Check the Project record, its related records and the Flow error emails or Setup > Flows paused and failed interviews
6  Check that the Project save by the integration passes the validation rules on the Project object for each record type
7  Check any records or tasks created by existing automation after Phase changes to Transition Complete or Terminated

Expected
No flow fault, validation error or Apex error occurs for any integration update.
Existing automation runs as it does for a manual change and creates no duplicate or unexpected records.
Any validation rule that blocks the integration is reported to the developer.

---

Test Case Title: SF-9873.28 — Regression (Technical Details): Related Account, Agreement and Project functions after sync

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Run a full sync on Test Project 0001 (all six fields)
3  Open Test Account 0001, its Agreements and its Projects, and check the related lists and key fields
4  Create a new Project and a new Agreement manually in Salesforce and save
5  Edit and save the Project, Account and Agreement manually in the Client Solutions app
6  Check page load, record save and related list behavior

Expected
The sync does not change fields outside the six in scope.
Manual create and edit still work with no new error and no change in behavior.
Record ownership and last modified details show the integration user for sync updates only.

---

Test Case Title: SF-9873.29 — Reports (AC1, AC2): Reports on Phase and Transitioned date reflect synced values

Test Steps
1  Login to the QA sandbox as an Implementation User
2  Open an existing report or create a test report on Projects that shows Phase, Transitioned date, Implementation Experience and Re-Implementation Type (ask the developer for the report type names)
3  Filter the report to the test projects
4  Change Stage and Completion Date in Monday.com, sync and refresh the report
5  Group the report by Phase

Expected
The report shows the synced Phase and Transitioned date values for the test projects.
Grouping by Phase shows the project under the correct Phase.
No existing report breaks. Any dashboard that uses these fields still loads with no error.
