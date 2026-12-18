# QA Features Index — 2026 Sprint 13 (11/2/2026 - 11/20/2026)

Source: Aha! feature SF-10058 read directly on 2026-11-13. Release reference: SF-R-379. This is a single-feature pull, not the full "QA Feature list" report. The sprint's other features are not in this folder.

Scope: features with a QA owner (Aha! "QA" field filled in). Features tagged "No QA" are excluded even when the QA field is filled in. "No UAT" does not exclude a feature. 1 in scope, 0 excluded (of the features pulled so far).

Test case source rule: built from linked Requirements; from the Description only when there are none. Each `test-cases.md` states which.

**Totals:** 1 feature, 26 test cases (26 from Requirements, 0 from Description).

| QA Owner | Features | Test Cases |
|---|---|---|
| Gopala Krishna Tadi | 1 | 26 |

## Tracking

QA Exec Status values: Not Started / In Progress / Passed / Failed / Blocked / On Hold / N/A. Update here and in each feature's QA Tracking checklist together.

### Gopala Krishna Tadi

| Reference # | Feature Name | Aha! Status | POD | TC Source | # TCs | QA Exec Status | Folder |
|---|---|---|---|---|---|---|---|
| SF-10058 | Add a 'Case Closed Date' field to Article Feedback Cases | Ready to Merge in Stage | POD Team 2 (Knowledge & Salesforce AI) | Requirements | 26 | Not Started | [SF-10058](./SF-10058/test-cases.md) |

## Flags for QA / PO attention

- SF-10058: Sandbox field `Case_Closed_Date__c` is described as set on create and update into Closed, and maintained by the flow `Knowledge_Article_Feedback_assign_to_queue`. The requirement describes a flow on update only. Confirm intended behavior (cases SF-10058.8, SF-10058.12).
- SF-10058: Requirement uses `Feedback_Status__c` and `Article_Link__c`. The sandbox names are `afl__Feedback_Status__c` and `afl__Article_Link__c`.
- SF-10058: Requirement says "TODAY" (date) but the field is Date/Time and AC2 says "date time". Confirm whether time of day must be stored (SF-10058.5).
- SF-10058: No backfill is stated for records closed before release (SF-10058.16).
- SF-10058: An earlier copy of this feature and test cases exists in `../2026 Sprint 13/SF-10058/`. It was not changed or reused.

## Excluded features

| Reference # | Feature Name | Reason |
|---|---|---|
| — | — | None among the features pulled so far |
