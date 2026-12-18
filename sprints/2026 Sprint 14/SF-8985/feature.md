# SF-8985 — Output of POC: Sensitive Data Protection - Block Attachments to case that contain PII/PHI

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-8985 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Grooming Complete |
| POD | POD Team 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt)) |
| QA owner | Veera Kancharla |
| Dev owner | Sandhya Sambasivan |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-8985 |

## Requirements

<!-- One block per linked requirement. If there are none, write "None linked." -->

### SF-8985-1 — Placeholder for Requirements - Block Case Attachments Containing PII/PHI

**Placeholder.** The build requirements are not written yet. Target to complete: **19 November 2026**, ahead of Sprint 14 (11/23 - 12/11/2026). Tracked by the to-do on this feature. Structure follows [SF-8663-1](https://healthequity.aha.io/requirements/SF-8663-1).

**Aha! Feature ID:** [SF-8985](https://healthequity.aha.io/features/SF-8985) (Build; epic Sensitive Data Protection)
**Solution Architect:** Eric Boie
**Product Owner:** Jaydip Bhattacharya
**Business SMEs:** Melissa Householder and Katrissa Andrew (Security); Lisa Kolodziej and Dan Forlenzo (Fraud); Darak Easterly (Data Governance)
**Developer / QA:** not yet assigned; no Dev, QA or BA estimate recorded

## The question (restated)

How should HealthEquity **prevent** attachments containing PHI/PII from being stored on a Case at the point of upload - blocking before storage rather than remediating afterwards, telling the teammate why, and letting approved Fraud and DIS exceptions through?

This is the only feature in the epic that is **preventative**. The others clean up after the fact.

**This feature may not be buildable as written, and that is the first thing to establish.** [SF-8663-1](https://healthequity.aha.io/requirements/SF-8663-1) records that **only one evaluated option claims true pre-ingestion blocking**, that claim has **never been verified hands-on** (the Spike was documentation-only), Salesforce Shield with Data Detect **does not block in real time** and is likely insufficient alone against this requirement, and a custom build is realistically **pattern-matching only** with no OCR. If pre-storage blocking does not hold up in the POC, the honest outcome for this feature is to re-scope it to post-storage detection and rapid removal, not to force a blocking design.

## What this placeholder is waiting on

- **POC** [SF-8663](https://healthequity.aha.io/features/SF-8663) - In Progress, due 20 November 2026. Blocking is the POC's **core** question, which makes this the most POC-dependent of the three build features. Its findings sections are still unfilled.
- **Spike** [SF-8983](https://healthequity.aha.io/features/SF-8983) - a declared dependency, and documentation-only. It produced a vendor shortlist, not a verified capability.
- **Security, Data Governance and Legal gate.** Routing Case attachment content through a third-party service needs BAA/DPA, data-residency and processing-terms review against HIPAA and SOC 2 obligations **before any connection is made**, including in a sandbox.
- **Approved exception list** - the Fraud and DIS cases that must be allowed through.

**The input lands after the output is due.** The POC is due **20 November**; these requirements are targeted for **19 November**. If the POC findings are not in by then, write the requirement as **conditional on blocking being proven**, with the post-storage fallback stated, rather than holding the document. Sprint 14 opens 23 November.

## Two design tensions to resolve, not paper over

1. **A false positive here stops a teammate working, in real time.** Unlike purge, this control is user-facing and synchronous. Worse, Fraud and DIS need to attach exactly the documents most likely to trip a PHI detector - claims forms and medical documentation. The exception model is therefore not a nice-to-have on this feature; it is the thing that decides whether the control is usable at all. Per-queue or per-case-type rule scoping is listed in [SF-8663-1](https://healthequity.aha.io/requirements/SF-8663-1) as **unverified and needing a vendor call**.
2. **Email-to-Case breaks the stated acceptance criterion.** The PRD requires that "the user receives a clear message indicating PHI/PII detection." That works for a UI upload. For Email-to-Case the attachment arrives server-side with no interactive session, so blocking means rejecting or stripping, and any feedback is an email reply or nothing at all. **Decide per ingestion path** - UI upload, Email-to-Case, API insert, Live Chat - what "blocked" means and what feedback is possible, rather than writing one rule for all of them.

## Scope boundary

[SF-8984](https://healthequity.aha.io/features/SF-8984) also carries "automated blocking of attachments at upload" as an optional item. **It should come out of [SF-8984](https://healthequity.aha.io/features/SF-8984) and live only here**, so one feature owns pre-storage blocking. Proposed split across the epic: [SF-7762](https://healthequity.aha.io/features/SF-7762) remediates data already there, [SF-8984](https://healthequity.aha.io/features/SF-8984) is ongoing automated enforcement, [SF-8985](https://healthequity.aha.io/features/SF-8985) is prevention at intake. **Confirm with the PO before writing.**

## What will replace this

- **Blocking mechanism** - what intercepts the upload, at what point in the save, and what the user or sender sees, per ingestion path.
- **Detection scope** - which file types are scanned, whether OCR is in play for scanned PDFs and images, and what happens to a file type that cannot be scanned (fail open or fail closed - a policy decision, not a technical one).
- **Exception model** - how a Fraud or DIS exception is configured, recognised at upload time, expired, and audited.
- **User messaging** - the actual wording, which must not itself restate the sensitive content it detected.
- **Audit record** - what is logged when an upload is blocked and when an exception lets one through.
- **Functional requirements and QA checks**, including: a clean file uploads normally, a seeded test file is blocked, an exception-queue upload succeeds, an unscannable file behaves per the agreed policy, and a **measured** false-positive rate on a control set rather than an asserted one.

## Remaining unknowns

1. **Can blocking be scoped per queue or case type?** Unverified. Without it, the Fraud and DIS exception model has no mechanism.
2. **Real detection accuracy and false-positive rate** against HealthEquity's actual attachment types. The vendor cites accuracy generically, not against our data.
3. **Which ingestion paths are in scope.** The POC's bar is at least one primary path; this feature implies all of them.
4. **Fail open or fail closed** when the scanner is unavailable or the file cannot be read.
5. **Data residency and processing terms** for third-party scanning of Case attachments, against HIPAA and SOC 2.
6. **Pricing** - quote-based, not published.
7. **Only one vendor was assessed.** No competing Salesforce DLP vendors were evaluated in the Spike.
8. **Breakage survey.** Listed as a dependency on the feature, scoped to nobody. It matters most here, because this control can stop work rather than just alter data.
9. **No estimates recorded** - Dev, QA and BA are all blank, and Developer and QA are unassigned.

## Done means

Whether pre-storage blocking is achievable is answered on this record; if it is, the mechanism, ingestion-path behaviour, exception model and messaging are documented and approved by Security and Data Governance, with Fraud and DIS confirming the exceptions work for their cases; functional requirements and QA checks are written including a measured false-positive figure; and if it is not achievable, the feature is re-scoped or closed with that stated plainly.

_Placeholder prepared by the SA (Claude-assisted) on 2026-11-09, structured on [SF-8663-1](https://healthequity.aha.io/requirements/SF-8663-1). No member data is recorded here._

## Description / Business Requirement

<!-- Context only when Requirements exist. This is the test source only when "Requirements" above says "None linked." -->

**Overview & Objectives**

| | Guidance | Details |
|---|---|---|
| BLUF | _1-2 liner summary on what we are doing_ | Implement a **preventative control that blocks attachments containing PHI/PII from being uploaded to Case records**. |
| Problem Statement | _Describe what problem we are solving with this feature & the pain points_ | Attachments containing PHI/PII are currently uploaded into Case records without restriction, introducing security, compliance, and audit risk. There is no mechanism to prevent sensitive files from entering Salesforce at the point of upload. This feature introduces **real-time enforcement to stop PHI/PII from being stored in attachments**. |
| Success Criteria (KPIs) | _How will success of this feature be measured?_ | - Attachments containing PHI/PII are **successfully blocked at upload**<br>- Users are **prevented from attaching sensitive files** to Cases<br>- Reduction in PHI/PII exposure via attachments |
| Business Value | _In what ways will this add value to the business? (If feature is part of an epic just copy over from epic)_ | Reduces risk of sensitive data exposure by **preventing PHI/PII from entering the system**, eliminating the need for downstream remediation. |
| Financial Impact | _What is the expected financial benefit of completing this effort? (If feature is part of an epic just copy over from epic)_ | Reduces financial exposure related to data breaches, compliance violations, and remediation costs by stopping sensitive data at intake. |
| In scope | _Describe what deliverables/ changes are in scope for this feature in total_ | - **Block attachment uploads to Case when PHI/PII is detected**<br>- Provide **user feedback when upload is blocked**<br>- Apply **exception handling where explicitly approved** |
| Out of scope | _What's explicitly not part of this feature?_ | - Detection/classification outside of attachment upload context<br>- Redaction/purge of existing data<br>- Historical attachment remediation<br>- Case field (non-attachment) handling |
| Screen Shots | _Relevant screen shots or supporting documentation links_ | |

**Product Requirements** _(if part of epic, pull applicable from epic into feature)_

| Title | User Story | Acceptance Criteria |
|---|---|---|
| **Block Attachments Containing PHI/PII** | As a Privacy Admin, I need the system to **prevent attachments containing PHI/PII from being uploaded to Case records** so that sensitive data does not enter Salesforce. | - Attachment is **scanned at time of upload**<br>- If PHI/PII is detected, upload is **blocked**<br>- Attachment is **not stored on the Case record** |
| **User Feedback on Blocked Uploads** | As an end user, I need to understand **why my attachment was blocked** so that I can take appropriate action. | - User receives **clear message indicating PHI/PII detection**<br>- Message provides **guidance (e.g., remove sensitive data or use approved channel)** |
| **Exception Handling for Approved Use Cases** | As a Privacy Admin, I need approved exceptions (e.g., Fraud workflows) to be **respected during attachment blocking** so that critical business processes can continue. | - Exception scenarios are **configurable and enforced**<br>- Allowed uploads under exception are **tracked/auditable** |

**Current State/Background**

| Question | Answer |
|---|---|
| How is this different from the current state? | Moves from **no preventative control** to **real-time blocking of sensitive attachments at upload**. |
| Which objects are being used for this today? | Case |
| What is the current state? | Attachments containing PHI/PII can be uploaded without restriction; reliance is on user behavior to avoid sensitive data exposure. |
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

- 2026-11-12 — Namrata Singhal: feature may become WNI depending on the POC in the current sprint; ETA for confirmation 11/18.

## QA Tracking

- [x] Feature pulled from Aha!
- [ ] Test cases generated (source: Requirements / Description)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
