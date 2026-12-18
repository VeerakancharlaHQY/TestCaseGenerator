# SF-8984 — Output of POC: Sensitive Data Protection - Automate Deletion/Purging

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-8984 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Grooming Complete |
| POD | POD Team 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt)) |
| QA owner | Veera Kancharla |
| Dev owner | Sandhya Sambasivan |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-8984 |

## Requirements

<!-- One block per linked requirement. If there are none, write "None linked." -->

### SF-8984-1 — Placeholder for Requirements - Automate Deletion/Purging

**Placeholder.** The build requirements are not written yet. Target to complete: **19 November 2026**, ahead of Sprint 14 (11/23 - 12/11/2026). Tracked by the to-do on this feature. Structure follows [SF-8663-1](https://healthequity.aha.io/requirements/SF-8663-1). This replaces the generic placeholder content written on 25 August 2026.

**Aha! Feature ID:** [SF-8984](https://healthequity.aha.io/features/SF-8984) (Build; epic Sensitive Data Protection)
**Solution Architect:** Eric Boie
**Product Owner:** Jaydip Bhattacharya
**Business SMEs:** Melissa Householder and Katrissa Andrew (Security); Lisa Kolodziej and Dan Forlenzo (Fraud); Darak Easterly (Data Governance)
**Developer / QA:** not yet assigned

## The question (restated)

What is the implementation approach for **automated** detection, redaction and purging of PHI/PII in Case records and attachments - the architecture, where redaction is chosen over purge, how attachments are scanned, and how approved exceptions for Fraud and Data Governance are honoured at run time without relying on user behaviour?

The difference from the rest of this epic is the word **automated**: this feature is the enforcement engine, not a one-off remediation run.

## The narrower scope actually recorded on the feature

The PRD describes a broad automation platform, but the BA summary on this feature states the concrete ask:

> Finish updating the Archive rules to include purging dates. Add obfuscation prior to archiving for sensitive fields.

**Reconcile these before writing the requirement.** The BA summary points at extending the existing Own Backup archive policies - a much smaller job than the PRD's detection engine, and consistent with the Dev Estimate of 5 against the previous placeholder's claim of 200-250 development hours. One of those two is wrong, and which one it is determines the whole shape of this requirement.

## What this placeholder is waiting on

- **POC** [SF-8663](https://healthequity.aha.io/features/SF-8663) - In Progress, due 20 November 2026, and a declared dependency of this feature. Its findings and recommendation sections are still unfilled. [SF-8663-1](https://healthequity.aha.io/requirements/SF-8663-1) names [SF-8984](https://healthequity.aha.io/features/SF-8984) as depending on one unresolved question: whether a DLP vendor's delete and quarantine actions satisfy purge, or whether a separate native or custom mechanism is needed.
- **Scope boundary against the sibling features** - see below.
- **Approved rule set and exception list** - which fields are redacted, purged or retained, and the Fraud and DIS cases that must be kept. Owned by Security and Data Governance.

**The input lands after the output is due.** The POC is due **20 November**; these requirements are targeted for **19 November**. If the POC findings are not in by then, write against the **native and custom-build path** and mark the vendor path unconfirmed, rather than holding the document. Sprint 14 opens 23 November.

## Scope boundary to settle first

Three features in this epic currently describe overlapping work, and all three are open:

| **Feature** | **Describes** |
|---|---|
| [SF-8984](https://healthequity.aha.io/features/SF-8984) (this one) | Automated detection, automated redaction/purge of Case data, automated attachment scanning, and optional blocking at upload |
| [SF-7762](https://healthequity.aha.io/features/SF-7762) | Execution of purge, deletion and obfuscation on Case fields and attachments, with rule-based handling and exceptions |
| [SF-8985](https://healthequity.aha.io/features/SF-8985) | Blocking attachments containing PII/PHI at upload - which [SF-8984](https://healthequity.aha.io/features/SF-8984) also lists as an optional item |

The working split that makes sense: [SF-7762](https://healthequity.aha.io/features/SF-7762) **= the one-off remediation of data already there**; [SF-8984](https://healthequity.aha.io/features/SF-8984) **= the ongoing automated enforcement going forward**; [SF-8985](https://healthequity.aha.io/features/SF-8985) **= pre-storage blocking**, which should be dropped from this feature's scope rather than carried as optional in two places. **Confirm with the PO before writing.**

## What will replace this

- **Architecture** - what performs detection, what triggers it (on create/update, scheduled batch, or archive-time), and where the rules live.
- **Redact vs purge vs retain** per Case field, with the masking standard for each.
- **Attachment scanning** - on ingestion, on a schedule, or both, and what happens to a file that fails.
- **Exception handling** - how a Fraud or Data Governance exception is requested, approved, recognised at run time, expired, and recorded.
- **Audit evidence** - what is written where, so the action stays defensible once the data is gone.
- **Performance and scale** - batch sizing, governor limits, and whether Case operations slow down.
- **Functional requirements and QA checks**, including the negative test that an exception record is **not** remediated, and a false-positive measurement rather than an assertion.

## Existing inputs worth reusing

- **Own Backup archive configuration** - the archiver policies and run user, and the fact that files and attachments archive _with_ their parent record. This is the most directly relevant input given the BA summary, which asks for purging dates on the archive rules and obfuscation before archiving.
- **File-to-parent mapping** - the Securiti set of Production files older than seven years, resolved to parent object and record type, including the key-prefix collision gotcha.
- **Securiti structured scan analysis** - member-record counts outside existing archive policies, noting those counts are sample-based rather than measured.

## Remaining unknowns

1. **Is this an archive-rule extension or a detection engine?** The BA summary and the PRD disagree. Everything else depends on this.
2. **Does purge mean delete or obfuscate in place?** Both appear in the PRD, with different consequences for usability and audit.
3. **Scope boundary** against [SF-7762](https://healthequity.aha.io/features/SF-7762) and [SF-8985](https://healthequity.aha.io/features/SF-8985).
4. **Rollback.** The previous placeholder asserted a rollback capability. Whether that is achievable at all after a purge is unverified.
5. **False-positive target.** The previous placeholder asserted under 5 percent. That number has no measured basis yet.
6. **Archived and backup copies** - whether removal must reach Own Backup archives, Data Cloud and downstream extracts.
7. **Breakage survey.** The feature lists checking all departments for processes that break when PHI/PII is redacted. That survey has not happened and is not scoped to anyone.
8. **Developer and QA** are unassigned, while Dev Estimate is 5 and QA Estimate 1.5.

## Done means

The automation approach is decided and documented on this record; the scope boundary against [SF-7762](https://healthequity.aha.io/features/SF-7762) and [SF-8985](https://healthequity.aha.io/features/SF-8985) is agreed with the PO; the field and attachment handling matrix is approved by Security and Data Governance; the exception workflow is agreed and testable; functional requirements and QA checks are written; and the build proceeds with QA in the normal path.

_Placeholder prepared by the SA (Claude-assisted) on 2026-11-09, structured on [SF-8663-1](https://healthequity.aha.io/requirements/SF-8663-1). No member data is recorded here._

## Description / Business Requirement

<!-- Context only when Requirements exist. This is the test source only when "Requirements" above says "None linked." -->

**Overview & Objectives**

| | Guidance | Details |
|---|---|---|
| BLUF | _1-2 liner summary on what we are doing_ | Implement **automated detection and remediation** of PHI/PII on the Case object, including system-driven redaction, purge, and prevention of sensitive data storage. |
| Problem Statement | _Describe what problem we are solving with this feature & the pain points_ | Currently, the platform relies on user behavior to prevent PHI/PII from being stored in Cases. There is no consistent or automated mechanism to detect, remediate, or prevent sensitive data exposure, creating security, compliance, and audit risk. This feature introduces **automated detection and enforcement** to identify and remove PHI/PII without relying on manual intervention. |
| Success Criteria (KPIs) | _How will success of this feature be measured?_ | - PHI/PII is **systematically detected and automatically redacted or purged** in Case records<br>- Sensitive attachments are **automatically removed or blocked**<br>- Reduction in manual handling of sensitive data |
| Business Value | _In what ways will this add value to the business? (If feature is part of an epic just copy over from epic)_ | Reduces risk of sensitive data exposure through **automated enforcement**, improving compliance posture and minimizing dependency on user behavior. |
| Financial Impact | _What is the expected financial benefit of completing this effort? (If feature is part of an epic just copy over from epic)_ | Reduces potential financial impact associated with data breaches, regulatory violations, and manual remediation efforts through automation. |
| In scope | _Describe what deliverables/ changes are in scope for this feature in total_ | **Automation-driven capabilities:**<br>- Automated detection of PHI/PII within Case data<br>- Automated redaction/purge of identified sensitive data<br>- Automated scanning and purge of attachments<br>- (Optional/Nice to have) Automated blocking of attachments containing PHI/PII at upload |
| Out of scope | _What's explicitly not part of this feature?_ | - Manual-only remediation approaches<br>- Non-Case objects<br>- Standalone classification-only capability without automated enforcement |
| Screen Shots | _Relevant screen shots or supporting documentation links_ | |

**Product Requirements** _(if part of epic, pull applicable from epic into feature)_

| Title | User Story | Acceptance Criteria |
|---|---|---|
| **Automated PHI/PII Detection (Case Data)** | As a Salesforce Admin, I need the system to **automatically detect and classify PHI/PII in Case records** so that sensitive data can be acted on without manual review. | - System scans Case fields (description, comments, notes) for PHI/PII<br>- PHI/PII is automatically identified and flagged<br>- Detection results are available for downstream automated actions |
| **Automated Redaction / Purge of Case Data** | As a Privacy Admin, I want PHI/PII detected in Case records to be **automatically redacted or purged based on defined rules** so that we enforce compliance without relying on users. | - Identified PHI/PII is automatically redacted or removed based on rules<br>- Data is no longer visible to unauthorized users<br>- Exception handling is supported for approved business use cases (e.g., Fraud) |
| **Automated Attachment Scanning & Remediation** | As a Privacy Admin, I want attachments to be **automatically scanned and remediated (purged/redacted)** when PHI/PII is detected so that sensitive files do not persist in Salesforce. | - Attachments are scanned for PHI/PII upon ingestion or via scheduled process<br>- Attachments containing PHI/PII are automatically removed or sanitized<br>- Exceptions are applied where documented business need exists |
| **Automated Attachment Blocking (Optional)** | As a Privacy/Security stakeholder, I want the system to **automatically block attachments containing PHI/PII at upload** so that sensitive data is prevented from entering Salesforce. | - System detects PHI/PII during upload attempt<br>- Upload is blocked or intercepted<br>- User receives appropriate feedback/message indicating reason |

**Current State/Background**

| Question | Answer |
|---|---|
| How is this different from the current state? | Moves from **manual reliance on users** to **system-driven automated detection, redaction, purge, and prevention** of PHI/PII. |
| Which objects are being used for this today? | Case |
| What is the current state? | No automated enforcement; PHI/PII may be stored in Case fields and attachments, with inconsistent or manual remediation. |
| Link to any current state documentation/flows | |

**Dependencies**

| Title | Type (project or resource) | Details |
|---|---|---|
| Security Team | Resource | Might end up having questions for them on this feature. |
| Fraud | Resource | Known ask on not redacting some information they need to do their cases. |
| All Depts | Resource | May need to check with all depts to see if they have any business processes that will be broken by redacting PHI/PII. |
| Data Governance | Resource | May need to meet with data governance on their expectations. |

**SME Registry (if applicable)**

| Group | Role | Name(s) |
|---|---|---|
| Security | Business SME | Melissa Householder, Katrissa Andrew |
| Fraud | Business SME | Lisa Kolodziej, Dan Forlenzo |
| Data Governence | Business SME | Darak Easterly |

**PO Solution Notes (optional)**

_Enter here any solution ideas you already have as PO for consideration – including a visual/chart/mock ups_

## Notable Comments

<!-- Only comments that change scope, acceptance or testing. Mask names and data. -->

None.

## QA Tracking

- [x] Feature pulled from Aha!
- [ ] Test cases generated (source: Requirements / Description)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
