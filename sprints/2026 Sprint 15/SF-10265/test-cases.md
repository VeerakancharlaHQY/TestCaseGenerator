# SF-10265: Salesforce Primary & Secondary Category Updates and Field Mapping — Test Cases

Source: Requirements (SF-10265-1 Solution Architect Delivery Template). Test input is limited to the Functional Requirements Matrix FR-1 to FR-12 with their Business Acceptance Criteria (one per FR, cited as "FR-n AC"), and the Testing Strategy section (Test Approach, cited TA, and Test Scenarios 1 to 15 in the order listed, cited TS1 to TS15). Other sections, the appendices as lists of values only where the FRs and scenarios point to them, and the Description are context.
Scope: Case Primary and Secondary Category picklists and dependencies for the File and Data Services (DIS) record type, removal of 23 combinations and Script under Classic, 29 Classic Tier 2 routing combinations (27 new, 2 retained) with OLA of 3 days and the "DIS, 3" milestone, retained legacy routing records, unchanged Tier 1 routing, existing cases, WU_DISCase behaviors listed in the scenarios, routing metadata picklist values, and deployment validation tests. Not covered: reports and dashboards, knowledge article, UAT sign-off, SF-10382 feature content, profiles and FLS (not in the three sections).
Generated: 2026-12-15

Assumptions:
- Names taken from the Requirements and unverified in the QA sandbox: Case fields Primary_Category__c, Secondary_Category__c, Platform__c, OLA_Time__c, Calculate_OLA__c, Delivery Due Date; record type DIS (label "File and Data Services"); custom metadata type DIS_Case_Assignment_Method__mdt with fields Platform__c, RecordType__c, QueueId__c, OLA_Days__c, Label and DeveloperName; queue "Classic Tier 2"; queue "Account and Data Services - Tier 1"; milestone "DIS, 3"; Apex tests WU_DISCaseTest and CaseTriggerHandlerTest; Case Origin values "Email - COBRA Errors - HQY" and "Email - COBRA Errors - HYD"; Client Solutions Console app. The Requirements give a queue record ID; it is masked here and the queue is identified by name.
- Platform picklist values used: Classic, Complink, FEDs, File Management, Legacy, v5 (from FR-1 AC). Verify the exact labels.
- Combination lists: the 27 new combinations are the rows of Appendix A (Bug Triage 11, Database Update 11, File Request 3, Project Work 1, Service Recovery 1); the 23 removed combinations are the rows of Appendix B (Employer - Classic 10, Files - Posted 2, Member - Classic 7, Script 4). The lists are quoted in the steps below because FR-3, FR-4, FR-5 and TS1 refer to them. The Appendix A and B secondary values are used as written, including "SSO/Balance Share" (Bug Triage) and "SSO" (Database Update).
- Count conflict: the Requirements say "29 combinations" (27 new + 2 retained), while Success Metrics mention "28 combinations". Cases use 29. Confirm with the Solution Architect.
- Count conflict: FR-2 describes adding 4 new and 5 existing Secondary values (and Claims already assigned in Production), but Appendix A also uses Mobile, Investments, Reimbursement Account, Card, TBO and Call Request, which Appendix D marks as already on the DIS record type. Cases check every Secondary value in the Appendix A lists, not only the nine named in FR-2.
- FR-1 AC says Service Recovery appears "alongside the retained Classic categories" and TS8 says the Classic Primary list has 14 values: API Access, Card, Custom Files, Data Exchange, Employer - Classic, File - Not Processed, Files - Posted, Member - Classic, Service Recovery, Service Recovery - Classic, Bug Triage, Database Update, File Request, Project Work (Appendix C). Both Service Recovery and Service Recovery - Classic are expected. Open question in the Requirements: whether both should stay under Classic (BRD Open Question 1, Product Owner confirmation). Cases follow the current text.
- The QA sandbox must have the planned staging refresh from Production complete (Claims on the DIS record type; Requirements Dependencies). If not, cases using Claims (SF-10265.7, .9, .12, .14, .18, .22) are expected to fail for that reason. Confirm refresh status before execution.
- Approval status in the Requirements reads "Pending solution review" and prototype validation "Pending sandbox walkthrough", while Aha! shows Solution Review "Completed". Confirm the build is ready for QA. The Requirements name a developer who differs from the Aha! dev owner; not a test input.
- How a case is created for TS14 "through the agent runtime" (SF-10382) is not described. Steps use the agent mechanism named by the developer. Confirm the entry point and test user before execution.
- How an existing case with a removed combination is created before release is not described. Use cases created before the deployment (a pre-deployment export or pre-existing sandbox cases) or ask the developer for sandbox cases that carry removed values. Record IDs are not listed here.
- The 3-day OLA is read from OLA_Time__c = 3 on the case and the "DIS, 3" milestone on the case Milestones related list. Where the milestone is shown in the UI is not stated; confirm the location.
- Blocked reassignment (TS13) shows an error from the existing WU_DISCase check "owner must be a DIS queue"; the message text is not given. Record the observed text.
- Values for a "non-DIS queue" and a "non-DIS user" in TS13 are not named; use any active non-DIS queue and user in the QA sandbox.
- Production steps are not included; all cases run in the QA sandbox. Test data is synthetic only (Subject "Test Case 0001", etc.). Test cases are created with Platform = Classic and the DIS record type unless stated.
- Common precondition for all cases: the SF-10265 package is deployed to the QA sandbox, and the tester is a user who can create File and Data Services cases in the Client Solutions Console (profile not stated in the Requirements).

---

Test Case Title: SF-10265.1 — Positive (FR-1 AC, TS8): Classic Primary Category list shows the four new values and Service Recovery

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Open the Client Solutions Console app
3  Click New on Cases and select the record type File and Data Services, then click Next
4  Select Platform = Classic
5  Open the Primary Category list and record every value shown
6  Confirm that Bug Triage, Database Update, File Request, Project Work and Service Recovery are in the list
7  Confirm that the retained Classic categories are also in the list: API Access, Card, Custom Files, Data Exchange, Employer - Classic, File - Not Processed, Files - Posted, Member - Classic, Service Recovery - Classic
8  Count the values shown

Expected
All five values (Bug Triage, Database Update, File Request, Project Work, Service Recovery) appear alongside the retained Classic categories.
The list has 14 values, matching Appendix C (Classic after release), with no extra values.

---

Test Case Title: SF-10265.2 — Negative (FR-1 AC): New Primary Categories do not appear for Complink, FEDs, File Management, Legacy or v5

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Open the Client Solutions Console app
3  Click New on Cases, select File and Data Services and click Next
4  Select Platform = Complink and open the Primary Category list
5  Confirm that Bug Triage, Database Update, File Request, Project Work and Service Recovery are not shown
6  Change Platform to FEDs and repeat step 5
7  Change Platform to File Management and repeat step 5
8  Change Platform to Legacy and repeat step 5
9  Change Platform to v5 and repeat step 5

Expected
For each of Complink, FEDs, File Management, Legacy and v5, none of the five values is offered in the Primary Category list.
(TS8: with Platform = v5 or Complink, the four new values do not appear.)

---

Test Case Title: SF-10265.3 — Negative (FR-1): New Primary and Secondary values are not available on other Case record types

Test Steps
1  Login to the QA sandbox as a user who can create cases of more than one record type
2  Click New on Cases and select a record type other than File and Data Services
3  Select Platform = Classic if the field is available
4  Open the Primary Category list and check for Bug Triage, Database Update, File Request and Project Work
5  Open the Secondary Category list (after selecting any available Primary Category) and check for Identity, Tier 2 Review, UI/Portal and Project Work

Expected
The new values are not offered on the other record type, which supports FR-1 and FR-2 adding them to the DIS record type.
If the other record type does not use these fields, record that and mark the case Not Applicable.

---

Test Case Title: SF-10265.4 — Positive (FR-11 AC, FR-3 AC, TS8): Script is not offered as a Primary Category under Classic

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Click New on Cases in the Client Solutions Console and select File and Data Services
3  Select Platform = Classic
4  Open the Primary Category list and look for Script
5  Select each Primary Category in turn and confirm no Script Secondary values (Adhoc Report, DataBricks Report, Dev Run Request, Service Recovery under Script) are reachable

Expected
Script is not in the Classic Primary Category list.
None of the four removed Script combinations can be created on a new Classic case.

---

Test Case Title: SF-10265.5 — Regression (FR-11 AC): Existing case with Primary Category Script still shows and reports its value

Test Steps
1  Login to the QA sandbox as a user with access to cases
2  Open an existing File and Data Services case created before the deployment with Primary Category = Script (see Assumptions)
3  Confirm the Primary and Secondary Category values on the record
4  Edit a non-category field (for example, add a comment in Description) and click Save
5  Run or open a Case report (or list view) that shows Primary Category and filter to the case

Expected
The case opens and saves without error with Primary Category = Script and its original Secondary Category unchanged.
The report shows the original Script value.

---

Test Case Title: SF-10265.6 — Positive (FR-4 AC, FR-2 AC): Bug Triage offers exactly its 11 Secondary Categories

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Click New on Cases, select File and Data Services, Platform = Classic
3  Select Primary Category = Bug Triage
4  Open the Secondary Category list and record every value
5  Compare with the expected list: UI/Portal, Enrollment, Contributions, Mobile, Investments, Reimbursement Account, Finance, Card, Communications, Identity, SSO/Balance Share
6  Count the values

Expected
Exactly the 11 listed Secondary Categories are offered. No other value (for example Claims, Term By Omission (TBO), Call Request, SSO) is offered.

---

Test Case Title: SF-10265.7 — Positive (FR-4 AC, FR-2 AC): Database Update offers exactly its 11 Secondary Categories

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Click New on Cases, select File and Data Services, Platform = Classic
3  Select Primary Category = Database Update
4  Open the Secondary Category list and record every value
5  Compare with the expected list: UI/Portal, Enrollment, Contributions, Mobile, Claims, Investments, Reimbursement Account, Finance, Card, Identity, SSO
6  Count the values

Expected
Exactly the 11 listed Secondary Categories are offered. No other value (for example Communications, SSO/Balance Share) is offered.

---

Test Case Title: SF-10265.8 — Positive (FR-4 AC): File Request, Project Work and Service Recovery offer only their listed Secondary Categories

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Click New on Cases, select File and Data Services, Platform = Classic
3  Select Primary Category = File Request and open the Secondary Category list
4  Select Primary Category = Project Work and open the Secondary Category list
5  Select Primary Category = Service Recovery and open the Secondary Category list
6  Select Primary Category = Service Recovery - Classic and open the Secondary Category list

Expected
File Request offers exactly 3 values: Term By Omission (TBO), Tier 2 Review, Call Request.
Project Work offers exactly 1 value: Project Work.
Service Recovery offers exactly 1 value: Service Recovery.
Service Recovery - Classic still offers Service Recovery.

---

Test Case Title: SF-10265.9 — Regression (FR-4 AC, TS7): Retained dependencies Files - Posted / Claims and Service Recovery - Classic / Service Recovery are still selectable

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Click New on Cases, select File and Data Services, Platform = Classic
3  Select Primary Category = Files - Posted and open the Secondary Category list
4  Select Secondary Category = Claims
5  Change Primary Category to Service Recovery - Classic and select Secondary Category = Service Recovery
6  Complete required fields with test data (Subject "Test Case 0001") and click Save for each combination (two separate cases)

Expected
Files - Posted / Claims is offered and saves.
Service Recovery - Classic / Service Recovery is offered and saves.
Files - Posted keeps its other retained Secondary values (6 Tier 1 Secondaries plus Claims, per Appendix D note).

---

Test Case Title: SF-10265.10 — Negative (FR-4 AC): Secondary Category values from another Primary Category cannot be selected

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Click New on Cases, select File and Data Services, Platform = Classic
3  Select Primary Category = Project Work and open the Secondary Category list; look for UI/Portal, Identity and Tier 2 Review
4  Select Primary Category = File Request and look for Project Work and Identity
5  Select Primary Category = Bug Triage and look for Claims, Term By Omission (TBO), Call Request and Tier 2 Review

Expected
None of the listed values is offered under the Primary Category where it does not belong (per Appendix A and D).

---

Test Case Title: SF-10265.11 — Positive (FR-2 AC): New Secondary Categories Identity, Project Work, Tier 2 Review and UI/Portal can be selected and saved

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Create a File and Data Services case with Platform = Classic, Primary Category = Bug Triage, Secondary Category = Identity, Subject "Test Case 0001", and click Save
3  Create a case with Primary Category = Bug Triage, Secondary Category = UI/Portal, Subject "Test Case 0002", and click Save
4  Create a case with Primary Category = File Request, Secondary Category = Tier 2 Review, Subject "Test Case 0003", and click Save
5  Create a case with Primary Category = Project Work, Secondary Category = Project Work, Subject "Test Case 0004", and click Save
6  Open each saved case and read the Primary and Secondary Category values

Expected
All four cases save without error and show the selected Primary and Secondary Category values.

---

Test Case Title: SF-10265.12 — Positive (FR-2 AC, TS6): Claims, Communications, Contributions, Enrollment, Finance and SSO are offered and savable on a DIS case

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Create a case with Platform = Classic, Primary Category = Bug Triage, Secondary Category = Communications, Subject "Test Case 0005", and click Save
3  Create a case with Bug Triage / Contributions (Subject "Test Case 0006") and click Save
4  Create a case with Bug Triage / Enrollment (Subject "Test Case 0007") and click Save
5  Create a case with Bug Triage / Finance (Subject "Test Case 0008") and click Save
6  Create a case with Database Update / SSO (Subject "Test Case 0009") and click Save
7  Create a case with Database Update / Claims (Subject "Test Case 0010") and click Save
8  Open each saved case and read the Secondary Category value

Expected
All six Secondary Categories are offered under the Primary Categories listed in Appendix D and each case saves with the selected values.
Claims is offered under Database Update and Files - Posted.

---

Test Case Title: SF-10265.13 — Negative (FR-3 AC, TS5): The 10 removed Employer - Classic combinations cannot be selected

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Click New on Cases, select File and Data Services, Platform = Classic
3  Select Primary Category = Employer - Classic and open the Secondary Category list
4  Look for each removed value: 401k, Advisor, Bug Triage, Call Request, Financial, Mobile, Portal, Product, Reimbursement Plan, SSO/Balance Share
5  Count the values that remain

Expected
None of the 10 removed Employer - Classic combinations is offered.
Only the 5 retained Tier 1 Secondary values remain (Appendix D note), and they are not reduced.

---

Test Case Title: SF-10265.14 — Negative (FR-3 AC, TS5): The 2 removed Files - Posted combinations cannot be selected and retained values remain

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Click New on Cases, select File and Data Services, Platform = Classic
3  Select Primary Category = Files - Posted and open the Secondary Category list
4  Look for Bug Triage and Term By Omission (TBO)
5  Confirm Claims is offered and count the other retained values

Expected
Bug Triage and Term By Omission (TBO) are not offered under Files - Posted.
Claims and the 6 Tier 1 Secondary values remain.

---

Test Case Title: SF-10265.15 — Negative (FR-3 AC, TS5): The 7 removed Member - Classic combinations cannot be selected

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Click New on Cases, select File and Data Services, Platform = Classic
3  Select Primary Category = Member - Classic and open the Secondary Category list
4  Look for each removed value: Bug Triage, Card, Claims, Financial, Investments, Portal, Reimbursement Account
5  Count the values that remain

Expected
None of the 7 removed Member - Classic combinations is offered.
Only the 6 retained Tier 1 Secondary values remain (Appendix D note).

---

Test Case Title: SF-10265.16 — Regression (FR-3 AC, TS9): Existing case with a removed combination still opens, saves and reports with its original values

Test Steps
1  Login to the QA sandbox as a user with access to cases
2  Open an existing File and Data Services case created before the deployment with a removed combination (for example Employer - Classic / Portal)
3  Confirm the Primary and Secondary Category values on the record and in the page layout
4  Edit another field (for example Description) and click Save
5  Open a Case report or list view that shows Primary and Secondary Category and find the case
6  Repeat steps 2 to 5 for one case with Member - Classic / Financial

Expected
Both cases open and save without a picklist error.
Original Primary and Secondary Category values still show on the record and in the report.

---

Test Case Title: SF-10265.17 — Positive (FR-5 AC, TS1): All 11 Bug Triage combinations route to Classic Tier 2 with OLA 3 and the DIS, 3 milestone

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  For each Secondary Category below, create a separate File and Data Services case with Platform = Classic, Primary Category = Bug Triage, Subject "Test Case 00nn" and click Save without selecting an owner: UI/Portal, Enrollment, Contributions, Mobile, Investments, Reimbursement Account, Finance, Card, Communications, Identity, SSO/Balance Share
3  After each save, open the case and read Case Owner
4  Read OLA_Time__c (or the OLA field on the case) and the Milestones related list
5  Do not change the owner manually

Expected
For each of the 11 cases, Case Owner = Classic Tier 2 with no manual re-routing.
OLA is 3 days (OLA_Time__c = 3).
The "DIS, 3" milestone is attached.
No error is shown on save.

---

Test Case Title: SF-10265.18 — Positive (FR-5 AC, TS1): All 11 Database Update combinations route to Classic Tier 2 with OLA 3 and the DIS, 3 milestone

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  For each Secondary Category below, create a separate File and Data Services case with Platform = Classic, Primary Category = Database Update, Subject "Test Case 00nn" and click Save: UI/Portal, Enrollment, Contributions, Mobile, Claims, Investments, Reimbursement Account, Finance, Card, Identity, SSO
3  After each save, open the case and read Case Owner
4  Read OLA_Time__c and the Milestones related list

Expected
For each of the 11 cases, Case Owner = Classic Tier 2 with no manual re-routing.
OLA is 3 days.
The "DIS, 3" milestone is attached.
No error is shown on save.

---

Test Case Title: SF-10265.19 — Positive (FR-5 AC, TS1): File Request and Project Work combinations route to Classic Tier 2 with OLA 3

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  For each combination below, create a separate case with Platform = Classic and click Save without selecting an owner: File Request / Term By Omission (TBO); File Request / Tier 2 Review; File Request / Call Request; Project Work / Project Work
3  After each save, open the case and read Case Owner, OLA_Time__c and the Milestones related list

Expected
For each of the 4 cases, Case Owner = Classic Tier 2, OLA is 3 days, and the "DIS, 3" milestone is attached.

---

Test Case Title: SF-10265.20 — Positive (FR-5 AC, TS3): Service Recovery / Service Recovery (plain Primary) routes to Classic Tier 2 with OLA 3

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Create a case with Platform = Classic, Primary Category = Service Recovery, Secondary Category = Service Recovery, Subject "Test Case 0011", and click Save
3  Open the case and read Case Owner, OLA_Time__c and the Milestones related list

Expected
Case Owner = Classic Tier 2, OLA is 3 days (OLA_Time__c = 3), and the "DIS, 3" milestone is attached.

---

Test Case Title: SF-10265.21 — Data integrity (FR-5): The 27 new routing metadata records have the specified values

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Custom Metadata Types > DIS_Case_Assignment_Method > Manage Records
3  Search for the 27 records using the Appendix A DeveloperNames (for example Classic_Bug_Triage_UI_Portal, Classic_Project_Work_Project_Work, Classic_ServiceRecovery_ServiceRecovery)
4  For each record check Label, Platform__c, RecordType__c, Queue (QueueId__c), OLA_Days__c, Primary_Category__c and Secondary_Category__c
5  Count the records found

Expected
27 records exist, one per Appendix A row.
Each has Label "To Classic Tier 2", Platform__c = Classic, RecordType__c = DIS, queue = Classic Tier 2, OLA_Days__c = 3.
Primary and Secondary values on each record match the Appendix A row.
Any DeveloperName shortened to 40 characters is recorded as observed.

---

Test Case Title: SF-10265.22 — Regression (FR-7 AC, TS2, TS7): Files - Posted / Claims and Service Recovery - Classic / Service Recovery still route to Classic Tier 2 with OLA 3

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Create a case with Platform = Classic, Primary Category = Files - Posted, Secondary Category = Claims, Subject "Test Case 0012", and click Save
3  Create a case with Platform = Classic, Primary Category = Service Recovery - Classic, Secondary Category = Service Recovery, Subject "Test Case 0013", and click Save
4  Open each case and read Case Owner, OLA_Time__c and the Milestones related list
5  In Setup > Custom Metadata Types > DIS_Case_Assignment_Method > Manage Records, open Other_not_already_listed_Classic_HC and Taxes and compare with the baseline values before the deployment

Expected
Both cases route to Classic Tier 2 with a 3-day OLA.
The records Other_not_already_listed_Classic_HC and Taxes are unchanged from the baseline.

---

Test Case Title: SF-10265.23 — Data integrity (FR-6 AC): The 23 legacy routing records are retained without change

Test Steps
1  Obtain the pre-deployment export of DIS_Case_Assignment_Method__mdt as the baseline
2  Login to the QA sandbox as a System Administrator
3  Open Manage Records for DIS_Case_Assignment_Method
4  Find the 23 legacy DeveloperNames in Appendix B (for example Authentication_Authorization, Classic_Files_Posted_Bug_Triage, Partner_Portal, Transfers)
5  Compare each record with the baseline (Primary, Secondary, Platform, queue, OLA)
6  Confirm that no routing record is missing compared with the baseline

Expected
All 23 legacy records exist and are identical to the baseline.
No routing record is deleted. Only the 27 new records are additional.

---

Test Case Title: SF-10265.24 — Regression (FR-6 AC, TS4): Existing case with a removed combination keeps its owner and OLA when edited

Test Steps
1  Login to the QA sandbox as a user with access to cases
2  Open an existing File and Data Services case created before the deployment with a removed combination routed to Classic Tier 2 (for example Employer - Classic / Bug Triage); record Case Owner and OLA_Time__c
3  Edit a non-category field and click Save
4  Re-open the case and compare Case Owner and OLA_Time__c with the values from step 2
5  Repeat for a closed case with a removed combination if one is available

Expected
Case Owner and OLA behavior are the same as before the deployment. The case is not re-routed.
The save succeeds and no routing record is missing.

---

Test Case Title: SF-10265.25 — Regression (FR-8 AC, TS10): Tier 1 combinations still route to Account and Data Services - Tier 1 with the same OLA

Test Steps
1  Obtain the pre-deployment owner and OLA for an Employer - Classic / Merge/Split Employers case (baseline from the previous release or an existing case)
2  Login to the QA sandbox as a user who can create File and Data Services cases
3  Create a case with Platform = Classic, Primary Category = Employer - Classic, Secondary Category = Merge/Split Employers, Subject "Test Case 0014", and click Save
4  Create one more case with another combination outside this change that routes to Account and Data Services - Tier 1 (use a retained Member - Classic or Files - Posted Tier 1 Secondary value)
5  Open each case and read Case Owner and OLA_Time__c
6  Compare with the baseline

Expected
Each case is assigned to Account and Data Services - Tier 1 with the same OLA as before the change.
No Tier 1 case is routed to Classic Tier 2.

---

Test Case Title: SF-10265.26 — Regression (FR-9 AC): Existing open and closed cases keep their category, owner and OLA values after release

Test Steps
1  Obtain a pre-deployment export of Primary Category, Secondary Category, Owner and OLA_Time__c for a sample of open and closed File and Data Services cases (baseline)
2  Login to the QA sandbox as a user with access to cases
3  Open each sampled case after the deployment and read the same fields
4  Run a Case report grouped by Primary and Secondary Category and confirm the sample cases still appear

Expected
Values for each sampled case match the baseline. No data was migrated or converted.
All cases open and appear in the report.

---

Test Case Title: SF-10265.27 — Positive (FR-10 AC): Case created in the Client Solutions Console saves without error and is assigned per the routing metadata

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Open the Client Solutions Console and create a case with Platform = Classic, Primary Category = Database Update, Secondary Category = Card, Subject "Test Case 0015"
3  Click Save
4  Open the case and read Case Owner
5  In Manage Records for DIS_Case_Assignment_Method, open Classic_Database_Update_Card and compare its queue

Expected
The case saves without error and Case Owner equals the queue on the routing record (Classic Tier 2).

---

Test Case Title: SF-10265.28 — Regression (FR-10 AC, TS14): Case created through the agent runtime saves without rollback and ends with Owner = Classic Tier 2

Test Steps
1  Login to the QA sandbox and prepare the agent runtime entry point named by the developer (see Assumptions)
2  Trigger the agent to create a File and Data Services case with Platform = Classic, Primary Category = Bug Triage, Secondary Category = UI/Portal, Subject "Test Case 0016"
3  Confirm the agent reports success
4  Open the created case and read Case Owner and OLA_Time__c
5  Check the debug or error log for WU_DISCase errors during the run

Expected
The case is saved without rollback and without error.
Case Owner = Classic Tier 2 and OLA is 3 days.
No WU_DISCase error is logged.

---

Test Case Title: SF-10265.29 — Regression (TS11): A case with Delivery Due Date filled keeps Calculate_OLA__c = true and does not take OLA_Time__c from the metadata

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Create a case with Platform = Classic, Primary Category = Bug Triage, Secondary Category = Card, Delivery Due Date = a future date, Subject "Test Case 0017"
3  Click Save and open the case
4  Read Calculate_OLA__c, OLA_Time__c and Case Owner
5  Create a second case with the same combination and Delivery Due Date blank (Subject "Test Case 0018") and compare

Expected
For the case with Delivery Due Date filled, Calculate_OLA__c = true and OLA_Time__c is not set from the metadata (not 3 from the routing record).
For the case with Delivery Due Date blank, OLA_Time__c = 3.
Both cases route to Classic Tier 2.

---

Test Case Title: SF-10265.30 — Regression (TS12): A case with Origin "Email - COBRA Errors - HQY" or "HYD" keeps its owner

Test Steps
1  Login to the QA sandbox as a user who can create File and Data Services cases
2  Create a case with Origin = "Email - COBRA Errors - HQY", Platform = Classic, Primary Category = Bug Triage, Secondary Category = Card, Subject "Test Case 0019", and set the Owner to a DIS queue or user chosen for this test
3  Click Save and open the case; read Case Owner
4  Repeat with Origin = "Email - COBRA Errors - HYD" (Subject "Test Case 0020")

Expected
For both cases Case Owner remains the owner chosen or defaulted (not changed to Classic Tier 2 by the routing logic), matching existing behavior.

---

Test Case Title: SF-10265.31 — Positive and Negative (TS13): Manual reassignment to Classic Tier 2 is allowed; reassignment to a non-DIS queue or user is blocked

Test Steps
1  Login to the QA sandbox as a user who can change case owners
2  Open a DIS case created in SF-10265.17
3  Click Change Owner, select the Classic Tier 2 queue and click Submit
4  Click Change Owner, select an active non-DIS queue and click Submit
5  Click Change Owner, select an active user who is not a DIS queue and click Submit
6  Re-open the case and read Case Owner

Expected
Reassigning to Classic Tier 2 succeeds.
Reassigning to a non-DIS queue or to a user is blocked with an error (existing WU_DISCase rule), and Case Owner is unchanged after steps 4 and 5.

---

Test Case Title: SF-10265.32 — Regression (TS15, Business Rules): Changing the category on an existing case does not change its owner

Test Steps
1  Login to the QA sandbox as a user who can edit File and Data Services cases
2  Open a case routed to Classic Tier 2 (from SF-10265.17); record Case Owner and OLA_Time__c
3  Edit the case and change the Primary Category to File Request and the Secondary Category to Tier 2 Review
4  Click Save and re-open the case
5  Repeat with a case owned by Account and Data Services - Tier 1, changing to Project Work / Project Work

Expected
Case Owner does not change after the category change in either case. The case is not re-routed.
The save succeeds.

---

Test Case Title: SF-10265.33 — Data integrity (FR-12 AC): Routing metadata picklists contain the new values and match the case values

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Custom Metadata Types > DIS_Case_Assignment_Method > Fields > Primary_Category__c
3  Check the values for Bug Triage, Database Update, File Request and Project Work
4  Open the field Secondary_Category__c and check the values Communications, Enrollment, Finance, Identity, Project Work, SSO, Tier 2 Review, UI/Portal
5  Open three of the 27 routing records (for example Bug Triage / Communications, Database Update / SSO, File Request / Tier 2 Review) and compare the stored Primary and Secondary values, character by character, with the values a user selects on a Case

Expected
All twelve new values exist on the routing metadata picklists.
All 27 routing records deployed without error (see SF-10265.21) and each shows the same spelling as the Case picklist value, including "SSO/Balance Share" and "SSO".

---

Test Case Title: SF-10265.34 — Regression (TA): Apex tests WU_DISCaseTest and CaseTriggerHandlerTest pass in deployment validation

Test Steps
1  Obtain the deployment validation run (check-only deployment or sandbox deployment) of the SF-10265 package from the developer
2  Run or review the test results for WU_DISCaseTest and CaseTriggerHandlerTest
3  Confirm that the run included the SF-10382 changes if SF-10382 is bundled or already deployed

Expected
WU_DISCaseTest and CaseTriggerHandlerTest pass with no failures.
The package validates without errors and contains no Apex changes (FR-10).
