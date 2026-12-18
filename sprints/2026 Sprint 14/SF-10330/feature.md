# SF-10330 — QualtricsIVRBatch - QueryException "List has no rows for assignment to SObject" in Production

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10330 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | In Progress |
| POD | POD Team 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt)) |
| QA owner | Veera Kancharla |
| Dev owner | Manikandan Raju |
| Tags | Bug Triage |
| Aha! link | https://healthequity.aha.io/features/SF-10330 |

## Requirements

None linked.

## Description / Business Requirement

| Ticket #                |                                  |
| Date Reported           | 2026-10-15                       |
| Reported By (User Name) | Francisco Carlos Flores Balaguer |
| Department / Team    |                                                                                                                                                                                                                                                                  |
| Object               | Apex Class: QualtricsIVRBatch (Case, Contact)                                                                                                                                                                                                                    |
| Issue Title          | QualtricsIVRBatch - QueryException "List has no rows for assignment to SObject" in Production                                                                                                                                                                    |
| Description of Issue | In Production, QualtricsIVRBatch.execute() throws a QueryException for every Case where neither Survey\_Contact\_\_c nor ContactId has an email.                                                                                                                 |
|                      | \\                                                                                                                                                                                                                                                               |
|                      | Cause:                                                                                                                                                                                                                                                           |
|                      | \\                                                                                                                                                                                                                                                               |
|                      | - contactId is initialized to '' and checked with != null, so the Contact query always runs.                                                                                                                                                                     |
|                      | - When neither contact has an email, contactId stays empty, so the query looks for a Contact with a blank Id and finds nothing. Because the result is assigned directly to a single Contact variable, Salesforce throws an exception when no record is returned. |
|                      | - relatedContact is initialized to new Contact(), so the null check never sets bypassSurvey.                                                                                                                                                                     |
|                      | \\                                                                                                                                                                                                                                                               |
|                      | The Staging version of QualtricsIVRBatch does not have this issue: it uses String.isNotBlank(contactId), assigns the query to a List<Contact> with LIMIT 1, and checks isEmpty().                                                                                |
| Expected Behavior    | Cases with no contact email are bypassed (no survey sent) without an exception.                                                                                                                                                                                  |
| Actual Behavior | The batch item fails with a QueryException. 39-45% of batch items fail per run. |
| Error Message (if any) | System.QueryException: List has no rows for assignment to SObject |
| Date Occurred                                         | Every daily run. Errors per run (AsyncApexJob): 10/08: 2,678 of 6,573 | 10/09: 1,685 of 3,902 | 10/10: 1,284 of 2,935 | 10/11: 345 of 875 | 10/12: 537 of 1,378 | 10/13: 1,489 of 3,571 | 10/14: 1,785 of 4,003 | 10/15: 1,898 of 4,257 |
| No of Users Impacted                                  | N/A (batch job)                                                                                                                                                                                                                         |
| Was this a one-off Issue or is this still persisting? | Persisting                                                                                                                                                                                                                              |

**Steps to reproduce:**

| **Step#** | **Action**                                                                                                  | **Expected Result**         | **Actual Result**                                                 | **Additional Comment** |
|-----------|-------------------------------------------------------------------------------------------------------------|-----------------------------|-------------------------------------------------------------------|------------------------|
|           | Close a Participant Case with Origin = Phone, Survey\_Contact\_\_c blank, and a Case Contact with no email. |                             |                                                                   |                        |
|           | Run QualtricsIVRBatch (batch size 1).                                                                       | Case is bypassed, no error. | System.QueryException: List has no rows for assignment to SObject |                        |

[Image attachment omitted]

## Notable Comments

- 2026-10-15 — Reporter notes the bug is not present in Staging (screenshot attached in Aha!, not copied).

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Description)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
