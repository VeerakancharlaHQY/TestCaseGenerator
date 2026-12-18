# SF-9873 — QA/UAT:CIS Salesforce ↔ Monday.com Integration - Output of Spike - must do by 11/24

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-9873 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Blocked |
| POD | POD Team 3 (SFMC, Grow the Core Pillar 1 and 4) |
| QA owner | Lucia Pomoli |
| Dev owner | Gaurav Pargaonkar |
| Tags | Added after Sprint Start |
| Aha! link | https://healthequity.aha.io/features/SF-9873 |

## Requirements

### SF-9873-1 — Requirements

**Business Area:** CIS

**Current State:** N/A

**Summary Statement:** As a CIS user, I need an integration between Salesforce and Monday.com, so that account and project information are kept in sync across both systems.

**Requirements**

The integration will synchronize the following data fields between Monday.com and Salesforce:

**Functional Requirements**

1. Stage to Phase Mapping (Monday → Salesforce)
   1. Sync the Stage field from Monday.com Intake Board to the Phase field on the Salesforce Project Record
   2. Apply the following mapping rules:
      1. In Progress → Implementation
      2. Completed → Transition Complete
      3. Terminated → Terminated
      4. Waiting for Enrollments → Implementation
      5. Scoping → Pre-Kickoff
      6. Cancelled → Terminated
      7. Initial Build → Implementation
      8. Not Started → Pre-Kickoff
      9. On Hold → On Hold
      10. Transitioned - HSA Only → Transition Complete
2. Completion Date Sync (Monday → Salesforce)
   1. Sync the Completion Date field from Monday.com Intake Board to the Transitioned date field on Salesforce Project Record (Project Dates section)
3. Employee Count Sync (Salesforce → Monday)
   1. Sync the No. of Eligible Employees field from Salesforce Account to the EE Count field on Monday.com Intake/Portfolio Board
4. Experience Field Sync (Monday → Salesforce)
   1. Sync the Experience field from Monday.com Intake Board to the Implementation Experience field on Salesforce Project Record
5. Partner Information Sync (Salesforce → Monday)
   1. Sync the Reselling Partner field from Salesforce Agreement to the Partner field on Monday.com Intake/Portfolio Board
6. Re-Implementation Type Sync (Salesforce → Monday)
   1. Sync the Re-Implementation Type field from Salesforce Project Record to the Re-Implementation Type field on Monday.com Intake Board
7. Performance Guarantees (TBD)
   1. Sync Performance Guarantees data to Monday.com Intake Board (Salesforce source location TBD)

**Non-Functional Requirements**

1. Performance: Integration sync should complete within acceptable response time
2. Usability: Fields should auto-populate without manual intervention
3. Security: Integration must use secure authentication between Monday.com and Salesforce

**Technical Details**

1. Salesforce Object(s): Project Record, Account, Agreement
2. Object Record Type(s): CIS Client Project Management, Client Project Management - COBRA, Client Account, Order, Order - Submitted, Order - Subsequent, Order - Subsequent Submitted
3. User Profile(s): Implementation User
4. Lightning App(s): Client Solutions and Client Solutions Console

**Acceptance Criteria**

**GIVEN** the Stage field is updated in Monday.com (Intake Board)  
**WHEN** the integration sync runs  
**THEN** the Phase field in the Salesforce Project Record is automatically updated with the mapped value:

- In Progress → Implementation
- Completed → Transition Complete
- Terminated → Terminated
- Waiting for Enrollments → Implementation
- Scoping → Pre-Kickoff
- Cancelled → Terminated
- Initial Build → Implementation
- Not Started → Pre-Kickoff
- On Hold → On Hold
- Transitioned - HSA Only → Transition Complete

**GIVEN** the Completion Date field is updated in Monday.com (Intake Board)

**WHEN** the integration sync runs

**THEN** the Transitioned date field in the Salesforce Project Record (Project Dates section) is automatically updated with the same date value

**GIVEN** the No. of Eligible Employees field exists on a Salesforce Account

**WHEN** the integration sync runs

**THEN** the EE Count field in the Monday.com Intake Board is automatically populated with the Salesforce value

**GIVEN** the Experience field is updated in Monday.com (Intake Board)

**WHEN** the integration sync runs

**THEN** the Implementation Experience field in the Salesforce Project Record is automatically updated with the Monday.com value

**GIVEN** the Reselling Partner field exists on a Salesforce Agreement

**WHEN** the integration sync runs

**THEN** the Partner field in the Monday.com Intake Board is automatically populated with the Salesforce value

**GIVEN** the Re-Implementation Type field exists on a Salesforce Project Record

**WHEN** the integration sync runs

**THEN** the Re-Implementation Type field in the Monday.com Intake Board is automatically populated with the Salesforce value

**Test Scenario 1**

**Preconditions**

- A linked project/item exists in Monday.com and Salesforce
- The Salesforce Project Record is available for review

**Test steps**

1. Open the linked Monday.com Intake Board item.
2. Update the **Stage** field to one test value.
3. Allow or trigger the integration sync.
4. Open the corresponding Salesforce Project Record.
5. Verify the **Phase** field value.
6. Repeat for each mapping listed below.
7. Confirm the Salesforce **Phase** field updates to the correct mapped value for each Monday stage.

Stage-to-Phase mapping matrix

| Monday.com | Expected Salesforce Phase |
| In Progress | Implementation |
| Completed | Transition Complete |
| Terminated | Terminated |
| Waiting for Enrollments | Implementation |
| Scoping | Pre-Kickoff |
| Cancelled | Terminated |
| Initial Build | Implementation |
| Not Started | Pre-Kickoff |
| On Hold | On Hold |
| Transitioned - HSA Only | Transition Complete |

#####   

**Test Scenario 2**

**Preconditions**

- Linked Monday.com and Salesforce records exist
- Salesforce Project Record contains the Project Dates section

**Test steps**

1. Open the linked Monday.com item.
2. Update the **Completion Date** field to a known test date.
3. Allow or trigger the integration sync.
4. Open the Salesforce Project Record.
5. Navigate to the **Project Dates** section.
6. Verify the **Transitioned date** field.
7. Confirm the Salesforce **Transitioned date** field matches the Monday.com **Completion Date** exactly.

**Test Scenario 3**

**Preconditions**

- Salesforce Account is associated to the linked project/item
- No. of Eligible Employees contains a known value in Salesforce

**Test steps**

1. Open the related Salesforce Account.
2. Set or confirm a known value in **No. of Eligible Employees**.
3. Allow or trigger the integration sync.
4. Open the linked Monday.com Intake or Portfolio Board item.
5. Verify the **EE Count** field.
6. Confirm the Monday.com **EE Count** field is populated with the same value as Salesforce **No. of Eligible Employees**.

**Test Scenario 4**

**Preconditions**

- Linked Monday.com and Salesforce project records exist
- Implementation Experience field is visible on the Salesforce Project Record

**Test steps**

1. Open the linked Monday.com item.
2. Update the **Experience** field with a known test value.
3. Allow or trigger the integration sync.
4. Open the corresponding Salesforce Project Record.
5. Verify the **Implementation Experience** field.
6. Confirm the Salesforce **Implementation Experience** field matches the Monday.com **Experience** value.

**Test Scenario 5**

**Preconditions**

- A related Salesforce Agreement exists
- The **Reselling Partner** field contains a known value
- The linked Monday.com item is available

**Test steps**

1. Open the related Salesforce Agreement.
2. Set or confirm a value in **Reselling Partner**.
3. Allow or trigger the integration sync.
4. Open the linked Monday.com Intake or Portfolio Board item.
5. Verify the **Partner** field.
6. Confirm the Monday.com **Partner** field is populated with the same value as Salesforce **Reselling Partner**.

**Test Scenario 6**

**Preconditions**

- Linked Salesforce and Monday.com records exist
- Salesforce Project Record contains a known Re-Implementation Type value

**Test steps**

1. Open the Salesforce Project Record.
2. Set or confirm the **Re-Implementation Type** field.
3. Allow or trigger the integration sync.
4. Open the linked Monday.com Intake or Portfolio Board item.
5. Verify the **Re-Implementation Type** field in Monday.com.
6. Confirm the Monday.com **Re-Implementation Type** field matches the Salesforce Project Record value.

## Description / Business Requirement

**Overview & Objectives**

| | **Guidance** | **Details** |
|---|---|---|
| BLUF | _1-2 liner summary on what we are doing_ | Implement out of the box integration between Monday.com and Salesforce |
| Problem Statement | _Describe what problem we are solving with this feature & the pain points_ | Implementation team is moving out of smartsheet, excel, and other tools for project management and will be using Monday.com as their project management tool. Their project mgmt work in Monday needs to sync to the project objects in Salesforce. |
| Success Criteria (KPIs) | _How will success of this feature be measured?_ | Reduced manual updates between Monday and Salesforce (needs a specific target and current baseline from CIS) |
| Business Value | _In what ways will this add value to the business? (If feature is part of an epic just copy over from epic)_ | Run the business, opex |
| Financial Impact | _What is the expected financial benefit of completing this effort? (If feature is part of an epic just copy over from epic)_ | N/A |
| In scope | _Describe what deliverables/ changes are in scope for this feature in total_ | Out of the box integration between Monday.com and Salesforce. |
| | | \\ |
| | | Data Mapping and configuration. |
| Out of scope | _What’s explicitly not part of this feature?_ | Custom integration work. |
| | | \\ |
| | | Migration of checklists. |
| | | \\ |
| | | Clean up of existing objects or data in Salesforce. |
| | | \\ |
| | | UI changes in Salesforce. |
| | | \\ |
| | | Field changes in Salesforce. |
| Screen Shots | _Relevant screen shots or supporting documentation links_ | |

**Product Requirements** _(if part of epic, pull applicable from epic into feature)_

| **Title** | **User Story** | **Acceptance Criteria** |
|---|---|---|
| Syncing | As an Implementation TM, I need Salesforce and Monday to stay in sync so that I do not have to manually update information in both places. | Establish bi-directional (two-way) synchronization between Salesforce and Monday.com. |
| Syncing | As an Implementation TM, I need Monday to sync data to the correct fields and objects in Salesforce so that existing flows in Salesforce do not break and data is accurate. | Align key Salesforce project-related fields with corresponding Monday.com items (data mapping & configuration) |
| Syncing | As an Implementation TM, I need Salesforce to be accurate (ideally real time, minimally near-real time) with any data updates happening in Monday, and vice versa. | Salesforce remains the system of record for customer and project data, without redundant or unused functionality. |

**Current State/Background**

| **Question** | **Answer** |
| How is this different from the current state? | This will reduce manual updates being made in Salesforce as they are made in Monday |
| Which objects are being used for this today? | Projects, opportunities, checklists |
| What is the current state? | No integration exists |
| Link to any current state documentation/flows | |

**Dependencies**

| **Title** | **Type (project or resource)** | **Details** |
|---|---|---|
| N.A. | | |

**SME Registry**

| **Group** | **Role** | **Name(s)** |
|---|---|---|
| CIS | Requirements SME | Kendra Cicciu, Sarah Holt, Jessica Pyburn |
| CIS | UAT Tester | Kendra Cicciu |
| CIS | Final Sign Off | Jessica Pyburn |

**PO Solution Notes (optional)**

Initial ticket from OG Monday discovery for reference https://healthequity.aha.io/epics/SF-E-656

## Notable Comments

- 2026-07-20 — Angela Harvey: ready for QA except for 3 fields.
- 2026-11-04 — Gaurav Pargaonkar: moved to Ready for QA.
- 2026-11-09 — Namrata Singhal: testing failed, moved to Blocked; Angela Harvey to coordinate with the Monday.com team (ETA 11/11).
- 2026-11-19 — Namrata Singhal: agreed plan: dev completion and QA handoff by 11/20; business testing handoff 11/23; business sign-off EOD 11/23; emergency release 11/24 (CAB to be created); backup/rollback plan to be aligned with QA and business, with smoke testing support on 11/24 as needed.
- 2026-11-20 — Gaurav Pargaonkar: integration completed with a changed approach to resolve the issue in SF-10434: a dedicated integration user (Minimum Access - Integration profile, API-only permission set, plus a new permission set giving access to the Project object and required fields), the Monday.com package installed in Salesforce, and a new page layout ("Mondaydotcom_do_not_modify") assigned to that profile for all Project record types. Integration set up as a 2-way sync from the Monday.com Intake Board, with field mapping per the CIS mapping spreadsheet (<SharePoint link omitted>).
- 2026-11-20 — Namrata Singhal: will be deployed during the staggered deploy; this unblocks the stage refresh.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
