# SF-10176 — Client Chat Transfers - Normalize 'Product' Values in CTI Flow

Snapshot of the Aha! feature, pulled 2026-12-15. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10176 |
| Sprint (release) | 2026 Sprint 15 (12/14/2026 - 1/1/2027) (SF-R-381) |
| Aha! status | Testing Failed |
| POD | POD Team 2 (Knowledge & Salesforce AI) |
| QA owner | Gopala Krishna Tadi |
| Dev owner | Jagan Velraj |
| Tags | None |

## Requirements

### SF-10176-1 — Normalize Chat-Transferred Case Product Values to Standard Salesforce Picklist (HSA, FSA, HRA, etc.)

Aha! requirement status: Grooming Complete. Approval Status in the requirement: "Not yet submitted". Reference links in the body (architecture page) are not stored.

**1. Feature Overview**

- Feature name: Normalize 'Product' Values in CTI Flow (Chat Inbound).
- Related systems: Salesforce Service Cloud (Case object, CTI Flow); AWS Connect (chat transfer source, read-only, no changes).
- Problem statement: Inbound chat-transferred Salesforce Cases are auto-created with long-form Product values (e.g., "healthsavings") instead of the standard picklist acronyms (e.g., "HSA") used in reporting and case assignment. At least one escalated HSA adjustment case was missed by FinOps because their queue filter matched only "HSA", not "healthsavings".
- Expected outcomes: All inbound chat-transferred Cases populate the Product field with normalized, standard Salesforce picklist values, so downstream queue filters and reporting work without manual cleanup.
- Success metrics: 100% of inbound chat Cases created after go-live show a mapped Product value (HSA, FSA, HRA, HCFSA, LSA, DCFSA, COBRA, all) rather than the raw long-form string; 0 missed-case incidents attributable to unmatched Product filter values in the first full month.
- Dashboard/query: Use the existing report (referenced in the PRD) filtered to post-release Cases; spot-check that no new Cases show unmapped long-form values for the 8 known source strings.

**2. Solution Summary**

Proposed approach:
1. Create a Custom Metadata Type (e.g., Product_Value_Mapping__mdt) with records mapping each known raw chat-source value to its target Salesforce Product picklist value.
2. Update the CTI Flow that creates Cases from inbound chat: on receipt of a Product value, query the metadata type (Get Records) for a match.
3. If a match is found, set Case.Product to the mapped target value.
4. If no match is found, pass the original value through unchanged (per PRD requirement #3), so future unmapped values are visible rather than silently dropped.
5. Human agents retain full ability to manually edit the Product field after Case creation.
6. Create a permission set to allow access to the specific custom metadata.

Key design decisions:
- Use a Custom Metadata Type rather than a Custom Object or hardcoded CTI Flow logic. The mapping is static configuration, editable without a full deployment, and transparent to business stakeholders.
- Unmapped values pass through unchanged rather than defaulting to blank or "Other".
- Scope limited to inbound Chat Cases only. Voice cases and other channels are out of scope.

Solution classification: Config (Custom Metadata Type + Flow update). An Apex update may be required because some CTI flow logic is handled by a custom Apex class (casecreatefromamazonconnect). To-do in the requirement: check with the developer whether Apex needs to be updated.

**3. User Experience & Wireframes**

Client Services Chat Support agents. No UI change; the Product field appears the same, normalized on creation. No wireframes, user journey or data cloud design.

**4. Process Design**

- Current state: CTI Flow creates a Case from an inbound chat transfer and sets Product to the raw value passed by AWS Connect/portal (e.g., "healthsavings", "flexiblespendingaccount"), which does not match Salesforce standard picklist values.
- Future state: CTI Flow receives the raw Product value, looks it up against Product_Value_Mapping__mdt records, sets Case.Product to the mapped standard value if found, or passes the raw value through unchanged if not found, then the Case is created/saved as normal.
- Automation components: CTI Flow (existing, modified); a new Custom Metadata Type as a lookup/config table.
- Trigger conditions: Same as today, fires on Case creation from inbound chat transfer only (not Voice).
- Business rules (apply mapping exactly as specified in the PRD):
  - healthsavings -> HSA
  - flexiblespendingaccount -> FSA
  - healthreimbursement -> HRA
  - healthcarefexiblespending -> HCFSA
  - lifestylespending -> LSA
  - dependentcare -> DCFSA
  - all -> all (if selected, add all the values)
  - complink/cobra -> COBRA
  - Any value not in the mapping passes through unchanged.

**5. Data Model & Data Design**

- Platform: Salesforce (Case object, CTI Flow, Custom Metadata Type). AWS Connect is the source system; no changes required.
- Salesforce objects: Case (Product field, no schema change); new Custom Metadata Type Product_Value_Mapping__mdt with fields for Source Value and Target Value.
- Salesforce profiles: No profile or permission changes in this section; Custom Metadata Types are read via the CTI Flow (or Apex), not by direct user access.
- Field-level security/validations: Confirm Case.Product picklist already contains all 8 target values (HSA, FSA, HRA, HCFSA, LSA, DCFSA, COBRA, all). Per the PRD these should already exist.
- Data governance: Mapping table is configuration data, not member data; data sensitivity: None. Any future new product value may be captured in this metadata.
- Page layout updates/permission sets: N/A.

**6. Integration Design**

N/A. No external integration change. Unmapped/unknown values pass through unchanged (visible on the Case) rather than erroring or blocking Case creation.

**7. AI-Assisted Components, Code Artifacts, Prototype**

No AI use. Declarative: Custom Metadata Type + Flow update, related Apex. The mapping table is reusable if Member Services needs the same normalization. Validation in sandbox using the two example Cases referenced in the PRD (case numbers not stored here).

**8. User Story Readiness**

Dependent user stories: None identified.

Acceptance Criteria:
1. Given a new Case is created from an inbound Chat transfer, when the source Product value matches a defined mapping, then Case.Product is set to the corresponding standard value (HSA, FSA, HRA, HCFSA, LSA, DCFSA, COBRA, or all).
2. Given a new Case is created from an inbound Chat transfer, when the source Product value does not match any defined mapping, then Case.Product is set to the original unmapped value unchanged (not blank, not an error).
3. Given a Case has been created with a normalized Product value, a human agent can still manually edit the Product field afterward.
4. Voice cases are unaffected. No change to Product value handling outside the Chat inbound CTI flow.

Definition of Ready checklist: PRD approved; mapping table (8 source-to-target pairs) confirmed with the Business SME; confirmation that all 8 target values exist on the Case Product picklist; SA/developer assigned; open question on Member Services impact resolved (pending response); Target Sprint confirmed (Sprint 12, ahead of Peak).

**9. Testing Strategy**

- Test approach: Manual QA in sandbox: simulate inbound chat Case creation for each of the 8 mapped source values and at least one unmapped value, confirming the correct Product field outcome in each case.
- Test scenarios:
  1. Each of the 8 defined mappings (healthsavings->HSA, flexiblespendingaccount->FSA, healthreimbursement->HRA, healthcarefexiblespending->HCFSA, lifestylespending->LSA, dependentcare->DCFSA, all->all, complink/cobra->COBRA) verified individually.
  2. At least one unmapped/unknown value verified to pass through unchanged.
  3. Regression check: the existing FinOps queue filter report correctly picks up newly normalized Cases (re-test against the example Cases/report referenced in the PRD).

**10. Change Management, Risks, Review**

- Knowledge article: TBD, likely a brief internal note to Client Services agents that Product now auto-populates correctly (no agent action needed, field remains editable).
- Risk: If Member Services shares the same upstream data source, not extending this fix there could leave a parallel reporting gap (open question). Mitigation: confirm with the stakeholder whether Member Services needs the same mapping; if so, reuse the same Custom Metadata Type.
- Dependencies: None blocking; the fix lives entirely in Salesforce.
- Estimates in requirement: SA 1, Dev 2, QA 2.

**Open Questions (from the requirement)**

1. Correct legacy values on Case records created from Jul to Oct 2026. Out of scope as of now; agents have edit permission to the field.
2. Chatbot-created Cases (no human agent handover, created via the AWS API call). Currently out of scope. Check production for the existing data values for chatbot-created Cases.

## Description / Business Requirement

Context only because Requirements exist. Links, case numbers and report IDs are not stored.

- Business area: Client Services Chat Support. Platform: Salesforce / AWS Connect integration > CTI flow. AI-centric solution approved: No.
- Dependencies: None. The front-end teams could fix this but have no bandwidth until next year; the Salesforce team owns the fix.
- Problem: The Salesforce Case is auto-created with Product value "healthsavings" instead of "HSA". Other departments (for example FinOps) filter queue views on Product, and an escalated HSA adjustment case was missed because it did not show "HSA" only. The team member added "HSA" but did not remove "healthsavings", which kept the case out of the appropriate team's view.
- Objective: Accurate reporting of service issue types and financial/staffing forecasting. Target: Sprint 12 so the fix is in place before peak.
- User story: As a Chat, Client Services human agent, I want the Product values sent on a Chat support case normalized to our acronyms so that bad data does not cause a downstream reporting problem during peak.
- Current state: Product values on chat support cases are spelled out ("healthsavings", "flexible spending account", etc.) rather than matching the Salesforce multi-select values ("HSA", "FSA", "HRA", etc.).
- Future state: Product values on Chat cases transferred from AWS Connect are set to the Salesforce standard picklist values in the CTI Flow.
- Frequency and volume: All inbound chat transfers to human agents, client portals.
- Functional requirements in the Description (context only): FR 1 update the CTI flow to normalize incoming Product values (Must Have); FR 2 a mapped value such as "healthsavings" populates Case Product with the standard value such as "HSA" (Must Have); FR 3 follow the provided mapping, ending values must match Salesforce values for HSA, FSA, LSA, HRA, DCFSA, COBRA, Commuter and 'all'; unmapped values pass through unchanged (Must Have). Mapping is the same as listed under Business rules above.
- Data: Product value; data sensitivity None; sources: client portal, v5, Classic, Salesforce. Check values in an existing Salesforce report.
- Scope: In scope: normalizing the Product field values on Chat inbound transferred cases. Out of scope: all other updates to inbound values on Chat cases; no update to voice cases.
- Assumptions: Human agents can still update the Product field on the case; front-end portals cannot make this change before peak.
- Open question: Does this also impact Member Services? (message sent to a stakeholder on 2026-09-16, no answer recorded).
- Description Acceptance Criteria: the first criterion matches AC1 above; the second criterion is an unfinished placeholder ("when a value is , then ___").

## Notable Comments

- 2026-09-23 — A report exists to manage stray "healthsavings" values in the meantime, so the feature moved to Sprint 14. The business SME thinks the value "all" should be removed; this needs leadership confirmation because many existing records carry it. Whether "all" plays a part in surveys was being confirmed.
- 2026-12-09 and 2026-12-10 — Change waiting on merge to staging (PR problem, then a backlog of PRs).
- 2026-12-14 — Sent to the business SME for awareness and approval.
- 2026-12-14 — Business testing in the staging sandbox: when the front-end portals send "All", the Case Product shows a long multi-select list of products (FSA, HC and/or DC FSA, HC FSA, DC FSA, HSA, HRA, Premium HRA, COBRA, Direct Bill, several Commuter values, Adoption, Bicycle Reimbursement, E&E, Gym, Retiree, Tuition, Wellness, State Continuation, POP, PSP, Vendor Management, MMS, MMS+MMR, HPA, Plan Design Consultation). The Product Owner stated this is not an accurate product list for the test client and expected only "healthsavings" converted to "HSA". The business SME wants the "all" issue addressed in this change. Retest was to continue the next day.
- 2026-12-15 — Meeting scheduled the next day to decide how to handle the "all" behavior. This is open and changes the expected result for the "all" mapping.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
