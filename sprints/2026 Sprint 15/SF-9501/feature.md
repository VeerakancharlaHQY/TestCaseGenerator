# SF-9501 — Sandbox Refresh: Stage Environment FY27 - 11/24 Start

Snapshot of the Aha! feature, pulled 2026-12-15. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-9501 |
| Sprint (release) | 2026 Sprint 15 (12/14/2026 - 1/1/2027) (SF-R-381) |
| Aha! status | UAT Testing |
| POD | POD Team 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt) |
| QA owner | Veera Kancharla |
| Dev owner | Naveen Kumar Kasi Reddy |
| Tags | annual process, Sandbox Refresh |
| Aha! link | Not stored |

## Requirements

Seven requirements are linked. Each is a short activity description with an Aha! status. None contains a Functional Requirements, Acceptance Criteria or Testing Strategy section.

### SF-9501-1 — Cloning from Production (Est Time 11/24 - 11/26)

Aha! status: Completed.

Cloning of data from Production. Estimated timeline 3-5 days.

### SF-9501-2 — Activation of Clone in Stage (11/27/26)

Aha! status: Completed.

Once this is activated, users will be unable to log in to the Stage environment. Estimated timeline: 1 day to ensure full activation.

### SF-9501-3 — Post Refresh Activities (11/30 - 12/1)

Aha! status: Completed.

Integration points from Production should come over as-is. Reconfigure the NetSuite/Boomi processes in lower instances. See the attached reference document (a Word document, "Salesforce Post Refresh Steps"; not stored here). Estimated time 1-2 days.

### SF-9501-4 — Data Masking in Stage (12/1 - 12/7)

Aha! status: Completed.

Masking of data in Stage. Estimated timeline 7-10 days.

Requirement comments: progress notes of 20% (12/2) and 50% (12/7), and a note that "important objects are masked now".

### SF-9501-5 — Reconfiguring Conga CPQ (12/7-12/8)

Aha! status: Completed.

Reconfiguring Conga CPQ. Estimated time 2-3 hours.

### SF-9501-6 — Service Account User Setup (12/7 - 12/8)

Aha! status: In Progress.

Integration setup covering 16 items, which may take 2-3 days: Plum Sync, Boomi, Call Centre, Grooper, Data Bricks, SFMC, CompLink, Intercom, EDW, DynaTrace, Microsoft Defender, Finnesse, RA Renewals, NetSuite, Azure Single Sign-on, SailPoint.

### SF-9501-7 — User Access (12/9 - 12/10)

Aha! status: Backlog.

Users will be granted access after completion of Service Account User Setup. Password reset will need to be done in this step.

## Description / Business Requirement

Context only. This feature has linked Requirements.

Overview: full refresh of the Stage Sandbox environment, including planning, execution, communication and post-refresh activities. The goal is a smooth refresh with clear communication and minimal disruption to impacted teams.

Scope of work:
- Cloning from Production (3-5 days)
- Activation of Clone in Stage (1 day). Users cannot log in after this step until the final user setup is completed.
- Post Refresh Activities (1-2 days). Integration points from Production should come in as-is; reconfigure the NetSuite/Boomi processes in lower instances. A step-by-step guide is to be shared by the refresh owner and attached to the relevant requirement.
- Data Masking in Stage (7-10 days)
- Reconfiguring Conga CPQ (2-3 hours)
- Service Account User Setup (2-3 days for all applications). Integrations listed: Plum, Call Centre, Boomi, Grooper, Data Bricks, SFMC, CompLink, Intercom, Data Cloud, EDW, DynaTrace, Microsoft Defender, Finnesse, RA Renewals, NetSuite, Azure SSO, SailPoint.
- User Access Restoration: users are granted access after service account setup and password reset.
- Communication: Product Owners broadcast downtime and refresh details before work begins. Stage is unavailable from activation through completion of service account setup.

Timelines (updated 11/17 after the final release date before freeze moved from 11/13 to 11/19; earlier FY26 dates are struck through in Aha!):
- Stage unavailable 11/20 - 11/29; available from 11/30 (as written in the description)
- Cloning 11/24 - 11/26; Activation 11/27; Post Refresh 11/30 - 12/1; Data Masking 12/1 - 12/7; Conga CPQ 12/7 - 12/8; Service Account Setup 12/7 - 12/8; User Access 12/9 - 12/10

Downtime expectation: struck through in Aha! (prior-year wording about Sprint 107 and availability from 12/15/25).

Other fields: Feature category Build; Risk Green (on track); Dev estimate 2; QA estimate 2.5; Dev completion due date 2026-12-11; Business impact theme Platform Stability; Business unit impacted SFDC Tech Team.

Related features (titles only): five regression bugs are linked as "Relates to" (SF-10574, SF-10576, SF-10577, SF-10578, SF-10662), covering a profile relabel not applied in Staging, an upsert error on MSA amendment, missing Closed Won/Lost validations and stage fields on SPA and Renewal Opportunities, an error creating MSA or Funding Agreement, and an hourly batch job not scheduled for Contract Validation. Dependencies: SF-8340 (QA Validation post Stage Refresh), SF-8442 and SF-9502 (QA environment refresh), SF-10397 (Stage Refresh - QA Validation).

## Notable Comments

- 2026-11-17 — Feature blocked by a dependency on a monday.com item (SF-9873).
- 2026-11-23 — A link to a Confluence page "Salesforce Post Refresh Steps" was posted (link not stored here).
- 2026-12-14 — Feature moved to Sprint 15 because regression is to be completed by 12/16.

## QA Tracking

- [x] Feature pulled from Aha!
- [ ] Test cases generated (source: Requirements / Description) — not generated: no Functional Requirements, Acceptance Criteria or Testing Strategy sections exist in the Requirements or the Description
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
