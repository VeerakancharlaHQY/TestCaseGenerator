# SF-10105 — Add/Update Case Assignment Matrix and Case Assignment Rule Entries

Snapshot of the Aha! feature, pulled 2026-12-15. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10105 |
| Sprint (release) | 2026 Sprint 15 (12/14/2026 - 1/1/2027), SF-R-381 (also targeted to 2026 Sprint 14, SF-R-380) |
| Aha! status | Business Testing |
| POD | POD Team 1 (World Class Service, Servicing & Ops) |
| QA owner | Veera Kancharla |
| Dev owner | Naveen Kumar Kasi Reddy |
| Tags | None |
| Aha! link | Not stored |

## Requirements

### SF-10105-1 — Solution Architect Delivery Template

Aha! requirement status: Backlog. Requirement text updated in Aha! 2026-12-02. Sections 1 to 15 of the template exist. Test input is limited to the Functional Requirements (4A), Business Acceptance Criteria (4A) and Testing Strategy (12). Other sections are summarized below as context only.

**Table 1: Case Assignment Matrix records (Case_Assignment_Mapping__mdt)**

| Mapping (DeveloperName) | Platform | Primary > Secondary Category | Products (semicolon-separated) | Queue (exact name) | Queue API | Label / Description | Action |
|---|---|---|---|---|---|---|---|
| Review_Reimbursement | Classic | Payment Forms > EFT | HC FSA;DC FSA;HRA;HPA | FinOps - Payment & Deposits | FinOps_Payment_Deposits | Review Reimbursement / "Review Reimbursement" | EDIT existing |
| Pending_Claims | Classic | Funding > Pending Claims | HC FSA;DC FSA;HRA;HPA | Service Ops - Funding/Recon | FinOps_Funding_Recon | Pending Claims / "Claims stuck pending" | NEW |
| POA_Documentation_v5 | v5 | Participant Maintenance > Documentation | HC FSA;DC FSA;HRA;Premium HRA | Service Ops – Divorce, Death and POA | Classic_OPS_Death_Divorce | POA Documentation (v5) / "POA documentation" | NEW |
| POA_Documentation_Classic | Classic | Account Maintenance > Documentation | HC FSA;DC FSA;HRA;HPA | Service Ops – Divorce, Death and POA | Classic_OPS_Death_Divorce | POA Documentation (Classic) / "POA documentation" | NEW |

Queue names are shown exactly as they exist in Salesforce: spaces around the hyphen in "FinOps - Payment & Deposits", an en dash in "Service Ops – Divorce, Death and POA", and a hyphen in "Service Ops - Funding/Recon".

**Table 2: Functional requirements and Business Acceptance Criteria**

- **FR-1 Update Review_Reimbursement mapping description.** Edit the existing Case Assignment Mapping record so the description no longer contains outdated phrases. Routing is unchanged.
  - AC1: Given the Review_Reimbursement mapping (Classic, Payment Forms > EFT), when it is updated, then Description = "Review Reimbursement" and the phrases "Claims stuck pending" and "Update EFT on scheduled claim" no longer appear.
  - AC2: Given the same record after the update, when Platform, Primary/Secondary Category, Products and Queue are reviewed, then all values are identical to before the update.
- **FR-2 Create Pending_Claims mapping.** Create a new mapping record for Classic Funding > Pending Claims.
  - AC1: Label = "Pending Claims", DeveloperName = Pending_Claims, Platform = Classic, Primary = Funding, Secondary = Pending Claims, Products = HC FSA;DC FSA;HRA;HPA, Queue = "Service Ops - Funding/Recon", Queue API = FinOps_Funding_Recon, Description = "Claims stuck pending".
- **FR-3 Create POA_Documentation_v5 mapping.** Create a new mapping record for v5 Participant Maintenance > Documentation.
  - AC1: Label = "POA Documentation (v5)", DeveloperName = POA_Documentation_v5, Platform = v5, Primary = Participant Maintenance, Secondary = Documentation, Products = HC FSA;DC FSA;HRA;Premium HRA, Queue = "Service Ops – Divorce, Death and POA", Queue API = Classic_OPS_Death_Divorce, Description = "POA documentation".
- **FR-4 Create POA_Documentation_Classic mapping.** Create a new mapping record for Classic Account Maintenance > Documentation.
  - AC1: Label = "POA Documentation (Classic)", DeveloperName = POA_Documentation_Classic, Platform = Classic, Primary = Account Maintenance, Secondary = Documentation, Products = HC FSA;DC FSA;HRA;HPA, Queue = "Service Ops – Divorce, Death and POA", Queue API = Classic_OPS_Death_Divorce, Description = "POA documentation".
- **FR-5 Matrix data formatting.** New and edited records must follow the format of existing records so they display and match correctly.
  - AC1: Given any new or edited mapping record, when Product is saved, then values are separated by semicolons with no line breaks and no trailing separator.
  - AC2: Given any new or edited mapping record, when Queue and Queue API are compared with the Salesforce queue, then Queue equals the exact queue name and Queue API equals the queue DeveloperName listed in Table 1.
- **FR-6 Route Classic Funding > Pending Claims to Funding/Recon.** Extend the existing v5 Funding / Pending Claims entry in CaseEnhancedRules to include Classic. The v5 behavior must not change.
  - AC1: Given a Case with Record Type = Participant, Platform = Classic, Primary Category = Funding, Secondary Category = Pending Claims and Product including HC FSA, DC FSA, HRA, HPA, when the Case is created, then it is assigned to Service Ops - Funding/Recon with no manual reassignment.
  - AC2: Given a Case with Platform = v5, Primary Category = Funding, Secondary Category = Pending Claims, when the Case is created, then it is still assigned to Service Ops - Funding/Recon exactly as before.
- **FR-7 Route v5 Participant Maintenance > Documentation to Divorce, Death and POA.** Add rule criteria so POA documentation cases for v5 route to the Divorce, Death and POA queue.
  - AC1: Given a Case with Record Type = Participant, Platform = v5, Primary Category = Participant Maintenance, Secondary Category = Documentation and Product including HC FSA, DC FSA, HRA or Premium HRA, when the Case is created, then it is assigned to Service Ops – Divorce, Death and POA with no manual reassignment.
- **FR-8 Route Classic Account Maintenance > Documentation to Divorce, Death and POA.** Add rule criteria so POA documentation cases for Classic route to the Divorce, Death and POA queue.
  - AC1: Given a Case with Record Type = Participant, Platform = Classic, Primary Category = Account Maintenance, Secondary Category = Documentation and Product including HC FSA, DC FSA, HRA, HPA, when the Case is created, then it is assigned to Service Ops – Divorce, Death and POA with no manual reassignment.
- **FR-9 Confirm existing Classic EFT routing.** Existing rule entry for Classic Payment Forms > EFT already matches. No rule change is required.
  - AC1: Given a Case with Record Type = Participant, Platform = Classic, Primary Category = Payment Forms, Secondary Category = EFT and Product including HC FSA, DC FSA, HRA, HPA, when the Case is created, then it is assigned to FinOps - Payment & Deposits, unchanged from today.
- **FR-10 Entry order check (Developer).** Rule entries are evaluated in order and the first match wins. Verify placement when making updates.
  - AC1: Given the updated CaseEnhancedRules, when entries are reviewed top to bottom, then no earlier entry matches the FR-6, FR-7 or FR-8 combinations before the intended entry.
  - AC2: Given CaseEnhancedRules before and after the change, when the two versions are exported and compared, then only the entries described in FR-6 to FR-8 differ.
- **FR-11 Regression protection for existing routing.** Confirm the changes do not alter routing outside the three new combinations.
  - AC1: Given the existing Classic Member HSA Account Closure > Death/Divorce combination, when a Case is created, then it still routes to Service Ops – Divorce, Death and POA.
  - AC2: Given existing WageWorks/Client Case, Recon and Complink examples for Funding/Recon and Payment & Deposits, when Cases are created, then they route exactly as before.
  - AC3: Given Complink Participant Maintenance > Documentation, when a Case is created, then it still routes to Customer Operations - Participant.
- **FR-12 Deployment.** Build and validate in a sandbox, then deploy through Gearset.
  - AC1: Given the changes are validated in a sandbox, when QA completes FR-1 to FR-11, then the package is deployed to production through Gearset and a smoke test of the three new combinations passes.

**Testing Strategy (section 12)**

Test approach: sandbox test of matrix records and rule updates; regression of existing routing in the same rule; post-deployment smoke test in production. The BRD requires QA regression testing.

Test scenarios:
1. Classic Payment Forms > EFT still routes to FinOps - Payment & Deposits (FR-9).
2. Classic Funding > Pending Claims (Participant) routes to Service Ops - Funding/Recon (FR-6).
3. v5 Participant Maintenance > Documentation (Participant) routes to Service Ops – Divorce, Death and POA (FR-7).
4. Classic Account Maintenance > Documentation (Participant) routes to Service Ops – Divorce, Death and POA (FR-8).
5. v5 Funding > Pending Claims still routes to Service Ops - Funding/Recon (FR-6).
6. Existing Classic Member HSA Account Closure > Death/Divorce still routes to the Divorce, Death and POA queue (FR-11).
7. WageWorks/Client Case samples still route to Funding/Recon and Payment & Deposits as before (FR-11).
8. Complink Participant Maintenance > Documentation is unaffected (FR-11).

**Other sections (context only, not test input)**
- Solution classification: Config, metadata only, no code and no new objects. No profile, field-level security, page layout or permission set changes. No PHI or PII in the configuration data.
- Key design decisions: Classic Pending Claims extends the existing v5 Funding / Pending Claims entry; POA entries use the FSA/HRA products from the spreadsheet rows, not the HSA-only criteria of the existing Death/Divorce entry; all new rule criteria require the Participant record type; entry order is verified by the developer at build time.
- Risks: an earlier CaseEnhancedRules entry could catch the new combinations first; the v5 Pending Claims entry has no record type or product criteria; CaseEnhancedRules changes affect all Case routing. Mitigation: developer verifies entry position, exports the rule before and after, adds the Classic criteria as a separate branch, runs regression scenarios 5 to 8 and prepares a rollback.
- Assumptions in the template: the spreadsheet holds the final approved values; no other system reads the matrix metadata (not independently verified); the rule entries in the research note reflect the active CaseEnhancedRules; a v5 Pending Claims matrix row is out of scope; Classic Pending Claims rule criteria use the same five products as the matrix row (HC FSA, DC FSA, HRA, HPA, Incentive), to be confirmed during build. Note: Table 1 and FR-2/FR-6 list four products (no Incentive).
- Success metrics and first-month report, knowledge article update, and SLA/OLA tracking are described but not part of the functional requirements.
- Definition of Ready: SA, Dev and QA estimates and dependency owner contacts not yet entered. Approval status: "Pending review (feature is In Solution Design)". Sandbox validation pending (as written in the requirement).

## Description / Business Requirement

Executive summary: the embedded case assignment matrix has 4 stale or missing routing rows (per the business SME review and the attached spreadsheet), so 4 case-routing combinations are not handled correctly. One row needs a description cleanup, 3 new rows need to be added, and existing Case Assignment Rules need review to support the additions. Low-risk, configuration-only change (routing metadata, no PHI/PII, no automation redesign). The main open item is confirming whether any system besides Case Assignment Rules reads the matrix directly. It affects Member Services and Operations (150+ people per the originating idea). Success is measured by matrix accuracy plus confirmed rule alignment.

The Business Requirements Document and the matrix spreadsheet are linked in Aha! (SharePoint links not stored). Related records: idea SF-I-289, research note SF-N-1074.

## Notable Comments

- 2026-11-23 — Release owner asked the delivery lead to confirm the developer can complete the work in Sprint 14 and to update the dev completion due date (due date now 2026-12-01).
- 2026-12-08 — Product Owner noted that UAT is required in Staging for this feature and asked that Sprint 14 features carry the appropriate statuses and tags in Aha! ahead of the Staging refresh.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
