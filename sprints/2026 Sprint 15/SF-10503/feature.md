# SF-10503 — HOTFIX: Repeat Contact Rate by Originating TM (Enablement + Dashboard Update) - 12/17/26

Snapshot of the Aha! feature, pulled 2026-12-15. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10503 |
| Sprint (release) | 2026 Sprint 15 (12/14/2026 - 1/1/2027) (SF-R-381); also targeted to 2026 Sprint 14 (SF-R-380) |
| Aha! status | Ready to Merge in Stage |
| POD | POD Team 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt) |
| QA owner | Lucia Pomoli |
| Dev owner | Vasavi Nimmalla |
| Tags | Hotfix |
| Aha! link | Not stored |

Other Aha! fields: Release Date 2026-12-17; Deployment: Pull Request/Manual; Post Deployment Steps: FLS; Risk: Yellow (at risk; possible to correct); Dev Estimate 2; QA Estimate 1.5. Related: SF-10579, a QA bug "SF-10503.1 - Repeat caller flag is not set to True when a third matching case is created and the second case is closed" (Relates to).

Deployment components listed (names only): CaseRepeatContactService (class and test class), CaseTriggerHandler (class), the Case field Repeat_Caller_Origin_Case__c, and a validation rule list (One_System_Admin_can_change_closed_cases; the Aha! text is truncated).

## Requirements

One requirement is linked. It is a DRAFT Solution Architect Delivery Template (updated 12/02/2026). Excerpted below: the Solution Summary, Functional Requirements and Acceptance Criteria (section 4A), the differences from the feature Description (section 9A), the open questions (section 9C) and the Testing Strategy (section 12). Other sections (user experience, data model detail, integration, change management, risks) are in Aha! and were not copied.

### SF-10503-1 — Solution Architect Delivery Template – Repeat Caller Origin Flag and Agent/Team Lead Dashboard

Status in Aha!: In Solution Design. Header note: use a new field, Repeat_Caller_Origin_Case__c, and leave Repeat_Caller__c untouched. Backfill covers cases created from 11/1/2026 to date. The repeat window is 7 calendar days. The logic has no dependency on case status. Items marked OPEN were not confirmed by the business.

**Solution Summary.** Native Salesforce build. When an in-scope case is created, Salesforce looks back up to 7 calendar days for the immediately previous case for the same member (ContactId) with the same Primary and Secondary Category, on either channel (Phone or Chat), regardless of case status. If one exists, the checkbox Repeat_Caller_Origin_Case__c is set on that earlier (original) case, never on the new case. A lookup to User on the original case records the teammate who created it. Reports and Dynamic Dashboards are built on these fields. Credit goes to the Created By user of the original case. Team lead is the User's Manager and the next level is the Manager's Manager. Teammates see only their own numbers; supervisors and managers see the view grouped by team lead at their own level. History is backfilled for cases created from 11/1/2026 to date. Repeat_Caller__c (marks the new case at creation under the 72-hour IVR rule, used by Call Insights) is not read or changed.

**4A. Functional Requirements and Acceptance Criteria**

| ID | Functional Requirement | Acceptance Criteria |
|---|---|---|
| FR-1 | Evaluate each in-scope case at creation. | Given a new case with Platform Classic, v5 or Complink, Origin Phone or Chat, a ContactId, and both categories populated, when it is saved, then the lookup runs in the same transaction or immediately after. |
| FR-2 | Exclude out-of-scope cases. | Given a case with no ContactId, a blank Primary or Secondary Category, an Origin other than Phone or Chat (for example Email or Web), or a Platform other than Classic, v5 or Complink, then it is neither flagged nor used to flag another case. |
| FR-3 | Match on member and reason. | Given two cases for the same ContactId with the same Primary and Secondary Category, then they match. A different Primary or Secondary Category does not match. |
| FR-4 | Any channel. | Given a Phone case followed by a Chat case (or the reverse) that otherwise match, then the earlier case is flagged. |
| FR-5 | 7 calendar day window. | Given the earlier case was created within 7 calendar days of the new case, measured by calendar date of creation (weekends and holidays count as days), then it is flagged. Given it was created more than 7 calendar days earlier, then it is not. Whether a same-day follow-up counts, and whether day 7 is inclusive, is OPEN (Q-1). |
| FR-6 | Flag the original, not the new case, using the new field. | Given Case 1 then Case 2 qualifies, then Repeat_Caller_Origin_Case__c is set on Case 1 and Case 2 is not flagged. Repeat_Caller__c is not read or written. |
| FR-7 | Immediately previous case only. | Given Cases 1, 2 and 3 for the same member and reason, then Case 2 flags Case 1 and Case 3 flags Case 2. Case 3 does not flag Case 1. |
| FR-8 | Origin agent lookup. | Given an original case is flagged, then the origin agent lookup (User) on that case equals the Created By user of that case, regardless of owner changes or transfers. |
| FR-9 | Hierarchy from User. | Given the origin agent, then the team lead is that User's Manager and the next level is the Manager's Manager, both available for reporting and grouping. |
| FR-10 | Near real time. | Given a qualifying case is created, then the earlier case shows as flagged on the dashboard without a scheduled job delay (target latency: OPEN). |
| FR-11 | Historical backfill from 11/1/2026. | Given the backfill runs, then in-scope cases created from 11/1/2026 through the go-live date have Repeat_Caller_Origin_Case__c and the origin agent set using the same rules as FR-3 to FR-8. Cases created after go-live are handled by the live logic. Treatment of cases created before 11/1/2026 that are followed by a case on or after 11/1/2026 is OPEN (Q-12). |
| FR-12 | Teammate dashboard. | Given a teammate opens the dynamic dashboard, then they see only cases where they are the origin agent: the count of originals that led to a repeat, and the list of those cases. |
| FR-13 | Team lead grouping. | Given a supervisor or manager opens the dashboard, then results are grouped by team lead and limited to their own level of the hierarchy. |
| FR-14 | Reconciliation. | Given a sample period, then Salesforce flagged counts agree with the Databricks logic for the same rules, and every difference is explained (including the status exclusions the Databricks logic applies). |
| FR-15 | No dependency on case status. | Given a case in any status (including Cancelled, Void, Duplicate and Merged), then it is evaluated like any other case: it can be flagged as an original and can flag an earlier case. Given a case's status changes after creation, then no flag is set or cleared. |

**9A. Differences from the feature Description (Product Owner decisions pending)**

- Channels: Description says Phone only and Participant record type; this design says Phone and Chat, any channel.
- Backfill: Description says 30 days; this design says cases created from 11/1/2026 to date.
- Supervisor and manager views: Description says out of scope; this design includes them.
- Case status: Description excludes Duplicate, Merged and Cancelled and clears the flag on later change (A7); this design has no dependency on status (decided 12/02/2026).
- Same reason: Primary and Secondary Category (this design uses both).
- Credit: Created By of the original case in both. Confirm Chat cases are created under the handling agent's own user.

**9C. Open questions (summary)**

- Q-1: time zone for the calendar date of creation; whether a same-day follow-up counts; whether day 7 is inclusive.
- Q-2: whether the teammate number counts originals or every repeat case.
- Q-3: whether the origin agent is set on every in-scope case or only when flagged.
- Q-4: whether category edits or case deletion re-evaluate flags.
- Q-5: whether transfer exclusions used in the Databricks logic apply.
- Q-6: whether past repeats follow the current manager or the manager at the time.
- Q-7: supervisor and manager record access.
- Q-8: whether Chat cases are created under the handling agent's own user.
- Q-12: backfill boundary for cases before 11/1/2026 and the backfill end point.
- Q-13: whether the Duplicate__c checkbox is used or ignored.
- 9D: a spike is required to confirm the dynamic dashboard technique.

**12. Testing Strategy**

Approach: unit tests for the lookup logic, sandbox UAT by Member Services, and reconciliation against Databricks using de-identified or test data.

1. Phone then Phone, same reason, 3 calendar days apart: Case 1 flagged, Case 2 not (FR-6).
2. Phone then Chat, same reason: Case 1 flagged (FR-4).
3. Same member, different Secondary Category: no flag (FR-3).
4. Follow-up 7 days and 8 days after the original: the boundary behavior matches the confirmed rule for day 7 (FR-5, Q-1).
5. Original on a Friday and follow-up the following Monday (3 calendar days): flagged, because weekends count as days (FR-5).
6. Case created near midnight: the calendar date follows the confirmed time zone (FR-5, Q-1).
7. Three cases in a chain: Case 1 and Case 2 flagged, Case 3 not (FR-7).
8. Several cases created in one bulk transaction: correct immediate predecessor each time.
9. Transferred case: credit stays with the Created By user (FR-8).
10. Out-of-scope cases: no ContactId, blank category, Email origin, other platform (FR-2).
11. A follow-up case created with status Cancelled or Void still flags the earlier case (FR-15).
12. An original case later changed to Cancelled, Void, Duplicate or Merged keeps its flag, and a follow-up later changed to one of those statuses does not clear the original's flag (FR-15).
13. Agent sees only their own cases on the dashboard (FR-12).
14. Team lead, supervisor and manager groupings match the User manager chain (FR-9, FR-13).
15. Backfill covers cases created from 11/1/2026 and produces the same result as the live logic for the same period (FR-11).
16. Regression: Repeat_Caller__c values and the Call Insights display are unchanged after deployment.

## Description / Business Requirement

Context only; the feature has a linked Requirement. Summary of the Description (pulled 2026-12-15):

Feature title: MS TM Dashboard: Repeat Contact Rate by Originating TM (Enablement + Dashboard Update). Business area: Member Services. Platform: Salesforce (Case object, automation/configuration, Reports and Lightning Dashboards). Two parts: Part A (development) tracks whether each in-scope Member Services case was followed by a repeat contact and credits the originating TM; Part B (dashboard, built by the Solution Architect) adds the Repeat Contact Rate metric and updates the action text on the metric text boxes. Part B depends on Part A being deployed to Production.

Decisions confirmed 11/25/2026: originating TM is the case creator; in scope are Participant record type cases with Case Origin Phone; Duplicate, Merged and Cancelled cases are excluded; Member is the Participant's Contact; flags are not re-evaluated after category changes; 7 calendar days; 30-day backfill; target 2.72% or lower; on-target text "Great job - you are meeting target, keep it up."

Part A requirements A1 to A10 (originating TM, repeat flag on the earlier case, counted once, any TM follows up, reportable fields, in-scope only, status exclusions with flag clearing, calendar-day window, 30-day backfill, drill-down). Part B requirements B1 to B6 (Repeat Contact Rate metric with 2.72% target; action text for CSAT, Repeat Contact and Campaign Contribution; TM sees only own results; recent-case lag). Where these differ from the Requirement, see "9A" above. Example in the Description uses de-identified cases and members.

## Notable Comments

- 2026-12-12 — Product Owner asked whether this can be planned for the 12/7 deploy and included in the change request, noting it needs an exception from Member Services leadership to go out.
- 2026-12-14 — A teammate asked for confirmation that this can be deployed by 12/17.
- Earlier comments (2026-12-01, 2026-12-07) record the developer assignment and the dev completion target of 12/8. No change to scope.
- Linked QA bug SF-10579 (from Sprint 14 testing): the flag is not set when a third matching case is created and the second case is closed.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
