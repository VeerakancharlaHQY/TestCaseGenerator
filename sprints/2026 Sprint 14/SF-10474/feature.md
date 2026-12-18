# SF-10474 — Survey Results – Close the Loop case not created for Client Relationship Surveys since April 2026

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10474 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | In Progress |
| POD | POD Team 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt)) |
| QA owner | Veera Kancharla |
| Dev owner | Chaitanya Sira |
| Tags | Bug Triage |
| Aha! link | https://healthequity.aha.io/features/SF-10474 |

## Requirements

None linked.

## Description / Business Requirement

| Ticket #                |                   |
| Date Reported           | 11/17/2026        |
| Reported By (User Name) | Kendall Mathewson |

| Department / Team    | Client Services                                                                                                                                                                                                                                                                                                                                                         |
| Object               | Survey Results                                                                                                                                                                                                                                                                                                                                                          |
| Issue Title          | Close the Loop case not created for Client Relationship Surveys since April 2026                                                                                                                                                                                                                                                                                        |
| Description of Issue | SurveyResultsTrigger runs CreateSurveyCase after insert. For Client Relationship Surveys, it creates a Close the Loop (CTL) case only when NPS\_Overall\_Question\_\_c is at or below the "NPS Overall Question" threshold in the Survey\_Results\_Case\_\_c custom setting (currently 8). The CTL\_Followup\_\_c path explicitly excludes Client Relationship Surveys. |
|                      | \\                                                                                                                                                                                                                                                                                                                                                                      |
|                      | Starting with the April 2026 send, the Qualtrics integration writes the likely-to-recommend score to ClientNPS\_likely\_to\_recommend\_10\_scale\_\_c (a text field) instead of NPS\_Overall\_Question\_\_c, which is left blank. CreateSurveyCase was not updated to read the new field, so these records are never treated as CTL candidates.                         |
|                      | \\                                                                                                                                                                                                                                                                                                                                                                      |
|                      | Example record: <SF record ID> (score 5, NPS\_Overall\_Question\_\_c blank, no CTL case).                                                                                                                                                                                                                                                                              |
|                      | \\                                                                                                                                                                                                                                                                                                                                                                      |
|                      | Impact: 578 Client Relationship Survey results since April 1, 2026 have a score of 8 or lower and no CTL case.                                                                                                                                                                                                                                                          |
| Expected Behavior    | A CTL case is created when a Client Relationship Survey likely-to-recommend score is at or below the configured threshold (8).                                                                                                                                                                                                                                          |

| Actual Behavior | No CTL case is created because the score is stored in ClientNPS\_likely\_to\_recommend\_10\_scale\_\_c, which CreateSurveyCase does not read. |

| Error Message (if any) | None (silent failure) |

| Date Occurred                                         | Since the April 2026 Qualtrics send                                       |
| No of Users Impacted                                  |                                                                           |
| Was this a one-off Issue or is this still persisting? | Still persisting (July, October, and November 2026 results also affected) |

**Steps to reproduce:**

| **Step#** | **Action**                                                                                           | **Expected Result**                         | **Actual Result**                                                                                      | **Additional Comment**                                       |
|-----------|------------------------------------------------------------------------------------------------------|---------------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
|           | Qualtrics inserts a Client Relationship Survey result with a likely-to-recommend score of 8 or lower | Score populates NPS\_Overall\_Question\_\_c | Score populates ClientNPS\_likely\_to\_recommend\_10\_scale\_\_c; NPS\_Overall\_Question\_\_c is blank | See <SF record ID>                                           |
|           | SurveyResultsTrigger runs CreateSurveyCase on insert                                                 | Record qualifies as a CTL candidate         | Record is not evaluated as a candidate                                                                 | CTL\_Followup\_\_c path excludes Client Relationship Surveys |
|           | Check for a related CTL case                                                                         | CTL case exists                             | No CTL case                                                                                            | 578 affected records since April 1, 2026                     |

## Notable Comments

- 2026-11-20 — Chaitanya Sira posted a root cause analysis. Code reads only the old field (NPS Overall Question); that field has been blank since 13 April 2026. Two fix options: (1) update CreateSurveyCase to read the new field (recommended); (2) map the score to NPS_Overall_Question__c in the Qualtrics mapping, no Salesforce change. Final solution and handling of the 578 missed cases to be agreed with Kendall Mathewson.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Description)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
