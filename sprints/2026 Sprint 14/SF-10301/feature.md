# SF-10301 — QA Only: Batch 4 IAM Profile Work (Billing)

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10301 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | In Progress |
| POD | POD Team 5 (Billing & Fraud Ops) |
| QA owner | Hemanth Kumar |
| Dev owner | Hemanth Kumar |
| Tags | QA only |
| Aha! link | https://healthequity.aha.io/features/SF-10301 |

## Requirements

### SF-10301-1 — QA Findings & Recommendation (FinOps / Billing R4 access model)

**Update 2026-10-29 (Eric Boie, SA) - read this first**

- **Dev / build:** Sandhya Sambasivan. Ashwani Kumar has left HealthEquity.
- **Build from the checklist only:** [ClientOps\_R4\_Admin\_Walkthrough.html](<SharePoint link removed>) (version 2026-10-29). It replaces the R4 / FinOps walkthrough of 2026-10-06 and any FinOps\_Admin\_Walkthrough.html or runbook attached in Aha. Every step has a Staging / QA / Prod box, pre-set from a read-only check of all three orgs on 2026-10-29.
- **Target (Decision Log N18, 2026-10-29):** the QA build of 2026-10-13 (9 PSGs), plus `External\_Non\_DIS\_user` in `FinOps\_Case\_Handling` and `FinOps\_Treasury`.
  - The 9 PSGs: `FinOps\_Core`, `FinOps\_Case\_Handling`, `FinOps\_CreditDebit\_Memo`, `FinOps\_Treasury`, `FinOps\_Advanced\_Enrollment`, `FinOps\_Bulk\_Upload`, `FinOps\_NS\_Invoice\_Contacts`, `FinOps\_Business\_Analyst`, `FinOps\_Manager\_Approver`.
  - The 6 new sets: `FinOps\_Case\_Management`, `FinOps\_Email\_Send`, `FinOps\_CreditDebit\_Memo\_Access`, `FinOps\_Bulk\_Upload\_Notices`, `FinOps\_NS\_Invoice\_Contacts\_Access`, `FinOps\_Case\_Transfer`.
  - The QA build settles two earlier open items: managers get mass case transfer through `FinOps\_Case\_Transfer`, and no set shares its PSG's API name.
- **Other decisions applied:** `Account\_Action\_Gates` is the set for the Account actions (R1 step 1.11, which also carries the FSA email Apex classes). Remove `FSA\_MarketPlace\_Opt\_Out\_User` only after that set has the 3 Apex classes. Verification Bypass is kept for its current holders. Sensitive / encrypted field grants are kept (L5).
- **Steps done on 2026-10-29:** Staging 2 of 39, QA 14 of 39, Prod 0 of 39. In QA the only gap in the sets and PSGs is `External\_Non\_DIS\_user`, missing from the two PSGs above.
- **Not ready yet:** the R4 user list (roster "4 Billing" plus the relevant "5 Operations" rows, checked against active users in Prod) is not produced. Do not assign or reprofile R4 users until Eric sends it. Do not build R4 in Staging or Prod until the open items below are settled.

**Not confirmed yet - do not build:**

- `Dashboard\_Edit\_View` in `FinOps\_Business\_Analyst` (the design had report / dashboard authoring only).
- `Create\_Participant\_Cases` and `Customer\_Operations\_Participant\_Cases` in `FinOps\_Case\_Handling`.
- Scope: `Treasury\_Cash\_Disposition` must cover the Treasury work. `Account\_Closure` gives only the Account Closure Amount field, but the design lists account close / reopen, SSN / member end-date edit, enrollment / contribution and SIP AML.
- The NSARAging page for `FinOps\_NS\_Invoice\_Contacts` waits for InfoSec review SEC-017.
- Which FinOps PSG gets `Account\_Action\_Gates`.
- Account merge approval in `FinOps\_Business\_Analyst` (only if justified), and the FEDS backup handler.

The text below is the original record. Where it differs from the checklist or the Decision Log, the checklist and the Decision Log win.

* * *

_SA Lightweight Response - QA Findings & Recommendation. Expected configuration is taken from the R4 design on _[SF-9645](https://healthequity.aha.io/features/SF-9645?reference-class=Feature&visible-fields=icon%2Cref%2Cname)_ (SA Response _[SF-9645-1](https://healthequity.aha.io/requirements/SF-9645-1?reference-class=Requirement&visible-fields=icon%2Cref%2Cname)_ = Decision Log L1-L8; Build Documents _[SF-9645-2](https://healthequity.aha.io/requirements/SF-9645-2?reference-class=Requirement&visible-fields=icon%2Cref%2Cname)_ = the ClientOps R4 Spec, Runbook, Release Plan, Migration Assignments and Admin Walkthrough). Business acceptance is covered separately by UAT - this record covers __**technical conformance**__ only._

##### QA Findings & Recommendation

**Aha! Feature ID:** [SF-10301](https://healthequity.aha.io/features/SF-10301?reference-class=Feature&visible-fields=icon%2Cref%2Cname) (QA Only; build = [SF-9645](https://healthequity.aha.io/features/SF-9645?reference-class=Feature&visible-fields=icon%2Cref%2Cname), spike = [SF-9644](https://healthequity.aha.io/features/SF-9644?reference-class=Feature&visible-fields=icon%2Cref%2Cname), warranty = [SF-9646](https://healthequity.aha.io/features/SF-9646?reference-class=Feature&visible-fields=icon%2Cref%2Cname))  
**Solution Architect:** Eric Boie

**The question (restated):** Does the built R4 FinOps / Billing access model match the approved design - the read-only **Client Operations** base plus the `FinOps\_Core` read-only floor PSG and its 8 thin add-on PSGs - with inherited over-grants removed, separation of duties enforced by which add-ons are granted, and no legitimate access lost?

**Approach:** Verification against the approved design (L1-L8) in five passes. Access-model work of this kind is mostly proven by **negative** testing, so Pass 4 carries the most weight.

**Boundary with UAT.** QA proves the build matches the design and that the strips landed. UAT proves the remaining access is _sufficient_ for real Billing work. QA should **not** be asked to judge whether a stripped permission was business-necessary - that routes to the PO/UAT as a question, not a defect.

**Note on names:** [SF-9645-1](https://healthequity.aha.io/requirements/SF-9645-1?reference-class=Requirement&visible-fields=icon%2Cref%2Cname) lists the add-ons in short form (`Case\_Handling`, `Treasury`, etc.). Confirm the actual PSG developer names against the `ClientOps\_R4\_Spec` document before writing up results - they may carry a prefix.

**Pass 1 - Build verification (design conformance)**

| **Check**                                                  | **Expected**                                                                                                                                                                             | **Source**      |
|------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|
| `FinOps\_Core` is a **read-only floor**                    | **No** create / edit / delete object permissions anywhere in Core. This is the load-bearing check - if anything create-capable leaked in, SoD collapses for the read-only research roles | L2              |
| 8 add-on PSGs exist                                        | `Case\_Handling`, `CreditDebit\_Memo`, `Treasury`, `Advanced\_Enrollment`, `Bulk\_Upload`, `NS\_Invoice\_Contacts`, `Business\_Analyst`, `Manager\_Approver`                             | L3              |
| CPQ read-only is **in Core**                               | `Apttus\_CPQ\_User\_v3\_READ\_ONLY` is universal, carried by Core, and grants read only                                                                                                  | L4              |
| Billing-system field write placement                       | `Processed\_In\_Billing\_System\_\_c` write is in ` **Case\_Handling** `, not Core                                                                                                         | L4              |
| Sensitive member-field read is **not** in `Case\_Handling` | It is a separate control; `Case\_Handling` must not carry it                                                                                                                             | L3              |
| Ring-fence                                                 | `Client\_Operations\_Core` is **not** added to any FinOps PSG                                                                                                                            | R1-R4 standard  |
| Default second PSG                                         | Confirm `Ownbackup\_Archive` is assigned alongside the core, per the org-wide directive for all non-integration users                                                                    | R1/R2/R3 parity |
| PSG recalculation                                          | Status on all 9 PSGs reads _Updated_, not _Updating_ or _Failed_ - a PSG mid-recalculation grants nothing                                                                                | -               |

**Pass 2 - Assignment & migration**

- Roster is the **"4 Billing"** tab (~192 named) plus the relevant "5 Operations" rows, reconciled to live Production active users. The draft roster was ~9% stale - confirm the reconciliation was done, not assumed (L7).
- Every active in-scope user is on the **Client Operations** base and **off** the `Management` and `Supporting Departments` profiles, which is where almost all of them sat (and the source of the near-universal over-grants).
- The job -> PSG-bundle map has been applied. **Analyst and senior analyst receive the same bundle** ; the only tier delta is `Manager\_Approver` (L7).
- **Read-only research roles hold Core alone, with no add-ons** - Michelle Kunkel, Michael Christman / Dipti Shah, Rebecca Yang, and the Finance/Trust roles (L2).
- No direct user-level permission-set assignments remain outside documented exceptions.
- Exceptions are **request-based, not job baseline** : FEDS, time-boxed elevation, narrow Security-case-create (L3).

**Pass 3 - Positive functional, one pass per add-on**

Core floor alone: account / agreement / asset read, NetSuite linkage read, CPQ read, Client Solutions Console. Then, for a holder of each add-on: `Case\_Handling` - client and member case create and work, including the billing-system field; `CreditDebit\_Memo` - memo creation; `Treasury` - banking work; `Advanced\_Enrollment` - SSN / SIP-AML enrollment; `Bulk\_Upload` - the bulk upload path; `NS\_Invoice\_Contacts` - NS Invoice Contacts and Portal **as Salesforce features** ; `Business\_Analyst` - authoring; `Manager\_Approver` - the approver step.

**Out of scope for QA (L6):** the NetSuite application itself, posting, and SF-to-NetSuite sync. Much of the money movement happens in NetSuite; Salesforce holds the case, routing and documentation. Do not raise NetSuite behaviour as a defect here.

**Pass 4 - Negative, least privilege and SoD**

- A **Core-only** user can create or edit **nothing**. This is the SoD anchor for the read-only roles.
- For each add-on, a user who does **not** hold it is blocked from its capability - no banking without `Treasury`, no memo creation without `CreditDebit\_Memo`, no approval without `Manager\_Approver`, no SSN / SIP-AML without `Advanced\_Enrollment`, no bulk upload without `Bulk\_Upload`.
- Inherited over-grants are gone: CPQ and Conga full access, sales and marketing tooling, legacy NetSuite case fields.
- **Inverted test - read this carefully (L5).** Sensitive and encrypted data is **out of scope** and owned by the separate Shield / Field-Encryption + Privacy Center workstream. Migration must **PRESERVE** each user's existing sensitive and FLS grants. QA must confirm those grants are **still present** , not removed. It is easy to mis-test this as a strip and report a pass when the real outcome is a regression.

**Pass 5 - Regression, platform traps and access diff**

- **Page-layout assignment gap.** Core carries `Apttus\_CPQ\_User\_v3\_READ\_ONLY`, which grants read on roughly 130 Apttus / echosign / CMConfig objects, while the thin base profile has no layout assignment for them. Open detail and related records across those objects and confirm there is no `ConnectInJavaException ... no page layout assigned` error. If it fires, the fix belongs on the **profile** , not the PSG.
- **Apttus object / Apex / layout differences versus the legacy Sales Standard User profile are expected and are a watch item, not a blocker** - the layout functionality is unused and the differences self-resolve on the next Apttus package update to the Client Operations profile. Log them; do not gate the build (L8).
- **Adobe Sign** is delivered by the reuse permission set `Adobe\_Sign\_User`. Perform **one real end-to-end e-sign send** under the Client Operations base plus `Adobe\_Sign\_User`; only if a send errors should an internal echosign object be added (L8).
- `External\_Non\_DIS\_user` **must not have been stripped** - the removal analysis wrongly marks it "Confirmed strip" across 636 users spanning R1-R4, and the backing Apex matches on permission-set **name** , so a PSG does not satisfy it. Verify retention for any FinOps user who creates DIS cases.
- Automation keyed to profile or role **names** still fires - the `Opportunity\_Creation` flow profile-name condition and the `Can\_Hold\_Cases` role-name validation rule.
- **Before / after effective-access diff** for the full FinOps population: classify every delta as intended strip, intended add, or unexplained, and drive unexplained to zero.

**Findings (QA results):**

[To be completed as QA runs. Record per pass: checks executed, defects raised with severity, and for each gap whether it is a build defect, a design item still open (see Remaining unknowns), or an intended strip the business may dispute. Note explicitly whether the L5 sensitive-grant preservation check passed.]

**Answer / recommendation:**

[To be completed at the end of QA - whether the build conforms to L1-L8 and is ready for business UAT, plus any items that must be fixed before UAT begins.]

**Options considered (if applicable):** QA depth.

| **Option**                                                      | **Effort** | **Trade-offs**                                                                                                                                                       |
|-----------------------------------------------------------------|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Design conformance + SoD matrix + access diff ( **recommended** ) | Medium     | Proves the model, not just the records; the SoD matrix is where add-on leakage actually surfaces; scales without per-user testing                                    |
| Configuration conformance only                                  | Low        | Fast, but a PSG can be composed exactly right and still leak capability through the base or a stray direct assignment - would miss the SoD failures that matter most |
| Full per-user verification across the ~192 roster               | High       | Highest confidence but not deliverable in a sprint, and the before/after access diff already gives population-scale assurance                                        |

**Rough estimate for follow-on work:** QA is about **M** - 9 PSGs (1 core + 8 add-ons) and a SoD matrix that is nominally 9 x hold/not-hold. Prioritise the high-risk add-ons: `Treasury`, `Advanced\_Enrollment`, `CreditDebit\_Memo` and `Manager\_Approver`. Budget separate time for the access-diff review with the SA/PO, which is where disputed strips surface.

**Follow-on / dependencies:** confirm the target org with the SA before starting, and that R1 is complete there (base profile plus the reuse permission-set library). QA should be substantially green before business UAT begins. The Apttus differences are a watch item; the Adobe Sign send is a required one-off; L5 preservation needs coordination with the Shield/Privacy workstream; Warranty = [SF-9646](https://healthequity.aha.io/features/SF-9646?reference-class=Feature&visible-fields=icon%2Cref%2Cname).

**Remaining unknowns (design items still open - log as questions to the SA/PO, not defects):**

1. Credit/debit memo field coverage, plus future HighQ fields.
2. `NS\_Invoice\_Contacts` write scope.
3. Bulk-transfer mechanism.
4. Reopen-closed-case validation rule.
5. On-Hold and recalculation fields.
6. Account-merge approval (Vickie).
7. Reporting run-versus-author tiers.
8. FEDS holder list.
9. `Case Attachment Summary AI` purpose.
10. Who gets narrow Security-case-create.
11. The true owner set for `Finance\_Case\_Processed\_In\_Billing\_System`.
12. Roster reconciliation and active-status sweep.

**Timebox used:** [Enter here - QA not yet scheduled.]

**Done means:** Passes 1-5 executed with results recorded on this record; design conformance verified for `FinOps\_Core` plus the 8 add-ons; the SoD matrix executed for the high-risk add-ons at minimum; the L5 sensitive-grant **preservation** check explicitly confirmed; before/after access diff showing zero unexplained deltas; no open Sev1 or Sev2 access defects; open design items routed to the SA/PO; and business UAT cleared to start.

_Provenance: pre-filled by the SA (Claude-assisted) on 2026-10-13 from _[SF-9645-1](https://healthequity.aha.io/requirements/SF-9645-1?reference-class=Requirement&visible-fields=icon%2Cref%2Cname)_ (Decision Log L1-L8) and the ClientOps R4 document set; pending review and approval by Eric Boie._

## Description / Business Requirement

* * *

#### Business Requirements Template

**For Product Owners → Solution Architects Handoff**

**Story / Epic Title:** QA Only: Batch 4 IAM Profile Work (Billing)  
**Story ID (Aha! Feature Number):** SF-10301 (Epic: SF-E-840 Profile Work for IAM Team – FY27). Related: Spike SF-9644, Build SF-9645, Warranty SF-9646.  
**Business Area:** Billing / FinOps (Finance Operations): Cash Applications/Remittance, Check Processing, Collections/AP, Treasury, Advanced Enrollment, Service Operations, Business Analysts, Manager/Approver, Finance/Trust (read-only)  
**Business SME’s:** The Requirements SMEs and UAT testers are the same 36 people.

- Chris Gaines, Rebecca Yang, Jeff Reynolds, Kellie Riccardi, Carl Brown, James Ivie, Jared Burton, Peng Lu, Bill O’Connor, Matt Lichlyter
- Cindy Ruffin, Robin Manjarres, Bethany Romestan-Byrne, Brian Dajany, Linda Rodezno, Michael Simpson, Michelle Kassan, Teresa Tucker, Alison Lystrup, Shannon Wiggins
- John Ruby, Steven Stout, Charles Mills, Madhumathi Pothumanchi, Joyce Berry, Yalei Zhang, Anna Swetnika, Dipti Shah, Stefanie Banister-Skalski, Joshua Meadows
- Ian Harward, Erica Mathis, Eric McDonald, William Nelson, Thomas Surin, Praneeth Asthana
- **Final sign-off:** Rebecca Yang, Carl Brown, Jared Burton, Steven Stout, Charles Mills, Joshua Meadows, Thomas Surin

**Product Owner:** David Hunsaker  
**Solution Architect:** Eric Boie  
**QA:** Hemanth Kumar  
**Developer / CRM Admin:** Sandhya Sambasivan  
**Date:** 11/03/2026  
**Target Release / Sprint:** 2026 Sprint 13 (11/2/2026 – 11/20/2026)  
**Is AI-centric Solution approved?** No. This is a quality-assurance effort on access configuration.  
**Platform(s):** Salesforce. QA is executed in the QA instance (used only by QA and Solution Architects). Business users test later in Staging.

**Dependencies on other projects, features, or business teams:**

- SF-9645 Build: Batch 4 (the build being verified) and SF-9644 Spike
- SF-9646 Warranty (downstream)
- Batch 4 UAT Only feature, which handles business acceptance (feature ID to be linked)
- R1 completed in the target org (base profile plus the reuse permission-set library)
- R4 user list from Eric Boie (not yet produced)
- Decision Log L1–L8 and N18; checklist `ClientOps\_R4\_Admin\_Walkthrough.html` (version 2026-10-29)
- InfoSec review SEC-017 (blocks one page, see Open Questions)
- Shield / Field Encryption + Privacy Center workstream
- Programme-wide `External\_Non\_DIS\_user` remediation

* * *

##### 1. Business Context

**Problem statement**  
The Batch 4 build moves the Billing/FinOps population to the approved IAM access model: a thin read-only Client Operations base, a read-only floor group (`FinOps\_Core`) and 8 add-on groups. Before business users validate it in UAT, QA must prove that the build matches the approved design.

Specifically, QA must confirm that:

- the read-only floor does not allow create, edit or delete;
- separation of duties holds, so a teammate can only do what the add-ons they hold allow;
- inherited over-grants were removed;
- existing sensitive-data grants were preserved, not removed;
- no legitimately needed access was lost.

Without this verification, over-provisioning or access loss could reach UAT or production. A mid-recalculation or misconfigured group can silently grant too much or nothing at all.

**Business objective / success metric**  
Verify technical conformance of the R4 build to the approved design (Decision Log L1–L8, N18) and clear it for business UAT.

| Metric                                                                                                                                                                                               | Target                       |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------|
| Verification passes 1–5 executed with results recorded on SF-10301-1                                                                                                                                 | 5 of 5                       |
| Create/edit/delete permissions in `FinOps\_Core`                                                                                                                                                     | 0                            |
| FinOps PSGs showing status “Updated” (not Updating or Failed)                                                                                                                                        | 9 of 9                       |
| SoD checks run for each add-on (hold vs. not-hold), minimum for the high-risk add-ons (`FinOps\_Treasury`, `FinOps\_Advanced\_Enrollment`, `FinOps\_CreditDebit\_Memo`, `FinOps\_Manager\_Approver`) | All add-ons; high-risk first |
| Sensitive/encrypted-field grants confirmed preserved                                                                                                                                                 | Explicitly confirmed         |
| Unexplained deltas in the before/after access comparison                                                                                                                                             | 0                            |
| Open Sev1/Sev2 access defects                                                                                                                                                                        | 0                            |
| One real end-to-end Adobe Sign send under the new access                                                                                                                                             | Success                      |
| Open design items routed to SA/PO (not logged as defects)                                                                                                                                            | 100%                         |

**Requesting stakeholder(s) / sponsor**  
IAM leadership (Bhavesh Parekh, who requested the IAM programme), Billing/FinOps leadership, and the Solution Architect (Eric Boie) who specified the QA approach.

**Priority / urgency**

- Internal compliance and efficiency: IAM/SOX auditability and least privilege.
- QA should be substantially green before business UAT begins.
- Targeted for Sprint 13, part of the FY27 IAM programme (Epic SF-E-840). No regulatory deadline is documented.

* * *

##### 2. Users & Use Case

**Primary user(s) of this feature**

- **QA analyst** (Hemanth Kumar) executes verification.
- **Solution Architect** (Eric Boie) provides the design, decisions and checklist.
- **CRM Admin / Developer** (Sandhya Sambasivan) fixes build gaps.
- **Product Owner** reviews disputed strips and routes design questions.
- **Downstream:** Billing/FinOps teammates, IAM, and the SMEs who perform UAT.

**User stories**

- As a **QA analyst** , I want to verify the built access model against the approved design, so that UAT starts on a build that conforms.
- As a **Solution Architect** , I want negative and separation-of-duties testing, so that add-on leakage is found before release.
- As a **Product Owner** , I want gaps classified as build defects, open design items or intended strips, so that business decisions go to the right place.
- As an **IAM team member** , I want evidence that no unexplained access changes exist, so that the model is auditable.

**Current-state workflow**

- The QA build of 2026-10-13 holds 9 groups: `FinOps\_Core` plus 8 add-ons.
- The SA’s 10/29 update says the target is that build plus `External\_Non\_DIS\_user` in `FinOps\_Case\_Handling` and `FinOps\_Treasury` (Decision Log N18). In QA, that permission set is the only gap in the sets and groups.
- Checklist progress on 10/29: Staging 2 of 39 steps, QA 14 of 39, Prod 0 of 39.
- The R4 user list is not yet produced. R4 users must not be assigned or reprofiled until Eric sends it.
- The QA findings and recommendation are still blank.

**Desired future-state workflow**

1. Confirm the target org with the SA and that R1 is complete there.
2. **Pass 1 – Build verification:** compare configuration to the design.
3. **Pass 2 – Assignment and migration:** check assignments once the user list is delivered.
4. **Pass 3 – Positive functional testing:** one pass per add-on.
5. **Pass 4 – Negative, least privilege and SoD testing** (carries the most weight).
6. **Pass 5 – Regression, platform checks and access comparison.**
7. Record results and defects per pass, and classify each gap as a build defect, an open design item, or an intended strip the business may dispute.
8. Review the access comparison with the SA and PO, where disputed strips surface.
9. Record the recommendation, fix blocking items, then clear business UAT to start.

**Frequency & volume**  
A one-time QA effort for Batch 4. Scope is 9 groups, a separation-of-duties matrix of 9 × hold/not-hold, and a 39-step checklist. The population is about 192 named users on the “4 Billing” roster plus relevant “5 Operations” rows. QA relies on the population-level before/after comparison, not per-user testing. QA effort is estimated at medium.

* * *

##### 3. Functional Requirements
| #  | Requirement                                                                                                                                                                                                                                               | Priority | Notes                                                                                                                                                                                                                                        |
|----|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1  | `FinOps\_Core` is a read-only floor with no create, edit or delete object permissions                                                                                                                                                                     | Must     | The load-bearing check (L2). If create-capable access leaked in, separation of duties fails for read-only research roles                                                                                                                     |
| 2  | All 9 groups exist with the approved `FinOps\_` names and status “Updated”                                                                                                                                                                                | Must     | `FinOps\_Core`, `FinOps\_Case\_Handling`, `FinOps\_CreditDebit\_Memo`, `FinOps\_Treasury`, `FinOps\_Advanced\_Enrollment`, `FinOps\_Bulk\_Upload`, `FinOps\_NS\_Invoice\_Contacts`, `FinOps\_Business\_Analyst`, `FinOps\_Manager\_Approver` |
| 3  | The 6 new permission sets exist and no set shares its group’s API name                                                                                                                                                                                    | Must     | `FinOps\_Case\_Management`, `FinOps\_Email\_Send`, `FinOps\_CreditDebit\_Memo\_Access`, `FinOps\_Bulk\_Upload\_Notices`, `FinOps\_NS\_Invoice\_Contacts\_Access`, `FinOps\_Case\_Transfer`                                                   |
| 4  | CPQ read-only access is in Core (`Apttus\_CPQ\_User\_v3\_READ\_ONLY`) and grants read only                                                                                                                                                                | Must     | L4                                                                                                                                                                                                                                           |
| 5  | Billing-system field write is in `FinOps\_Case\_Handling`, not Core                                                                                                                                                                                       | Must     | L4                                                                                                                                                                                                                                           |
| 6  | Sensitive member-field read is not carried by `FinOps\_Case\_Handling`                                                                                                                                                                                    | Must     | L3                                                                                                                                                                                                                                           |
| 7  | `Client\_Operations\_Core` is not added to any FinOps group                                                                                                                                                                                               | Must     | Ring-fence, standard for R1–R4                                                                                                                                                                                                               |
| 8  | `Ownbackup\_Archive` is assigned alongside the core as the default second group                                                                                                                                                                           | Must     | Parity with R1–R3                                                                                                                                                                                                                            |
| 9  | Users are on the Client Operations base and off the Management and Supporting Departments profiles; assignments follow the job-to-group map; analyst and senior analyst get the same bundle, with `FinOps\_Manager\_Approver` as the only tier difference | Must     | Pass 2. Blocked until the R4 user list is produced                                                                                                                                                                                           |
| 10 | Read-only research roles hold Core alone with no add-ons                                                                                                                                                                                                  | Must     | L2                                                                                                                                                                                                                                           |
| 11 | No direct permission set assignments remain outside documented request-based exceptions (FEDS, time-boxed elevation, narrow Security-case-create)                                                                                                         | Must     | L3                                                                                                                                                                                                                                           |
| 12 | Positive functional testing for each add-on and for the Core floor                                                                                                                                                                                        | Must     | Pass 3                                                                                                                                                                                                                                       |
| 13 | Core-only users can create or edit nothing; users without an add-on are blocked from its capability                                                                                                                                                       | Must     | Pass 4. High-risk add-ons first                                                                                                                                                                                                              |
| 14 | Inherited over-grants are gone (CPQ and Conga full access, sales and marketing tooling, legacy NetSuite case fields)                                                                                                                                      | Must     | Pass 4                                                                                                                                                                                                                                       |
| 15 | Existing sensitive and encrypted-field grants are still present after migration                                                                                                                                                                           | Must     | Inverted test (L5). A “strip” check here would hide a regression                                                                                                                                                                             |
| 16 | No “no page layout assigned” error appears when opening records covered by the CPQ read-only access                                                                                                                                                       | Must     | If it appears, the fix belongs on the profile                                                                                                                                                                                                |
| 17 | Apttus differences versus the legacy Sales Standard User profile are logged, not treated as blockers                                                                                                                                                      | Should   | L8 watch item                                                                                                                                                                                                                                |
| 18 | One real Adobe Sign send succeeds under the Client Operations base plus `Adobe\_Sign\_User`                                                                                                                                                               | Must     | L8                                                                                                                                                                                                                                           |
| 19 | `External\_Non\_DIS\_user` is retained in `FinOps\_Case\_Handling` and `FinOps\_Treasury`, and for any user who creates DIS cases                                                                                                                         | Must     | N18                                                                                                                                                                                                                                          |
| 20 | Profile-name and role-name automations still fire (`Opportunity\_Creation` flow, `Can\_Hold\_Cases` validation rule)                                                                                                                                      | Must     | Regression                                                                                                                                                                                                                                   |
| 21 | Before/after effective-access comparison for the full FinOps population, with every delta classified as intended strip, intended add, or unexplained                                                                                                      | Must     | Unexplained must reach zero                                                                                                                                                                                                                  |
| 22 | Defects are logged with severity; design questions go to the SA/PO and are not logged as defects                                                                                                                                                          | Must     |                                                                                                                                                                                                                                              |
| 23 | Results, findings and recommendation are recorded on SF-10301-1                                                                                                                                                                                           | Must     |                                                                                                                                                                                                                                              |

**Business rules / logic**

- **QA vs. UAT boundary:** QA proves the build matches the design and that strips landed. UAT proves remaining access is sufficient for real Billing work. QA does not judge whether a stripped permission was business-necessary; that goes to the PO/UAT as a question.
- **Inverted sensitive-data test (L5):** Sensitive and encrypted data is owned by the Shield/Privacy workstream. Migration must preserve existing grants, and QA confirms they are still present.
- **NetSuite (L6):** The NetSuite application, posting and Salesforce-to-NetSuite sync are out of scope. Do not raise NetSuite behavior as a defect.
- **Apttus (L8):** Differences are a watch item, logged but not gating, and expected to resolve on the next Apttus package update.
- **Applied decisions (N18):**
  - `Account\_Action\_Gates` is the set for Account actions.
  - `FSA\_MarketPlace\_Opt\_Out\_User` is removed only after `Account\_Action\_Gates` has the 3 Apex classes.
  - Verification Bypass is kept for current holders.
  - Sensitive/encrypted-field grants are kept.
- **Precedence:** The 10/29 checklist and the Decision Log override the original SA record wherever they differ.
- **Do not build or assign yet:** Do not build R4 in Staging or Prod until the open items are settled, and do not assign or reprofile R4 users until the user list is delivered.

**Inputs required**

- Decision Log L1–L8 and N18
- Checklist `ClientOps\_R4\_Admin\_Walkthrough.html` (version 2026-10-29; each step has Staging/QA/Prod status)
- SA response SF-9645-1 and build documents SF-9645-2 (R4 Spec, Admin Runbook, Release Plan, Migration Assignments)
- R4 user list (roster “4 Billing” plus relevant “5 Operations” rows, checked against active Prod users). Not yet produced
- Test users with de-identified or synthetic data in the QA org

**Outputs / deliverables**

- Results per pass, with checks executed and defects raised by severity
- Separation-of-duties matrix results
- Before/after access comparison with every delta classified
- Confirmation of sensitive-grant preservation (L5)
- Adobe Sign test result
- Recommendation on whether the build conforms and is ready for UAT, plus items to fix first
- Open design items routed to the SA/PO

* * *

##### 4. Data Considerations

_No real member data is included in this document or should be used in QA testing._

**Data elements involved:** Permission set and group definitions, profile and assignment metadata, record-type and field-level access, and test user records. Described at the category level only.

**Data sensitivity:**  **Yes.** The access model controls who can see PII/PHI and banking, SSN and SIP/AML-related data. It is **flagged for security/compliance review** through the Shield/Privacy and InfoSec workstreams. QA uses test or de-identified users, never production member data.

**Data sources / systems of record:** Salesforce QA org (verification), Production (read-only comparison), the Decision Log and checklist, and the R4 user list.

**Retention / reporting needs:** QA results and the before/after access comparison serve as SOX audit evidence. Business sign-off for audit happens in UAT. No 1099-SA, 5498-SA or W-2 tie-in is identified.

* * *

##### 5. Integration & Dependencies

**Upstream/downstream systems affected:**

- Apttus/Conga CPQ package and its page layouts
- Adobe Sign (e-sign)
- OwnBackup (default archive access)
- DIS case-sharing logic, the `Opportunity\_Creation` flow, and the `Can\_Hold\_Cases` validation rule
- NetSuite is out of scope, but Salesforce holds the case, routing and documentation

**Known dependencies:**

- SF-9645 build completion, including adding `External\_Non\_DIS\_user` to the two groups in QA
- R4 user list from Eric Boie, which gates Pass 2 and the access comparison
- Target org confirmed with the SA, with R1 complete there
- InfoSec review SEC-017 for the NSARAging page
- Coordination with the Shield/Privacy workstream on sensitive-grant preservation
- Batch 4 UAT Only feature and SF-9646 Warranty downstream

**Third-party/vendor involvement:** Apttus/Conga, Adobe Sign and OwnBackup products are in the verification scope. NetSuite is not.

* * *

##### 6. Business Acceptance Criteria

1. Given the built `FinOps\_Core`, when its object permissions are reviewed, then no create, edit or delete permissions exist.
2. Given the 9 FinOps groups, when their status is checked, then all read “Updated” and carry the approved names.
3. Given Core carries CPQ read-only access, when a Core-only user opens CPQ-related records, then they can read them but cannot change them.
4. Given a user without `FinOps\_Case\_Handling`, when they try to write the billing-system field, then they cannot.
5. Given a user without `FinOps\_Treasury`, `FinOps\_CreditDebit\_Memo`, `FinOps\_Manager\_Approver`, `FinOps\_Advanced\_Enrollment` or `FinOps\_Bulk\_Upload`, when they try that add-on’s capability, then they are blocked.
6. Given a user who holds an add-on, when they perform that add-on’s work, then they can complete it.
7. Given a read-only research role, when their access is reviewed, then they hold Core alone with no add-ons.
8. Given each in-scope user after migration, when assignments are reviewed against the job-to-group map, then the user is on the Client Operations base with the correct groups and no direct permission set assignments outside documented exceptions.
9. Given a user with existing sensitive or encrypted-field grants, when migration is complete, then those grants are still present.
10. Given opening records covered by CPQ read-only access, when the page loads, then no “no page layout assigned” error appears.
11. Given a user in `FinOps\_Case\_Handling` or `FinOps\_Treasury` who creates DIS cases, when they save a case, then they keep access to it.
12. Given the profile-name and role-name dependent automations, when they are triggered after migration, then they still fire.
13. Given the full FinOps population, when before/after effective access is compared, then every difference is classified and none is unexplained.
14. Given one real Adobe Sign send under the new access, when it is completed, then it succeeds.
15. Given a gap found in QA, when it is logged, then it is classified as a build defect, an open design item, or a disputed strip, and design items go to the SA/PO.
16. Given QA is complete, when results are recorded, then no Sev1 or Sev2 access defects remain open and the recommendation states whether UAT may start.

* * *

##### 7. Scope Boundaries

**In scope**

- Verification Passes 1–5 against the approved design (L1–L8, N18)
- Separation-of-duties and least-privilege testing, with priority on the high-risk add-ons
- Preservation check for sensitive and encrypted-field grants (L5)
- Platform regression checks (page-layout gap, automations, Adobe Sign, `External\_Non\_DIS\_user`)
- Before/after access comparison, once the user list is available
- Recording results, defects and the recommendation on SF-10301-1

**Out of scope**

- Business acceptance of sufficiency (UAT)
- Judging whether a stripped permission was business-necessary (routed to the PO/UAT as a question)
- The NetSuite application, posting and sync (L6)
- Gating the build on Apttus differences (L8)
- Sensitive-data scoping and the Read Encrypted Fields holder review (Shield/Privacy workstream)
- Building R4 in Staging or Prod, and assigning or reprofiling R4 users, until open items are settled and the user list is delivered
- Warranty (SF-9646)

* * *

##### 8. Assumptions & Open Questions

**Assumptions**

- The Decision Log (L1–L8, N18) and the 10/29 checklist are the authoritative design; where they differ from the original SA record, they win.
- The QA instance is used only by QA and Solution Architects, and business users test in Staging.
- Eric Boie will confirm the target org before QA starts.
- QA depth is design conformance plus the SoD matrix plus the access comparison (the SA’s recommended option), not per-user testing across the full roster.
- The “QA only” tag is correct. Business acceptance is handled by the UAT feature.

**Open Questions**

1. **R4 user list:** When will Eric deliver it? Pass 2 and the access comparison can’t run without it.
2. **QA gap:** When will `External\_Non\_DIS\_user` be added to `FinOps\_Case\_Handling` and `FinOps\_Treasury` in QA?
3. **Staging/Prod build:** Who confirms the open items are settled so the Staging and Prod build can start?
4. **Sprint 13 timing:** Is the Sprint 13 target realistic given the blocked passes? Should the Risk field be revised?
5. **Business UAT link:** What is the Batch 4 UAT Only feature ID, so it can be linked?
6. **Not confirmed yet (do not build until the SA decides):**
   - `Dashboard\_Edit\_View` in `FinOps\_Business\_Analyst` (the design had report/dashboard authoring only)
   - `Create\_Participant\_Cases` and `Customer\_Operations\_Participant\_Cases` in `FinOps\_Case\_Handling`
   - Whether `Treasury\_Cash\_Disposition` covers the Treasury work (`Account\_Closure` gives only the Account Closure Amount field, but the design lists account close/reopen, SSN/member end-date edit, enrollment/contribution and SIP/AML)
   - The NSARAging page for `FinOps\_NS\_Invoice\_Contacts`, which waits for InfoSec review SEC-017
   - Which FinOps group gets `Account\_Action\_Gates`
   - Account merge approval in `FinOps\_Business\_Analyst` (only if justified) and the FEDS backup handler
7. **Design items to route to the SA/PO (not defects):**
   - Credit/debit memo field coverage and future HighQ fields
   - `FinOps\_NS\_Invoice\_Contacts` write scope
   - Reopen-closed-case validation rule
   - On-Hold and recalculation fields
   - Reporting run-versus-author tiers
   - FEDS holder list
   - Purpose of `Case Attachment Summary AI`
   - Who gets narrow Security-case-create
   - The true owner set for `Finance\_Case\_Processed\_In\_Billing\_System`
   - Roster reconciliation and active-status sweep
8. **Already settled by the QA build (per the SA’s 10/29 update):** managers get mass case transfer through `FinOps\_Case\_Transfer`, and no set shares its group’s API name.
9. **Aha! field corrections:** Business SME lists Bhavesh Parekh, who is the sponsor and not an SME. Business Unit and SteerCo show Fraud/Security, which doesn’t match Billing/FinOps.

* * *

##### 9. Supporting Materials

- Persona Journey Map attached (not applicable to this QA feature)
- Process flow diagram attached
- Sample data / field mapping attached (de-identified). The R4 Spec, Migration Assignments and checklist are the SA’s documents.
- Related stories/epics linked (SF-E-840, SF-9644, SF-9645; link SF-9646 and the Batch 4 UAT Only feature)
- Decision Log and Salesforce IAM Redesign Program Tracker referenced
- Compliance or legal review status noted. InfoSec review SEC-017 pending for the NSARAging page; Shield/Privacy coordination status to be noted.

## Notable Comments

- 2026-11-09 — Namrata Singhal: per David Hunsaker, because of changes to Sandhya Sambasivan's queue, this feature is now targeted for Sprint 14 (the description still says Sprint 13).
- 2026-11-20 — Sandhya Sambasivan: dev is covered as part of SF-10420.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
