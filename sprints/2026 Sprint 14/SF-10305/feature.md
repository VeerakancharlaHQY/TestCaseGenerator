# SF-10305 — QA Only: Batch 5 IAM Profile Work (Operations, Cobra Operations)

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10305 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Grooming Complete |
| POD | POD Team 5 (Billing & Fraud Ops) |
| QA owner | Hemanth Kumar |
| Dev owner | Hemanth Kumar |
| Tags | QA only |
| Aha! link | https://healthequity.aha.io/features/SF-10305 |

## Requirements

### SF-10305-1 — Placeholder for Requirements - QA Findings & Recommendation (Batch 5 Operations / COBRA Operations)

**Placeholder.** The SA QA record is not written yet. Target to complete: **19 November 2026** , ahead of Sprint 14 (11/23 - 12/11/2026). Tracked by the to-do on this feature. Structure follows the Batch 4 equivalent, [SF-10301-1](https://healthequity.aha.io/requirements/SF-10301-1) - which is what open question 1 on this feature asks for.

**Aha! Feature ID:** [SF-10305](https://healthequity.aha.io/features/SF-10305) (QA Only; epic Profile Work for IAM Team - FY27)  
**Solution Architect:** Eric Boie  
**Product Owner:** David Hunsaker  
**QA:** Hemanth Kumar  
**Build:** [SF-9648](https://healthequity.aha.io/features/SF-9648) | **Spike:** [SF-9647](https://healthequity.aha.io/features/SF-9647) | **UAT:** [SF-10306](https://healthequity.aha.io/features/SF-10306) | **Warranty:** [SF-9649](https://healthequity.aha.io/features/SF-9649)

##### The question (restated)

Does the Batch 5 build match the approved design well enough to clear business UAT - with the read-only floor genuinely read-only, COBRA product support still working for the COBRA Operations cohort and for nobody else, inherited over-grants removed, sensitive-data grants preserved, and every before/after access delta explained?

##### Reconcile three sources before writing a single check

**QA currently has three different pictures of the target state, and they disagree.** A QA plan written against the wrong one produces false defects and wastes Hemanth's time.

| **Source** | **What it says about Batch 5 group structure** |
|---|---|
| This feature's PRD (dated 11/03) | A COBRA Operations add-on group carrying `COBRA\_Read`, `COBRA\_Operations\_Core` and the 6 reuse COBRA permission sets |
| Spike response [SF-9647-1](https://healthequity.aha.io/requirements/SF-9647-1) | Shared `Operations\_Core` floor plus five sub-team add-ons; three net-new permission sets |
| The R5 decision walk-through (11/02 and 11/05) | COBRA sets **folded into the job PSGs** , Knowledge handled via add-on PSGs, a `POP\_Leader` package - and standardised job packages generally |

The R5 decisions are the most recent and supersede the other two, but they are **not yet in the Decision Log or the R5 walkthrough HTML**. Writing them up is a prerequisite for this QA record, not a parallel task. The PRD's open question 6 (two net-new sets or three) dissolves once this is settled.

##### What this placeholder is waiting on

- **Spike** [SF-9647](https://healthequity.aha.io/features/SF-9647) **closure and the Build Spec.** The PRD said the spike would close "today or tomorrow" as of 11/03; it is still In Progress. QA has no stable document to verify against until it closes.
- **Decision Log section for Batch 5** - still not allocated. M and N are in use. The D1-D23 and R5-Q/R5-U decisions need a home before QA can cite them.
- **Build** [SF-9648](https://healthequity.aha.io/features/SF-9648) **completion** in Sprint 13, which ends **20 November** - the day after this record is due.
- **Commuter scope.** Still undefined; interviews pending the leader's approval. Decide whether Commuter is in Batch 5 QA or deferred.

**This record is due before the thing it describes exists.** Target 19 November; the build finishes 20 November and the spike has already slipped. Write the **approach and the checks** by the 19th against the approved design, and leave the results sections empty until QA actually runs from 23 November. Do not wait for the build to write the plan.

##### The five passes to be written out

1. **Build verification** - configuration against the design: group names and status, the read-only floor carrying no create, edit or delete, no permission set sharing its group's API name, `Client\_Operations\_Core` not added to any Operations group, record-type availability on the base.
2. **Assignment and migration** - users on the Client Operations base and off legacy RMU-COBRA and Management, correct groups per the job-to-package map, no direct permission set assignments outside documented exceptions.
3. **Positive functional testing** per sub-team, with COBRA support (record types and the rate object) as the load-bearing case.
4. **Negative, least-privilege and separation-of-duties testing.** This pass carries the most weight: core-only users can create nothing; a user without an add-on is blocked from its capability; only the COBRA Operations cohort gets COBRA capability and **not** the rest of the 223 RMU-COBRA users; POP account write is limited to the four users reporting to Kendall Sheets.
5. **Regression, platform checks and access comparison** - the before/after effective-access comparison with every delta classified as intended strip, intended add, or unexplained, and unexplained driven to zero.

##### Two checks that must be written as inverted tests

1. **Sensitive and encrypted-field grants must still be present.** Writing this as a strip check would hide a regression rather than catch one. Same trap flagged on Batch 4 as L5.
2. ` **External\_Non\_DIS\_user** ` **must NOT have been stripped** for any user who creates DIS cases. The Apex matches on permission-set _name_, so a PSG assignment does not satisfy it. The programme-wide removal analysis wrongly marks this set as a confirmed strip across 636 users, which makes it the single most likely build defect in this batch.

##### Remaining unknowns

1. **Elevated-access dispositions.** The PRD lists these as open, but the R5 walk-through already decided Verification Bypass and Read Encrypted placement into the Claims, Card and COBRA add-ons. **Confirm which stands** , then QA verifies the decided outcome rather than re-litigating it.
2. **Target org.** The PRD assumes R1 is complete in the QA instance. Confirm before QA starts - this was a punch-list problem in R1.
3. **Developer.** The Aha field says Shivam Mishra; the build developer is Sandhya Sambasivan.
4. **Card Ops batch ownership** - R4 or R5. Leans R5, still unconfirmed.
5. **Open design items from the spike** that route to the SA and PO rather than being logged as defects: COBRA CPQ write, Claims Knowledge authoring, case reopen policy, Transfer Records on Card Ops.
6. **Release field** shows the "Ready for Planning" parking lot while Target Sprint is 14.

##### Done means

The QA approach and checks are documented on this record against the final Build Spec and Decision Log; the five passes are executed with results recorded; every access delta is classified and none is unexplained; no Sev1 or Sev2 access defect remains open; design questions are routed to the SA and PO rather than logged as defects; and the record states plainly whether UAT ([SF-10306](https://healthequity.aha.io/features/SF-10306)) may start.

_Placeholder prepared by the SA (Claude-assisted) on 2026-11-09. QA uses test or de-identified users only - no production member data._

## Description / Business Requirement

#### Business Requirements Template

_For Product Owners → Solution Architects Handoff_

**Story / Epic Title:** QA Only: Batch 5 IAM Profile Work (Operations, Cobra Operations)

**Story ID (Aha! Feature Number):** [SF-10305](https://healthequity.aha.io/features/SF-10305) (Epic: [SF-E-840](https://healthequity.aha.io/epics/SF-E-840) Profile Work for IAM Team – FY27). Related: Spike [SF-9647](https://healthequity.aha.io/features/SF-9647), Build [SF-9648](https://healthequity.aha.io/features/SF-9648), Warranty [SF-9649](https://healthequity.aha.io/features/SF-9649), UAT Only [SF-10306](https://healthequity.aha.io/features/SF-10306).

**Business Area:** Operations / COBRA Operations (COBRA, Commuter, POP, Claims, Card Ops, Program Management)

**Business SME's:** Requirements SMEs and UAT testers are the same 31 people.

- Jeffrey Jensen, Anastasia Lamb, Jeff Reynolds, Julie Potts, Wanda Cabler, Ginger Bell, Ritesh Sharma, Jennifer Singer, Sandu Seyum, Nicole Jackson
- Jasmine Francis, Kendall Sheets, Lisa Lopez, Kenyatta Thomas, Melinda Nelson, Tonya Carr, Linda Thornton, Jina Weis, Cassandra Blake, Jason Howard
- Julie Robotham, Leah Combs, Patricia Deer, Raquel Bergemann, Gail Wynn, Shanita Nelson, Yuriko Rivera, Charles Mills, Rohit Panedka, Russ Jakubowski, Chad Brown
- **Final sign-off:** Charles Mills, Chad Brown, Ginger Bell, Jennifer Singer, Ritesh Sharma, Russ Jakubowski

**Product Owner:** David Hunsaker  
**Solution Architect:** Eric Boie (Technical Architect Approver: Prashant Singh)  
**QA:** Hemanth Kumar  
**Developer / CRM Admin:** Shivam Mishra (per Aha! field; build developer is Sandhya Sambasivan, to confirm)  
**Date:** 11/03/2026  
**Target Release / Sprint:** 2026 Sprint 14 (11/23/2026 – 12/11/2026)  
**Is AI-centric Solution approved?** No. This is a quality-assurance effort on access configuration.  
**Platform(s):** Salesforce. QA is executed in the QA instance (used only by QA and Solution Architects). Business users test later in Staging.

**Dependencies on other projects, features, or business teams:**

- [SF-9648](https://healthequity.aha.io/features/SF-9648) Build: Batch 5 (the build being verified; Sprint 13)
- [SF-9647](https://healthequity.aha.io/features/SF-9647) Spike: Batch 5 (completing today or tomorrow), including the SA's Build Spec
- [SF-10306](https://healthequity.aha.io/features/SF-10306) UAT Only (business acceptance and C-level leader sign-off) and [SF-9649](https://healthequity.aha.io/features/SF-9649) Warranty (downstream)
- Eric Boie's tracker list of users, which is the source for in-scope users
- Shield / Field Encryption + Privacy Center workstream
- Programme-wide External\_Non\_DIS\_user remediation
- R1 completed in the target org (base profile plus the reuse permission-set library)

* * *

##### 1. Business Context

**Problem statement**  
The Batch 5 build moves Operations and COBRA Operations users to the approved IAM access model: a thin read-only Client Operations base plus job-named permission set groups (PSGs). Before business users validate it in UAT, QA must prove that the build matches the approved design.

Specifically, QA must confirm that:

- the read-only floor does not allow create, edit or delete;
- COBRA product support still works for the COBRA Operations cohort, because it lives in COBRA record types and permission sets, not in the profile;
- users outside the COBRA Operations cohort get no COBRA access;
- inherited over-grants were removed (the 17 interviewees held about 14 direct permission sets each);
- existing sensitive-data grants were preserved, not removed;
- no legitimately needed access was lost.

Migrating onto a read-only base would break COBRA support if the capability group and record-type availability don't travel with users. Without QA, over-provisioning or access loss could reach UAT or production.

**Business objective / success metric**  
Verify technical conformance of the Batch 5 build to the approved design and clear it for business UAT.

| Metric | Target |
|---|---|
| Verification passes 1–5 executed with results recorded on this feature | 5 of 5 |
| Create/edit/delete permissions in the read-only floor group | 0 |
| Batch 5 PSGs showing status "Updated" (not Updating or Failed) | All |
| COBRA Operations users able to complete COBRA support work | All in-scope users tested |
| Non-COBRA users on the legacy RMU-COBRA profile receiving COBRA access | 0 |
| Direct permission set assignments outside documented exceptions | 0 |
| Sensitive/encrypted-field grants confirmed preserved | Explicitly confirmed |
| Unexplained deltas in the before/after access comparison | 0 |
| Open Sev1/Sev2 access defects | 0 |
| Open design items routed to SA/PO (not logged as defects) | 100% |

**Requesting stakeholder(s) / sponsor**  
IAM leadership (Bhavesh Parekh, who requested the IAM programme), Operations / COBRA Operations leadership (Ginger Bell, AVP COBRA Ops) and Card Ops (Jennifer Singer), and the Solution Architect (Eric Boie).

**Priority / urgency**

- Internal compliance and efficiency: IAM/SOX auditability and least privilege.
- QA should be substantially green before business UAT begins.
- Part of the FY27 IAM programme (Epic [SF-E-840](https://healthequity.aha.io/epics/SF-E-840)), Batch 5 of 8. No regulatory deadline is documented.

* * *

##### 2. Users & Use Case

**Primary user(s) of this feature**

- **QA analyst** (Hemanth Kumar) executes verification.
- **Solution Architect** (Eric Boie) provides the design, decisions and QA approach.
- **CRM Admin / Developer** fixes build gaps found in QA.
- **Product Owner** reviews disputed strips and routes design questions.
- **Downstream:** Operations / COBRA Operations teammates, IAM, and the SMEs and leaders who perform UAT and sign-off.

**User stories**

- As a **QA analyst** , I want to verify the built Operations access model against the approved design, so that UAT starts on a build that conforms.
- As a **Solution Architect** , I want negative and separation-of-duties testing, so that access leakage is found before release.
- As a **Product Owner** , I want gaps classified as build defects, open design items or intended strips, so that business decisions go to the right place.
- As an **IAM team member** , I want evidence that no unexplained access changes exist, so that the model is auditable.

**Current-state workflow**

- The Build ([SF-9648](https://healthequity.aha.io/features/SF-9648)) is Grooming Complete and waiting on the spike ([SF-9647](https://healthequity.aha.io/features/SF-9647)) and the SA's Build Spec, which Eric Boie will attach when the spike finishes today or tomorrow.
- The proposed model is a shared Operations\_Core read-only floor plus sub-team add-ons (COBRA, Claims, Card Ops, POP, Program Management) and a thin leader delta. It is pending Eric's approval.
- Net-new permission sets identified so far: COBRA\_Read, COBRA\_Operations\_Core and Operations\_Core.
- There is no QA design record from the SA for this batch yet (status: Ready for SA).

**Desired future-state workflow**

1. The SA confirms the QA approach and target org, and that R1 is complete there.
2. **Pass 1 – Build verification:** compare configuration to the design.
3. **Pass 2 – Assignment and migration:** check assignments from Eric's tracker list.
4. **Pass 3 – Positive functional testing** per sub-team.
5. **Pass 4 – Negative, least privilege and SoD testing** (carries the most weight).
6. **Pass 5 – Regression, platform checks and access comparison.**
7. Record results and defects per pass, and classify each gap as a build defect, an open design item, or an intended strip the business may dispute.
8. Review the access comparison with the SA and PO.
9. Record the recommendation, fix blocking items, then clear UAT ([SF-10306](https://healthequity.aha.io/features/SF-10306)) to start.

**Frequency & volume**  
A one-time QA effort for Batch 5. The COBRA Operations cohort is 59 users per the SA analysis (52 COBRA Analysts I/II/III, 5 managers, 2 Tech COBRA Ops; about 56 per the Program Tracker). The full roster across sub-teams comes from Eric's tracker list. QA relies on the population-level before/after comparison, not per-user testing. QA effort is estimated at medium (Aha! QA estimate: 3).

* * *

##### 3. Functional Requirements

_Items below follow the SA's proposed model and the Batch 4 QA approach. Final names and checks are confirmed against the Build Spec._

| # | Requirement | Priority (Must/Should/Could) | Notes |
|---|---|---|---|
| 1 | The Operations read-only floor group has no create, edit or delete object permissions | Must | The load-bearing check. If create-capable access leaked in, separation of duties fails |
| 2 | The Client Operations base is read-only and baseline-only | Must | |
| 3 | All Batch 5 groups exist with approved names and status "Updated": the floor group plus COBRA, Claims, Card Ops, POP and Program Management add-ons, and the leader delta | Must | Names per the Build Spec |
| 4 | The COBRA Operations group carries COBRA\_Read, COBRA\_Operations\_Core and the 6 reuse COBRA permission sets, and Opportunity\_Create\_COBRA\_RM works by role | Must | |
| 5 | COBRA record-type availability is on the Client Operations base, with create gated by validation rule | Must | Without it, COBRA support breaks on the read-only base |
| 6 | No permission set shares its group's API name | Must | Lesson from Batch 4 |
| 7 | Client\_Operations\_Core is not added to any Operations group | Must | Ring-fence, standard for R1–R4 |
| 8 | Ownbackup\_Archive is assigned alongside the core as the default second group | Should | Confirm it applies to this batch; parity with R1–R4 |
| 9 | Users are on the Client Operations base and off the legacy RMU-COBRA and Management profiles, with the correct groups per the job-to-group map | Must | Source list is Eric's tracker. Pass 2 |
| 10 | Only the COBRA Operations cohort receives COBRA capability | Must | The rest of the 223 RMU-COBRA users must not (decision K22) |
| 11 | POP account write is limited to the four users reporting to Kendall Sheets (Danna Leslie, Jean Sorenson, Tawny Ewan, Tressa Patterson) | Must | |
| 12 | No direct permission set assignments remain outside documented exceptions | Must | |
| 13 | Positive functional testing for each sub-team's work, including COBRA support (COBRA record types and rate object) | Must | Pass 3 |
| 14 | Core-only users can create or edit nothing; users without an add-on are blocked from its capability | Must | Pass 4 |
| 15 | Inherited over-grants are removed, and elevated access items (Verification Bypass, Send Email with Case Delete, FlexTrack-MHM User permissions, Checklist\_\_c ViewAll) follow the logged decisions | Must | Decisions pending. QA verifies the outcome once decided |
| 16 | Existing sensitive and encrypted-field grants (COBRA benefit, courier and rate data, member identity data) are still present after migration | Must | Inverted test. A "strip" check here would hide a regression |
| 17 | External\_Non\_DIS\_user has not been stripped for any user who creates DIS cases | Must | Apex matches on permission-set name, so a PSG does not satisfy it |
| 18 | Profile-name and role-name automations still fire (Opportunity\_Creation flow, Can\_Hold\_Cases validation rule) | Must | Regression |
| 19 | No "no page layout assigned" error appears on records covered by read-only access | Must | If it appears, the fix belongs on the profile |
| 20 | Before/after effective-access comparison for the full population, with every delta classified as intended strip, intended add, or unexplained | Must | Unexplained must reach zero |
| 21 | Defects are logged with severity; design questions go to the SA/PO and are not logged as defects | Must | |
| 22 | Results, findings and recommendation are recorded on this feature or its SA requirement record | Must | |

**Business rules / logic**

- **QA vs. UAT boundary:** QA proves the build matches the design and that strips landed. UAT proves remaining access is sufficient for real work. QA does not judge whether a stripped permission was business-necessary; that goes to the PO/UAT as a question.
- **Inverted sensitive-data test:** Sensitive and encrypted data is owned by the Shield/Privacy workstream. Migration preserves existing grants, and QA confirms they are still present.
- Baseline profiles are read-only. Functional access comes through groups, and create/act access is added through add-ons so duties stay separated.
- Access is assigned only through the IAM process, never as a direct permission set.
- CPQ access is read-only across the programme. Any COBRA CPQ write need is an exception requiring a documented decision.
- The External\_Non\_DIS\_user permission set must not be renamed or stripped (4 test classes reference the name).
- C-level leader sign-off for audit happens in UAT ([SF-10306](https://healthequity.aha.io/features/SF-10306)), not in QA. InfoSec/compliance is a separate coordinated workstream, not a gate.
- QA verifies against the final Build Spec and Decision Log. Where the original spike record differs from them, those win.

**Inputs required**

- The SA's Build Spec and supporting documents (Admin Runbook, Migration Assignments, Release Plan), to be attached when the spike closes
- Decision Log entries for Batch 5 (not yet allocated)
- Eric Boie's tracker list as the source for in-scope users
- COBRA Support PSG Spec v2 and the RMU vs. RMU-COBRA profile analysis
- Test users with de-identified or synthetic data in the QA org

**Outputs / deliverables**

- Results per pass, with checks executed and defects raised by severity
- Separation-of-duties results per add-on
- Before/after access comparison with every delta classified
- Confirmation of sensitive-grant preservation
- Recommendation on whether the build conforms and is ready for UAT, plus items to fix first
- Open design items routed to the SA/PO

* * *

##### 4. Data Considerations

_No real member data is included in this document or should be used in QA testing._

**Data elements involved:** Permission set and group definitions, profile and assignment metadata, record-type availability, field-level access, and test user records. Described at the category level only.

**Data sensitivity:**  **Yes.** The access model controls who can see PII/PHI and COBRA rate and benefit data. It is **flagged for security/compliance review** through the separate InfoSec / Shield / Privacy workstream. QA uses test or de-identified users, never production member data.

**Data sources / systems of record:** Salesforce QA org (verification), Production (read-only comparison data), Eric's tracker list, and the Build Spec and Decision Log.

**Retention / reporting needs:** QA results and the before/after access comparison serve as SOX audit evidence. C-level leader sign-off is captured in UAT. IAM has access to the Program Tracker, and Eric provides additional data as it is ready.

* * *

##### 5. Integration & Dependencies

**Upstream/downstream systems affected:**

- IAM provisioning process
- DIS case-sharing logic, the Opportunity\_Creation flow and the Can\_Hold\_Cases validation rule
- Apttus/Conga CPQ package (read-only access)
- OwnBackup (default archive access)

**Known dependencies:**

- [SF-9648](https://healthequity.aha.io/features/SF-9648) build completing in Sprint 13 (ends 11/20), since QA starts 11/23
- Spike closure and the Build Spec from Eric Boie
- Eric's tracker list, which gates assignment checks
- Programme-wide External\_Non\_DIS\_user remediation
- Shield/Privacy coordination on sensitive grants and the Read Encrypted Fields holder review
- Commuter access still being defined (the leader provided documents; interviews pending her approval)
- [SF-10306](https://healthequity.aha.io/features/SF-10306) (UAT Only) and [SF-9649](https://healthequity.aha.io/features/SF-9649) (Warranty) downstream

**Third-party/vendor involvement:** Apttus/Conga and OwnBackup are in the verification scope. No other vendors identified.

* * *

##### 6. Business Acceptance Criteria

1. Given the built read-only floor group, when its object permissions are reviewed, then no create, edit or delete permissions exist.
2. Given the Batch 5 groups, when their status is checked, then all read "Updated" and carry the approved names.
3. Given a COBRA Operations user, when they perform COBRA support work after migration, then they can reach all required COBRA records and functions.
4. Given a user on the legacy RMU-COBRA profile who is outside the COBRA Operations cohort, when their access is reviewed, then they have no COBRA capability.
5. Given one of the four POP users reporting to Kendall Sheets, when they create or edit a POP account, then they can do so.
6. Given a POP user outside that group, when they attempt to create or edit a POP account, then they cannot.
7. Given a Core-only user, when they try to create or edit any record, then they cannot.
8. Given a user without a sub-team add-on, when they try that add-on's capability, then they are blocked.
9. Given each in-scope user after migration, when assignments are compared to Eric's tracker list and the job-to-group map, then the user is on the Client Operations base with the correct groups and no direct permission set assignments outside documented exceptions.
10. Given a user with existing sensitive or encrypted-field grants, when migration is complete, then those grants are still present.
11. Given a user who creates DIS cases, when they save a case after migration, then they keep access to it.
12. Given the profile-name and role-name dependent automations, when they are triggered after migration, then they still fire.
13. Given opening records covered by read-only access, when the page loads, then no "no page layout assigned" error appears.
14. Given the elevated-access decisions (Verification Bypass, Delete grants, Checklist\_\_c ViewAll, FlexTrack-MHM User), when decisions are logged, then the built access matches each decision.
15. Given the full population, when before/after effective access is compared, then every difference is classified and none is unexplained.
16. Given a gap found in QA, when it is logged, then it is classified as a build defect, an open design item, or a disputed strip, and design items go to the SA/PO.
17. Given QA is complete, when results are recorded, then no Sev1 or Sev2 access defects remain open and the recommendation states whether UAT may start.

* * *

##### 7. Scope Boundaries

**In scope**

- Verification Passes 1–5 against the approved design and Build Spec
- Separation-of-duties and least-privilege testing
- Preservation check for sensitive and encrypted-field grants
- Platform regression checks (page-layout gap, automations, External\_Non\_DIS\_user)
- Before/after access comparison, using Eric's tracker list
- Recording results, defects and the recommendation

**Out of scope**

- Business acceptance of sufficiency, SME validation and C-level leader sign-off (UAT, [SF-10306](https://healthequity.aha.io/features/SF-10306))
- Judging whether a stripped permission was business-necessary (routed to the PO/UAT as a question)
- Sensitive-data scoping and the Read Encrypted Fields holder review (Shield/Privacy workstream)
- InfoSec/compliance sign-off (separate workstream)
- External\_Non\_DIS\_user Apex remediation (tracked separately)
- Build and configuration work ([SF-9648](https://healthequity.aha.io/features/SF-9648)) and Warranty ([SF-9649](https://healthequity.aha.io/features/SF-9649))

* * *

##### 8. Assumptions & Open Questions

**Assumptions**

- The SA's proposed model will be approved when the spike closes, and the Build Spec will be attached.
- QA verifies against the final Build Spec and Decision Log, which win over the original spike record.
- The QA instance is used only by QA and Solution Architects, and business users test in Staging.
- QA depth is design conformance plus separation-of-duties checks plus the access comparison (the approach used for Batch 4), not per-user testing across the full roster.
- Eric's tracker list is the authoritative user list.
- The "QA only" tag is correct. Business acceptance is handled by [SF-10306](https://healthequity.aha.io/features/SF-10306).

**Open Questions**

1. **SA QA record:** Will Eric produce a "QA Findings & Recommendation" record for this batch, as he did for Batch 4? The status is "Ready for SA."
2. **Sprint alignment:** The Target Sprint is Sprint 14, but the Release field shows "SA Assignment." Which is correct? Can the build finish by 11/20 so QA can start 11/23?
3. **Developer:** Is Shivam Mishra the right developer, given Sandhya Sambasivan is on the build?
4. **Decision Log section:** Which section will Batch 5 use? M and N are in use.
5. **Elevated access dispositions:** What are the decisions for Verification Bypass (13 holders), Delete grants, Checklist\_\_c ViewAll, and FlexTrack-MHM User permissions? (For Batch 4, Verification Bypass was kept for current holders.)
6. **Net-new permission sets:** The tracker lists two and the SA response lists three. Which is correct?
7. **Commuter:** Commuter access is not yet defined, so Commuter QA scope is unconfirmed. When will it be?
8. **Card Ops batch:** Is Card Ops in this batch (R5) or R4? This leans R5.
9. **Open design items from the spike (route to SA/PO, not defects):** COBRA CPQ write exceptions, Claims Knowledge authoring, case reopen policy, Transfer Records on Card Ops.
10. **Aha! fields:** The Business SME field lists Bhavesh Parekh (the sponsor, not an SME), and Business Unit and SteerCo show Fraud/Security.

* * *

##### 9. Supporting Materials

- [ ] Persona Journey Map attached (not applicable to this QA feature)
- [ ] Process flow diagram attached
- [ ] Sample data / field mapping attached (de-identified). Build Spec and Migration Assignments to follow from the SA.
- [x] Related stories/epics linked ([SF-E-840](https://healthequity.aha.io/epics/SF-E-840), [SF-9647](https://healthequity.aha.io/features/SF-9647), [SF-9648](https://healthequity.aha.io/features/SF-9648))
- [ ] Link [SF-9649](https://healthequity.aha.io/features/SF-9649) (Warranty) and [SF-10306](https://healthequity.aha.io/features/SF-10306) (UAT Only)
- [x] Salesforce IAM Redesign Program Tracker referenced
- [ ] Compliance or legal review status noted (InfoSec/Shield/Privacy coordination status to be recorded)

## Notable Comments

None.

## QA Tracking

- [x] Feature pulled from Aha!
- [ ] Test cases generated (source: Requirements / Description)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
