# QA Features Index — 2026 Sprint 14 (11/23/2026 - 12/11/2026)

Source: Aha! report "QA Feature list", pulled 2026-11-23. Release reference: SF-R-380. The report returned 47 features.

Scope: features with a QA owner (Aha! "QA" field filled in). Features tagged "No QA" are excluded even when the QA field is filled in. "No UAT" does not exclude a feature. 28 in scope, 19 excluded.

Test case source rule: built from linked Requirements; from the Description only when there are none. Each `test-cases.md` states which.

**Totals:** 28 features, 593 test cases (541 from Requirements, 52 from Description). Test cases were generated on 2026-11-23 for 23 features. Five features are on hold (see "Test case generation status").

| QA Owner | Features | Features with test cases | Test Cases |
|---|---|---|---|
| Veera Kancharla | 12 | 9 | 230 |
| Gopala Krishna Tadi | 6 | 5 | 128 |
| Pooja Krishna | 4 | 4 | 87 |
| Lucia Pomoli | 3 | 3 | 86 |
| Hemanth Kumar | 3 | 2 | 62 |
| **Total** | **28** | **23** | **593** |

## Test case generation status

Generated 2026-11-23 for 23 features: 19 from Requirements (541 cases) and 4 from Description (52 cases: SF-10330, SF-10454, SF-10474, SF-10476). Each `test-cases.md` lists its own assumptions. Names that were not in `feature.md` are written generically and need a sandbox check.

**On hold, no test cases yet (5).** A teammate decision is needed on the source before these are generated.

| Reference # | Why it is on hold |
|---|---|
| SF-7762 | The only linked requirement is a placeholder. The user stories and acceptance criteria are in the Description, which the source rule does not allow when Requirements exist. |
| SF-8984 | Same as SF-7762. Its scope also conflicts between the BA summary and the Description. |
| SF-8985 | Same as SF-7762. It may become WNI depending on POC SF-8663. |
| SF-10305 | The requirement is a placeholder (SA QA record not written) and QA has three conflicting pictures of the Batch 5 group structure. The Description holds the functional requirements. |
| SF-10382 | No requirements. The Description is a single line, too thin to derive test cases. |

Options per feature: wait for the requirements, or generate from the Description with `Source: Description` stated in the header.

## Tracking

QA Exec Status values: Not Started / In Progress / Passed / Failed / Blocked / On Hold / N/A. Update here and in each feature's QA Tracking checklist together.

Aha! Status is the workflow status read from each feature on 2026-11-23. The folder link opens `test-cases.md`, or the feature folder where none has been generated yet.

### Veera Kancharla

| Reference # | Feature Name | Aha! Status | POD | TC Source | # TCs | QA Exec Status | Folder |
|---|---|---|---|---|---|---|---|
| SF-7762 | Output of POC: Sensitive Data Protection - Delete/Purge Data - Case and Attachments | Completed | POD 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt) | Requirements (placeholder only, see flags) | 0 | Not Started | [SF-7762](./SF-7762/) |
| SF-8984 | Output of POC: Sensitive Data Protection - Automate Deletion/Purging | Grooming Complete | POD 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt) | Requirements (placeholder only, see flags) | 0 | Not Started | [SF-8984](./SF-8984/) |
| SF-8985 | Output of POC: Sensitive Data Protection - Block Attachments to case that contain PII/PHI | Grooming Complete | POD 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt) | Requirements (placeholder only, see flags) | 0 | Not Started | [SF-8985](./SF-8985/) |
| SF-9046 | Training Sandbox Deployment Update - From PROD 2026 Sprint 12 | QA Testing | POD 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt) | Requirements | 14 | Not Started | [SF-9046](./SF-9046/test-cases.md) |
| SF-9047 | Training Sandbox Deployment Update - 2026 Sprint 13 | Blocked | POD 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt) | Requirements | 14 | Not Started | [SF-9047](./SF-9047/test-cases.md) |
| SF-10073 | Email templates in Salesforce for Termination Team | In Progress | POD 1 (World Class Service, Servicing & Ops) | Requirements | 54 | Not Started | [SF-10073](./SF-10073/test-cases.md) |
| SF-10096 | CLIENT WEB PORTAL NEW CASE CATEGORY | Grooming Complete | POD 1 (World Class Service, Servicing & Ops) | Requirements | 35 | Not Started | [SF-10096](./SF-10096/test-cases.md) |
| SF-10105 | Add/Update Case Assignment Matrix and Case Assignment Rule Entries | Grooming Complete | POD 1 (World Class Service, Servicing & Ops) | Requirements | 33 | Not Started | [SF-10105](./SF-10105/test-cases.md) |
| SF-10210 | Calendly Integration for HSA Retention Team - Build/QA/UAT/GO Live - Emergency Deploy on 12/15/26 | In Progress | POD 1 (World Class Service, Servicing & Ops) | Requirements | 40 | Not Started | [SF-10210](./SF-10210/test-cases.md) |
| SF-10330 | QualtricsIVRBatch - QueryException "List has no rows for assignment to SObject" in Production | In Progress | POD 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt) | Description | 14 | Not Started | [SF-10330](./SF-10330/test-cases.md) |
| SF-10474 | Survey Results – Close the Loop case not created for Client Relationship Surveys since April 2026 | In Progress | POD 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt) | Description | 14 | Not Started | [SF-10474](./SF-10474/test-cases.md) |
| SF-10476 | Case – GEHA Postal accounts not receiving GEHA post-call survey | In Progress | POD 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt) | Description | 12 | Not Started | [SF-10476](./SF-10476/test-cases.md) |

### Gopala Krishna Tadi

| Reference # | Feature Name | Aha! Status | POD | TC Source | # TCs | QA Exec Status | Folder |
|---|---|---|---|---|---|---|---|
| SF-10060 | Field updates to Knowledge article classification meta-data to support optimization (no code) | Grooming Complete | POD 2 (Knowledge & Salesforce AI) | Requirements | 31 | Not Started | [SF-10060](./SF-10060/test-cases.md) |
| SF-10176 | Client Chat Transfers - Normalize 'Product' Values in CTI Flow | Grooming Complete | POD 2 (Knowledge & Salesforce AI) | Requirements | 27 | Not Started | [SF-10176](./SF-10176/test-cases.md) |
| SF-10180 | Assign the Knowledge approval to the article owner, either a person or a queue. | Grooming Complete | POD 2 (Knowledge & Salesforce AI) | Requirements | 25 | Not Started | [SF-10180](./SF-10180/test-cases.md) |
| SF-10183 | Cobra Email AI Agent v2 - Expansion of Pilot, Eligibility Email | Grooming Complete | POD 2 (Knowledge & Salesforce AI) | Requirements | 29 | Not Started | [SF-10183](./SF-10183/test-cases.md) |
| SF-10382 | DIS AgentForce Agent | In Progress | POD 2 (Knowledge & Salesforce AI) | Description (one line, see flags) | 0 | Not Started | [SF-10382](./SF-10382/) |
| SF-10487 | [Shark Tank] – QA/UAT: Knowledge “Flag for Review” Flow | QA Testing | POD 2 (Knowledge & Salesforce AI) | Requirements | 16 | Not Started | [SF-10487](./SF-10487/test-cases.md) |

### Pooja Krishna

| Reference # | Feature Name | Aha! Status | POD | TC Source | # TCs | QA Exec Status | Folder |
|---|---|---|---|---|---|---|---|
| SF-9486 | Create Contracts Cases automatically on a net new Partner MSA record | In Progress | POD 4 (Sales Cloud, CPQ and CLM) | Requirements | 20 | Not Started | [SF-9486](./SF-9486/test-cases.md) |
| SF-9633 | Client Console App Tabs update | Grooming Complete | POD 4 (Sales Cloud, CPQ and CLM) | Requirements | 25 | Not Started | [SF-9633](./SF-9633/test-cases.md) |
| SF-10288 | Update Opportunity Team Roles and Contact Roles | Grooming Complete | POD 4 (Sales Cloud, CPQ and CLM) | Requirements | 30 | Not Started | [SF-10288](./SF-10288/test-cases.md) |
| SF-10454 | INC0710199 Mass Update Function on Leads List View Defaulting to Disqualified | Grooming Complete | POD 4 (Sales Cloud, CPQ and CLM) | Description | 12 | Not Started | [SF-10454](./SF-10454/test-cases.md) |

### Lucia Pomoli

| Reference # | Feature Name | Aha! Status | POD | TC Source | # TCs | QA Exec Status | Folder |
|---|---|---|---|---|---|---|---|
| SF-9873 | QA/UAT:CIS Salesforce ↔ Monday.com Integration - Output of Spike - must do by 11/24 | Blocked | POD 3 (SFMC, Grow the Core Pillar 1 and 4) | Requirements | 29 | Not Started | [SF-9873](./SF-9873/test-cases.md) |
| SF-10044 | Partner Account Page Fields & Picklist Updates | Grooming Complete | POD 3 (SFMC, Grow the Core Pillar 1 and 4) | Requirements | 27 | Not Started | [SF-10044](./SF-10044/test-cases.md) |
| SF-10212 | SFMC Mandatory Login IP Allowlist – Enable Blocking Mode Before Salesforce Enforcement - Enable in Production before 1/27/27(Standard Change) | Grooming Complete | POD 3 (SFMC, Grow the Core Pillar 1 and 4) | Requirements | 30 | Not Started | [SF-10212](./SF-10212/test-cases.md) |

### Hemanth Kumar

| Reference # | Feature Name | Aha! Status | POD | TC Source | # TCs | QA Exec Status | Folder |
|---|---|---|---|---|---|---|---|
| SF-10301 | QA Only: Batch 4 IAM Profile Work (Billing) | In Progress | POD 5 (Billing & Fraud Ops) | Requirements | 38 | Not Started | [SF-10301](./SF-10301/test-cases.md) |
| SF-10305 | QA Only: Batch 5 IAM Profile Work (Operations, Cobra Operations) | Grooming Complete | POD 5 (Billing & Fraud Ops) | Requirements (placeholder only, see flags) | 0 | Not Started | [SF-10305](./SF-10305/) |
| SF-10435 | Fast Follow - Adobe Document Spacing | Grooming Complete | POD 5 (Billing & Fraud Ops) | Requirements | 24 | Not Started | [SF-10435](./SF-10435/test-cases.md) |

## Flags for QA / PO attention

These come from the Aha! pull. Each needs a QA or PO decision before test cases are generated for that feature.

**Requirements are placeholders or thin (the source rule gives little to test)**
- SF-7762, SF-8984, SF-8985: the linked requirement is "Placeholder for Requirements" text. The testable user stories and acceptance criteria are in the Description. Decide whether to wait for the requirements or use the Description.
- SF-10305: SF-10305-1 says the SA QA record is not written. QA has three conflicting pictures of the Batch 5 group structure, spike SF-9647 is still In Progress and there is no Build Spec. The Description holds the functional requirements.
- SF-10301: SF-10301-1 has blank Findings and Recommendation sections, but it does contain a full test approach (five passes, checks tables, SoD and regression checks), so 38 cases were built from it. The R4 user list is not produced, so Pass 2 (SF-10301.10 to .13) and the access comparison (.37) are blocked. `External_Non_DIS_user` is known to be missing from two groups in QA, so SF-10301.8 and .35 are expected to fail until it is added. One item waits on InfoSec review SEC-017.
- SF-10382: no requirements, and the Description is one line ("Moving from Enginuity to AgentForce Agent for DIS use case..."). Too thin to derive test cases.
- SF-10212: SF-10212-1 is a Draft v0.1 that does not meet Definition of Ready. SF-10212-2 "Overview Slides" has an empty body.

**Conflicting or ambiguous requirements**
- SF-8984: the BA summary (extend Archive rules with purging dates and obfuscation) conflicts with the Description (a full automated PHI/PII detection engine). Scope overlaps with SF-7762 and SF-8985.
- SF-8985: may become WNI depending on POC SF-8663. A comment dated 2026-11-12 says so. Pre-storage blocking may not be achievable.
- SF-10060: the Description says to convert text fields to picklists. The requirement and the 11/4 comment say to keep the old fields and add parallel new ones. Open questions remain on the new Audience field name, Article Sub-Type and field-level security.
- SF-10176: the "all" mapping is unclear and may be dropped. Source values contain typos. The Description acceptance criteria has an unfinished placeholder. The requirement says "Not yet submitted". An 11/2 comment saying solution review is completed was reported during the pull but is not in the pulled `feature.md` (its only comment is dated 2026-09-23); check Aha! directly.
- SF-10180: the requirement says "requires regrooming". SF-10180-2 overlaps SF-10180-1. "Approver Type" is listed as mandatory but defaults to Owner. Which permission set counts as "Knowledge approver" is open.
- SF-10183: the requirement data model still lists Case fields that the components table and the 11/12 comment say were removed. TAC1-3 are blank. The requirement says "not yet approved" while Aha! status is Grooming Complete.
- SF-10288: the requirement is marked "Draft. Not submitted" and sits in "In Solution Design". Counts differ from the Description (16 vs 15, 8 vs 9, 19 vs 20). The Small Market and Ent/Mid-Market record types do not exist in Production or sandbox. Nine open questions.
- SF-9486: SF-9486-1 is two images only. SF-9486-2 is the real source. FR-2, FR-3 and FR-7 are struck through, so the live set is FR-1, 4, 5, 6, 8, 9. The Description conflicts with the narrower SA rule. SA approval is pending while the feature is In Progress.
- SF-9633: the requirement says business acceptance criterion 1 cannot be met as written (lead conversion cannot open Account, Contact and Opportunity as subtabs of the Lead). The business review had not happened.
- SF-10044: the requirement body stops at TS13 and has 10 acceptance criteria. The Description lists TS01-TS24 and 13 acceptance criteria. Aha! returns the same text on a re-read.
- SF-9873: item 7 (Performance Guarantees) is TBD. Acceptance criteria cover six of seven functional requirements.
- SF-10435: the requirement includes date/time items (FR-4, FR-5) that the Description calls out of scope. A comment dated 11/06 says interim fixes are in production and the long-term fix moves to a later sprint. Confirm Sprint 14 scope with the Product Owner.
- SF-10487: the requirement says "no custom build required". The Description and acceptance criteria say a custom Flow was built.
- SF-10210: eight business questions are open (booking window, lead time, reminders, reschedule/SLA and others) and could change acceptance criteria.
- SF-10474: two fix options are still open, and a backfill decision is needed for records already affected.
- SF-10476: the fix is pending business confirmation.
- SF-10454: Description has no formal acceptance criteria. Per comments, Sprint 14 covers root cause analysis only.

**Schedule and status**
- SF-10330 and SF-7762: the Aha! read shows In Progress and Completed. The report showed Grooming Complete and Blocked. Both show team board status Backlog. The index uses the status read from the feature.
- SF-9046: status QA Testing, but comments (11/05 to 11/19) report a failing validation and a Training Sandbox storage issue that blocks QA from creating cases. Related QA bug features: SF-10338, SF-10443.
- SF-9046 and SF-9047: identical requirement text. Both sit in Sprint 14. SF-9047 is Blocked with no explanation.
- SF-9873: Blocked. Business testing planned 11/23 and an emergency release 11/24. Added after sprint start.
- SF-10073: a 11/09 business decision says Production deployment is on hold. UAT passed. The requirement and description text are very large (about 190K characters).
- SF-10096: the requirement is very large (about 206K characters). A possible dependency on the Client Web Portal team creating an ACH category.
- SF-10210: the emergency deploy is 12/15/26, after Sprint 14 ends on 12/11. Target Sprint lists 13, 14 and 15. Build is waiting on a Calendly admin license.
- SF-10212: the design puts monitoring mode at about Dec 1 and blocking mode at about Jan 12, 2027, so most acceptance-criteria tests fall after Sprint 14. All steps run in production (SFMC has no sandbox for Security Settings). Also scheduled in Sprint 15.
- SF-10382: a 11/19 comment says it spills over to Sprint 15. Aha! still shows Sprint 14 (and 13).
- SF-10476: also targeted at Sprint 15 (planned spillover).

**Owner data**
- SF-10105: no Aha! assignee. The Developer field names Naveen Kumar Kasi Reddy.
- Dev owner in each `feature.md` is the Aha! assignee. The separate Aha! Developer field differs on SF-9046, SF-9047, SF-10301, SF-10305 and SF-10435.
- SF-7762, SF-8984, SF-8985: the placeholder text names QA and Dev owners that differ from the Aha! fields.

**Unmasked items left for review**
- Shared business mailboxes remain in SF-10073, SF-10096 and SF-10183 (client termination, COBRA ACH, customer delivery and eligibility inboxes), one Knowledge article number in SF-10073, and the specialist line in SF-10210-1. They are organizational values, not member data.

## Excluded features

| Reference # | Feature Name | Reason |
|---|---|---|
| SF-8663 | POC Sensitive Data Protection - PII/PHI Detection, Blocking incl. attachments | No QA tag; QA field empty |
| SF-9501 | Sandbox Refresh: Stage Environment FY27 - 11/26 Start | No QA tag; QA field empty |
| SF-9648 | Build: Batch 5 IAM Profile Work (Operations, Cobra Operations) - dev only | No QA tag (QA field: Hemanth Kumar) |
| SF-9656 | Build: Batch 6 IAM Profile Work (Product, Corporate Reporting, Training) | No QA tag; QA field empty |
| SF-9661 | SPIKE: Batch 7 IAM Profile Work (Corporate Applications, Legal) | No QA tag; QA field empty |
| SF-9664 | SPIKE: Batch 8 IAM Profile Work (Service Account, Support Services) | QA field empty (no tags) |
| SF-9796 | Security Dashboard - Survey Results | No QA tag; QA field empty |
| SF-10007 | Discovery: Partner Account Pages - Partner Details | No QA tag; QA field empty |
| SF-10030 | Living Report for CAM_Action_Log details (stand Change) | No QA tag; QA field empty |
| SF-10046 | Discovery: Can Total Active Products be used as the source of truth for Client Status | No QA tag; QA field empty |
| SF-10099 | [SPIKE] Sales Mobile UX Enhancements | No QA tag; QA field empty |
| SF-10190 | [SPIKE] CPQ Doc 1 — Configure & Price | No QA tag; QA field empty |
| SF-10209 | Spike: Qualtrics Discover Merge CaseRecordType with UserType field | No QA tag; QA field empty |
| SF-10279 | SPIKE:  Lead-Based Conversion with Account and Contact Matching | No QA tag; QA field empty |
| SF-10356 | POC: Fraud Templates Filled in 100% of time | No QA tag (QA field: Hemanth Kumar) |
| SF-10387 | M360 FSA Member Campaign Audience Integration - Marketplace | No QA tag (QA field: Lucia Pomoli) |
| SF-10420 | IAM Project - Updates for Batch 1-4 - QA and Staging Only | No QA tag (QA field: Hemanth Kumar) |
| SF-10433 | Update ALL existing prompts to basic LLM - Standard Chg | No QA tag; QA field empty |
| SF-10437 | Update Empyrean price list with AI tool in QA/Staging | No QA tag; QA field empty |

SF-9648, SF-10356, SF-10387 and SF-10420 have a QA owner but are excluded because the No QA tag wins. SF-9664 has no QA owner and no No QA tag, so it is excluded only because the QA field is empty. Confirm these five if the exclusion looks wrong.
