# SF-9486 — Create Contracts Cases automatically on a net new Partner MSA record

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-9486 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | In Progress |
| POD | POD Team 4 (Sales Cloud, CPQ and CLM) |
| QA owner | Pooja Krishna |
| Dev owner | Manju Thomas |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-9486 |

## Requirements

### SF-9486-1 — Outcome of spike - Determine if failure to create case was a one-off or a legitimate issue requiring a fix

Additional conversation with Lilia (legal) now indicates new development needed, but will confirm with further investigation: [two image attachments omitted]

### SF-9486-2 — SA Requirement template

Solution Architect Delivery Template

**SF-9486 – Create Contracts Cases automatically on a net new Partner MSA record**

# 1. Feature Overview

**Feature Name:** Create Contracts Cases automatically on a net new Partner MSA record

**Aha!:** SF-9486 (https://healthequity.aha.io/features/SF-9486)

**Product Owner:** Bella Crawford

**Solution Architect:** LeighAnn Mountcastle

**Related Systems:** Salesforce Sales Cloud, CPQ and CLM (Apttus Agreement object Apttus\_\_APTS\_Agreement\_\_c, Case). POD Team 4.

**Business Stakeholder:** Lilia Bucur (Contracting, Business SME). Additional input from John Kim and Pooja Krishna (non-standard MSA case testing). Lisa C’s activation team is affected.

**Problem Statement:** When a net new Partner MSA reaches Approved Request, no case is created in the Contract Team (Legal) queue. Legal therefore doesn’t know to review the MSA and move it to Fully Signed, which is the handoff to the Contract Deal Desk team for activation. This delays activation, and an MSA can be missed entirely. The approval email says a case will be created automatically, so the record looks handled when it isn’t. Today the activation team works around this by manually monitoring for these MSAs (likely via a report or partner manager communication). That workaround is undocumented and unowned.

**Research (SF-N-1076) found the cause**: the CreateLegaCases logic has no Partner MSA distinction. The gate that decides which agreements reach it is in ApttusAgreementTriggerHandler.afterUpdate(), and net new Partner MSAs don’t pass it. LeighAnn reproduced the gap in staging, and three previously activated MSAs had no case.

**Expected Outcomes:** Every net new Partner MSA that reaches Approved Request automatically gets one case in the Contract Team (Legal) queue, linked to the agreement. The manual monitoring workaround is retired, and the approval email statement becomes accurate.

**Success Metrics (OKRs/KPIs):**

- Zero approved net new Partner MSAs without an associated case after release.
- Exactly one case per qualifying MSA (no duplicates, including non-standard MSAs that already generate cases).
- Activation team’s manual monitoring retired. Baseline volume of missed MSAs and hours saved are [unknown] and should be sized before build.

**Create Dashboard/Query to track performance in first month (suggested, not required):**

- Report of MSA agreements (Partner account) at Approved Request or later with no related case.
- Legal queue case report filtered to the new case source, showing age to Fully Signed.

# 2. Solution Summary

**Proposed Solution Approach:** Add one entry condition to ApttusAgreementTriggerHandler.afterUpdate() so net new MSAs tied to a Partner account are passed to the existing CreateLegaCases method. That method already creates the case and assigns it to the Contract Team (Legal) queue.

The condition is:

- MSA record type
- Apttus\_\_Status\_\_c changing to Approved Request (new ≠ old)
- Agreement\_Type\_\_c = New
- Related Account is a Partner account record type

Per the research note, collect candidate agreement and account IDs inside the loop, then query Account once outside the loop to filter to Partner record type. This matches how beforeUpdate IM assignment already works.

**Key Design Decisions:**

- Extend existing logic rather than build a new flow or trigger (matches the assumption that non-standard MSA logic can be extended).
- The discriminator is **Partner account + Agreement Type = New**.
- Scope is limited to net new Partner MSAs.
- Reuse CreateLegaCases case defaults (record type, subject, priority, origin) instead of defining new ones.
- The Agentforce Coworker snippet in SF-N-1076 is a starting point only. The Developer determines the final implementation.

**Solution Classification (Config / Integration / Dev / Hybrid):** Dev. Apex trigger handler change with test class updates. No new objects or fields.

**Execution Path (SA vs Developer):** SA (LeighAnn Mountcastle) owns design and acceptance criteria. Developer (Manju Thomas) builds. QA: Pooja Krishna.

# 3. User Experience & Wireframes

**User Personas / Roles:** Contract Team (Legal) queue members; Contract Deal Desk/activation team (Lisa C’s team); partner managers and approval email recipients.

**Wireframes / Mockups Link:** N/A. No UI change.

**User Journey Flow:** Partner MSA is created and approved (Approved Request) → case is created automatically in the Contract Team (Legal) queue → Legal reviews and moves the MSA to Fully Signed → Contract Deal Desk activates.

**Data Model/Schema Design (Data Cloud/Data Bricks):** N/A.

# 4. Process Design

**Current State:**

1. A net new Partner MSA is created manually (record number ends in .0).
2. Approval moves status to Approved Request, and the approval email says a case will be created.
3. No case is created, because the record doesn’t pass the afterUpdate() entry criteria.
4. The activation team catches it manually, or it is missed.

Non-standard MSAs already generate cases (confirmed by John Kim and Pooja Krishna).

**Future State Process Flow:** On the Approved Request transition, a net new Partner MSA passes the new criteria and CreateLegaCases creates one case assigned to the Contract Team (Legal) queue and linked to the agreement. The approval email is unchanged and now accurate. The manual monitoring step is retired after post-release validation.

**Automation Components:** ApttusAgreementTriggerHandler.afterUpdate() (modify); CreateLegaCases (reuse, verify duplicate handling); associated Apex test class.

**Trigger Conditions:** Agreement update where status changes to Approved Request, and the record is an MSA with Agreement Type = New and a Partner account.

**Business Rules:**

- Fire only on the status transition (old ≠ Approved Request, new = Approved Request) so re-saves don’t create more cases.
- No case for Client/Enterprise MSAs under this feature.
- No duplicate case where one already exists for the same agreement.

# 4A. Functional Requirements & Acceptance Criteria

| **ID** | **Functional Requirement** | **Acceptance Criteria** |
|---|---|---|
| FR-1 | Create a case for a net new Partner MSA at Approved Request | Given an MSA with Agreement Type = New on a Partner account, when status changes to Approved Request, then one case is created, assigned to the Contract Team (Legal) queue and linked to the agreement. |
| FR-2 | ~~Fire regardless of origination~~ | ~~Given a Partner MSA is created, when it reaches Approved Request, then a case is created in both situations.~~ |
| FR-3 | ~~Exclude non-Partner MSAs~~ | ~~Given an MSA on a non-Partner account, when it reaches Approved Request, then behavior is unchanged from today.~~ |
| FR-4 | Preserve existing behavior | Given a non-standard MSA or MSA Amendment that generates a case today, when it reaches Approved Request, then exactly one case is created. |
| FR-5 | No duplicates on re-save | Given a Partner MSA already at Approved Request, when it is saved again without a status transition, then no additional case is created. |
| FR-6 | Case defaults | Given a case created by this logic, when reviewed, then record type, subject, priority and origin match the existing CreateLegaCases output. |
| FR-7 | ~~Bulk safety~~ | ~~Given a bulk update of 200 qualifying agreements, when processed, then all cases are created with no governor limit errors (no SOQL inside loops).~~ ~~**_NOTE_**: this should be extremely rare, likely NEVER~~ |
| FR-8 | Approval email unchanged | Given the change is deployed, when the approval email fires, then its content is unchanged and the case it references exists. |
| FR-9 | Deployment | Given validation in a sandbox, when QA completes FR-1 to FR-8, then the change is deployed to production and a smoke test passes. |

# 5. Data Model & Data Design

**Platform:** Salesforce (Sales Cloud, CPQ and CLM).

**Other Applications:** Aha! (tracking); deployment pipeline (confirm Gearset).

**Salesforce Objects:** Apttus\_\_APTS\_Agreement\_\_c, Account (record type filter), Case, Group (queue).

**Salesforce Profiles:** None.

**Field-Level Security/Validations:** No new fields. Confirm Partner Account record type Id and the Agreement\_Type\_\_c picklist value “New” in each org.

**Data Governance Considerations:** Partner contract metadata only. No PHI, PII or payment data. Confirm with Legal that no in-scope agreement fields are confidential commercial terms.

**Page Layout Updates/Permission Sets:** None.

# 6. Integration Design (Low/No Code)

**Integration Overview:** None. Internal Salesforce Apex change.

**Integration Type:** N/A

**Integration Flow:** N/A

**Data Mapping:** N/A

**Error Handling & Monitoring:** Use the first-month report (section 1) to detect any approved Partner MSA without a case.

**Integration Ownership:** Salesforce team, POD Team 4 (Sales Cloud, CPQ and CLM).

# 7. AI-Assisted Solution Components

**AI Application Usage in Design:** The solution has no AI component (AI-centric solution approved: No). Agentforce Coworker was used in research (SF-N-1076) to suggest candidate trigger logic, which is a reference only. This template was drafted by Claude from the Aha! feature, requirement, comments and research note.

**Suggested Prompts:** “Summarize Aha! feature [ID] into the SA Delivery Template format”; “List open questions and conflicts across feature [ID], its comments and its research note.”

# 8. Solution Design Code / Technical Artifacts

**Code Artifacts:** Modified ApttusAgreementTriggerHandler.afterUpdate(); updated Apex test class(es) covering FR-1 to FR-7. Candidate logic is in SF-N-1076.

**Repository / Location:** [TBD. Confirm repo and deployment pipeline with Developer.]

**Reusable Components:** CreateLegaCases; the existing collect-then-query pattern from beforeUpdate IM assignment.

# 10. Prototype / POC

**Prototype/POC Details:** Staging reproduction by LeighAnn confirmed no case at Approved status. Sandbox build and test is pending.

**Prototype Description:** Implement the new condition in a sandbox, then run the FR-1 to FR-8 scenarios.

**Clickable Prototype Link:** N/A

**Validation Outcomes:** Gap reproduced in staging; three production MSAs activated without a case; code-level cause identified in research. Fix not yet validated.

# 11. User Story Readiness

**Dependent User Stories:** Requirement SF-9486-1 (spike outcome, currently Backlog). Linked idea SF-I-217 (Planned). Research note SF-N-1076.

**Acceptance Criteria:** See section 4A (FR-1 to FR-9).

**Definition of Ready Checklist:**

☒ Business requirements template completed (Bella Crawford)

☒ Gap reproduced in staging

☒ Technical cause identified (SF-N-1076)

☐ Confirm whether CreateLegaCases already prevents duplicates

☐ Reconcile sprint and release date

☐ SA estimate entered (BA 3, Dev 3, QA 3 already in Aha!)

# 12. Testing Strategy

**Test Approach:** Sandbox unit and functional testing, regression of existing MSA case creation, then a production smoke test. Use test or de-identified agreements.

**Test Scenarios:**

1. Net new Partner MSA (Type = New) moved to Approved Request → one case in the Legal queue, linked (FR-1).
2. Manually created (.0) net new Partner MSAs create a case (FR-2).
3. MSA on a non-Partner account → behavior unchanged (FR-3).
4. Non-standard MSA and MSA Amendment → behavior unchanged, exactly one case (FR-4).
5. Re-save of an Approved Request Partner MSA → no second case (FR-5).
6. Case field defaults match existing output (FR-6).
7. ~~Bulk update of 200 agreements → no governor limit errors (FR-7).~~ ~~_Questionable if we need to test this, as the scenario would likely never occur_~~
8. Approval email unchanged and the case exists (FR-8).
9. Regression testing - confirm cases are still created for non-standard client account MSAs and any MSA amendments. (_see #3 and 5 above_)

# 13. Change Management

**Knowledge Article Required:** Recommended. Notify the Contract Team (Legal) and activation team that Partner MSAs now generate cases and the manual monitoring can stop.

**Documentation Location:** TBD. Confirm with Product Owner.

**Documentation Summary:** Net new Partner MSAs now generate a Contract Team (Legal) case at Approved Request. Legal moves the MSA to Fully Signed to hand off to the Contract Deal Desk for activation.

# 14. Risks, Dependencies, Assumptions

**Risks:**

- Duplicate cases if another path already creates cases for some Partner MSAs.
- Changes to the agreement trigger handler affect all agreement updates, so regression coverage matters.

**Mitigation Plans:**

- Add the duplicate guard and re-save test (FR-4, FR-5).
- Narrow entry criteria (status transition, MSA record type, Type = New, Partner account) and run the full regression scenarios.

**Dependencies:**

- N/A

**Assumptions:**

- Existing logic can be extended rather than rebuilt.
- Case ownership is the existing Contract Team (Legal) queue.
- No sharing or security changes are needed for Legal.
- Out of scope: retroactive cases for MSA <MSA record number> and the three historical MSAs (handle operationally), changes to the approval workflow or email, and non-MSA agreement types.

# 15. Solution Review & Approval

**Review Stakeholders:** Bella Crawford (Product Owner), Lilia Bucur (Business SME), LeighAnn Mountcastle (SA), Manju Thomas (Developer), Pooja Krishna (QA); Lisa C’s activation team (informed).

**Approval Status:** Pending review (Aha! status: Ready for SA).

**SA Estimate:** TBD (not tracked as a separate field in Aha!).

**Dev Estimate:** 3 (per Aha! custom field)

**QA Estimate:** 3 (per Aha! custom field; BA estimate also 3)

## Description / Business Requirement

**Business Requirements Template**

**For Product Owners → Solution Architects Handoff**

**Story / Epic Title:** Create Contracts Cases automatically on a net new Partner MSA record
**Story ID (Aha! Feature Number):** [SF-9486](https://healthequity.aha.io/features/SF-9486)

**Business Area:** Legal / Contracting (SteerCo Group: Legal & Contracting)

**Business SME's:** Lilia Bucur (Contracting). Additional input from John Kim and Pooja Krishna on non-standard MSA case behavior; Lisa C's activation team as the group currently absorbing the manual workaround.

**Product Owner:** Bella Crawford

**Date:** 10/9/2026
**Target Release / Sprint:** 2026 Sprint 14 (11/23/2026 – 12/11/2026). Note: the Release Date field on the record reads 10/29/2026 — these two conflict and should be reconciled before handoff.

**Is AI-centric Solution approved?** No

**Platform(s):** Salesforce — Sales Cloud, CPQ and CLM (Apttus **APTS\_Agreement** c, Case). POD Team 4.

**Are there dependencies on other project(s), Features or Business Teams:**

- Originating idea [SF-I-217](https://healthequity.aha.io/ideas/SF-I-217) ("Contracts Case was not created automatically on a net new MSA record") is linked as research.
- Lisa C's activation team currently handles these records manually and will be affected by the change.
- No in-flight project or release dependencies known.

**1. Business Context**

**Problem statement:** Partner MSA records that are created net new (manually, record number ending in .0) do not generate a Contracts case to the Contract Team (Legal) queue when they reach Approved Request status. LeighAnn Mountcastle confirmed this is a gap in the case creation automation rather than a one-off glitch: she identified three previously activated MSAs with no case created, and reproduced the behavior in staging where an MSA reaching Approved status produced no case. Compounding the gap, the approval email tells the recipient that no action is needed because a case will be created automatically — so the record looks handled when it isn't. Why now: the activation team has been silently absorbing this by manually monitoring for these MSAs, most likely off a report or direct communication with partner managers, which is undocumented, unowned, and easy to drop.

**Business objective / success metric:** Every net new partner MSA that reaches Approved status generates a Contracts case in the Legal queue automatically, eliminating the manual monitoring workaround and closing the gap between what the approval email promises and what the system does. Target metric: zero approved net new partner MSAs without an associated case post-release. Current baseline volume of missed records: [unknown]. Hours saved by the activation team: [unknown].

**Requesting stakeholder(s) / sponsor:** Lilia Bucur, Legal/Contracting. Raised via idea [SF-I-217](https://healthequity.aha.io/ideas/SF-I-217) after MSA <MSA record number> was approved 4/17 with no case created.

**Priority / urgency:** Internal efficiency and process-integrity risk. Risk field is Green (on track); Business Impact Theme is Platform Stability. No regulatory or contractual deadline identified. Primary urgency driver is that approved MSAs can fall through with no owner or follow-up.

**2. Users & Use Case**

**Primary user(s) of this feature:** Contract Team (Legal) queue members; the activation team (Lisa C's team) currently performing the manual monitoring; partner managers and anyone who receives the MSA approval notification.

**User story:** As a Contract Team (Legal) teammate, I want a case to be created automatically when a net new partner MSA is approved, so that the record has a clear owner and work item instead of relying on someone noticing it manually.

**Current-state workflow:**

1. A net new partner MSA record is created manually in Salesforce (record number ends in .0).
2. The record is routed for approval and the status changes to Approved Request.
3. The approval email fires and tells the recipient no action is needed — a case will be created automatically.
4. No case is created. The automation does not cover net new / manually created MSA records.
5. The activation team identifies the MSA through manual monitoring — likely a report or direct communication with partner managers — and activates it outside of any case. Records not caught this way have no owner and no follow-up.

Non-standard MSAs already generate cases correctly, per John Kim and Pooja Krishna's testing. For a brand-new client, the client MSA is created automatically when the first order agreement is activated.

**Desired future-state workflow:**

1. A net new partner MSA record is created.
2. The record is approved; status changes to Approved Request.
3. Automation evaluates the record and creates a Contracts case assigned to the Contract Team (Legal) queue, regardless of whether the MSA originated manually or system-generated.
4. The approval email statement ("a case will be created") is now accurate.
5. Legal works the case to completion; the manual monitoring step is retired.

**Frequency & volume:** [unknown] — number of net new partner MSAs approved per month has not been quantified. Three historical examples were supplied by LeighAnn as evidence; the full population size should be sized from a report on approved MSAs without a related case before build.

**3. Functional Requirements**

| # | Requirement | Priority (Must/Should/Could) | Notes |
|---|---|---|---|
| 1 | When a net new partner MSA record reaches Approved Request status, the system creates a Contracts case assigned to the Contract Team (Legal) queue | Must | Core gap confirmed in staging by LeighAnn |
| 2 | Case creation must fire regardless of how the MSA record originated (manually created / .0 record number vs. system-generated) | Must | Record origination is the suspected discriminator in the current logic |
| 3 | The case must be linked to the originating MSA/Agreement record | Must | So Legal can work from the case back to the agreement |
| 4 | Confirm and document whether standard MSAs should generate a case, or only non-standard | Must | Open question — see Section 8; drives the entry criteria for requirement 1 |
| 5 | Do not create duplicate cases where one already exists for the same MSA | Should | Non-standard MSAs already generate cases; guard against double-creation |
| 6 | Define case field defaults (record type, subject, priority, origin) for the new case | Should | Values to be confirmed with Lilia Bucur — [unknown] |

**Business rules / logic:** Trigger point is MSA status transition to Approved Request. The current rule appears scoped so that manually created net new MSA records are excluded; that exclusion needs to be removed or replaced with correct criteria. Whether standard-terms MSAs are in or out of the trigger condition is unresolved (Section 8).

**Inputs required:** MSA/Agreement record (Apttus **APTS\_Agreement** c), its approval status transition, record origination type, and agreement type (standard vs. non-standard).

**Outputs / deliverables:** A Contracts case in the Contract Team (Legal) queue, linked to the MSA record. Existing approval email notification is unchanged.

**4. Data Considerations**

**Data elements involved:** Agreement/contract record fields (record number, agreement type, approval status, related account/partner), and case fields (queue/owner, subject, record type, related agreement). Partner and contract data only.

**Data sensitivity:** No. No PHI, PII, or payment data identified — this is partner contract metadata. Confirm with Legal if any agreement fields in scope are considered confidential commercial terms.

**Data sources / systems of record:** Salesforce (Apttus CLM Agreement object; Case object).

**Retention / reporting needs:** None identified. No regulatory reporting tie-ins (no 1099-SA, 5498-SA, or W-2 Box 12 impact). If the activation team's manual monitoring report is retired, note it so reporting owners are aware — report name [unknown].

**5. Integration & Dependencies**

**Upstream/downstream systems affected:** Apttus CLM approval process, the existing MSA approval email notification, and any Flow or automation currently creating cases for non-standard MSAs. Any report or list view the activation team uses to monitor for uncased MSAs.

**Known dependencies:** Linked idea [SF-I-217](https://healthequity.aha.io/ideas/SF-I-217). Coordination with Lisa C's activation team before the manual process is retired.

**Third-party/vendor involvement:** Apttus/Conga CLM is the managed package involved; no external partner system changes expected.

**6. Business Acceptance Criteria**

- Given a net new partner MSA record created manually (record number ending in .0), when its status changes to Approved Request, then a Contracts case is created and assigned to the Contract Team (Legal) queue and is linked to that MSA record.
- Given a system-generated MSA record, when its status changes to Approved Request, then existing case creation behavior is unchanged and no duplicate case is created.
- Given a non-standard MSA that already generates a case today, when this change is deployed, then exactly one case is still created.
- Given an MSA for which a case has been created, when the approver receives the automated approval email stating a case will be created, then that statement is accurate.
- Given the change is live in Production, when the Contracting team reviews newly approved net new MSAs, then they confirm each has an associated case without manual intervention.

_Technical Solution Acceptance Criteria to be added by the Solution Architect (LeighAnn Mountcastle)._

**7. Scope Boundaries**

**In scope**

- Automation change so that net new partner MSA records create a Contracts case to the Legal queue on approval
- Case linkage to the originating MSA and duplicate prevention
- Confirmation of the standard vs. non-standard MSA entry condition

**Out of scope**

- Changes to the broader MSA approval workflow itself
- Retroactive case creation for MSA <MSA record number> or the three historical examples — handle operationally
- Updates to the approval email notification template or content
- Agreement record types other than MSA
- Changes to who can see or edit agreement or case data

**8. Assumptions & Open Questions**

**Assumptions**

- The non-standard MSA case creation logic can be extended rather than rebuilt.
- Case ownership for net new partner MSAs is the same Contract Team (Legal) queue used today.
- The activation team's manual monitoring can be retired once the automation is live.
- No security model or sharing changes are needed for Legal to work these cases.

**Open questions**

- Should contracts cases be created for standard MSAs as well as non-standard MSAs, and if yes, what action is Legal expected to take on a standard-terms case? LeighAnn raised this on 9/21: for a brand-new client the MSA is auto-created when the first order agreement is activated, and if it uses all standard terms there is nothing for Legal to redline. This needs an answer from Lilia Bucur before build, as it defines the trigger condition.
- What exactly does the activation team monitor today (report, list view, or partner manager communication), and who owns retiring it?
- What are the correct case field defaults (record type, subject, priority, origin)? [unknown]
- Should the three historical uncased MSAs be reconciled, and by whom?

**9. Supporting Materials**

- [ ] Persona Journey Map attached — not applicable
- [ ] Process flow diagram attached — not attached
- [x] Sample data / field mapping attached (de-identified) — three production MSA record links and one staging test record provided in LeighAnn's 9/21 comment; approval email attached to the record (<attachment name omitted>)
- [x] Related stories/epics linked — idea [SF-I-217](https://healthequity.aha.io/ideas/SF-I-217) linked as research
- [ ] Compliance or legal review status noted — not required; Legal is the requesting business area, not a reviewer here

---

**Previous Template prior to LeighAnn's latest updates - leaving below for context only**

**Overview & Objectives**

| | **Guidance** | **Details** |
|---|---|---|
| BLUF | _1-2 liner summary on what we are doing_ | Investigate why MSA record <MSA record number> (a manually created net-new record) failed to auto-generate a Legal queue case upon approval, despite triggering an automated email telling the user a case would be created. Determine if this is a logic gap, a system glitch, or both — and define the fix or next step. |
| Scope | _List each specific outcome, deliverable or question to be answered from this feature_ | - Investigation of the auto-case-creation logic tied to MSA record approval (status → Approved Request) |
| | | - Analysis of whether record origination (manually created vs. system-generated) affects trigger eligibility |
| | | - Review of the automated email notification logic to determine why it fired when case creation did not |
| | | - Review of the specific record: Agreement <MSA record number> (<agreement name>) |
| | | - Documentation of findings and a recommended next step (fix, training, or process update) |
| Out of scope | _What's explicitly not part of this feature?_ | - Changes to the broader MSA approval workflow — this investigation is scoped to the case auto-creation gap only |
| | | - Retroactive case creation for this specific record (handle operationally outside this spike) |
| | | - Updates to the email notification template or content |
| | | - Any other Agreement record types beyond MSA |
| Problem Statement | _Problem statement, issue we will aim to solve after completing research_ | - MSA record <MSA record number> was manually created (record number ending in .0), approved on 4/17, and did not auto-generate a case to the Contract Team (Legal) queue |
| | | - The automation trigger fired partially — the approval email notification sent successfully — but the case creation step did not execute |
| | | - The user was explicitly told via automated email that no action was needed and a case would be created; that case was never created |
| | | - Without a case, the MSA has no Legal queue work item and is at risk of falling through the cracks with no owner or follow-up |
| | | - Current hypothesis: case auto-creation logic may only be scoped to MSA records originating from a specific source or record type, excluding manually created (net-new) records |
| Screen Shots | _Relevant screen shots or supporting documentation links_ | |

**Dependencies (if applicable)**

n/a

**SME Registry (if applicable)**

| **Group** | **Role** | **Name(s)** |
|---|---|---|
| Contracting | Business SME | Lilia Bucur |

---

**BLUF:** _Investigate Lilia's provided incident to determine if updates need to be made to the logic if a gap exist._

**Scope:** _Investigate the cause of the incident only and provide the solution or next step for a build, training, etc. if needed._

**Notes (optional):** _See below_

---

From Lilia Bucur: Normally, all MSA records, upon approval (status turns to Approved Request), generate a case automatically assigned to the Contract Team (Legal) queue.

However, this MSA record <MSA record number> <Salesforce record link omitted> did not generate automatically a case.

The most likely explanation is that a case wasn't created because the system is not set up to create a case off of a net new MSA record, which was manually created, record number ending in .0.

Please investigate whether this is a system glitch, or whether my assumption above is correct and the process needs to be updated, so that a case is automatically created in this situation.

Reason for investigation and correction: when record was approved on 4/17, the case was not created, however the user received an automated email notification, see attached, telling her that no action is needed and that a case record will automatically be created.

Without a case this record would fall thru the cracks.

## Notable Comments

- 2026-07-22 — Bella Crawford: moved out to Sprint 12; not urgent per business discussion between LeighAnn Mountcastle and Lilia Bucur.
- 2026-09-21 — Bella Crawford: open requirement raised by LeighAnn Mountcastle: should contracts cases be created for standard MSAs as well as non-standard MSAs, and if yes, what action is Legal expected to take; suggests clarifying the requirement before treating it as a build.
- 2026-09-21 — LeighAnn Mountcastle: confirms a gap in case creation automation for net new partner MSA records; activation team has been monitoring and activating these manually; three past MSAs were activated without a case (production links omitted) and a staging test confirmed no case at Approved status; a new enhancement/build is needed.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
