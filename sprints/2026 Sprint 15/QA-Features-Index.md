# QA Features Index — 2026 Sprint 15 (12/14/2026 - 1/1/2027)

Source: Aha! report "QA Feature list", pulled 2026-12-15. Release reference: SF-R-381. The report returned 9 features. SF-10265 was added at the teammate's request (it was not in the report rows).

Scope: features with a QA owner (Aha! "QA" field filled in). Features tagged "No QA" are excluded even when the QA field is filled in. "No UAT" does not exclude a feature. 9 in scope (8 from the report plus SF-10265), 1 excluded.

Test case source rule: built from linked Requirements. For this sprint, test input is limited to the Functional Requirements, Acceptance Criteria and Testing Strategy sections (teammate instruction, 2026-12-15). Each `test-cases.md` states which.

**Totals:** 9 features in scope, 7 with test cases, 245 test cases (all from Requirements). 2 features have no test cases yet (SF-10484, SF-9501).

| QA Owner | Features | Test Cases |
|---|---|---|
| Veera Kancharla | 5 | 181 |
| Gopala Krishna Tadi | 2 | 15 |
| Pooja Krishna | 1 | 13 |
| Lucia Pomoli | 1 | 36 |

## Tracking

QA Exec Status values: Not Started / In Progress / Passed / Failed / Blocked / On Hold / N/A. Update here and in each feature's QA Tracking checklist together.

### Veera Kancharla

| Reference # | Feature Name | Aha! Status | POD | TC Source | # TCs | QA Exec Status | Folder |
|---|---|---|---|---|---|---|---|
| SF-10073 | Email templates in Salesforce for Termination Team | UAT Testing | POD Team 1 (World Class Service, Servicing & Ops) | Requirements | 87 | Not Started | [SF-10073](./SF-10073/test-cases.md) |
| SF-10096 | CLIENT WEB PORTAL NEW CASE CATEGORY | Business Testing | POD Team 1 (World Class Service, Servicing & Ops) | Requirements | 29 | Not Started | [SF-10096](./SF-10096/test-cases.md) |
| SF-10105 | Add/Update Case Assignment Matrix and Case Assignment Rule Entries | Business Testing | POD Team 1 (World Class Service, Servicing & Ops) | Requirements | 31 | Not Started | [SF-10105](./SF-10105/test-cases.md) |
| SF-10265 | Salesforce Primary & Secondary Category Updates and Field Mapping | Grooming Complete | POD Team 1 (World Class Service, Servicing & Ops) | Requirements | 34 | Not Started | [SF-10265](./SF-10265/test-cases.md) |
| SF-9501 | Sandbox Refresh: Stage Environment FY27 - 11/24 Start | UAT Testing | POD Team 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt) | Requirements (none usable) | 0 | Not Started | [SF-9501](./SF-9501/feature.md) |

### Gopala Krishna Tadi

| Reference # | Feature Name | Aha! Status | POD | TC Source | # TCs | QA Exec Status | Folder |
|---|---|---|---|---|---|---|---|
| SF-10176 | Client Chat Transfers - Normalize 'Product' Values in CTI Flow | Testing Failed | POD Team 2 (Knowledge & Salesforce AI) | Requirements | 15 | Not Started | [SF-10176](./SF-10176/test-cases.md) |
| SF-10484 | Mayo Clinic Portal - Updates - Production Live Date - (12/17/2026) | Business Testing | POD Team 2 (Knowledge & Salesforce AI) | Not pulled | 0 | Not Started | — |

### Pooja Krishna

| Reference # | Feature Name | Aha! Status | POD | TC Source | # TCs | QA Exec Status | Folder |
|---|---|---|---|---|---|---|---|
| SF-9989 | [BUILD] MSA Agreement Amendment Issues - docs failing to move over for back office TMs | QA Testing | POD Team 4 (Sales Cloud, CPQ and CLM) | Requirements | 13 | Not Started | [SF-9989](./SF-9989/test-cases.md) |

### Lucia Pomoli

| Reference # | Feature Name | Aha! Status | POD | TC Source | # TCs | QA Exec Status | Folder |
|---|---|---|---|---|---|---|---|
| SF-10503 | HOTFIX: Repeat Contact Rate by Originating TM (Enablement + Dashboard Update) - 12/17/26 | Ready to Merge in Stage | POD Team 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt) | Requirements | 36 | Not Started | [SF-10503](./SF-10503/test-cases.md) |

## Flags for QA / PO attention

- **SF-10484:** not pulled. The agent's Aha! read was rejected at the permission prompt. Needs the teammate to approve the read or paste the Requirements.
- **SF-9501:** the 7 requirements are short activity notes and the Description is a plan overview. None has Functional Requirements, Acceptance Criteria or Testing Strategy, so no test cases were written. Teammate to choose: give a source (post-refresh steps document, or related features SF-8340 and SF-10397), allow cases from the requirement descriptions, or leave without cases. Five Staging regression bugs (SF-10574, SF-10576, SF-10577, SF-10578, SF-10662) were logged after the refresh.
- **SF-10073:** conflicting or missing requirement rows (family folders in FR-01 vs FR-25/FR-26, FR-28 listed twice, FR-30 Run Out vs Cutoff wording, AC-09 mapping vs FR-29/27/44, FR-46 to FR-48 absent, field count stated as 9 and 10). Legal/Compliance sign-off (R-01), PDF compatibility (OQ-09) and report extension (OQ-10) open.
- **SF-10096:** file size limit conflict (10 MB stated, Apex heap about 6 MB, error seen above 12 MB). "Client Case" vs "WageWorks, Client Case" record type name. Requirement text still says In Solution Design / Sprint 14. Related bugs SF-10530, SF-10532, SF-10533 to retest.
- **SF-10105:** product list conflict (four products in Table 1, FR-2 and FR-6; five in the requirement's Assumptions text, including Incentive). Requirement was updated 2026-12-02, so Sprint 14 cases are out of date. Queue name hyphen vs en dash unconfirmed.
- **SF-10176:** the "all" product mapping is unresolved after a failed business test on 2026-12-14. A decision meeting is set for 2026-12-16, so case .9 needs updating after it. Aha! status is Testing Failed.
- **SF-10265:** 29 combinations in the requirement vs 28 in Success Metrics. Staging must be refreshed from Production first (Claims missing from the DIS record type in staging). Requirement says Pending solution review while Aha! shows Completed. Requirement names a different developer from the Aha! dev owner.
- **SF-10503:** the Description and the Requirement disagree on scope (record type, channels, platform, status exclusions, backfill). Cases follow the Requirement. Dashboard cases may not be runnable until Part A is deployed. Many questions marked OPEN in the requirement.
- **SF-9989:** the requirement has no FR-n or Testing Strategy section, so cases come from its Acceptance Criteria AC-1 to AC-8. Requirement is Draft v0.1 with approvals pending, while a 12/15 developer comment says it is ready to test. The QA Back Office Team change is a manual Setup change that a refresh removes.
- All sprint: no field, queue, profile, flow or object names were verified in the sandbox yet (see Assumptions in each `test-cases.md`).

## Excluded features

| Reference # | Feature Name | Reason |
|---|---|---|
| SF-10573 | Add Vanta related field to Opportunity - Quick Win | No QA tag; QA field empty |
