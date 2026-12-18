# SF-10060 — Field updates to Knowledge article classification meta-data to support optimization (no code)

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10060 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Grooming Complete |
| POD | POD Team 2 (Knowledge & Salesforce AI) |
| QA owner | Gopala Krishna Tadi |
| Dev owner | Jagan Velraj |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-10060 |

## Requirements

<!-- One block per linked requirement. If there are none, write "None linked." -->

### SF-10060-1 — Field updates to Knowledge article classification meta-data to support optimization (no code)

# Requirement: **SF-10060-1 -** Field updates to Knowledge article classification meta-data to support optimization (no code)

1. **Feature Overview**

**Feature Name:** Field updates to Knowledge article classification meta-data to support optimization (no code)

**Aha!:** SF-10060 — https://healthequity.aha.io/features/SF-10060

**Product Owner:** Amy Larion

**Solution Architect:** Vishal Khanna

**Developer / QA:** Jagan Velraj / Gopala Krishna Tadi

**Related Systems/Components:**

- Salesforce Knowledge (Knowledge\_\_kav);
- AI Knowledge Recommendations (text-field dependency — see Key Design Decisions);
- Data Categories (considered as an alternative, not selected for this release — see Open Questions)

**Business Stakeholder:**

- Ashley Parrott (Business SME),
- Support Services

**Problem Statement:** Current Knowledge metadata fields do not consistently categorize article content, making it difficult to distinguish article purpose, intended audience, process ownership, and applicable products/platforms.

**Expected Outcomes:** Knowledge authors can tag articles with structured, reportable metadata (Article sub-type, audience _(this should be Audience Group)_, product, platform, intent) instead of open text, improving search, governance, and reporting — including the SME's stated need to report on articles by group (e.g., all Member Services articles, all Client-facing articles).

**Success Metrics:** Ability to run a reliable count/report of articles by Audience group and by Article Sub-Type immediately post-release.

**Dashboard/Query recommendation:** Build a Knowledge Article report grouped by the new Audience _(Audience Group)_ and Article Sub-Type fields, run once pre-release (baseline, should be ~0 populated) and once 30 days post-release (adoption check).

1. **Solution Summary**

**Proposed Solution Approach:**

1. Create two net-new fields (Article Sub-Type, Audience (better call it Audience Group))
2. Create three 3 new fields that sit alongside the existing/old Product/Platform/Intents text fields rather than converting them in place.
3. Additionally, remove the Vendor Partner field from the Knowledge page layout..
   1. Exception - do not remove from the Training page layout
4. Create Flow to grab data from the new picklist field, and populate the related old text field, so that AI Knowledge Recommendation can continue to have the latest up to date information about the knowledge article.

**Key Design Decisions:**

- Product/Platform/Intents are **not** being converted from text → picklist.

Per Kendall's note, AI Knowledge recommendation can only read a text field, so the existing text fields (Products\_\_c, Platforms\_\_c, Intents\_\_c) must stay intact and continue to be populated. New picklist fields will be added alongside them for structured reporting.

- ⚠️ **Naming collision found in PROD:** Audience\_\_c already exists on Knowledge\_\_kav as a single-select picklist (Internal/External).

The new Audience field (multi-select, 6 org-group values) cannot reuse that API name — needs a new API name, and a decision on whether the old field is retired or kept for its original purpose.

The proposed new field may be called "**Audience Group**".

- ⚠️ **Conceptual overlap found in PROD:** Type\_of\_Article\_\_c already exists (values: Client Service Pages / Member Service Pages / Client and Partner Pages) — different values than the requested Article Sub-Type, but overlapping intent. Needs a decision on whether it's deprecated once Article Sub-Type ships.

**Solution Classification:** Config

- 5 new custom fields,
- page layout updates
- light data migration (export/backfill of existing article values into new picklists).
- Flow to move new picklist value to old text field

**Execution Path:**

- SA/Admin-led field build and layout changes;
- Developer support for the backfill/import step;
- QA validates picklist values and reporting.

1. **User Experience & Wireframes**

No new UI/screens

Simply adding standard picklist and multi-select picklist fields on the existing Knowledge Article edit/view layout.

1. **Process Design**

**Current State:** Knowledge authors tag Product, Platform, and Intent as free text (Products\_\_c, Platforms\_\_c, Intents\_\_c), with no structured Article Sub-Type or audience-group field.

The existing Audience\_\_c field only distinguishes Internal vs. External,

and Vendor\_Partner\_\_c is visible on the layout for a narrower training-article use case. There's no reliable way to report on articles by functional group (Member Services vs. Client Services, etc.).

**Future State:** Authors select from structured picklists for Article Sub-Type, Audience (group), Product, Platform, and Intent, enabling direct reporting (e.g., "all Member Services articles").

The legacy free-text fields remain populated in parallel (via a Flow), solely to keep feeding AI Knowledge recommendations.

Vendor Partner no longer appears on the layout.

**Automation Components:** None — this is manual tagging by authors going forward. The initial backfill of historical articles is a one-time data load, not ongoing automation.

**Business Rules:** Existing values in Products\_\_c, Platforms\_\_c, and Intents\_\_c wont be deleted or altered — they must remain intact and populated for AI Knowledge recommendation to keep functioning.

1. **Data Model & Data Design**

**Platform:** Salesforce — object Knowledge\_\_kav

**Current State:**

| **Field (label)**           | **API Name**           | **Current Data Type** | **Current Values**                                                   |
|-----------------------------|------------------------|-----------------------|----------------------------------------------------------------------|
| Type of Article             | Type\_of\_Article\_\_c | Picklist (255)        | Client Service Pages, Member Service Pages, Client and Partner Pages |
| (Note - field to be hidden) |                        |                       |                                                                      |
| Audience                    | Audience\_\_c          | Picklist (255)        | Internal, External                                                   |
| Products                    | Products\_\_c          | Text (150)            | Free text                                                            |
| Platforms                   | Platforms\_\_c         | Text (200)            | Free text                                                            |
| Intents                     | Intents\_\_c           | Text (50)             | Free text (added under SF-9225)                                      |
| Vendor Partner              | Vendor\_Partner\_\_c   | Picklist (255)        | All, Conduent, Teleperformance                                       |

**Proposed Net-New Fields:**

| **Proposed Field**   | **Proposed Data Type** | **Values**                                                                                                           | **Current State**                                                                                             |
|----------------------|------------------------|----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| Article Sub-Type     | Single-select picklist | Procedure, Reference, Form & Documentation Guide, Policy & Compliance, Escalation & Routing, Quick Reference         | No equivalent field exists by this name (conceptual overlap with Type\_of\_Article\_\_c — see Open Questions) |
| Audience Group (new) | Multi-select picklist  | Member Services, Client Services, Broker Services, Operations/Internal, Management/Leadership, Training/Facilitation | Name conflicts with existing Audience\_\_c — needs new API name (see Open Questions)                          |

**Proposed New Fields for Existing ones (added as new parallel fields, old field retained unchanged):**

| **Field** | **Current Data Type (unchanged)**           | **Proposed New Field Data Type & API Name**              | **Current Values (retained)** | **Proposed New Values** |
|-----------|---------------------------------------------|----------------------------------------------------------|-------------------------------|-------------------------|
| Product   | Text (150) — Products\_\_c, retained as-is  | Multi-select picklist (new field) — Product\_2\_\_c      | Free text                     | HSA, HCFSA, DCFSA, LPFSA, HRA, LSA, Commuter - Transit, Commuter - Parking, Cobra, Direct Bill, State Continuation, Cash Card, Marketplace, Not Applicable |
| Platform  | Text (200) — Platforms\_\_c, retained as-is | Multi-select picklist (new field) — Platform\_2\_\_c     | Free text                     | Classic, V5, Complink, FEDs, Salesforce, Platform Agnostic |
| Intents   | Text (50) — Intents\_\_c, retained as-is    | Single-select picklist (new field) — Intents\_2))c       | Free text                     | Account Setup & Maintenance, Eligibility & Enrollment, Contributions, Claims & Reimbursements, Card & Payments, Distributions & Investments, COBRA / Direct Bill / State Continuation, Commuter Benefits, Compliance & Regulatory, Communications & Outreach, Portal & Login / Authentication, EDI & File Integration, Reporting, Escalation & Routing, Salesforce / Tools & Systems |

**Field-Level Security:** New fields need View/Edit granted to whatever profile(s)/permission set(s) Knowledge authors and admins currently use — TBD, needs confirmation (see Open Questions).

**Page Layout Updates:**

- Add: Article Sub-Type, Audience (Group) (new), Product (new), Platform (new), Intents (new) to the Knowledge Article layout.
- Remove: Vendor Partner (Vendor\_Partner\_\_c) from the layout. The field itself is untouched — it just comes off the layout.

**Data Governance Considerations:** This is article classification metadata only — no PHI/PII/member data involved.

1. **Integration Design**

Not applicable — no integrations built or modified.

1. **AI-Assisted Solution Components**

Claude was used to help analyze the PROD schema, cross-check the ticket against existing fields, and draft this document. Separately and more directly relevant to the solution itself:

AI Knowledge recommendation's dependency on text fields (not picklists) is the reason the Product/Platform/Intents approach is additive rather than a straight type conversion.

1. **Solution Design Code / Technical Artifacts**

- No Apex or triggers expected.
- A data migration/import file (CSV or Data Loader job) for backfilling existing article records' new picklist values, built from the Section 5 value mapping and Ashley Parrott's taxonomy spreadsheet.
- A flow is required to auto populate the three old text fields.

1. **Prototype / POC**

Not applicable — config-only field/layout change.

1. **User Story Readiness**

**Proposed Implementation Sequence:**

1. **Org-wide dependency scan** on Products\_\_c, Platforms\_\_c, Intents\_\_c, and Vendor\_Partner\_\_c — confirm none are referenced in a flow, validation rule, report type, or integration that would break when Vendor Partner comes off the layout or when new fields are added.
2. **Back up / export current values** for all existing Knowledge Articles on Products\_\_c, Platforms\_\_c, Intents\_\_c (and Audience\_\_c / Type\_of\_Article\_\_c for reference) — full data export, taken _before_ any field or layout change, so there's a clean pre-change snapshot to restore from or map against.
3. **Build the 5 new fields** (Article Sub-Type, Audience [new API name], Product, Platform, Intents) in sandbox first — metadata-only, no data yet.
4. **Build the old-value → new-picklist mapping** for Product, Platform, and Intents from the exported data (Article Sub-Type and Audience have no prior data, so these are manually tagged going forward rather than backfilled from a mapping).
5. **Update the page layout:** add the 5 new fields, remove Vendor Partner — contingent on Step 1 confirming it's safe to do so.
6. **Grant field-level security** on all 5 new fields to the relevant profiles/permission sets.
7. **Import the mapped values** back into the new picklist fields for existing articles (bulk load), while leaving Products\_\_c, Platforms\_\_c, and Intents\_\_c untouched so AI Knowledge recommendation keeps working off them.
8. **Build the Flow on Knowledge object, to grab the picklist value from the new fild, and auto set on the related old fields. If multiple values are selected, use a comma to separate the values in the text field.**
9. **QA/UAT in sandbox:** validate picklist/multi-select behavior, confirm reporting works (e.g., "all Member Services articles"), and confirm the old text fields are still intact and feeding AI recommendations correctly.
10. **Deploy to production** via the standard change pipeline; repeat the export → import backfill against PROD using the sandbox-validated mapping.
11. **Post-release validation:** compare the pre-change export against the post-import picklist values to confirm no records were missed or mis-mapped; update Knowledge-authoring documentation/training.

**Functional Requirements:**

| **ID** | **Requirement** | **Priority** |
|--------|-----------------|--------------|
| FR-01  | Add Article Sub-Type (single-select picklist, 6 values) to Knowledge\_\_kav and the article layout | Must |
| FR-02  | Add a new Audience field (multi-select picklist, 6 values) under a non-conflicting API name | Must |
| FR-03  | Add new Product, Platform, and Intents picklist fields without altering or clearing Products\_\_c, Platforms\_\_c, Intents\_\_c | Must |
| FR-04  | Remove Vendor Partner field from the Knowledge Article page layout (field itself untouched) | Must |
| FR-05  | Export pre-change values for Products\_\_c/Platforms\_\_c/Intents\_\_c prior to any field work | Must |
| FR-06  | Backfill/import mapped values into the new picklist fields for existing articles | Should |
| FR-07  | Grant FLS on all 5 new fields to Knowledge author/admin profiles or permission sets | Must |
| FR-08  | Value from the new picklist field should auto set to corresponding old text field. (Example: value in Product\_2\_\_c should save to Product\_\_c) | Must |

**Acceptance Criteria:**

- AC-01: Given a Knowledge author opens an article, when they view the layout, then Article Sub-Type, Audience, Product, Platform, and Intents all appear as picklist/multi-select fields, and Vendor Partner does not appear.
- AC-02: Given the pre-change data export, when the new picklist fields are populated post-import, then every article's mapped value traces back to its original free-text value with no silent data loss.
- AC-03: Given AI Knowledge recommendation runs after this release, when it reads article metadata, then Products\_\_c, Platforms\_\_c, and Intents\_\_c are still populated exactly as before.
- AC-04: Given a report is run grouping by the new Audience field, then articles tagged "Member Services" (etc.) return correctly.

1. **Testing Strategy**

Sandbox validation of field creation, layout changes, and the backfill import against a copy of PROD data, followed by a spot-check reconciliation (export vs. post-import) before promoting to production. QA to confirm AI Knowledge recommendation still functions against the untouched text fields.

1. **Change Management**

**Knowledge Article Required:** Yes — update internal documentation for Knowledge authors on how to use the 5 new fields, and that Vendor Partner is no longer on the layout.

1. **Risks, Dependencies, Assumptions**

**Risks:**

- R-01: If the org-wide dependency scan is skipped, removing Vendor Partner from the layout or touching the old text fields could silently break a flow, report, or integration.
- R-02: The Audience naming collision (Section 2) isn't yet resolved — if the new field is built without a naming decision, it will fail at creation or create a confusing duplicate.
- R-03: Backfill mapping for Product/Platform/Intents may not have a clean 1:1 match for every historical free-text value — some old values may not cleanly map into the new fixed picklist options.

**Mitigation Plans:**

- Run the dependency scan and resolve the Audience naming decision before any field creation begins.
- Flag any unmapped legacy values during the export/mapping step (Section 11, step 4) for manual review rather than guessing a mapping.

**Dependencies:**

- Ashley Parrott's taxonomy spreadsheet (referenced in the Aha comment thread) as the source of truth for final field values.
- SA/Admin availability to run the dependency scan and build the fields.

**Assumptions:**

- No Apex or integration code reads Products\_\_c, Platforms\_\_c, Intents\_\_c, or Vendor\_Partner\_\_c in a way that would break from this change (to be confirmed by the dependency scan, not assumed).
- Data Categories (the alternative approach Anudeep raised) is out of scope for this release.

1. **Solution Review & Approval**

**Review Stakeholders:** Ashley Parrott (Business SME), Amy Larion (Product Owner), Vishal Khanna (Solution Architect), Jagan Velraj (Developer), Gopala Krishna Tadi (QA)

**Approval Status:** Grooming Complete (per Aha workflow status); Solution Review marked Completed 9/24/2026 per custom field, though the open items below suggest a few design decisions are still outstanding.

**Open Questions**

1. **Audience naming conflict:** Audience\_\_c already exists in PROD (Internal/External). What should the new multi-select Audience field's API name/label be, and does the old field get retired, renamed, or left as-is for a different purpose?
2. **Article Sub-Type vs. Type of Article:** Type\_of\_Article\_\_c already exists with different values (Client Service Pages / Member Service Pages / Client and Partner Pages). Does this get deprecated once Article Sub-Type ships, or do both remain in use for different purposes?
3. **Dependent picklist:** Per Amy Larion's 9/24 comment — will Article Sub-Type be a dependent picklist (e.g., dependent on Intents or another field), or fully independent?
4. **Legacy value mapping:** For historical free-text values in Products\_\_c/Platforms\_\_c/Intents\_\_c that don't cleanly map to a new fixed picklist option, how should those be resolved — left unmapped, defaulted to a catch-all value (e.g., "Not Applicable"), or manually reviewed article-by-article?
5. **Org-wide dependency scan ownership:** Who runs the dependency scan on the 4 existing fields before layout/field work begins, and when?
6. **Field-level security:** Which specific profiles/permission sets need View/Edit on the 5 new fields?
7. **Old field visibility going forward:** Now that Products\_\_c/Platforms\_\_c/Intents\_\_c must stay populated for AI Knowledge recommendation, should they remain visible on the layout (editable by authors) or be hidden/read-only now that the new picklists are the primary author-facing fields?
8. **Taxonomy sheet reconciliation:** Does Ashley Parrott's SharePoint taxonomy spreadsheet referenced in the comment thread match the values listed in the ticket exactly, or does it contain additional detail (e.g., for Intents) not reflected here?
9. **Sizing/timeline:** Amy Larion's comment estimated this as a "size 3" given the 2 additions + 3 parallel field builds + backup/restore + layout edit — is that sizing and the current Sprint 13 target still accurate given the open design decisions above?

## Description / Business Requirement

<!-- Context only when Requirements exist. This is the test source only when "Requirements" above says "None linked." -->

**BLUF:** To support Knowledge process and performance optimization;

- add Article Sub-Types
- and Audience fields
- convert Product/Platform/Intents to structured picklists instead of open text,
- remove Vendor Partner field from Knowledge page layout.

**Requested by / Business SME:** Ashley Parrott

**Object:**

- Object: Knowledge (`Knowledge__kav`)
- Reference record: <Salesforce record link>

**The Change Exactly:**

**Add 2 new fields:**

- **Article Sub-Type**
  - Definition: Type of article
  - Data Type: Single value picklist/drop down
  - Values:
    - Procedure,
    - Reference,
    - Form & Documentation Guide,
    - Policy & Compliance,
    - Escalation & Routing,
    - Quick Reference
- **Audience**
  - Definition: who the article is intended for (internal)
  - Data Type: Multi-Select Picklist with 6 options
  - Values:
    - Member Services,
    - Client Services,
    - Broker Services,
    - Operations/Internal,
    - Management/Leadership,
    - Training/Facilitation
  - Current Categories (visibility on who can see this article)
  - I need to be able to report on articles that pertain to a specific group aka Member Service articles, all Client Facing articles
  - New field Audience

**Add New Fields (instead of update the Data types) on 3 existing Knowledge fields**

- The request is to change the data type on the Text fields below to a structured picklist/dropdown.
  - Ashley says it is ok to remove the old/existing data in these fields by changing the type, however we could replace with new fields if SA recommends it.
- Data Export: old values from production prior to change.
- Data Upload: import new values upon release.

- **Product:**
  - Data Type: Multi-Select Picklist
  - Values HSA, HCFSA, DCFSA, LPFSA, HRA, LSA, Commuter - Transit, Commuter - Parking, Cobra, Direct Bill, State Continuation, Cash Card, Marketplace, Not Applicable
- **Platform:**
  - Data Type: multi-select picklist
  - Values: Classic, V5, Complink, FEDs, Salesforce, Platform Agnostic
- **Intents:**
  - Data Type: Single Select picklist
  - Definition: topics 1 article answers a single question,
  - Values: (Provided in sheet) Account Setup & Maintenance, Eligibility & Enrollment, Contributions, Claims & Reimbursements, Card & Payments, Distributions & Investments, COBRA / Direct Bill / State Continuation, Commuter Benefits, Compliance & Regulatory, Communications & Outreach, Portal & Login / Authentication, EDI & File Integration, Reporting, Escalation & Routing, Salesforce / Tools & Systems

**Remove from the current page layout:**

- Vendor Partner field (from Layout)

**Why this is Important:**

- Current Knowledge metadata fields do not consistently categorize Knowledge content, making it difficult to distinguish article purpose, audience, process ownership, and applicable products/platforms. We'd like to update some of the existing fields to be structured picklists instead of open text fields.

**Note:** In AI Knowledge reco it can only **use a text field.** (Kendall) We would need to keep the old and create a new picklist that populate the text field to use with Knowledge recommendations mapping.

**Data Categories** is an option (Anudeep) - Part of Knowledge. Admins would have to update the data categories with the business Ops maintaining field level organization. The benefit is we can use data retrievers to look at the data categories for bot and knowledge. Used today to control.

## Notable Comments

<!-- Only comments that change scope, acceptance or testing. Mask names and data. -->

- 2026-09-23 — Groomed with the business SME; a field-values taxonomy spreadsheet was provided (SharePoint link omitted).
- 2026-09-24 — Review questions: whether Article Sub-Type is a dependent picklist; run an org-wide scan before changing a field data type; export old data and re-import into new fields, with unmatched old values addressed as needed. Sized as "3", not a quick win.
- 2026-11-03 — Vishal Khanna: existing Knowledge field Audience (picklist: Internal, External) is in use, so asks to label the new field "Audience Group"; asks whether existing "Type of Article" should be deprecated given overlap with Article Sub-Type.
- 2026-11-04 — Amy Larion: changing data types was decided as bad design in Solution Review; keep the existing text fields (required for Knowledge) and add structured fields, with automation copying the picklist value into the text fields.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
