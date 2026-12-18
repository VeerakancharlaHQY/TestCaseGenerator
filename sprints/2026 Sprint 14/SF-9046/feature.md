# SF-9046 — Training Sandbox Deployment Update - From PROD 2026 Sprint 12

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-9046 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | QA Testing |
| POD | POD Team 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt)) |
| QA owner | Veera Kancharla |
| Dev owner | Veera Kancharla |
| Tags | No UAT, Training Sandbox |
| Aha! link | https://healthequity.aha.io/features/SF-9046 |

## Requirements

<!-- One block per linked requirement. If there are none, write "None linked." -->

### SF-9046-1 — Ensure Dev (Training) Sandbox Stays Current Through Staggered Deployments

Requirement Title: Ensure Dev (Training) Sandbox Stays Current Through Staggered Deployments

**Business Area**

Training & Enablement / Salesforce Platform Operations

**Current State**

In the current state, the Dev (Training) Sandbox should be consistently updated in alignment with Production deployments.

This ensures:

- Environment drift between Dev (Training) and Production
- Training exercises that do not match the Prod system

**FUNCTIONAL REQUIREMENTS**

**Summary Statement**

As a HealthEquity Trainer, I want the Dev (Training) Sandbox to remain continuously in sync with Production deployments so that all training and hands-on exercises accurately reflect the current Production functionality and processes, especially through the February staggered deployment cycle and into Sprint 1 – FY2027 and beyond.

**Requirements**

1. Ensure all code and configuration from deployments are updated to the Dev (Training) sandbox inclusive of
   1. Quick Wins between Releases
   2. Production Deployment for current Release

**Functional Requirements**

The SFDC Team shall support an operational process to keep the Dev (Training) Sandbox aligned with Production across staggered deployments and ongoing releases.

**ACCEPTANCE CRITERIA**

1. Given that a SFDC Release is complete and has been fully deployed to Production

   When the Quick Win updates and regular release updates are deployed to Production for the Release

   Then all code and configuration changes are present and functioning in the Dev (Training) Sandbox.

**TESTING SCENARIOS**

Post Production Smoke Testing of applicable Release Features

## Description / Business Requirement

<!-- Context only when Requirements exist. This is the test source only when "Requirements" above says "None linked." -->

**BLUF:** To ensure the new hire Agent classes are able to use a stable training environment, and stays out of Staging, I'd like the Training environment <Training sandbox URL> to be routinely refreshed and profiles unfrozen (to avoid delays in accessing the environment.

Scope of feature:

- Refresh training environment with Quick Wins between Salesforce Releases
- Refresh training environment with Production Deployment code and configuration for current Sprint Release
- Establish a regular refresh schedule for training environment and align on it with training so that its taking place during their "off season" times for new hires coming in

## Notable Comments

<!-- Only comments that change scope, acceptance or testing. Mask names and data. -->

- 2026-11-05 — Namrata Singhal: validation failing; team working to resolve; deploy still pending, ETA 11/6.
- 2026-11-10 — Namrata Singhal: tech team reported a storage space issue in the Training Sandbox; QA team unable to create any cases; resolution needed ASAP.
- 2026-11-19 — Namrata Singhal: Salesforce to add more space by 11/19; Jaydip Bhattacharya to unblock by 11/20.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
