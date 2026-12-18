# SF-9989: [BUILD] MSA Agreement Amendment Issues - docs failing to move over for back office TMs — Test Cases

Source: Requirements (SF-9989-1 Solution Design v0.1). Test input is limited to section 6 "Acceptance Criteria & Test Scenarios" (AC-1 to AC-8), with the business rules BR-1 to BR-6 and the "After" permission table cited by those criteria. Other sections are context only.
Scope: Back Office Team profile Amend of an In Effect / Activated MSA, document carryover, original MSA status and Related Agreement link, Delete not available, no access to unshared MSAs, no regression for Implementation User and OCS teammates, permission verification by SOQL, and no DUPLICATE_VALUE error. Out of scope: Production steps, the report "MSA Amendments – Document Carryover (Back Office)", Implementation User profile changes, ComplyConfig clone spec changes, and non-MSA agreement types.
Generated: 2026-12-15

Assumptions:
- The Requirement has no sections named "Functional Requirements" (no FR-n IDs) or "Testing Strategy". The closest equivalents are the business rules BR-1 to BR-6 (section 4.2) and the AC-1 to AC-8 table titled "Acceptance Criteria & Test Scenarios" (section 6). Case titles cite AC-n, with the BR-n that the AC itself references. Confirm with the Product Owner that this reading is correct.
- The Requirement status is Draft (v0.1), all reviewer decisions are Pending, and the Definition of Ready states the design is not ready. The developer comment of 2026-12-15 says the feature is ready to test in QA and Staging. Confirm the final design before execution.
- Names used from the Requirement: Back Office Team profile, Implementation User profile, the objects Apttus__APTS_Agreement__c (MSA record type), Apttus__APTS_Related_Agreement__c and Apttus__Agreement_Document__c, the Amend action (/apex/Apttus__LightningAgreementAmend), the statuses In Effect, Activated, Request, In Amendment and Being Amended, and the records Contract Validation Log and Order Form Data. Verify each in the QA sandbox.
- The Amend button label, the prompts after clicking Amend ("complete the prompts") and the Delete control location are not described. Steps use the generic wording "Amend", "Continue" and "Delete". Adjust to the actual UI.
- The Related Agreement record is checked on the related list of the original MSA. Which related list (or other view) shows it is not stated.
- The text of the "no access" outcome in AC-5 is not given. Cases record the observed message and do not assume wording. Whether "denied" means the Amend button is absent or an error appears is not stated.
- AC-5 requires an MSA that is not shared with the Back Office Team test user. Setting this up depends on the Private org-wide default and on how the record is owned and shared in the QA sandbox. The test data owner and sharing setup are not specified.
- AC-6 refers to "an OCS teammate". The profile or permission set of an OCS teammate is not stated. Use a test user that represents an OCS teammate.
- AC-8 refers to Contract Validation Log and Order Form Data records on the MSA. How to create them on a synthetic MSA is not described. Use an MSA that already has such records in the QA sandbox.
- The test user for Back Office Team is named in the Aha! comment; the name is omitted here. Use a Back Office Team test user and confirm in Setup that the user is on the Back Office Team profile and not on Implementation User. The Requirement notes that a prior test used an Implementation User and could not reproduce the defect.
- The Back Office Team change exists in QA as a manual Setup change and a QA refresh removes it. Check the profile permissions (SF-9989.11) before starting.
- The "After" table also lists field-level access mirroring Implementation User, except Funding fields. AC-1 is the stated confirmation that no FLS change is needed. The Requirement does not list fields, so FLS is not tested field by field.
- Delete, View All and Modify All are verified on three objects (AC-4, AC-7). Whether a Delete control exists on the Agreement Document related list for any profile is not stated.
- Test data: synthetic only (for example "Test MSA 0001", "Test Document 0001"). Do not use real client or employer contract data or real contract documents.

---

Test Case Title: SF-9989.1 — Positive (AC-1, BR-1, BR-2): Back Office Team user amends an In Effect / Activated MSA without error

Test Steps
1  Login to the QA sandbox as a Back Office Team test user (profile = Back Office Team)
2  Open an MSA (for example "Test MSA 0001") with Status Category = In Effect and Status = Activated, that has at least one Agreement Document and is shared with the user with edit access
3  Note the number of Agreement Documents in the related list of the MSA
4  Click Amend
5  Complete the prompts and click Continue
6  Observe the page for any error message
7  Open the new MSA that was created
8  Check Status Category and Status on the new MSA

Expected
No error displays, including "Attempt to dereference a null object" and no unhandled flow fault.
A new MSA is created with Status Category = Request and Status = In Amendment.

---

Test Case Title: SF-9989.2 — Positive (AC-2, BR-3): New MSA has the same number of Agreement Documents as the original

Test Steps
1  Login to the QA sandbox as a Back Office Team test user
2  Open an In Effect / Activated MSA (for example "Test MSA 0002") with at least three Agreement Documents (for example "Test Document 0001" to "Test Document 0003")
3  Note the number and names of Agreement Documents in the related list
4  Click Amend, complete the prompts and click Continue
5  Open the new MSA and go to the Agreement Documents related list
6  Compare the number and names of documents with the original MSA
7  Open the original MSA and check that its Agreement Documents are still present

Expected
The new MSA has the same number of Agreement Documents as the original, and no manual step was needed to move them.
The original MSA still shows its Agreement Documents.

---

Test Case Title: SF-9989.3 — Positive (AC-3, BR-2, BR-4): Original MSA is Being Amended and a Related Agreement record links original to new

Test Steps
1  Login to the QA sandbox as a Back Office Team test user
2  Complete the Amend of an In Effect / Activated MSA (for example "Test MSA 0003") as in SF-9989.1
3  Open the original MSA
4  Check the Status field
5  Open the Related Agreement related list (or the Related Agreement record) of the original MSA
6  Open the Related Agreement record and check the two agreements it links
7  Check that exactly one Related Agreement record links the original MSA to the new MSA

Expected
Status of the original MSA = Being Amended.
A Related Agreement record links the original MSA to the new MSA, and no duplicate link is created.

---

Test Case Title: SF-9989.4 — Boundary (AC-1, AC-2, BR-3): Amend an MSA that has exactly one Agreement Document

Test Steps
1  Login to the QA sandbox as a Back Office Team test user
2  Open an In Effect / Activated MSA (for example "Test MSA 0004") that has exactly one Agreement Document ("Test Document 0004")
3  Click Amend, complete the prompts and click Continue
4  Check for any error message
5  Open the new MSA and check the Agreement Documents related list
6  Check Status Category and Status of the new MSA

Expected
No error displays.
The new MSA has exactly one Agreement Document, matching the original.
Status Category = Request and Status = In Amendment.

---

Test Case Title: SF-9989.5 — Negative (AC-4, BR-5): Delete is not available on an Agreement record

Test Steps
1  Login to the QA sandbox as a Back Office Team test user
2  Open an Agreement (MSA) record (for example "Test MSA 0005") the user can edit
3  Check the record's actions menu and the list view row actions for Delete
4  Try the delete action through any other available route in the UI (for example the list view)
5  Note any message shown

Expected
Delete is not available on the Agreement record, and the record cannot be deleted by the user.
Any attempt shows an insufficient access message. Record the exact message.

---

Test Case Title: SF-9989.6 — Negative (AC-4, BR-5): Delete is not available on Related Agreement and Agreement Document records

Test Steps
1  Login to the QA sandbox as a Back Office Team test user
2  Open the Agreement Documents related list on an MSA (for example "Test MSA 0005") and check the row actions of "Test Document 0005" for Delete
3  Open the Agreement Document record and check the actions menu for Delete
4  Open a Related Agreement record and check the actions menu for Delete
5  Note any message shown if a delete is attempted from any route

Expected
Delete is not available on Agreement Document or Related Agreement records.
No record is deleted. Record the exact message if a delete is attempted.

---

Test Case Title: SF-9989.7 — Negative (AC-5, BR-6): Back Office Team user cannot edit an MSA that is not shared with them

Test Steps
1  Identify an MSA (for example "Test MSA 0006") that is owned by another user and not shared with the Back Office Team test user (Private sharing; no sharing rule or team access for the user)
2  Login to the QA sandbox as the Back Office Team test user
3  Search for "Test MSA 0006" and try to open it directly
4  If the record can be opened in read-only mode, try Edit on any field
5  Note the result and any message

Expected
The user cannot edit the MSA. Access is denied (the record is not visible or cannot be edited).
Record the exact behavior and message.

---

Test Case Title: SF-9989.8 — Negative (AC-5, BR-6): Back Office Team user cannot amend an MSA that is not shared with them

Test Steps
1  Use the MSA from SF-9989.7 ("Test MSA 0006"), which is In Effect / Activated and not shared with the Back Office Team test user
2  Login to the QA sandbox as the Back Office Team test user
3  Try to open the MSA and click Amend (or try the Amend page for the record if the button is not visible)
4  If the process starts, complete the prompts and click Continue
5  Login as a user who owns the MSA and check the MSA Status and the list of Related Agreement records

Expected
Access is denied and Amend does not complete.
No new MSA is created, the original MSA Status is unchanged (still Activated) and no Related Agreement record is created.

---

Test Case Title: SF-9989.9 — Regression (AC-6): Implementation User amends an MSA with documents and documents carry over

Test Steps
1  Login to the QA sandbox as an Implementation User test user (profile = Implementation User)
2  Open an In Effect / Activated MSA (for example "Test MSA 0007") with at least two Agreement Documents that the user can edit
3  Note the number of Agreement Documents
4  Click Amend, complete the prompts and click Continue
5  Open the new MSA and compare the Agreement Documents with the original
6  Check Status Category and Status of the new MSA

Expected
Amend succeeds with no error.
All Agreement Documents appear on the new MSA, and Status Category = Request and Status = In Amendment.

---

Test Case Title: SF-9989.10 — Regression (AC-6): OCS teammate amends an MSA with documents and documents carry over

Test Steps
1  Login to the QA sandbox as a test user that represents an OCS teammate
2  Open an In Effect / Activated MSA (for example "Test MSA 0008") with at least two Agreement Documents that the user can edit
3  Note the number of Agreement Documents
4  Click Amend, complete the prompts and click Continue
5  Open the new MSA and compare the Agreement Documents with the original
6  Check Status Category and Status of the new MSA

Expected
Amend succeeds with no error.
All Agreement Documents appear on the new MSA, and Status Category = Request and Status = In Amendment.

---

Test Case Title: SF-9989.11 — Integration (AC-7): Verification SOQL returns the expected object permissions for the Back Office Team profile

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open Developer Console > Query Editor (or Workbench)
3  Run the verification SOQL from section 4.3 of the Requirement: ObjectPermissions for Parent.Profile.Name = 'Back Office Team' and the objects Apttus__APTS_Agreement__c, Apttus__APTS_Related_Agreement__c and Apttus__Agreement_Document__c
4  Compare PermissionsCreate, PermissionsRead and PermissionsEdit for each object with the "After" column
5  Repeat in the Staging sandbox

Expected
For all three objects, PermissionsCreate = true, PermissionsRead = true and PermissionsEdit = true.
Results match the "After" column in QA and in Staging.

---

Test Case Title: SF-9989.12 — Negative (AC-7, BR-5): Delete, View All and Modify All remain off

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Use the result of the verification SOQL from SF-9989.11
3  Check PermissionsDelete, PermissionsViewAllRecords and PermissionsModifyAllRecords for each of the three objects
4  Open Setup > Profiles > Back Office Team > Object Settings and open each of the three objects to confirm the same on screen
5  Repeat in the Staging sandbox

Expected
PermissionsDelete, PermissionsViewAllRecords and PermissionsModifyAllRecords = false for all three objects in QA and Staging.
Object Settings show Delete, View All and Modify All unchecked.

---

Test Case Title: SF-9989.13 — Regression (AC-8): Amend of an MSA with Contract Validation Log and Order Form Data records raises no DUPLICATE_VALUE error

Test Steps
1  Login to the QA sandbox as a Back Office Team test user
2  Open an In Effect / Activated MSA (for example "Test MSA 0009") that has Contract Validation Log and Order Form Data records and at least one Agreement Document
3  Click Amend, complete the prompts and click Continue
4  Observe the page for any error, including DUPLICATE_VALUE
5  Open the new MSA and check the Contract Validation Log and Order Form Data related lists
6  If an error appears, check the debug log of the user and note the error text
7  Repeat in the Staging sandbox

Expected
Amend completes and no DUPLICATE_VALUE error displays in QA or Staging.
The new MSA is created with Status Category = Request and Status = In Amendment and the exclusions from SF-9186 remain in effect.
