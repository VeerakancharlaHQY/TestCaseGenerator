# SF-9486: Create Contracts Cases automatically on a net new Partner MSA record — Test Cases

Source: Requirements (SF-9486-2, SA Requirement template: Section 4 Process Design business rules, Section 4A functional requirements FR-1, FR-4, FR-5, FR-6, FR-8 and FR-9, and Section 12 Test Scenarios 1, 4, 5, 6, 8 and 9). SF-9486-1 contains only two images and no testable text, so it is not used. The Description / Business Requirement and the previous template text are background only.
Scope: Automatic creation of one Contract Team (Legal) queue case, linked to the agreement, when a net new Partner MSA moves to Approved Request; no duplicate cases on re-save; unchanged behavior for non-standard MSAs and MSA Amendments (regression); case defaults matching the existing case creation output; approval email unchanged; Apex unit tests; and the deployment smoke test. Out of scope: the approval workflow itself, the approval email template, retroactive cases for the historical MSAs, non-MSA agreement types, and any change to who can see or edit agreement or case data. The removed requirements listed under Assumptions are not tested.
Generated: 2026-11-23

Assumptions:
- SF-9486-1 (spike outcome) has only two attached images and one sentence. It has no testable content. SF-9486-2 is the source. The QA owner may want to confirm that nothing in the images adds scope.
- Removed scope (struck through in the Requirement) and not tested: FR-2 (fire regardless of origination, manual or system-generated), FR-3 (exclude non-Partner MSAs, behavior unchanged on non-Partner accounts), and FR-7 (bulk update of 200 qualifying agreements, no governor limit errors; the note says this is expected to be extremely rare). Test Scenarios 2, 3 and 7 are removed for the same reason. The matching Description items (cases regardless of origination, system-generated MSA behavior) are not tested separately.
- The Description conflicts with the Requirement. The Description states that case creation must fire regardless of how the MSA originated and leaves open whether standard MSAs create cases. The Requirement narrows the rule to: MSA record type, status changing to Approved Request, Agreement Type = New and a Partner account. These cases follow the Requirement. Whether a standard-terms MSA on a Partner account should create a case is an open question (Description Section 8) and is not tested as a separate condition. Cases use Agreement Type = New on a Partner account as the qualifying record.
- The Requirement states Agreement Type = New as the discriminator. Whether Agreement Type = New is the same as a manually created record number ending in .0 is not stated. Test data is set up with Agreement Type = New; record the record number format that results.
- Business rule "No case for Client/Enterprise MSAs under this feature" overlaps removed FR-3 and is not tested as a separate case. Non-standard MSAs on client accounts are covered as regression (FR-4).
- Names that appear in the feature and should be verified in the QA sandbox: object `Apttus__APTS_Agreement__c`, `Apttus__Status__c` (value Approved Request, also Fully Signed), `Agreement_Type__c` (value New), the Apex class `ApttusAgreementTriggerHandler` (method afterUpdate) and the method `CreateLegaCases` (spelled this way in the feature), the Contract Team (Legal) queue, and the Partner account record type. The MSA record type name, the exact status values before Approved Request, the Case lookup field that links to the agreement, and the case record type, subject, priority and origin values are not given. Steps use "the lookup to the agreement on the Case" and compare new cases with cases from the existing logic instead of stating values.
- Whether CreateLegaCases already prevents duplicate cases is unconfirmed (Definition of Ready item). Cases SF-9486.9 and SF-9486.11 record actual behavior and need a decision.
- The Requirement says the trigger fires only when the old status is not Approved Request and the new status is Approved Request. If a record leaves Approved Request and returns, this rule would allow a second case, which conflicts with the success metric "exactly one case per qualifying MSA". SF-9486.11 records the behavior.
- Test users: the Requirement does not name profiles or permission sets. The approver, a Contract Team (Legal) queue member, a Contract Deal Desk (activation team) user and an administrator are used as personas. Names are placeholders.
- Section 6 suggests a report of Partner MSAs at Approved Request or later with no related case, and a Legal queue case report. These are "suggested, not required". Case SF-9486.17 runs them as ad hoc checks only if they exist.
- Production steps (FR-9 smoke test) are written as verification steps. Use only test or de-identified agreements. Do not use the three historical MSAs or any real partner data.
- Test data is synthetic: "Test Partner Account 0001", "Test Partner Account 0002", "Test Client Account 0001", agreements named "Test MSA 0001" and so on.

---

Test Case Title: SF-9486.1 — Positive (FR-1, TS1): Net new Partner MSA reaching Approved Request creates one case in the Contract Team (Legal) queue

Test Steps
1  Login to the QA sandbox as a Contract Deal Desk test user (or the role that creates MSAs)
2  Open "Test Partner Account 0001" (Partner account record type) and create a new Agreement with the MSA record type
3  Set Agreement Type = New, fill in the required fields and save as "Test MSA 0001"
4  Open the agreement and check its Related Cases (or the Case related list) and confirm there are none
5  Move the agreement through the approval process until Status = Approved Request (use the approver test user where required)
6  Refresh the agreement and open the cases related to it
7  Open the new case and check the Owner, the linked agreement, the Subject, Status, Priority, Origin and Record Type

Expected
Exactly one case exists for "Test MSA 0001" after Status changes to Approved Request.
The case Owner is the Contract Team (Legal) queue.
The case is linked to the agreement through the agreement lookup.
No error or fault appears when the status changes.

---

Test Case Title: SF-9486.2 — UI (FR-1): Case is reachable from the agreement and the agreement from the case

Test Steps
1  Use "Test MSA 0001" from SF-9486.1 at Approved Request
2  Login as a Contract Team (Legal) queue member
3  Open the Contract Team (Legal) queue list view in the Case tab
4  Find the case for "Test MSA 0001" and open it
5  Click the agreement link on the case
6  On the agreement, open the related case from the Cases related list
7  Take ownership of the case or accept it from the queue, then save

Expected
The case appears in the Contract Team (Legal) queue list view.
The agreement link on the case opens "Test MSA 0001".
The agreement shows the case in its related list, and the same case opens.
The Legal user can open and work the case with no access error.

---

Test Case Title: SF-9486.3 — Positive (FR-1): Several net new Partner MSAs each get their own case

Test Steps
1  Login to the QA sandbox as a Contract Deal Desk test user
2  Create "Test MSA 0002" on "Test Partner Account 0001" and "Test MSA 0003" on "Test Partner Account 0002", both with MSA record type and Agreement Type = New
3  Move "Test MSA 0002" to Approved Request and check its cases
4  Move "Test MSA 0003" to Approved Request and check its cases
5  Compare the agreement linked on each case with the agreement that was approved
6  Check the case count on "Test Partner Account 0001" and "Test Partner Account 0002" and on the Legal queue

Expected
Each agreement has exactly one case, linked to the correct agreement.
The cases do not link to each other's agreement.
The Legal queue increases by two cases in total for these two approvals.

---

Test Case Title: SF-9486.4 — Boundary (FR-1, Req Business Rules): Case is created only at the Approved Request transition

Test Steps
1  Login to the QA sandbox as a Contract Deal Desk test user
2  Create "Test MSA 0004" on "Test Partner Account 0001" with MSA record type and Agreement Type = New
3  Move the agreement through each status before Approved Request that the approval process allows (record each status name), checking the related cases after every change
4  Move the agreement to Approved Request and check the related cases
5  Move the agreement on to Fully Signed (if allowed in the QA sandbox) and check the related cases again

Expected
No case is created at any status before Approved Request.
One case is created at the change to Approved Request.
Moving to Fully Signed does not create another case.

---

Test Case Title: SF-9486.5 — Negative (FR-1, Section 4 entry criteria): Agreement of a different record type on a Partner account does not create a case from the new logic

Test Steps
1  Login to the QA sandbox as a Contract Deal Desk test user
2  On "Test Partner Account 0001" create an agreement of a record type other than MSA that the QA sandbox allows (record the record type), with Agreement Type = New if the field is available
3  Move the agreement to Approved Request if the process allows it
4  Check the related cases
5  Check the debug log or the Legal queue for any case created for this agreement

Expected
No case is created by the new logic for a record type other than MSA, because MSA record type is part of the entry condition.
Behavior matches what happens for this record type before the change (record the baseline).
If no other record type can reach Approved Request in the QA sandbox, mark the case as blocked and note it.

---

Test Case Title: SF-9486.6 — Regression (FR-4, TS4, TS9): Non-standard MSA on a client account creates exactly one case

Test Steps
1  Login to the QA sandbox as a Contract Deal Desk test user
2  Open "Test Client Account 0001" and create a non-standard MSA (the type that creates a case today) named "Test MSA 0005"
3  Move the agreement to Approved Request
4  Check the related cases and the Legal queue
5  Open the case and note record type, subject, priority, origin and owner

Expected
Exactly one case is created for "Test MSA 0005". No second case appears.
The case is assigned and populated the same way as before the change.
No error appears on the status change.

---

Test Case Title: SF-9486.7 — Regression (FR-4, TS4, TS9): MSA Amendment creates exactly one case

Test Steps
1  Login to the QA sandbox as a Contract Deal Desk test user
2  Create an MSA Amendment on a test account (a Partner account and a client account, in two runs), named "Test MSA Amendment 0001" and "Test MSA Amendment 0002"
3  Move each amendment to Approved Request
4  Check the related cases of each amendment and the Legal queue
5  Compare the cases with cases created before the change (QA sandbox baseline or a Production reference with no member data)

Expected
Each amendment that creates a case today still creates exactly one case.
Each case matches the pre-change record type, subject, priority, origin and owner.
No duplicate case appears for either amendment.

---

Test Case Title: SF-9486.8 — Regression (FR-4): Non-standard MSA on a Partner account creates exactly one case

Test Steps
1  Login to the QA sandbox as a Contract Deal Desk test user
2  Create a non-standard MSA on "Test Partner Account 0001" named "Test MSA 0006" (the kind that creates a case today)
3  Move the agreement to Approved Request
4  Check the related cases, the Legal queue and the Case tab for cases linked to this agreement
5  Check whether more than one automation path created a case (review debug logs or case created time and created by)

Expected
Exactly one case exists for "Test MSA 0006". The existing logic and the new Partner MSA condition do not both create a case.
If two cases exist, record it as a defect for the duplicate risk named in the Requirement.

---

Test Case Title: SF-9486.9 — Boundary (Business Rules, duplicate guard, FR-4): No second case when a case already exists for the agreement

Test Steps
1  Login to the QA sandbox as a Contract Deal Desk test user
2  Create "Test MSA 0007" on "Test Partner Account 0001" with MSA record type and Agreement Type = New
3  Before approval, create a case manually and link it to "Test MSA 0007" through the agreement lookup (record the case record type used)
4  Move the agreement to Approved Request
5  Check the cases linked to the agreement

Expected
Record whether a second case is created. The Requirement states that no duplicate case should be created where one already exists for the same agreement, so only the manually created case is expected.
If a second case is created, record it and raise it with the SA, because it is an open item whether CreateLegaCases already prevents duplicates.

---

Test Case Title: SF-9486.10 — Positive (FR-5, TS5): Re-saving a Partner MSA at Approved Request does not create another case

Test Steps
1  Login to the QA sandbox as a Contract Deal Desk test user
2  Use "Test MSA 0001" at Approved Request with one case
3  Click Edit and Save with no change
4  Edit a field that does not change the status (for example the agreement name or a description field) and save
5  Save the record a third time from a different user, such as an administrator
6  Check the related cases and the Legal queue after each save

Expected
The case count stays at one after every save.
No new case is created and the existing case is not changed.
No error appears on save.

---

Test Case Title: SF-9486.11 — Boundary (FR-5, Business Rules): Status leaves Approved Request and returns

Test Steps
1  Login to the QA sandbox as a Contract Deal Desk test user
2  Use a net new Partner MSA at Approved Request that already has one case
3  Move the agreement to another status that the process allows (for example by recall or rejection) and save
4  Check the related cases
5  Move the agreement back to Approved Request and save
6  Check the related cases and the Legal queue

Expected
Record the result. The business rule creates a case only on the transition into Approved Request. The success metric says exactly one case per qualifying MSA.
If a second case is created on the second transition, record it and ask the SA whether this is accepted.
No error appears on any save.
If the process does not allow leaving Approved Request in the QA sandbox, mark the case as blocked.

---

Test Case Title: SF-9486.12 — Positive (FR-6, TS6): New case defaults match the existing case creation output

Test Steps
1  Login to the QA sandbox as a Contract Deal Desk test user
2  Open the case created for "Test MSA 0001" (net new Partner MSA) and note the Record Type, Subject, Priority, Origin, Status, Owner and any other populated field
3  Open the case created for "Test MSA 0005" (non-standard client MSA, existing logic) and note the same fields
4  Compare the two cases field by field, ignoring fields that must differ (agreement lookup, case number, created date)
5  Check the Subject on both for a pattern that includes the agreement or account name (record the pattern)

Expected
Record Type, Priority and Origin are the same on both cases.
The Subject follows the same pattern as the existing logic (the new logic reuses the CreateLegaCases defaults, no new defaults are defined).
Both cases are owned by the Contract Team (Legal) queue.
Any difference is recorded as a defect against FR-6.

---

Test Case Title: SF-9486.13 — Positive (FR-8, TS8): Approval email is unchanged and the case it refers to exists

Test Steps
1  Login to the QA sandbox as a Contract Deal Desk test user and create "Test MSA 0008" on "Test Partner Account 0001" with MSA record type and Agreement Type = New
2  Move it to Approved Request using a test approver whose mailbox is a test address (for example test.approver@example.com)
3  Open the approval email and compare the subject, sender, recipients and body with the email before the change (saved baseline or the QA sandbox email for a non-standard MSA)
4  Read the sentence that says a case will be created
5  Open the agreement and confirm the case exists and its created time is before or at the time the email was sent

Expected
The email subject, sender and body are unchanged, including the statement that a case will be created.
The case exists at the time the email is received, so the statement is accurate.
No extra email is sent for the new case.

---

Test Case Title: SF-9486.14 — Role-based access (FR-1, Assumptions): Case is created regardless of which user approves, and Legal can work it

Test Steps
1  Login to the QA sandbox as the approver test user and move "Test MSA 0009" (net new Partner MSA) to Approved Request
2  Repeat with "Test MSA 0010" moved by a Contract Deal Desk test user
3  Repeat with "Test MSA 0011" moved by a test user who is not a member of the Contract Team (Legal) queue and has the lowest access that can approve
4  Check each agreement for one case owned by the Legal queue
5  Login as a Contract Team (Legal) queue member and open each case, edit it and change its status
6  Login as a Contract Deal Desk (activation) test user and open the cases and the agreements

Expected
Each approval creates exactly one case, with no permissions error for the approving user.
The Legal queue member can open and edit each case. No sharing change was needed.
The activation team user can see the agreement and its case, as before the change.
No profile, permission set or sharing change is required.

---

Test Case Title: SF-9486.15 — Flow/automation (Section 4 risks, Section 2): Other agreement updates and automation are not affected

Test Steps
1  Login to the QA sandbox as a Contract Deal Desk test user
2  Update "Test MSA 0001", a non-MSA agreement and a client account agreement (edit fields, change owner, change a non-approval status) and save
3  Check that the existing assignment logic that runs before an agreement is updated (the IM assignment mentioned in the feature) still runs for a test agreement where it applies
4  Check the related cases after each update
5  Review Setup > Paused and Failed Flow Interviews and the debug log for errors tied to the agreement update

Expected
Agreement updates that do not change the status to Approved Request create no case.
The existing before-update assignment behavior is unchanged.
No Apex or Flow error appears, and save times are not noticeably longer.

---

Test Case Title: SF-9486.16 — Positive (Section 3 journey, FR-1): Legal handoff to Contract Deal Desk from the new case

Test Steps
1  Use "Test MSA 0001" at Approved Request with its Legal queue case
2  Login as a Contract Team (Legal) queue member and take ownership of the case
3  Review the agreement and update it to Fully Signed using the normal process
4  Close the case with the status Legal normally uses
5  Login as a Contract Deal Desk (activation) test user, open the agreement and move it to activated (the normal activation action)
6  Check the cases on the agreement

Expected
The Legal user works the case from the queue to completion and moves the agreement to Fully Signed.
The Contract Deal Desk user can activate the agreement.
No additional case is created at Fully Signed or at activation.
The agreement and case record the same history as for non-standard MSAs.

---

Test Case Title: SF-9486.17 — Reports (Section 1 suggested reports, Section 6 Error Handling): Approved Partner MSAs without a case

Test Steps
1  Login to the QA sandbox as a System Administrator or reporting user
2  If a report exists for agreements at Approved Request or later with no related case, run it filtered to the test Partner account agreements ("Test MSA 0001" to "Test MSA 0011")
3  If the report does not exist, create a temporary report with MSA agreements on Partner accounts at Approved Request or later with no related case, and delete it after the test
4  Run the Legal queue case report (or a temporary report) for cases created in the test period
5  Compare the results with the test data

Expected
No net new Partner MSA created and approved after the change appears without a case.
The Legal queue case report shows the cases created in this test linked to their agreements.
If the report exists in Production, it is not changed by this feature. Reports are suggested and not required, so a missing report is not a defect.

---

Test Case Title: SF-9486.18 — Salesforce-specific (Section 5): Partner account record type and Agreement Type value New exist as the logic expects

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Account > Record Types and confirm the Partner record type exists
3  Open the account test records "Test Partner Account 0001" and "Test Client Account 0001" and confirm their record types
4  Go to Setup > Object Manager > Agreement > Fields & Relationships > Agreement Type and confirm the value New exists and is active
5  Confirm the MSA record type exists on the Agreement object
6  Note the record type IDs in the QA sandbox and compare with the IDs in the code or custom metadata, if they are stored there
7  Confirm that no new fields, page layouts or permission sets were added for this feature

Expected
The Partner account record type, the Agreement Type value New and the MSA record type exist.
The test accounts use the correct record types.
No hard-coded record type ID points to the wrong org. The change adds no new fields, layouts or permission sets.

---

Test Case Title: SF-9486.19 — Regression (FR-9, Section 8): Apex unit tests for the trigger handler pass

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Apex Test Execution
3  Select the test class (or classes) for ApttusAgreementTriggerHandler and the case creation logic and run them
4  Review the results and the code coverage for ApttusAgreementTriggerHandler
5  Review the developer's list of the scenarios covered (FR-1, FR-4, FR-5 and FR-6)

Expected
All tests pass.
Coverage for ApttusAgreementTriggerHandler meets the pipeline requirement for deployment.
The tests cover a qualifying Partner MSA, a non-standard MSA, a re-save with no status change, and the case defaults.
No test depends on existing org data.

---

Test Case Title: SF-9486.20 — Positive (FR-9): Production smoke test after deployment (verification only)

Test Steps
1  After the deployment, confirm with the developer that the change was deployed through the pipeline and QA completed FR-1 to FR-8 in the QA sandbox (production-only step; run with a test partner account and test agreement approved by the Contracting team, never with historical MSAs)
2  In Production, create or use a designated test Partner MSA (Agreement Type = New) on a test Partner account and move it to Approved Request
3  Check that one case is created in the Contract Team (Legal) queue and is linked to the agreement
4  Re-save the agreement and confirm no second case is created
5  Confirm the approval email is unchanged
6  Confirm the Contracting team sees the case without manual intervention
7  Remove or close the test records according to the Production test data process

Expected
One case is created for the test MSA, owned by the Contract Team (Legal) queue and linked to the agreement.
No duplicate is created on re-save.
The email is unchanged and the case exists.
No error appears. The smoke test passes. Any failure is reported to the SA at once.
