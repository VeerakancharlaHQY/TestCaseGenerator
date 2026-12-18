# SF-9989 — [BUILD] MSA Agreement Amendment Issues - docs failing to move over for back office TMs

Snapshot of the Aha! feature, pulled 2026-12-15. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-9989 |
| Sprint (release) | 2026 Sprint 15 (12/14/2026 - 1/1/2027) (SF-R-381) |
| Aha! status | QA Testing |
| POD | POD Team 4 (Sales Cloud, CPQ and CLM) |
| QA owner | Pooja Krishna |
| Dev owner | LeighAnn Mountcastle |
| Tags | Bug Triage, MIG |
| Aha! link | Not stored |

## Requirements

### SF-9989-1 — Solution Design v0.1 — Back Office Team profile access for MSA Amend

Design status: Draft (v0.1, 2026-12-07). Solution type: Config. Related systems: Salesforce Sales Cloud; Conga CLM (Apttus) managed package. Source spike: SF-9674. Predecessor: SF-9186. Names of individuals are omitted.

**1. Problem and outcome.** Teammates on the Back Office Team profile cannot complete the native Conga CLM Amend action on an In Effect / Activated MSA. The action fails with "Attempt to dereference a null object" (or produces a new MSA without its Agreement Documents). The workaround routes every Back Office MSA amendment to the onshore OCS team. 12 teammates are documented on INC0675314; 110 active users hold the profile in Production.

Expected outcome: a Back Office Team teammate can amend an In Effect / Activated MSA, and every Agreement Document on the original appears on the new In Amendment MSA with no manual step. The OCS workaround is retired.

Success metrics (context only): 0 new incidents for failed MSA amendments in 30 days after Production release; 0 MSA amendments by Back Office Team users with no Agreement Documents (where the original had at least one), measured in a new report "MSA Amendments – Document Carryover (Back Office)"; 0 Back Office amendments processed by OCS within 2 weeks. Baselines for two metrics are TBD.

**2. Solution at a glance.** Grant Create, Read and Edit object permissions on three Conga CLM objects on the Back Office Team custom profile (fix from spike SF-9674, applied and retested in QA). The Amend action is native Conga CLM managed-package functionality (/apex/Apttus__LightningAgreementAmend). It inserts a new Agreement, a Related Agreement junction record and new Agreement Document records, and fails when the running user lacks Create on those objects. No Apex, Flow or layout changes. The profile is not in source control, so the change is applied in Setup per environment with before/after evidence.

Findings: Production has the same gap as QA (profile is Read-only on the three objects). The Implementation User profile already has Create/Edit on all three objects. 8 of the 9 teammates in the spike's user list are on Implementation User; 1 is on Back Office Team. The Staging reproduction in SF-9674-1 used an Implementation User, which explains why it did not reproduce the defect.

Key decisions: D1 grant on the Back Office Team profile (alternative: permission set; revisit if IAM direction requires it). D2 Create, Read, Edit only (no Delete). D3 manual Setup change per environment with before/after SOQL evidence. D4 Apttus_CMConfig__AgreementRelatedLineItem__c is not granted (struck through in the design: MSA amendments do not have agreement line items).

Out of scope: Implementation User profile changes; ComplyConfig clone spec changes (SF-9186 exclusions stay as deployed); SF-9186 open item on validation log records with a blank Unique Name; Delete, View All, Modify All; Conga package, Amend UI or non-MSA agreement types changes; moving the profile into source control.

**3. Users and journey.** Roles: Back Office Team teammate (Off Shore Team role; Back Office Team profile, changed by this design); Implementation User teammate (CIS Team - Small role; no change); OCS onshore teammate (no change); Lead Contracts Administrator (Business SME, UAT); Salesforce developer/admin (System Administrator).

Today: the teammate opens an MSA (Status Category In Effect, Status Activated), clicks Amend then Continue, and gets the error or a new MSA without documents, then hands the amendment to OCS. After release: a new MSA is created with Status Category Request / Status In Amendment, the original changes to Being Amended, all Agreement Documents appear on the new MSA's related list, and no handoff is needed. No UI changes.

**4. Build specification.**

Data model: no new objects or fields. Objects in scope: Apttus__APTS_Agreement__c (MSA record type), Apttus__APTS_Related_Agreement__c, Apttus__Agreement_Document__c. Sharing (Production, 2026-12-07): Agreement org-wide default is Private; Related Agreement is Public Read/Write; Agreement Document is Controlled by Parent.

Automation: no new automation. Component depending on this change: Conga CLM Amend action (managed-package Visualforce action), fires when a user clicks Amend on an MSA with Status Category = In Effect and Status = Activated; clones the Agreement and child records per the ComplyConfig clone spec and inserts Related Agreement and Agreement Document records. Requires the object permissions below and relies on the SF-9186 clone spec exclusions.

Business rules:
- BR-1: A Back Office Team user with edit access to an In Effect / Activated MSA can complete Amend without an error.
- BR-2: The new MSA has Status Category = Request and Status = In Amendment; the original has Status = Being Amended.
- BR-3: The number of Agreement Document records on the new MSA equals the number on the original MSA.
- BR-4: A Related Agreement record links the original MSA to the new MSA.
- BR-5: Back Office Team users cannot delete Agreement, Related Agreement or Agreement Document records through this change.
- BR-6: Back Office Team users cannot edit Agreements that are not shared with them (Private OWD unchanged).

Security and access: Back Office Team profile only. Field-level security changes: none planned (assumption: the QA retest passed without FLS changes; confirmed by AC-1). Sharing/OWD changes: none. Page layouts: none.

| Object | Before (Prod, 2026-12-07) | After |
|---|---|---|
| Apttus__APTS_Agreement__c | Read | Create, Read, Edit |
| Apttus__APTS_Related_Agreement__c | Read | Create, Read, Edit |
| Apttus__Agreement_Document__c | Read | Create, Read, Edit |
| All three objects | Delete, View All, Modify All = off | Unchanged (off) |
| Back Office Team profile, Agreement object field access | Read-only (FLS) | Mirror the Implementation User field access, except any fields related to Funding; necessary fields have Edit access |

Setup path: Setup > Profiles > Back Office Team > Object Settings > [object] > Edit. Verification SOQL (run before and after in each org): query ObjectPermissions for Parent.Profile.Name = 'Back Office Team' and the three objects above, returning PermissionsCreate, PermissionsRead, PermissionsEdit, PermissionsDelete, PermissionsViewAllRecords and PermissionsModifyAllRecords.

Proof of concept: the developer applied Create/Read/Edit on the three objects in QA and retested as a Back Office Team test user. The null-object error no longer occurs. Not yet proven: end-to-end document carryover on an MSA with documents.

**5. Build plan (summary).** Run the SOQL in QA, Staging and Production before the change; test end-to-end in QA; apply to Staging; confirm SF-9186 clone spec exclusions in Staging and Production; build the report "MSA Amendments – Document Carryover (Back Office)" (owner TBD); QA in Staging executes AC-1 to AC-8; UAT in Staging; apply in Production in the release window with after-state SOQL and Setup Audit Trail evidence. QA note: the change exists in QA only as a manual Setup change and a QA refresh removes it.

**6. Acceptance Criteria and Test Scenarios.**

| ID | Given | When | Then | Test type |
|---|---|---|---|---|
| AC-1 | A Back Office Team user with edit access to an MSA (In Effect / Activated) that has at least one Agreement Document | They click Amend and complete the prompts | No error displays; a new MSA exists with Status Category Request and Status In Amendment (BR-1, BR-2) | UAT |
| AC-2 | AC-1 completed | The tester compares related lists | The new MSA has the same number of Agreement Documents as the original (BR-3) | UAT |
| AC-3 | AC-1 completed | The tester checks the original MSA | Status = Being Amended and a Related Agreement record links original to new (BR-2, BR-4) | Integration |
| AC-4 | A Back Office Team user on any Agreement, Related Agreement or Agreement Document record | They look for Delete | Delete is not available (BR-5) | Regression |
| AC-5 | A Back Office Team user and an MSA not shared with them | They try to edit or amend it | Access is denied (BR-6) | Regression |
| AC-6 | An Implementation User and an OCS teammate | Each amends an MSA with documents | Both succeed with documents carried over (no regression) | Regression |
| AC-7 | The change is deployed to an org | The admin runs the verification SOQL | Results match the "After" column; Delete, View All, Modify All are false | Integration |
| AC-8 | A Back Office Team user amends an MSA that has Contract Validation Log and Order Form Data records | Amend runs | No DUPLICATE_VALUE error (SF-9186 exclusions intact) | Regression |

Definition of Ready (as written): not ready; the report owner and D4 were TBD and design status is Draft.

**7. Risks, dependencies, assumptions (context only).** Most spike-listed teammates are on Implementation User, so the fix may not resolve their failures (retest after release). Granting Create/Edit to all 110 profile users broadens who can create and edit Agreements; Private OWD limits Edit to shared records. Manual profile changes can drift between orgs and are lost on sandbox refresh. The "unhandled fault in flow" in the original incident is not explained by the spike. IAM work may require permission sets instead of profile grants. Assumptions: no FLS change needed; Conga CLM package version matches across orgs; Back Office teammates already have record-level access to MSAs they amend.

**8. Change management (context only).** Knowledge article: short release note for Back Office Team, OCS and Contracts Administration. No training.

**9. Review and approval.** All reviewers Pending (Solution Architect, Product Owner, Technical Architect Approver, Developer, QA, Business SME).

## Description / Business Requirement

Context only. The feature has a linked Requirement, which is the test source.

BUILD following SPIKE SF-9674. Incident INC0675314 (reported 6/5 and 6/11). Departments: Account Manager, Lead Contracts Administrator. Object: APTS_ComplyConfig/MSA. Issue: certain users get an error when amending the MSA record, and signed contract documents from the Agreement Documents section do not carry over into the subsequent amendment MSA record. An earlier set of users was fixed; a further set of 12 users (names omitted) has the same issue. Expected: all users who can amend MSA agreements can transfer MSA documents systematically (not manually) to the subsequent "in amendment" MSA record. Actual: documents not moving over, no visible error. Persistent across multiple users.

Steps reported: log in as an affected user; navigate to an MSA to amend; click Amend (new MSA created, with an "Unhandled fault in flow" noted); new MSA is generated without agreement documents.

Aha! custom field summary: Feature Summary - BA: "Need to grant access to the agreement related objects identified in the spike SF-9674". Feature Category: Bug. Solution Review: Completed. Estimates: Dev 5, BA 2, QA 4.

## Notable Comments

- 2026-11-02 — Scheduling: the feature depends on spike SF-9674; next steps expected by 11/18.
- 2026-11-09 — Product Owner note to check with the IAM team before build starts (may affect profile versus permission set, D1).
- 2026-12-15 — Developer states the feature is ready to test with a Back Office Team test user, in both QA and Staging.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
