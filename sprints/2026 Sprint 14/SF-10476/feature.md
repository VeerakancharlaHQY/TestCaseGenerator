# SF-10476 — Case – GEHA Postal accounts not receiving GEHA post-call survey

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10476 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | In Progress |
| POD | POD Team 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt)) |
| QA owner | Veera Kancharla |
| Dev owner | Chaitanya Sira |
| Tags | Bug Triage |
| Aha! link | https://healthequity.aha.io/features/SF-10476 |

## Requirements

None linked.

## Description / Business Requirement

| Ticket #                |   |
| Date Reported           |   |
| Reported By (User Name) |   |

| Department / Team    |  |
| Object               | Case (configuration: Qualtrics\_Survey\_Members\_Geha\_\_mdt) |
| Issue Title          | GEHA Postal accounts not receiving GEHA post-call survey |
| Description of Issue | Phone cases on <client name> Postal Health Rewards (<SF record ID>) and <client name> Postal Wellness Pays (<SF record ID>) receive the regular "MS Post Call Unified" survey instead of "Member Services - GEHA." |
|                      | \\ |
|                      | In QualtricsIntegrationUtils.determineCaseSurvey(), Phone cases with the Participant record type call isMembershipGeha(incomingCase.AccountId), which compares the case's Account ID against the custom metadata type Qualtrics\_Survey\_Members\_Geha\_\_mdt. If the ID is not in that list, the code falls through to "Member Services - Phone" ("MS Post Call Unified" in Qualtrics). The Qualtrics\_Survey\_\_c custom setting only turns a survey on or off after the survey name is picked; it cannot change which survey a case gets. |
|                      | \\ |
|                      | The metadata contains only three accounts: Member\_Services\_GEHA\_1 (<client name> Health Rewards), Member\_Services\_GEHA\_2 (<client name> Wellness Pays), and Member\_Services\_GEHA\_3 (<client name> Medicare Reimbursement Account). Both Postal accounts were created in July 2024, after this list was set up, and were never added. Nothing in the Apex or custom settings changed to cause this. |
|                      | \\ |
|                      | Example: Case <case number> meets every GEHA branch condition (Phone origin, Participant record type, v5 platform, not an unauthorized contact) and its account is <client name> Postal Health Rewards. |
|                      | \\ |
|                      | Code note: QualtricsIntegrationHandler and QualtricsIntegrationUtils were last deployed November 11, 2026, by Gearset Integration. Read-only access shows only the current version, so it could not be compared to the version that ran on September 2. The current GEHA logic matches survey behavior since early 2025, and nothing points to a regression. |
| Expected Behavior    | Phone-origin, Participant record type, v5 cases on <client name> Postal Health Rewards and <client name> Postal Wellness Pays receive the "Member Services - GEHA" survey. |

| Actual Behavior | These cases fall through to "Member Services - Phone" ("MS Post Call Unified" in Qualtrics). Since January 2025, <client name> Postal Health Rewards has about 1,072 "MS Post Call Unified" results and only 12 "Member Services - GEHA"; <client name> Postal Wellness Pays has 84 regular and 1 GEHA. For comparison, the three listed accounts mostly get the GEHA survey (about 7,300 Health Rewards, 890 Wellness Pays, 1,950 Medicare Reimbursement). |

| Error Message (if any) | None |

| Date Occurred                                         |                                                               |
| No of Users Impacted                                  |                                                               |
| Was this a one-off Issue or is this still persisting? | Still persisting (long-standing, since at least January 2025) |

**Steps to reproduce:**

| **Step#** | **Action**                                                                                                                          | **Expected Result**                        | **Actual Result**                      | **Additional Comment**                                           |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|----------------------------------------|------------------------------------------------------------------|
|           | Create a Phone-origin case with the Participant record type on the v5 platform for <client name> Postal Health Rewards (<SF record ID>). | Case qualifies for the GEHA survey branch. | Same                                   | Same behavior on <client name> Postal Wellness Pays (<SF record ID>). |
|           | Complete the case so the Qualtrics survey fires.                                                                                    | "Member Services - GEHA" survey is sent.   | "MS Post Call Unified" survey is sent. |                                                                  |

## Notable Comments

- 2026-11-20 — Chaitanya Sira posted a root cause analysis. The GEHA custom metadata records were last updated in October 2022 and the two Postal accounts were never added. Fix: add two metadata records (Member_Services_GEHA_4 and _5) for the Postal accounts. No code changes required. Final solution to be agreed with Kendall Mathewson.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Description)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
