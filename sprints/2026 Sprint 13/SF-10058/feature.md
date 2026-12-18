# SF-10058 — Add a 'Case Closed Date' field to Article Feedback Cases

Snapshot of the Aha! feature, pulled 2026-11-13. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10058 |
| Sprint (release) | 2026 Sprint 13 (11/2/2026 - 11/20/2026), SF-R-379 |
| Aha! status | Ready to Merge in Stage (team status: Ready for QA) |
| POD | POD Team 2 (Knowledge & Salesforce AI) |
| QA owner | Gopala Krishna Tadi |
| Dev owner | Jagan Velraj |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-10058 |

Epic: SF-E-858 Knowledge BAU FY27. Linked idea: SF-I-269. Feature updated in Aha! on 2026-11-13.

## Requirements

### SF-10058-1 — Case Closed Date on Article Feedback and auto set to TODAY when Feedback Status is Closed

**Summary**

Add a **Case Closed Date** field to the Article Feedback object, and automatically populate it with today's date when the case is closed. This lets the Knowledge team report on time-to-close for Article Feedback Cases.

**Requirement 1: New Field**

Create a new field called **Case Closed Date** on the **Article Feedback** object.

- Field type: Date/Time, to match the existing Case Created Date field type for consistency
- API name: `Case_Closed_Date__c`
- Add the field to the Article Feedback case page layout
- Make the field available for reports and report types tied to Article Feedback Cases

**Requirement 2: Flow to Auto-Populate the Field**

Build a Flow that sets **Case Closed Date** to **TODAY** when the **Feedback Status** field changes to **Closed**.

- Trigger: Record-triggered Flow on Article Feedback object, on update
- Condition: `Feedback_Status__c` = "Closed" (and the field was not already "Closed", that is, trigger only on the transition into Closed, not every time the record is saved while already Closed)
- Action: Set `Case_Closed_Date__c` = TODAY
- If Article Feedback is reopened:
  - If Feedback Status is set to some value after it was set to Closed, the triggered Flow will refire when status is set in future again to Closed. This will reset the Case Closed Date.
  - If Feedback Status is set to some value after it was set to Closed, then set the Case Closed Date field to blank.

**Acceptance Criteria**

1. Case Closed Date field exists on the Article Feedback object.
2. Field auto-populates with today's date time, when Feedback Status is set to Closed.
3. Field is visible on the Article Feedback case page layout.
4. Field is available for filtering/grouping in Article Feedback reports.
5. Reports can calculate Average Time to Close (Case Closed Date − Case Created Date) for Article Feedback Cases.

## Description / Business Requirement

Context only, because the feature has a linked Requirement.

**Product Requirements**

User story: As a Knowledge/Support Services team member, I need a Case Closed Date field on Article Feedback Cases, so that I can report on resolution time, aging, and backlog for Article Feedback Cases separately from Knowledge Cases.

Acceptance criteria (as written on the feature):

1. A new "Case Closed Date" field to the Article Feedback object exists.
2. The field is automatically populated when an Article Feedback case is closed (when Feedback Status = Closed).
3. Field is available for filtering and grouping in Salesforce reports/report types for Article Feedback Cases.
4. Reports can calculate Average Time to Close using Case Closed Date and Case Created Date for Article Feedback cases.
5. Field is visible on the Article Feedback case page layout.

**Current state / background**

- Today there is no dedicated field capturing when an Article Feedback Case was closed, so time-to-close cannot be calculated.
- The Article Feedback object is used. It has a URL field, Article Link, that points the feedback to the article.
- Knowledge Dashboards could not show Average Time to Close for Article Feedback, because no field shows when the feedback was closed. Knowledge Cases and Article Feedback are different objects and cannot be combined in one report.

**Additional feature information**

- BLUF: Add a Case Closed Date field to Article Feedback Cases so resolution-time, aging, backlog and Knowledge process reporting can be built.
- Success criteria: The Knowledge team can report Average Time to Close for Article Feedback Cases, separately from Knowledge Cases.
- In scope: (1) new Case Closed Date field (date/datetime); (2) populate it automatically when an Article Feedback Case is closed, for example by flow; (3) make it available in reports and report types for Article Feedback; (4) enable Average Time to Close (Case Closed Date minus Case Created Date) on the Knowledge Dashboards.
- Out of scope: changes to Knowledge Case reporting; combining Article Feedback and Knowledge Case counts in one dashboard component; building the dashboard/report components themselves (BAU CRM/reporting work).
- Business units impacted: Client Services/Broker Services, Implementation (CIS), Member Services, Operations, Service Delivery/ESD, Support Services.

## Notable Comments

- 2026-10-09 — Product Owner noted the requirement was not yet on the feature and described the change as small. Requirement SF-10058-1 was created the same day.
- 2026-10-13 — Reviewed with the Solution Architect: the dev estimate is just above a quick win.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
