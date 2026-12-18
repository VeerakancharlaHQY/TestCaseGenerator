# SF-10487 — [Shark Tank] – QA/UAT: Knowledge “Flag for Review” Flow

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10487 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | QA Testing |
| POD | POD Team 2 (Knowledge & Salesforce AI) |
| QA owner | Gopala Krishna Tadi |
| Dev owner | Gopala Krishna Tadi |
| Tags | No Dev required |
| Aha! link | https://healthequity.aha.io/features/SF-10487 |

## Requirements

### SF-10487-1 — Test 'Flag for Review' new flow

From the original phase 1 requirements, only Flag for review needs to be tested.

This sets an article’s review date and lets a reviewer publish directly from the dashboard - no custom build required.

#### Acceptance Criteria

| # | Scenario | Acceptance Criteria |
|---|---|---|
| **AC1** | **Flag for Review** | Given an eligible Salesforce Knowledge article, when the user initiates **Flag for Review**, then the custom Flow completes successfully and the article is flagged for review. |
| **AC2** | **Review Date** | Given an article is successfully flagged for review, when the Flow completes, then the appropriate review date is populated or updated on the article. |
| **AC3** | **Reviewer List View** | Given an article has been flagged for review, when an authorized reviewer opens the configured reviewer list view, then the article is visible and available for reviewer action. |
| **AC4** | **Review / Publish** | Given a reviewer selects the flagged article, when the review is completed, then the reviewer can complete the intended publish action from the configured review experience. |
| **AC5** | **QA / UAT** | All acceptance criteria above pass QA and UAT with no blocking defects prior to deployment. |

## Description / Business Requirement

**QA/UAT only ticket for testing the new "Flag for Follow" up custom Flow.**

Related: Einstein-Powered Knowledge Gap Recommendations (SF-9742)

[PRD: Proactive Knowledge Article Recommendations](<SharePoint link omitted>)

### BLUF

Complete QA and UAT of the custom Salesforce Knowledge **Flag for Review** Flow developed as part of SF-9767. The original solution assumed this capability was available out of the box; during implementation, Jagan Velraj identified that a custom Flow was required. Development is complete and this ticket covers validation only.

### Background

The original requirement under SF-9767 was thought to be OOTB, but Jagan found it needed a custom Flow. The development is done but needs QA and UAT.

“Install the native Flag for Review flow and configure the reviewer list view. This sets an article’s review date and lets a reviewer publish directly from the dashboard.”

### In Scope

- QA testing of the custom **Flag for Review** Flow.
- Validate that a Knowledge article can be successfully flagged for review.
- Validate that the Flow sets/updates the appropriate article review date.
- Validate that flagged articles appear correctly in the reviewer list view.
- Validate that the reviewer can access the article and complete the intended review/publish action from the dashboard/list-view experience.
- UAT and sign-off of this functionality.

### Out of Scope

- New development or redesign of the recommendation solution.
- Testing the other requirements from SF-9767.
- Changes to Einstein Knowledge recommendations or recommendation-generation logic.
- Enhancements beyond defects identified during QA/UAT.

### Acceptance Criteria

| # | Scenario | Acceptance Criteria |
|---|---|---|
| **AC1** | **Flag for Review** | Given an eligible Salesforce Knowledge article, when the user initiates **Flag for Review**, then the custom Flow completes successfully and the article is flagged for review. |
| **AC2** | **Review Date** | Given an article is successfully flagged for review, when the Flow completes, then the appropriate review date is populated or updated on the article. |
| **AC3** | **Reviewer List View** | Given an article has been flagged for review, when an authorized reviewer opens the configured reviewer list view, then the article is visible and available for reviewer action. |
| **AC4** | **Review / Publish** | Given a reviewer selects the flagged article, when the review is completed, then the reviewer can complete the intended publish action from the configured review experience. |
| **AC5** | **QA / UAT** | All acceptance criteria above pass QA and UAT with no blocking defects prior to deployment. |

## Notable Comments

None.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
