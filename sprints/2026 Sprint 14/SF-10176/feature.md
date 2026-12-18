# SF-10176 — Client Chat Transfers - Normalize 'Product' Values in CTI Flow

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10176 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Grooming Complete |
| POD | POD Team 2 (Knowledge & Salesforce AI) |
| QA owner | Gopala Krishna Tadi |
| Dev owner | Jagan Velraj |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-10176 |

## Requirements

<!-- One block per linked requirement. If there are none, write "None linked." -->

### SF-10176-1 — Normalize Chat-Transferred Case Product Values to Standard Salesforce Picklist (HSA, FSA, HRA, etc.)

1. **Feature Overview**

**AWS - Salesforce Integration Architecture - Link:** https://healthequity.atlassian.net/wiki/spaces/SAL/pages/21630451730/End-to-End+Architecture+for+Chat+Migration+to+Amazon+Connect+with+Parloa+AI+and+Salesforce+Integration

| Item | Detail |
|---|---|
| **Feature Name** | Normalize 'Product' Values in CTI Flow (Chat Inbound) |
| **Product Owner** | Amy Larion |
| **Solution Architect** | Vishal Khanna |
| **Related Systems** | Salesforce Service Cloud (Case object, CTI Flow); AWS Connect (chat transfer source - read-only, no changes) |
| **Business Stakeholder** | Tasha Carine (Business SME); Client Services Chat Support (Business Unit Impacted) |
| **Problem Statement** | Inbound chat-transferred Salesforce Cases are auto-created with long-form Product values (e.g., "healthsavings") instead of the standard picklist acronyms (e.g., "HSA") used elsewhere in reporting and case assignment. This has caused at least one escalated HSA adjustment case to be missed by FinOps because their queue filter only matched "HSA," not "healthsavings." |
| **Expected Outcomes** | All inbound chat-transferred Cases populate the Product field with normalized, standard Salesforce picklist values, so downstream queue filters and reporting (FinOps, staffing forecasting) work reliably without manual cleanup. |
| **Success Metrics (OKRs/KPIs)** | 100% of inbound chat Cases created after go-live show a mapped Product value (HSA, FSA, HRA, HCFSA, LSA, DCFSA, COBRA, all) rather than the raw long-form string; We should have 0 missed-case incidents attributable to unmatched Product filter values in the first full month post-release. |
| **Create Dashboard/Query to track performance in first month** | Use existing report (referenced in PRD) filtered to post-release Cases; spot-check that no new Cases show unmapped long-form values for the 8 known source strings. |

1. **Solution Summary**

| Item | Detail |
|---|---|
| **Proposed Solution Approach** | 1. Create a Custom Metadata Type (e.g., Product\_Value\_Mapping\_\_mdt) with records mapping each known raw chat-source value to its target Salesforce Product picklist value. |
| | 2. Update the CTI Flow that creates Cases from inbound chat, on receipt of a Product value, query the metadata type (Get Records) for a match. |
| | 3. If a match is found, set Case.Product to the mapped target value. |
| | 4. If no match is found, pass the original value through unchanged (per PRD requirement #3), so future unmapped values are visible rather than silently dropped. |
| | 5. Human agents retain full ability to manually edit the Product field after Case creation. |
| | 1. Create a permission set to allow access to the speicfic custom metadata. |
| **Key Design Decisions** | Use Custom Metadata Type rather than a Custom Object or hardcoded CTI Flow logic - mapping is static configuration data, needs to be edit-able/extendable without a full deployment, and should be transparent/auditable to business stakeholders (see prior analysis). |
| | Unmapped values pass through unchanged rather than defaulting to blank or "Other," preserving visibility into new/unknown source strings for future mapping additions. |
| | Scope limited to inbound Chat Cases only. The Voice cases and other channels are explicitly out of scope per PRD. |
| **Solution Classification (Config / Integration / Dev / Hybrid)** | Config (Custom Metadata Type + Flow update; Apex update may be required as some logic of the CTI flow is handled by a custom Apex class Name: casecreatefromamazonconnect) |
| | _To-Do: Check with Jagan if Apex needs to be updated too._ |

1. **User Experience & Wireframes**

| Item | Detail |
|---|---|
| **User Personas / Roles** | Client Services Chat Support agents (no UI change - Product field appears the same, just normalized on creation). |
| **Wireframes / Mockups Link** | N/A - not applicable. No UI change; backend/Flow logic change only. |
| **User Journey Flow** | N/A - not applicable. Agent-facing Case workflow is unchanged; only the system-set initial Product value differs. |
| **Data Model/Schema Design (Data Cloud/Data Bricks)** | N/A - not applicable. |

1. **Process Design**

| Item | Detail |
|---|---|
| **Current State** | CTI Flow creates a Case from an inbound chat transfer and sets Product to the raw value passed by AWS Connect/portal (e.g., "healthsavings," "flexiblespendingaccount"), which does not match Salesforce's standard picklist values. |
| **Future State Process Flow** | CTI Flow receives the raw Product value → looks it up against the Product\_Value\_Mapping\_\_mdt records → sets Case.Product to the mapped standard value if found, or passes the raw value through unchanged if not found → Case is created/saved as normal. |
| **Automation Components** | CTI Flow (existing, modified); Create a new Custom Metadata Type as a lookup/config table. |
| **Trigger Conditions** | Same as today - fires on Case creation from inbound chat transfer only (not Voice). |
| **Business Rules** | Apply mapping exactly as specified in PRD: · healthsavings→HSA · flexiblespendingaccount→FSA · healthreimbursement→HRA · healthcarefexiblespending→HCFSA · lifestylespending→LSA, · dependentcare→DCFSA · all→all (if selected, add all the values) · complink/cobra→COBRA. Any value not in the mapping passes through unchanged. |

1. **Data Model & Data Design**

| Item | Detail |
|---|---|
| **Platform** | Salesforce (Case object, CTI Flow, Custom Metadata Type) |
| **Other Applications** | AWS Connect (source system - no changes required; mapping handled entirely within Salesforce per PRD's "no upstream dependency" decision) |
| **Salesforce Objects** | Case (Product field, no schema change); A new Custom Metadata Type Product\_Value\_Mapping\_\_mdt with fields for Source Value and Target Value |
| **Salesforce Profiles** | N/A — not applicable. No profile/permission changes; Custom Metadata Types are read via CTI Flow (or Apex), not direct user access. |
| **Field-Level Security/Validations** | Confirm Case.Product picklist already contains all 8 target values (HSA, FSA, HRA, HCFSA, LSA, DCFSA, COBRA, all) - per PRD these should already exist. |
| **Data Governance Considerations** | Mapping table is configuration data, not member/PII data - no special data sensitivity per PRD (Data sensitivity: None). Any future new product value may be captured in this metadata. |
| **Page Layout Updates/Permission Sets** | N/A - not applicable. |

1. **Integration Design (Low/No Code)**

| Item | Detail |
|---|---|
| **Integration Overview** | N/A - not applicable. No external integration change; fix is contained entirely within Salesforce, with AWS Connect/portal unaffected per PRD. |
| **Integration Type** | N/A |
| **Integration Flow** | N/A |
| **Data Mapping** | Handled via Custom Metadata Type records, not an external integration mapping. |
| **Error Handling & Monitoring** | Unmapped/unknown values pass through unchanged (visible on the Case) rather than erroring or blocking Case creation. |
| **Integration Ownership** | N/A |

1. **AI-Assisted Solution Components**

| Item | Detail |
|---|---|
| **AI Application Usage in Design** | No — per PRD, "Is AI-centric Solution approved?" = No. |
| **Suggested Prompts** | N/A — not applicable. |

1. **Solution Design Code / Technical Artifacts**

| Item | Detail |
|---|---|
| **Code Artifacts** | Declarative: Custom Metadata Type + Flow update, related Apex. |
| **Repository / Location** | CTI Flow (existing, Custom Metadata Type Product\_Value\_Mapping\_\_mdt (new). |
| **Reusable Components** | Metadata mapping table is reusable if Member Services has the same normalization |

1. **Prototype / POC**

| Item | Detail |
|---|---|
| **Prototype/POC Details** | N/A — not applicable. |
| **Prototype Description** | N/A — not applicable. |
| **Clickable Prototype Link** | N/A |
| **Validation Outcomes** | To be validated in sandbox using the two example cases referenced in the PRD (Case <Case number>, Case <Case number>). |

1. **User Story Readiness**

| Item | Detail |
|---|---|
| **Dependent User Stories** | None identified. |
| **Acceptance Criteria** | Given a new Case is created from an inbound Chat transfer, when the source Product value matches a defined mapping, then Case.Product is set to the corresponding standard value (HSA, FSA, HRA, HCFSA, LSA, DCFSA, COBRA, or all. |
| | Given a new Case is created from an inbound Chat transfer, when the source Product value does **not** match any defined mapping, then Case.Product is set to the original unmapped value unchanged (not blank, not an error |
| | Given a Case has been created with a normalized Product value, a human agent can still manually edit the Product field afterward |
| | Voice cases are unaffected - no change to Product value handling outside the Chat inbound CTI flow. |
| **Definition of Ready Checklist** | PRD approved; mapping table (8 source→target pairs) confirmed with Business SME; confirmation that all 8 target values exist on the Case Product picklist; SA/developer assigned; open question on Member Services impact resolved (pending response from Gregory McCord); Target Sprint confirmed (Sprint 12, ahead of Peak). |

1. **Testing Strategy**

| Item | Detail |
|---|---|
| **Test Approach** | Manual QA in sandbox: simulate inbound chat Case creation for each of the 8 mapped source values and at least one unmapped value, confirming correct Product field outcome in each case. |
| **Test Scenarios** | Each of the 8 defined mappings (healthsavings→HSA, flexiblespendingaccount→FSA, healthreimbursement→HRA, healthcarefexiblespending→HCFSA, lifestylespending→LSA, dependentcare→DCFSA, all→all, complink/cobra→COBRA) verified individually |
| | At least one unmapped/unknown value verified to pass through unchanged |
| | Regression check: existing FinOps queue filter report correctly picks up newly normalized Cases (re-test against the example Cases/report referenced in the PRD). |

1. **Change Management**

| Item | Detail |
|---|---|
| **Knowledge Article Required** | TBD — likely a brief internal note to Client Services agents confirming Product field will now auto-populate correctly (no agent action needed, field remains editable). |
| **Documentation Summary** | Inbound Chat Cases now auto-populate Product with standardized picklist values via a new Custom Metadata mapping table referenced by the CTI Flow; unmapped values pass through unchanged; agents can still manually override. |

1. **Risks, Dependencies, Assumptions**

| Item | Detail |
|---|---|
| **Risks** | If Member Services shares the same upstream data source, failing to extend this fix there could leave a parallel reporting gap (open question, unresolved as of PRD). |
| **Mitigation Plans** | Confirm with Gregory McCord whether Member Services needs the same mapping; if so, reuse the same Custom Metadata Type rather than duplicating logic. |
| **Dependencies** | None blocking - PRD confirms no dependency on portal/front-end teams since fix lives entirely in Salesforce. |
| **Assumptions** | Front-end portals cannot make this change before Peak, so the fix must be Salesforce-side only; human agents retain manual override ability on Product field. |

1. **Solution Review & Approval**

| Item | Detail |
|---|---|
| **Review Stakeholders** | Amy Larion (Product Owner), Tasha Carine (Business SME), _(Solution Architect - TBD)_ |
| **Approval Status** | Not yet submitted |
| **SA Estimate** | 1 |
| **Dev Estimate** | 2 |
| **QA Estimate** | 2 |

**Open Questions**

1. **Correct legacy values on Case records created from Jul to Oct 2026. - Should we scope this?**
   1. **Note - this is out of scope as of now. Agents have edit permission to the field.**
2. **Chatbot created cases - cases where human agent is not handed over a case, and the Chatbot handles on its won still get auto created in Salesforce, via AWS' API call to Salesforce. Do we need to update that logic?**
   1. **Note - currently out os scope.**
   2. **Check PROD for the existing data values for chatbot created cases.**

## Description / Business Requirement

<!-- Context only when Requirements exist. This is the test source only when "Requirements" above says "None linked." -->

[BAU PRD Client Chat Transfer Product Value](<SharePoint link omitted>)

**Story / Epic Title: Normal:** Chat\_Inbound Normalize 'Product' Values in CTI Flow

**Story ID (Aha! Feature Number):**

**Business Area:** Client Services Chat Support

**Business SME's:** Tasha Carine

**Product Owner:** Amy Larion

**Date: Target Release / Sprint:**

**Is AI-centric Solution approved? (Yes/No)** No

**Platform(s):** Salesforce / AWSC integration > CTI flow

**Are there dependencies on other project(s), Features or Business Teams:** No. Although the front-end teams could fix this, they do not have bandwidth until next year. Vishal and Jagan confirmed this is a simple, though code, fix the Salesforce team can own.

**1. Business Context**

**Problem statement:** The SF case is auto created with Product value "healthsavings" instead of "HSA", which is what we want for accurate reporting to match all other interactions. This is being surfaced as a higher risk issue as other depts- like FinOps- have filters on their queue views and we had an escalated HSA adjustment case missed which was missed because it didn't reflect "HSA" only, it also showed "healthsavings" selected. In this case the TM added 'HSA'- but hadn't removed "healthsavings" and that prevented it from being worked by the appropriate team.

**Business objective / success metric:** Accurate reporting of types of service issues and financial/staffing forecasting.

**Requesting stakeholder(s) / sponsor:** Tasha Carine, Client Services team

**Priority / urgency:** Sprint 12 so that we can fix before peak

**2. Users & Use Case**

**Primary user(s):** Client Services Chat support agents

**User story:** As a Chat, Client service human agent, I want the Product values sent on a Chat support case to be normalized to our acronyms to so that I can be confident that bad data does not cause a business reporting problem downstream during Peak.

**Current-state workflow:** 'Product' values on chat support cases are spelled out "healthsavings', 'flexible spending account', etc. Where they should be normalized to match salesforce data multi-select values "HSA", "FSA", "HRA", etc.

**Example Cases:**

<Case number>

<Salesforce record link>

**<Case number>:** <Salesforce record link>

**Report:** <Salesforce report link>

**Desired future-state workflow:** 'Product' values on Chat cases transferred from AWS Connect are set to the Salesforce standard picklist values. e.g instead of 'healthsavings', 'HSA' in the CTI Flow.

**Frequency & volume:** All inbound chat transfers to human agents, Client portals.

**3. Functional Requirements**

| **#** | **Requirement** | **Priority** | **Notes** |
|-------|-----------------|--------------|-----------|
| 1 | Update the CTI flow that creates Salesforce Cases from inbound chat interactions to normalize incoming Product values to the corresponding Salesforce Product picklist values. | Must Have | |
| 2 | When a mapped Product value is received (e.g., "healthsavings"), the CTI flow shall populate the Salesforce Case Product field with the standardized Salesforce value (e.g., "HSA"). | Must Have | |
| 3 | Follow the mapping provided. The ending value should always match what is available in Salesforce today for HSA, FSA, LSA, HRA, DCFSA, COBRA, Commuter, and '_all_'. | Must Have | Any Product values not included in the provided normalization mapping should continue to pass through unchanged until a mapping is defined. |
| | Healthsavings > **HSA** | | |
| | Flexiblespendingaccount > **FSA** | | |
| | Healthreimbursement > **HRA** | | |
| | Healthcarefexiblespending > **HCFSA** | | |
| | lifestylespending> **LSA** | | |
| | Dependentcare > **DCFSA** | | |
| | all **> all** | | |
| | **Complink or cobra > COBRA** | | |
| | Any Product values not included in the provided normalization mapping should continue to pass through unchanged until a mapping is defined. | | |

**Business rules / logic: Follow the value mapping. Match the value to the comparable value in Salesforce.**

- Healthsavings > **HSA**
- Flexiblespendingaccount > **FSA**
- Healthreimbursement > **HRA**
- Healthcarefexiblespending > **HCFSA**
- lifestylespending> **LSA**
- Dependentcare > **DCFSA**
- all **> all**
- **Complink or cobra > COBRA**

**Inputs required:** Data sent from Client portals for Product value.

**Outputs / deliverables:** Set the value for Product to HSA, FSA or HRA if it comes in as long character string on Client chat transfer cases.

4. Data Considerations

**Data elements involved:** _Product _value

**Data sensitivity:** None

**Data sources / systems of record:** Client portal, V5, Classic, Salesforce

**Retention / reporting needs:**

- **Check the value here:** <Salesforce report link>

**5. Integration & Dependencies**

**Upstream/downstream systems affected:**

- AWS Connect not affected if we do this change in Salesforce

**Known dependencies:**

- **We are performing this change in Salesforce so that we are not dependent on the upstream systems, like the portals.**

**6. Business Acceptance Criteria**

- Given a new Client case is transferred from the Client portal to Chat > CS agents when a case is created, then the Product value is transformed from healthsavings to HSA in Salesforce (or set to one of the picklist values for Product (HSA, FSA, HRA, etc.)
- Given a new Client case is transferred from the Client portal to Chat when a value is , then \_\_\_.

**7. Scope Boundaries**

- **In scope:** updates required to normalize the values of the Product field in Chat inbound transferred cases.
- **Out of scope:** all other updates to inbound values on Chat cases. No update to voice cases.

**8. Assumptions & Open Questions**

**Assumptions:**

- Human agents should still be able to update the Product field on the case.
- Front end portals do not have time to make this change and difficult to coordinate before Peak.

**Open questions:**

- Does this also impact Member Services? > Amy has a message out to Gregory McCord 9-16-206

## Notable Comments

<!-- Only comments that change scope, acceptance or testing. Mask names and data. -->

- 2026-09-23 — Amy Larion: a report exists to manage stray "healthsavings" values in the interim; feature moved to Sprint 14. The business SME thinks the value "all" should be removed; needs leadership confirmation because many existing records carry it. Waiting on confirmation whether "all" plays any part in surveys.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
