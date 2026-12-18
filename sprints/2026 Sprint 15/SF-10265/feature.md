# SF-10265 — Salesforce Primary & Secondary Category Updates and Field Mapping

Snapshot of the Aha! feature, pulled 2026-12-15. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10265 |
| Sprint (release) | 2026 Sprint 15 (12/14/2026 - 1/1/2027) |
| Aha! status | Grooming Complete (team status: Backlog) |
| POD | POD Team 1 (World Class Service, Servicing & Ops) |
| QA owner | Veera Kancharla |
| Dev owner | Naveen Kumar Kasi Reddy |
| Tags | None |
| Aha! link | Not stored |

## Requirements

### SF-10265-1 — Solution Architect Delivery Template

Masked per Data handling: individual names replaced by roles, Salesforce record and queue IDs masked, Aha! link removed. Headings are demoted one level.

Prepared November 20, 2026, against BRD SF-10265\_BRD\_Primary\_Secondary\_Category\_Update\_11\_20\_2026. Case picklists, field dependencies, routing metadata records and the DIS record type verified in Production (11/20). Apex and the routing metadata picklist fields reviewed in Sandbox.

#### 1. Feature Overview

**Feature Name**

Salesforce Primary & Secondary Category Updates and Field Mapping (DIS Classic Tier 2 category rework)

**Aha!**

SF-10265 (Release: SA Assignment; Target Sprint: 2026 Sprint 15)

**Product Owner**

Product Owner

**Solution Architect**

Solution Architect

**Related Systems**

- Salesforce Service Cloud: Case object, DIS (File and Data Services) record type, Client Solutions Console
- Custom metadata DIS\_Case\_Assignment\_Method\_\_mdt (routing and OLA source)
- Apex WU\_DISCase, invoked from StandardCaseTrigger through WU\_WorkUnitHandler
- DIS entitlement milestone ("DIS, 3") and MilestoneTriggerTimeCalculatorDISCalcOLA
- Queue: Classic Tier 2

**Business Stakeholder**

Business SME, Data Services (Classic), Business SME. Impacted business units: Data Ingestion & Services; Operations; Partner Services/RMs; Service Delivery/ESD.

**Problem Statement**

Several Classic Primary and Secondary Categories on File and Data Services cases overlap (for example Portal, Financial and Bug Triage appear under Employer - Classic, Member - Classic and Files - Posted). Submitters pick the wrong combination, and Data Services finds and re-routes misrouted cases by hand at daily standups. There is also no category for project work, bug triage, database updates or file requests.

**Expected Outcomes**

- Submitters choose from four clear work-type Primary Categories (Bug Triage, Database Update, File Request, Project Work) with defined Secondary Categories.
- All 29 approved Classic Tier 2 combinations (27 new, 2 retained) route automatically to Classic Tier 2 with a 3-day OLA.
- Fewer misrouted cases and less manual re-routing for Data Services.
- The Data Services manager can assign and track project work in Salesforce.

**Success Metrics (OKRs/KPIs)**

- Share of new Classic DIS cases that are reassigned away from their initial queue within 3 business days (lower is better; numeric target set by the Product Owner).
- Share of new Classic DIS cases created with one of the 27 new combinations (adoption).
- Count of new Classic DIS cases that receive no routing match (expected: 0 for the 28 combinations).
- OLA attainment on Classic Tier 2 cases (DIS, 3 milestone completed on time).

**Create Dashboard/Query to track performance in first month**

Build a 30-day report set filtered to Record Type = File and Data Services, Platform = Classic, Created Date ≥ release date:

- Cases by Primary and Secondary Category, grouped by Owner (queue).
- Case History report on Owner changes for those cases, to count re-routes.
- Case Milestones report for "DIS, 3" on Classic Tier 2, showing completed vs. violated.

Reference SOQL for adoption and routing:

SELECT Primary\_Category\_\_c, Secondary\_Category\_\_c, Owner.Name, COUNT(Id) FROM Case WHERE RecordType.DeveloperName = 'DIS' AND Platform\_\_c = 'Classic' AND CreatedDate >= :releaseDate GROUP BY Primary\_Category\_\_c, Secondary\_Category\_\_c, Owner.Name

#### 2. Solution Summary

**Proposed Solution Approach**

Declarative change plus new routing metadata. Add the 8 new picklist values to Case and make them, the existing Service Recovery Primary and 5 existing Secondary values available on the DIS record type. Enable the 5 Primary values (and remove Script) under Classic in the Platform → Primary dependency, swap 23 field dependencies for 27, add the needed values to the routing metadata picklists, then create 27 DIS\_Case\_Assignment\_Method\_\_mdt records pointing to Classic Tier 2 with a 3-day OLA. The 23 legacy routing records are retained. The existing WU\_DISCase Apex already routes by Platform + Primary + Secondary, so no code changes are needed.

**Key Design Decisions**

- Routing stays in DIS\_Case\_Assignment\_Method\_\_mdt. No Case Assignment Rules, Flows or Omni-Channel routing are added, because WU\_DISCase already owns DIS routing and SF-10382 expects the metadata queue to win during case creation.
- Create new metadata records rather than repurposing the 23 legacy records. Legacy DeveloperNames do not match their categories, and new records get a readable naming convention: Classic\_<Primary>\_<Secondary>, truncated to 40 characters.
- Retain the 23 legacy records (BRD Open Question 2, Product Owner decision). Routing runs on insert only and the removed combinations can no longer be selected, so they are inert for new cases; they keep refreshing OLA\_Time\_\_c when old-value cases are edited.
- Script is removed from the Classic column of the Platform → Primary Category dependency because none of its Classic Secondary Categories remain. The value stays active for history.
- Add the plain Service Recovery Primary under Classic with its own dependency and Classic Tier 2 routing record, and leave Service Recovery - Classic unchanged (BRD Open Question 1). Both values will appear under Classic and both route to Classic Tier 2.
- OLA is 3 days for all 27 new records, matching the existing Classic Tier 2 standard (confirmed by the SA; closes the BRD FR-6 note).
- Keep every existing picklist value active as a historical value. No case data is converted.

**Solution Classification (Config / Integration / Dev / Hybrid)**

Config (declarative metadata only: picklist values, field dependencies, record type picklist assignments, custom metadata records). No Apex, Flow or integration changes.

**Execution Path (SA vs Developer)**

Developer (Developer) builds and deploys the configuration and custom metadata through the standard sandbox → Production pipeline. SA (Solution Architect) owns the design, reviews the metadata diff before deployment, and supports QA (QA).

#### 3. User Experience & Wireframes

**User Personas / Roles**

- Submitters: internal teams, Partner Services/RMs and Account Managers creating File and Data Services cases in the Client Solutions Console.
- Receiving team: Data Services (Classic) members of the Classic Tier 2 queue.
- Data Services manager (Business SME): assigns and tracks Project Work cases.

**Wireframes / Mockups Link**

Not applicable. Standard Salesforce dependent picklists on the existing case layout; no UI design change.

**User Journey Flow**

Submitter opens a new File and Data Services case → selects Platform = Classic → selects a Primary Category (for example Bug Triage) → sees only that category's Secondary Categories → saves → case is assigned to Classic Tier 2 with a 3-day OLA and milestone → Data Services works the case.

**Data Model/Schema Design (Data Cloud/Data Bricks)**

No change. No Data Cloud or Databricks objects are affected. Downstream reports that group by Primary or Secondary Category will show the new values from release forward.

#### 4. Process Design

**Current State**

Submitters choose from overlapping Classic categories. The 23 combinations being removed already route to Classic Tier 2 through legacy metadata records, but the wording makes it hard to pick correctly, and misrouted cases are fixed by hand at daily standups. There are no categories for project work, bug triage, database updates or file requests.

**Future State Process Flow**

Submitter picks a work-type Primary Category and a dependent Secondary Category → WU\_DISCase (before insert) builds the key Platform + Primary + Secondary → matches one of the 29 Classic Tier 2 metadata records → sets Owner = Classic Tier 2 and OLA\_Time\_\_c = 3 → the DIS, 3 milestone attaches → Data Services works the case. Combinations outside this change keep routing as they do today.

**Automation Components**

- StandardCaseTrigger → WU\_WorkUnitHandler('Case') → WU\_DISCase (existing, unchanged).
- bulkBeforeInsert: sets OwnerId and OLA\_Time\_\_c from the metadata.
- bulkBeforeUpdate: refreshes OLA\_Time\_\_c on a key match and enforces that DIS cases are owned by a DIS queue.
- restoreOwnerOnCreationRefire (SF-10382): restores the metadata queue if an assignment-rule fallback changes the owner during creation.
- DIS entitlement milestone ("DIS, 3") with MilestoneTriggerTimeCalculatorDISCalcOLA.

**Trigger Conditions**

- Routing fires on case insert only, when Record Type = DIS and Platform + Primary + Secondary matches a metadata record with RecordType\_\_c = DIS.
- Cases with Origin "Email - COBRA Errors - HQY" or "Email - COBRA Errors - HYD" keep their owner (existing behavior).
- OLA\_Time\_\_c is set only when Delivery Due Date is blank.
- The bypass running user (HardcodedValues\_\_c) skips the logic (existing behavior).

**Business Rules**

- Secondary Category options are controlled by the selected Primary Category on the DIS record type.
- All 29 approved Classic Tier 2 combinations (27 new, 2 retained) route to Classic Tier 2 with a 3-day OLA.
- Removed combinations cannot be selected on new cases; existing cases keep their values.
- No picklist value is deactivated or deleted.
- Changing the category on an existing case does not re-route it; the case keeps its current owner (existing behavior, documented for teammates).

#### 5. Data Model & Data Design

**Platform**

Salesforce Service Cloud

**Other Applications**

None

**Salesforce Objects**

- Case: Primary\_Category\_\_c (dependent on Platform\_\_c), Secondary\_Category\_\_c (dependent on Primary\_Category\_\_c); picklist values and both dependencies change. Platform\_\_c values, OLA\_Time\_\_c, Calculate\_OLA\_\_c (read or set by existing Apex, unchanged).
- Case record type DIS (label File and Data Services): picklist value assignments.
- DIS\_Case\_Assignment\_Method\_\_mdt: 27 records created; 25 existing Classic Tier 2 records unchanged (23 legacy retained, 2 active). Picklist values added to Primary\_Category\_\_c and Secondary\_Category\_\_c (FR-12).
- Group (queue) Classic Tier 2: unchanged.

**Salesforce Profiles**

No profile changes.

**Field-Level Security/Validations**

No FLS changes. No new validation rules. The existing WU\_DISCase checks still apply (owner must be a DIS queue; a case cannot close without a Queue Processor).

**Data Governance Considerations**

- No PHI, PII or financial data is involved; per the Business SME these case categories do not carry it.
- Existing picklist values remain active as historical values so historical reporting stays accurate.
- Custom metadata changes are deployed through source control so the routing table has an audit trail.

**Page Layout Updates/Permission Sets**

No page layout or permission set changes. The record type picklist assignments for DIS are updated to include the 8 new values.

#### 6. Integration Design (Low/No Code)

**Integration Overview**

Not applicable. No upstream or downstream integration reads or writes these fields (per the Business SME). Email-to-Case is not used for this record type.

**Integration Type**

None

**Integration Flow**

None

**Data Mapping**

Not applicable. See Appendix A for the category-to-queue routing map.

**Error Handling & Monitoring**

Existing WU\_DISCase errors are logged through ErrorLog.errorLogEvent('WU\_DISCase', ex). Monitor the error log for WU\_DISCase entries for the first two weeks after release.

**Integration Ownership**

Not applicable

#### 7. AI-Assisted Solution Components

**AI Application Usage in Design**

Claude was used during solution design to analyze the routing metadata export and the field dependency workbook, find where the metadata is consumed in Apex, check picklist values and milestone coverage in Sandbox, and draft this template. All findings were checked against Sandbox metadata and code. No AI component is part of the delivered solution.

**Suggested Prompts**

- "Compare this DIS\_Case\_Assignment\_Method\_\_mdt export against the Create New Field Dependency tab and list any combination with no routing record."
- "Generate the CustomMetadata XML files for these 26 Classic Tier 2 routing records using the attached field values."
- "Write QA test cases that check each of the 29 Classic Tier 2 combinations routes with OLA\_Time\_\_c = 3."

#### 8. Solution Design Code / Technical Artifacts

**Code Artifacts**

- No new Apex, Flow or LWC.
- Metadata in the deployment package: CustomField Case.Primary\_Category\_\_c (new values; Platform controlling-value settings for Classic) and Case.Secondary\_Category\_\_c (new values and Primary dependencies); RecordType Case.DIS (picklist value assignments: 4 new Primary values; 4 new and 5 existing Secondary values, plus Claims, which is already present in Production); 26 CustomMetadata records DIS\_Case\_Assignment\_Method.<DeveloperName>.
- CustomField DIS\_Case\_Assignment\_Method\_\_mdt.Primary\_Category\_\_c and Secondary\_Category\_\_c (new picklist values, FR-12). No destructive changes.

**Repository / Location**

HealthEquity Salesforce source repository, standard feature branch for SF-10265 (developer to confirm branch name).

**Reusable Components**

Existing WU\_DISCase routing framework and DIS\_Case\_Assignment\_Method\_\_mdt; future DIS routing changes need only metadata records.

#### 10. Prototype / POC

**Prototype/POC Details**

No separate POC needed. The developer configures the change in the development sandbox for a walkthrough with the Business SME before QA.

**Prototype Description**

Sandbox walkthrough: create one case per new Primary Category and show the dependent Secondary list, Classic Tier 2 assignment, OLA of 3 and the milestone.

**Clickable Prototype Link**

Not applicable

**Validation Outcomes**

Pending sandbox walkthrough.

#### 11. User Story Readiness

**Dependent User Stories**

- Story 1: Picklist values, DIS record type assignments and Platform → Primary dependency (FR-1, FR-2, FR-11).
- Story 2: Field dependency changes (FR-3, FR-4).
- Story 3: Routing metadata: add picklist values, create 27 records, retain 25 (FR-5, FR-6, FR-7, FR-12).
- Story 4: Regression of unchanged routing and existing cases (FR-8, FR-9, FR-10).
- External dependency: SF-10382 (WU\_DISCase owner protection) is in Sandbox; coordinate deployment order and test class runs.

**Acceptance Criteria**

See the Functional Requirements Matrix below.

##### Functional Requirements Matrix

| **Requirement** | **Business Acceptance Criteria** |
| FR-1 Add four new Primary Category values to Case.Primary\_Category\_\_c: Bug Triage, Database Update, File Request, Project Work. Add them, and the existing value Service Recovery, to the DIS (File and Data Services) record type. Enable all five under Platform = Classic only in the Platform → Primary Category field dependency. | When a teammate creates a File and Data Services case with Platform = Classic, Bug Triage, Database Update, File Request, Project Work and Service Recovery appear in the Primary Category list alongside the retained Classic categories. They do not appear when Platform is Complink, FEDs, File Management, Legacy or v5. |
| FR-2 Add four new Secondary Category values to Case.Secondary\_Category\_\_c: Identity, Project Work, Tier 2 Review, UI/Portal. Make them available on the DIS record type. Also add five existing Secondary values that are on the field but not assigned to the DIS record type in Production: Communications, Contributions, Enrollment, Finance, SSO. Claims is already assigned in Production; it is missing in staging today, which the planned staging refresh from Production resolves (Appendix D; see Dependencies). | When a teammate selects one of the new Primary Categories, every Secondary Category that belongs to it (per FR-4) is offered and can be saved on the case, including Communications, Contributions, Enrollment, Finance and SSO. |
| FR-3 Remove the 23 Primary → Secondary field dependencies on the workbook "Remove Current Field Dependency" tab (BRD Appendix A.2). Remove the dependency only; do not deactivate or delete any picklist value. | When a teammate selects Employer - Classic, Member - Classic, Files - Posted or Script, none of the 23 removed combinations can be selected on a new case. Existing cases that carry those combinations still show and report their original values. |
| FR-4 Create the 26 new field dependencies on the workbook "Create New Field Dependency" tab and enable Service Recovery → Service Recovery for the plain Service Recovery Primary (BRD Appendix B.2, 27 rows). Retain Files - Posted / Claims and Service Recovery - Classic / Service Recovery. | For each new Primary Category, only the Secondary Categories listed for it are offered (Bug Triage 11, Database Update 11, File Request 3, Project Work 1, Service Recovery 1). Files - Posted / Claims and Service Recovery - Classic / Service Recovery are still offered. |
| FR-5 Create 27 DIS\_Case\_Assignment\_Method\_\_mdt records, one per BRD Appendix B.2 row, with Platform\_\_c = Classic, RecordType\_\_c = DIS, QueueId\_\_c = Classic Tier 2 (<Classic Tier 2 queue ID, masked>), OLA\_Days\_\_c = 3, Label = "To Classic Tier 2", and DeveloperName per Appendix A. | When a teammate submits a Classic File and Data Services case with any of the 27 combinations, it is assigned to the Classic Tier 2 queue with no manual re-routing, shows an OLA of 3 days, and gets the 3-day DIS milestone. |
| FR-6 Retain the 23 legacy DIS\_Case\_Assignment\_Method\_\_mdt records for the removed combinations without change (Appendix B; BRD Open Question 2). | After release, cases that already carry a removed combination keep their owner and OLA behavior, and no routing record is deleted. |
| FR-7 Leave the two existing Classic Tier 2 metadata records unchanged: Other\_not\_already\_listed\_Classic\_HC (Files - Posted / Claims) and Taxes (Service Recovery - Classic / Service Recovery). In Production, Claims is on the DIS record type and enabled under Files - Posted, so this combination works today. It is missing in staging only today; the planned staging refresh from Production resolves this (see Dependencies). | Cases submitted with Files - Posted / Claims or Service Recovery - Classic / Service Recovery continue to route to Classic Tier 2 with a 3-day OLA, as they do today. |
| FR-8 Make no change to combinations outside the workbook lists, including the 17 that route to Account and Data Services - Tier 1 (BRD Appendix A.3). | Cases submitted with a combination that is not part of this change keep routing to the same queue, including Account and Data Services - Tier 1, with the same OLA as before. |
| FR-9 Do not update existing cases. No data migration or value conversion. | Existing open and closed cases keep their current Primary and Secondary Category, owner and OLA values after release, and remain viewable and reportable. |
| FR-10 Make no Apex changes. WU\_DISCase continues to own routing and OLA assignment, including the SF-10382 owner-protection logic. | Cases created from the Client Solutions Console and through the agent runtime are saved without error and assigned to the queue defined in the routing metadata. |
| FR-11 Uncheck "Script" under Platform = Classic in the Platform → Primary Category field dependency. All four of its Classic Secondary Categories are removed under FR-3, and Script is enabled only for Classic. Keep the value active for historical cases. | When a teammate creates a Classic File and Data Services case, Script is no longer offered as a Primary Category. Existing cases with Script still show and report it. |
| FR-12 Add the values the new routing records need to the picklist fields on DIS\_Case\_Assignment\_Method\_\_mdt. Primary\_Category\_\_c: Bug Triage, Database Update, File Request, Project Work. Secondary\_Category\_\_c: Communications, Enrollment, Finance, Identity, Project Work, SSO, Tier 2 Review, UI/Portal. Deploy them before or with the FR-5 records. | All 27 routing records deploy without error, and each one shows the same Primary and Secondary values a teammate selects on the case. |

**Definition of Ready Checklist**

- Approved category lists attached (Classic Salesforce Queue Rework (Changes Only), version 3) and BRD dated 11/20/2026.
- Production picklist values confirmed, including "Service Recovery - Classic" and "Term By Omission (TBO)".
- Platform → Primary Category dependency confirmed from the Production UI API export of 11/20 (Appendix C; identical to staging): Platform\_\_c controls Primary\_Category\_\_c, and 10 Primary values are enabled under Classic today.
- Primary → Secondary dependency and DIS record type availability confirmed from the Production UI API export of 11/20 (Appendix D): Script has exactly four Classic Secondaries, and five existing Secondary values must be added to the DIS record type in Production (six in staging, including Claims).
- Routing metadata create list approved by the SA (Appendix A); legacy records retained (Appendix B).
- Assignment path confirmed: File and Data Services (DIS) cases are assigned only through DIS\_Case\_Assignment\_Method\_\_mdt, not standard Case assignment rules (SA, 11/20/2026; closes BRD Open Question 3, item 4).
- SF-10382 deployment sequence agreed.
- Staging refresh from Production complete, and post-refresh picklist checks match Appendices C and D.
- QA test data plan ready: one case per combination in the QA sandbox.
- Estimates entered for SA, Dev and QA.

#### 12. Testing Strategy

**Test Approach**

Functional testing in the QA sandbox for each of the 29 Classic Tier 2 combinations (27 new plus 2 retained), negative testing for removed combinations, regression for unchanged routing and existing cases, then UAT with the Business SME in the UAT sandbox. Run WU\_DISCaseTest and CaseTriggerHandlerTest during deployment validation.

**Test Scenarios**

- Each of the 27 combinations in BRD Appendix B.2 routes to Classic Tier 2 with OLA\_Time\_\_c = 3 and the DIS, 3 milestone.
- Files - Posted / Claims and Service Recovery - Classic / Service Recovery still route to Classic Tier 2.
- Service Recovery / Service Recovery (plain Primary) routes to Classic Tier 2 with OLA\_Time\_\_c = 3.
- An existing case with a removed combination keeps its owner and OLA when edited (legacy records retained).
- None of the 23 removed combinations can be selected on a new case.
- Claims, Communications, Contributions, Enrollment, Finance and SSO are offered under their new Primary Categories on a DIS case (Appendix D).
- Files - Posted / Claims is still selectable and routes to Classic Tier 2.
- With Platform = Classic, the Primary list matches Appendix C (14 values, including the 4 new ones and Service Recovery, and excluding Script). With Platform = v5 or Complink, the 4 new values do not appear.
- An existing case with a removed combination still opens, saves and reports with its original values.
- Tier 1 combinations (for example Employer - Classic / Merge/Split Employers) still route to Account and Data Services - Tier 1.
- A case with Delivery Due Date filled keeps Calculate\_OLA\_\_c = true and does not get OLA\_Time\_\_c from the metadata.
- A case with Origin "Email - COBRA Errors - HQY" keeps its owner.
- Manually reassigning a DIS case to Classic Tier 2 is allowed; reassigning to a non-DIS queue or user is blocked.
- Case created through the agent runtime saves without rollback and ends with Owner = Classic Tier 2 (SF-10382 regression).
- Changing the category on an existing case does not change its owner.

#### 13. Change Management

**Knowledge Article Required**

Yes

**Documentation Location**

Data Services knowledge base / case assignment matrix (business-owned; location set by the Product Owner).

**Documentation Summary**

Updated Classic category guide for submitters: the four new Primary Categories and their Secondary Categories, which old combination each one replaces (Appendix A), and a note that changing a category after submission does not move the case. Business SME updates the case assignment matrix after Production release.

#### 14. Risks, Dependencies, Assumptions

**Risks**

- A picklist value spelling mismatch between the dependency and the metadata (for example "Service Recovery" vs. "Service Recovery - Classic") leaves cases unrouted.
- If the new Primary values are not enabled under Classic in the Platform → Primary dependency, submitters cannot see them even though they exist on the record type.
- If Communications, Contributions, Enrollment, Finance and SSO are not added to the DIS record type, 8 of the 27 combinations cannot be selected, even with dependencies and routing records in place.
- Staging and Production are out of sync today: Claims is missing from the DIS record type in staging, and the Secondary Category export differs. If the planned refresh from Production slips or is incomplete, build and testing in staging would not reflect Production behavior.
- Two Service Recovery Primaries (Service Recovery and Service Recovery - Classic) will both appear under Classic, which may confuse submitters, the problem this feature sets out to fix.
- If the FR-12 values are missing from the routing metadata picklists, the 27 routing records fail to deploy or do not match case values.
- Deployment conflict with SF-10382, which changed WU\_DISCase in Sandbox on 11/19.
- Partial deployment (dependencies without metadata, or the reverse) causes a window of unrouted or unselectable combinations.
- Historical scope expansion during DIS UAT (raised 11/4).

**Mitigation Plans**

- Build metadata keys from the Production picklist values; QA checks each key against a created case.
- Include the Platform → Primary dependency in the deployment package; QA checks the Classic column against Appendix C.
- Include the DIS record type picklist assignments for the 4 new and 5 existing Secondary values in the package, plus Claims (no-op in Production); QA checks Appendix D.
- Staging is scheduled to be refreshed from Production before development begins. After the refresh, re-run the Primary\_Category\_\_c and Secondary\_Category\_\_c UI API checks in staging and confirm they match Appendices C and D before build starts.
- Confirm with the Product Owner that both Service Recovery Primaries should stay under Classic; if not, uncheck Service Recovery - Classic under Classic (value stays active).
- Retrieve DIS\_Case\_Assignment\_Method\_\_mdt field metadata from Production and add the FR-12 values in the same package as the records.
- Deploy after SF-10382, or bundle with it, and run WU\_DISCaseTest in validation.
- Ship picklist, dependency, record type and metadata changes in one deployment.
- Hold UAT to the Functional Requirements Matrix; route new asks to a follow-up Aha! record.

**Dependencies**

- SF-10382 (WU\_DISCase owner protection) deployment sequencing.
- Planned staging refresh from Production before development begins. This resolves the known staging differences (Claims on the DIS record type and its Files - Posted and Member - Classic dependencies) and gives the build a Production-accurate baseline for the routing metadata picklists (FR-12). Development should not start until the refresh is complete.
- Business SME availability for UAT.
- Post-release case assignment matrix update by Business SME.

**Assumptions**

- The version 3 workbook is the approved scope: 4 Primary values, 4 Secondary values, 23 dependencies removed, 26 created, 2 retained.
- Routing metadata in Production matches Sandbox (verified 11/20). WU\_DISCase in Production (last modified 7/16/2026) contains the routing logic this feature relies on but predates SF-10382.
- No Flow, integration or Omni-Channel configuration reads these category values.
- DIS cases are assigned only through DIS\_Case\_Assignment\_Method\_\_mdt; the active Case assignment rule (CaseEnhancedRules) does not route them (confirmed by the SA, 11/20/2026).
- The 8 new values, the Service Recovery Primary and the 5 existing Secondary values need to be available only on the DIS (File and Data Services) record type.
- Routing metadata picklist values were checked in Sandbox; Production values are assumed to match and are confirmed after the staging refresh and at retrieve time (FR-12).

#### 15. Solution Review & Approval

**Review Stakeholders**

Product Owner (PO), Solution Architect (SA), Developer (Developer), QA (QA), Business SME (Business SME), Pod 1 lead (Pod 1).

**Approval Status**

Pending solution review

**SA Estimate**

4 hours (proposed): design, metadata diff review, QA support

**Dev Estimate**

8–12 hours (proposed): picklist values, dependencies, record type assignments, routing metadata picklist values, 27 metadata records, deployment

**QA Estimate**

8–12 hours (proposed): 29 routing scenarios, negative and regression tests, UAT support

#### Appendix A — New Routing Metadata Records (27)

All records: Label "To Classic Tier 2"; Platform\_\_c = Classic; RecordType\_\_c = DIS; QueueId\_\_c = <Classic Tier 2 queue ID, masked>; OLA\_Days\_\_c = 3.

| **Primary Category** | **Secondary Category** | **Proposed DeveloperName** | **Replaces** |
|----------------------|------------------------|------------------------------------------------|------------------------------------------|
| Bug Triage | UI/Portal | Classic\_Bug\_Triage\_UI\_Portal | Employer - Classic / Portal |
| Bug Triage | Enrollment | Classic\_Bug\_Triage\_Enrollment | Employer - Classic / Product |
| Bug Triage | Contributions | Classic\_Bug\_Triage\_Contributions | Employer - Classic / Bug Triage |
| Bug Triage | Mobile | Classic\_Bug\_Triage\_Mobile | Employer - Classic / Mobile |
| Bug Triage | Investments | Classic\_Bug\_Triage\_Investments | Employer - Classic / Financial |
| Bug Triage | Reimbursement Account | Classic\_Bug\_Triage\_Reimbursement\_Account | Employer - Classic / Reimbursement Plan |
| Bug Triage | Finance | Classic\_Bug\_Triage\_Finance | Employer - Classic / 401k |
| Bug Triage | Card | Classic\_Bug\_Triage\_Card | Employer - Classic / Advisor |
| Bug Triage | Communications | Classic\_Bug\_Triage\_Communications | Files - Posted / Bug Triage |
| Bug Triage | Identity | Classic\_Bug\_Triage\_Identity | Member - Classic / Bug Triage |
| Bug Triage | SSO/Balance Share | Classic\_Bug\_Triage\_SSO\_Balance\_Share | Employer - Classic / SSO/Balance Share |
| Database Update | UI/Portal | Classic\_Database\_Update\_UI\_Portal | Member - Classic / Portal |
| Database Update | Enrollment | Classic\_Database\_Update\_Enrollment | Member - Classic / Reimbursement Account |
| Database Update | Contributions | Classic\_Database\_Update\_Contributions | Script / Dev Run Request |
| Database Update | Mobile | Classic\_Database\_Update\_Mobile | Script / Adhoc Report |
| Database Update | Claims | Classic\_Database\_Update\_Claims | Member - Classic / Claims |
| Database Update | Investments | Classic\_Database\_Update\_Investments | Member - Classic / Investments |
| Database Update | Reimbursement Account | Classic\_Database\_Update\_Reimbursement\_Ac | Script / DataBricks Report |
| Database Update | Finance | Classic\_Database\_Update\_Finance | Member - Classic / Financial |
| Database Update | Card | Classic\_Database\_Update\_Card | Member - Classic / Card |
| Database Update | Identity | Classic\_Database\_Update\_Identity | Script / Service Recovery |
| Database Update | SSO | Classic\_Database\_Update\_SSO | New combination |
| File Request | Term By Omission (TBO) | Classic\_File\_Request\_Term\_By\_Omission\_TB | Files - Posted / Term By Omission (TBO) |
| File Request | Tier 2 Review | Classic\_File\_Request\_Tier\_2\_Review | New combination |
| File Request | Call Request | Classic\_File\_Request\_Call\_Request | Employer - Classic / Call Request |
| Project Work | Project Work | Classic\_Project\_Work\_Project\_Work | New combination |
| Service Recovery | Service Recovery | Classic\_ServiceRecovery\_ServiceRecovery | New routing record (BRD Open Question 1) |

**Retained, unchanged (2):** Other\_not\_already\_listed\_Classic\_HC (Files - Posted / Claims); Taxes (Service Recovery - Classic / Service Recovery).

#### Appendix B — Legacy Routing Metadata Records Retained (23)

Retained without change per BRD Open Question 2. These records stay in DIS\_Case\_Assignment\_Method\_\_mdt but cannot match new cases once their combinations are removed (FR-3).

| **Current Primary Category** | **Current Secondary Category** | **DeveloperName** |
|------------------------------|--------------------------------|------------------------------------------------|
| Employer - Classic | 401k | Authentication\_Authorization |
| Employer - Classic | Advisor | Rollovers |
| Employer - Classic | Bug Triage | Employer\_Portal |
| Employer - Classic | Call Request | Trade\_File\_Processing |
| Employer - Classic | Financial | Billing\_HC |
| Employer - Classic | Mobile | Outbound\_SSO |
| Employer - Classic | Portal | Card\_Management |
| Employer - Classic | Product | Mobile\_Web |
| Employer - Classic | Reimbursement Plan | Console |
| Employer - Classic | SSO/Balance Share | Mobile\_App |
| Files - Posted | Bug Triage | Classic\_Files\_Posted\_Bug\_Triage |
| Files - Posted | Term By Omission (TBO) | Classic\_Files\_Posted\_Term\_by\_Omission\_TB |
| Member - Classic | Bug Triage | Advisor |
| Member - Classic | Card | Distributions |
| Member - Classic | Claims | Inbound\_SSO\_Troubleshooting |
| Member - Classic | Financial | Other\_not\_already\_listed\_HC1 |
| Member - Classic | Investments | Broker\_Portal |
| Member - Classic | Portal | Account\_Management |
| Member - Classic | Reimbursement Account | Login\_General |
| Script | Adhoc Report | Partner\_Portal |
| Script | DataBricks Report | Other\_non\_contribution\_configurator |
| Script | Dev Run Request | Member\_Portal |
| Script | Service Recovery | Transfers |

#### Appendix C — Platform → Primary Category, Classic Column (DIS Record Type)

Source: Production UI API picklist-values export for record type <DIS record type ID, masked>, 11/20/2026 (identical to staging). Platform index Classic = 0.

| **Primary Category** | **Classic today** | **Classic after release** |
|----------------------------|--------------------|------------------------------------------------|
| API Access | Enabled | Enabled |
| Card (also v5) | Enabled | Enabled |
| Custom Files | Enabled | Enabled |
| Data Exchange | Enabled | Enabled |
| Employer - Classic | Enabled | Enabled (Tier 1 Secondaries remain) |
| File - Not Processed | Enabled | Enabled |
| Files - Posted | Enabled | Enabled (Claims and Tier 1 Secondaries remain) |
| Member - Classic | Enabled | Enabled (Tier 1 Secondaries remain) |
| Script | Enabled | Removed (FR-11) |
| Service Recovery | Not on record type | Enabled (FR-1) |
| Service Recovery - Classic | Enabled | Enabled |
| Bug Triage | Not on record type | Enabled (FR-1) |
| Database Update | Not on record type | Enabled (FR-1) |
| File Request | Not on record type | Enabled (FR-1) |
| Project Work | Not on record type | Enabled (FR-1) |

#### Appendix D — Secondary Categories for the Classic Tier 2 Combinations (DIS Record Type)

Source: Production UI API picklist-values export for Secondary\_Category\_\_c, record type <DIS record type ID, masked>, 11/20/2026. Staging differs only for Claims as of 11/20; resolved by the planned refresh from Production.

| **Secondary Category** | **On DIS record type today (Production)** | **Classic Primary today** | **Classic Primary after release** |
|------------------------|-------------------------------------------|------------------------------------|----------------------------------------------|
| UI/Portal | No (new value) | — | Bug Triage, Database Update |
| Identity | No (new value) | — | Bug Triage, Database Update |
| Tier 2 Review | No (new value) | — | File Request |
| Project Work | No (new value) | — | Project Work |
| Enrollment | No (add to record type) | — | Bug Triage, Database Update |
| Contributions | No (add to record type) | — | Bug Triage, Database Update |
| Finance | No (add to record type) | — | Bug Triage, Database Update |
| Communications | No (add to record type) | — | Bug Triage |
| Claims | Yes (missing in staging until refresh) | Files - Posted, Member - Classic | Database Update, Files - Posted |
| SSO | No (add to record type) | — | Database Update |
| Mobile | Yes | Employer - Classic | Bug Triage, Database Update |
| Investments | Yes | Member - Classic | Bug Triage, Database Update |
| Reimbursement Account | Yes | Member - Classic | Bug Triage, Database Update |
| Card | Yes | Member - Classic | Bug Triage, Database Update |
| SSO/Balance Share | Yes | Employer - Classic | Bug Triage |
| Term By Omission (TBO) | Yes | Files - Posted | File Request |
| Call Request | Yes | Employer - Classic | File Request |
| Service Recovery | Yes | Script, Service Recovery - Classic | Service Recovery - Classic, Service Recovery |

After FR-3 and FR-11, Adhoc Report, DataBricks Report and Dev Run Request have no Classic Primary (they stay under Script/Report - Complink or - V5 where enabled today). Employer - Classic keeps 5 Tier 1 Secondaries, Member - Classic keeps 6, and Files - Posted keeps 6 plus Claims.

## Description / Business Requirement

Context only (the feature has Requirements). Request to enhance the current Primary and Secondary Category structure by updating existing category wording, adding four new Primary Categories and four new Secondary Categories, and aligning the associated field mapping for clearer issue categorization. The Description links to a field dependency workbook and a Business Requirements document (links not stored).

## Notable Comments

- 2026-11-04 — Feature ownership and scope discussed with POD 1. Feature noted as targeted for Sprint 16 at that time (Aha! now shows Sprint 15). DIS work has historically had scope expansion during UAT; ownership to be followed up.
- 2026-11-23 — Solution Review found a dependency on the Agent Force Agent feature (SF-10382), which relies on DIS case-assignment metadata and DIS knowledge articles. New routing values may need matching updates there. Impact to be added to feature and UAT scope if identified.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
