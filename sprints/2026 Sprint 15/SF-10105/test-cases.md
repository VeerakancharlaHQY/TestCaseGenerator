# SF-10105: Add/Update Case Assignment Matrix and Case Assignment Rule Entries — Test Cases

Source: Requirements (SF-10105-1 Solution Architect Delivery Template). Test input is limited to the Functional Requirements FR-1 to FR-12, their Business Acceptance Criteria (AC1, AC2, AC3 in the order listed per FR) and the Testing Strategy scenarios 1 to 8 (TS1 to TS8). Other sections and the Description are context only.
Scope: Matrix record edit and creation (Case_Assignment_Mapping__mdt), matrix data format, new and extended routing in CaseEnhancedRules, existing Classic EFT routing, entry order and before/after rule comparison, regression of existing routing, and Gearset deployment with a production smoke test. Not covered: v5 Pending Claims matrix row, Knowledge article, first-month report, SLA/OLA, profiles, field-level security, page layouts (not in the three sections).
Generated: 2026-12-15

Assumptions:
- Names taken from the Requirements: Case_Assignment_Mapping__mdt (Case Assignment Mappings), DeveloperNames Review_Reimbursement, Pending_Claims, POA_Documentation_v5, POA_Documentation_Classic, the CaseEnhancedRules assignment rule, the Participant record type, the queues "FinOps - Payment & Deposits", "Service Ops - Funding/Recon", "Service Ops – Divorce, Death and POA" and "Customer Operations - Participant", and queue API names FinOps_Payment_Deposits, FinOps_Funding_Recon, Classic_OPS_Death_Divorce. All are unverified in the QA sandbox.
- Queue name punctuation: hyphen in "FinOps - Payment & Deposits" and "Service Ops - Funding/Recon", en dash in "Service Ops – Divorce, Death and POA". The Definition of Ready says the Product Owner will correct queue name spelling in the BRD. Compare sandbox queue names character by character.
- Conflict on Classic Pending Claims products: Table 1, FR-2 and FR-6 list HC FSA, DC FSA, HRA, HPA. The requirement's Assumptions section says the Classic criteria use five products including Incentive. Cases use the four listed products. SF-10105.12 records the observed result for Incentive and does not assume a result. Confirm the intended product list.
- The Requirements say "Product including ...". Whether Product can hold several values on one Case is not stated. Cases use one product per Case unless noted.
- How a Case is created for routing is not stated. Steps use the normal agent categorization path in the QA sandbox with the active assignment rule applied. Confirm the creation path.
- API names and picklist values for Platform, Product, Primary Category and Secondary Category on Case are not given. Labels from the Requirements are used. Verify each value exists on Case. "HSA" is used as a product outside the new lists; confirm it is a valid value.
- The non-Participant record type is not named. Cases SF-10105.11, .17 and .21 need a valid non-Participant Case record type from the developer. Behavior for non-matching Cases (default routing) is not described, so negative cases compare the owner with the owner before the change and do not assume a queue.
- A before-change export of Case_Assignment_Mapping__mdt and CaseEnhancedRules is needed as the baseline (FR-1 AC2, FR-10 AC2). If no baseline exists, those cases cannot be completed.
- The existing combinations for FR-11 are not detailed: "Classic Member HSA Account Closure > Death/Divorce" is treated as Primary Category "Member HSA Account Closure" and Secondary Category "Death/Divorce". The meaning of WageWorks/Client Case, Recon and Complink examples (client, platform or other) and their exact record type, platform, product and categories must come from the developer or Product Owner.
- FR-12 production steps depend on production access and agreement on how test Cases are created and cleaned up in production. Do not use real member data.
- The Requirements show approval status "Pending review" and "sandbox validation pending". Confirm the build is ready for QA before execution.
- Test data is synthetic only (for example "Test Case 0001", "Test Contact 0001").

---

Test Case Title: SF-10105.1 — Positive (FR-1, AC1): Review_Reimbursement description is cleaned up

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Custom Metadata Types > Case Assignment Mappings and click Manage Records
3  Open the Review_Reimbursement record
4  Read the Description field in full, including after scrolling, and check for line breaks or extra spaces
5  Search the Description for the phrases "Claims stuck pending" and "Update EFT on scheduled claim"

Expected
Description = "Review Reimbursement".
Neither "Claims stuck pending" nor "Update EFT on scheduled claim" appears in the Description.

---

Test Case Title: SF-10105.2 — Data integrity (FR-1, AC2): Review_Reimbursement routing values are unchanged

Test Steps
1  Obtain the before-change export or screenshot of the Review_Reimbursement record (baseline)
2  Login to the QA sandbox as a System Administrator
3  Open the Review_Reimbursement record in Case Assignment Mappings
4  Compare Platform, Primary Category, Secondary Category, Products and Queue with the baseline
5  Compare the same values with Table 1: Classic, Payment Forms > EFT, HC FSA;DC FSA;HRA;HPA, "FinOps - Payment & Deposits"

Expected
Platform, Primary Category, Secondary Category, Products and Queue are identical to the baseline.
Values agree with Table 1. Only the Description differs from the baseline.

---

Test Case Title: SF-10105.3 — Positive (FR-2, AC1): Pending_Claims mapping record is created with the specified values

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Custom Metadata Types > Case Assignment Mappings > Manage Records
3  Open the Pending_Claims record
4  Check Label, DeveloperName, Platform, Primary Category, Secondary Category, Products, Queue, Queue API and Description
5  Count the records with DeveloperName Pending_Claims

Expected
Label = "Pending Claims", DeveloperName = Pending_Claims, Platform = Classic, Primary = Funding, Secondary = Pending Claims.
Products = HC FSA;DC FSA;HRA;HPA.
Queue = "Service Ops - Funding/Recon", Queue API = FinOps_Funding_Recon, Description = "Claims stuck pending".
Exactly one Pending_Claims record exists.

---

Test Case Title: SF-10105.4 — Positive (FR-3, AC1): POA_Documentation_v5 mapping record is created with the specified values

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Custom Metadata Types > Case Assignment Mappings > Manage Records
3  Open the POA_Documentation_v5 record
4  Check Label, DeveloperName, Platform, Primary Category, Secondary Category, Products, Queue, Queue API and Description
5  Count the records with DeveloperName POA_Documentation_v5

Expected
Label = "POA Documentation (v5)", DeveloperName = POA_Documentation_v5, Platform = v5, Primary = Participant Maintenance, Secondary = Documentation.
Products = HC FSA;DC FSA;HRA;Premium HRA.
Queue = "Service Ops – Divorce, Death and POA" (en dash), Queue API = Classic_OPS_Death_Divorce, Description = "POA documentation".
Exactly one record exists.

---

Test Case Title: SF-10105.5 — Positive (FR-4, AC1): POA_Documentation_Classic mapping record is created with the specified values

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Custom Metadata Types > Case Assignment Mappings > Manage Records
3  Open the POA_Documentation_Classic record
4  Check Label, DeveloperName, Platform, Primary Category, Secondary Category, Products, Queue, Queue API and Description
5  Count the records with DeveloperName POA_Documentation_Classic

Expected
Label = "POA Documentation (Classic)", DeveloperName = POA_Documentation_Classic, Platform = Classic, Primary = Account Maintenance, Secondary = Documentation.
Products = HC FSA;DC FSA;HRA;HPA.
Queue = "Service Ops – Divorce, Death and POA" (en dash), Queue API = Classic_OPS_Death_Divorce, Description = "POA documentation".
Exactly one record exists.

---

Test Case Title: SF-10105.6 — Data integrity (FR-5, AC1): Product values use semicolons with no line breaks or trailing separator

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open each of these records in Case Assignment Mappings: Review_Reimbursement, Pending_Claims, POA_Documentation_v5, POA_Documentation_Classic
3  For each record, open the Products field in edit view and inspect the value, including the end of the text
4  Check that values are separated by a semicolon only (no comma, no space-only separator, no line break)
5  Check that the value does not end with a semicolon or blank line
6  Open one existing unchanged mapping record and compare its Products format with the four records
7  Close each record without saving

Expected
All four records show Products on a single line, separated by semicolons, with no trailing separator.
The format matches the existing unchanged record.

---

Test Case Title: SF-10105.7 — Data integrity (FR-5, AC2): Queue and Queue API match the Salesforce queues

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Queues and open "FinOps - Payment & Deposits", "Service Ops - Funding/Recon" and "Service Ops – Divorce, Death and POA"
3  Note the exact Queue name and the Queue Name (API) of each
4  Open Review_Reimbursement, Pending_Claims, POA_Documentation_v5 and POA_Documentation_Classic in Case Assignment Mappings
5  Compare Queue and Queue API of each record with the queue from step 3, character by character, including hyphen versus en dash and spaces

Expected
Queue equals the exact queue name and Queue API equals the queue DeveloperName listed in Table 1 for every record.
Review_Reimbursement: FinOps_Payment_Deposits. Pending_Claims: FinOps_Funding_Recon. Both POA records: Classic_OPS_Death_Divorce.
Any mismatch in punctuation or spacing is logged as a defect.

---

Test Case Title: SF-10105.8 — Positive (FR-6, AC1, TS2): Classic Funding > Pending Claims with HC FSA routes to Service Ops - Funding/Recon

Test Steps
1  Login to the QA sandbox as a Member Services agent
2  Create a Case using the normal categorization path with Record Type = Participant, Platform = Classic, Product = HC FSA, Primary Category = Funding, Secondary Category = Pending Claims
3  Enter Subject "Test Case 0001" and use a test Contact "Test Contact 0001"
4  Save the Case with the active assignment rule applied
5  Open the Case and check the Owner
6  Open Case History and check that there was no manual reassignment

Expected
Case Owner = Service Ops - Funding/Recon queue.
The Case is assigned at creation with no manual reassignment.

---

Test Case Title: SF-10105.9 — Positive (FR-6, AC1, TS2): Classic Funding > Pending Claims routes for DC FSA, HRA and HPA

Test Steps
1  Login to the QA sandbox as a Member Services agent
2  Create a Case with Record Type = Participant, Platform = Classic, Product = DC FSA, Primary Category = Funding, Secondary Category = Pending Claims, Subject "Test Case 0002", and save
3  Check the Owner
4  Repeat steps 2 and 3 with Product = HRA and Subject "Test Case 0003"
5  Repeat steps 2 and 3 with Product = HPA and Subject "Test Case 0004"

Expected
Each of the three Cases is owned by the Service Ops - Funding/Recon queue at creation, with no manual reassignment.

---

Test Case Title: SF-10105.10 — Negative (FR-6, AC1): Classic Funding > Pending Claims with a product outside the list

Test Steps
1  Record the expected owner for this combination before the change from the baseline or from the developer (not Service Ops - Funding/Recon through the Classic Pending Claims criteria)
2  Login to the QA sandbox as a Member Services agent
3  Create a Case with Record Type = Participant, Platform = Classic, Product = HSA, Primary Category = Funding, Secondary Category = Pending Claims, Subject "Test Case 0005", and save
4  Check the Owner and compare it with the before-change owner

Expected
The Classic Pending Claims criteria do not newly capture the Case.
Owner is the same as before the change. No error appears.

---

Test Case Title: SF-10105.11 — Negative (FR-6, AC1): Classic Funding > Pending Claims with a record type other than Participant

Test Steps
1  Get a valid non-Participant Case record type from the developer and the before-change owner for it
2  Login to the QA sandbox as a Member Services agent
3  Create a Case with that record type, Platform = Classic, Product = HC FSA, Primary Category = Funding, Secondary Category = Pending Claims, Subject "Test Case 0006", and save
4  Check the Owner and compare it with the before-change owner

Expected
The Case is not routed by the new Classic criteria because they require the Participant record type.
Owner is the same as before the change.

---

Test Case Title: SF-10105.12 — Boundary (FR-6, AC1): Classic Funding > Pending Claims with Incentive (product list conflict)

Test Steps
1  Confirm with the Product Owner whether Incentive is in the Classic Pending Claims product list (see Assumptions)
2  Login to the QA sandbox as a Member Services agent
3  Create a Case with Record Type = Participant, Platform = Classic, Product = Incentive, Primary Category = Funding, Secondary Category = Pending Claims, Subject "Test Case 0007", and save
4  Check the Owner

Expected
If Incentive is not in scope (Table 1 list): Owner is the same as before the change.
If Incentive is in scope: Owner = Service Ops - Funding/Recon.
The observed result is recorded and the conflict is resolved with the Product Owner.

---

Test Case Title: SF-10105.13 — Regression (FR-6, AC2, TS5): v5 Funding > Pending Claims still routes to Service Ops - Funding/Recon

Test Steps
1  Login to the QA sandbox as a Member Services agent
2  Create a Case with Platform = v5, Primary Category = Funding, Secondary Category = Pending Claims, Subject "Test Case 0008", and save (use the same record type and product as the existing v5 behavior)
3  Check the Owner
4  Compare with the before-change owner for the same inputs

Expected
Case Owner = Service Ops - Funding/Recon queue, exactly as before the change.

---

Test Case Title: SF-10105.14 — Positive (FR-7, AC1, TS3): v5 Participant Maintenance > Documentation with HC FSA routes to Service Ops – Divorce, Death and POA

Test Steps
1  Login to the QA sandbox as a Member Services agent
2  Create a Case with Record Type = Participant, Platform = v5, Product = HC FSA, Primary Category = Participant Maintenance, Secondary Category = Documentation
3  Enter Subject "Test Case 0009" and a test Contact "Test Contact 0001"
4  Save the Case with the active assignment rule applied
5  Check the Owner and Case History

Expected
Case Owner = Service Ops – Divorce, Death and POA queue.
The Case is assigned at creation with no manual reassignment.

---

Test Case Title: SF-10105.15 — Positive (FR-7, AC1, TS3): v5 Participant Maintenance > Documentation routes for DC FSA, HRA and Premium HRA

Test Steps
1  Login to the QA sandbox as a Member Services agent
2  Create a Case with Record Type = Participant, Platform = v5, Product = DC FSA, Primary Category = Participant Maintenance, Secondary Category = Documentation, Subject "Test Case 0010", and save
3  Check the Owner
4  Repeat steps 2 and 3 with Product = HRA and Subject "Test Case 0011"
5  Repeat steps 2 and 3 with Product = Premium HRA and Subject "Test Case 0012"

Expected
Each of the three Cases is owned by the Service Ops – Divorce, Death and POA queue at creation, with no manual reassignment.

---

Test Case Title: SF-10105.16 — Negative (FR-7, AC1): v5 Participant Maintenance > Documentation with a product outside the list

Test Steps
1  Get the before-change owner for this combination from the baseline or the developer
2  Login to the QA sandbox as a Member Services agent
3  Create a Case with Record Type = Participant, Platform = v5, Product = HPA (not in the v5 list), Primary Category = Participant Maintenance, Secondary Category = Documentation, Subject "Test Case 0013", and save
4  Check the Owner and compare it with the before-change owner

Expected
The new v5 POA criteria do not capture the Case.
Owner is the same as before the change.

---

Test Case Title: SF-10105.17 — Negative (FR-7, AC1): v5 Participant Maintenance > Documentation with a record type other than Participant

Test Steps
1  Get a valid non-Participant Case record type and the before-change owner from the developer
2  Login to the QA sandbox as a Member Services agent
3  Create a Case with that record type, Platform = v5, Product = HC FSA, Primary Category = Participant Maintenance, Secondary Category = Documentation, Subject "Test Case 0014", and save
4  Check the Owner and compare it with the before-change owner

Expected
The Case is not routed to Service Ops – Divorce, Death and POA by the new criteria.
Owner is the same as before the change.

---

Test Case Title: SF-10105.18 — Positive (FR-8, AC1, TS4): Classic Account Maintenance > Documentation with HC FSA routes to Service Ops – Divorce, Death and POA

Test Steps
1  Login to the QA sandbox as a Member Services agent
2  Create a Case with Record Type = Participant, Platform = Classic, Product = HC FSA, Primary Category = Account Maintenance, Secondary Category = Documentation
3  Enter Subject "Test Case 0015" and a test Contact "Test Contact 0001"
4  Save the Case with the active assignment rule applied
5  Check the Owner and Case History

Expected
Case Owner = Service Ops – Divorce, Death and POA queue.
The Case is assigned at creation with no manual reassignment.

---

Test Case Title: SF-10105.19 — Positive (FR-8, AC1, TS4): Classic Account Maintenance > Documentation routes for DC FSA, HRA and HPA

Test Steps
1  Login to the QA sandbox as a Member Services agent
2  Create a Case with Record Type = Participant, Platform = Classic, Product = DC FSA, Primary Category = Account Maintenance, Secondary Category = Documentation, Subject "Test Case 0016", and save
3  Check the Owner
4  Repeat steps 2 and 3 with Product = HRA and Subject "Test Case 0017"
5  Repeat steps 2 and 3 with Product = HPA and Subject "Test Case 0018"

Expected
Each of the three Cases is owned by the Service Ops – Divorce, Death and POA queue at creation, with no manual reassignment.

---

Test Case Title: SF-10105.20 — Negative (FR-8, AC1): Classic Account Maintenance > Documentation with a product outside the list

Test Steps
1  Get the before-change owner for this combination from the baseline or the developer
2  Login to the QA sandbox as a Member Services agent
3  Create a Case with Record Type = Participant, Platform = Classic, Product = Premium HRA (not in the Classic list), Primary Category = Account Maintenance, Secondary Category = Documentation, Subject "Test Case 0019", and save
4  Check the Owner and compare it with the before-change owner

Expected
The new Classic POA criteria do not capture the Case.
Owner is the same as before the change.

---

Test Case Title: SF-10105.21 — Negative (FR-8, AC1): Classic Account Maintenance > Documentation with a record type other than Participant

Test Steps
1  Get a valid non-Participant Case record type and the before-change owner from the developer
2  Login to the QA sandbox as a Member Services agent
3  Create a Case with that record type, Platform = Classic, Product = HC FSA, Primary Category = Account Maintenance, Secondary Category = Documentation, Subject "Test Case 0020", and save
4  Check the Owner and compare it with the before-change owner

Expected
The Case is not routed to Service Ops – Divorce, Death and POA by the new criteria.
Owner is the same as before the change.

---

Test Case Title: SF-10105.22 — Negative (FR-7, FR-8, AC1): Platform and category combinations are not crossed

Test Steps
1  Get the before-change owners for the two combinations below from the baseline or the developer
2  Login to the QA sandbox as a Member Services agent
3  Create a Case with Record Type = Participant, Platform = Classic, Product = HC FSA, Primary Category = Participant Maintenance, Secondary Category = Documentation, Subject "Test Case 0021", and save
4  Check the Owner and compare it with the before-change owner
5  Create a Case with Record Type = Participant, Platform = v5, Product = HC FSA, Primary Category = Account Maintenance, Secondary Category = Documentation, Subject "Test Case 0022", and save
6  Check the Owner and compare it with the before-change owner

Expected
Neither Case is captured by the new POA criteria, which apply only to v5 Participant Maintenance > Documentation and Classic Account Maintenance > Documentation.
Both Owners are the same as before the change.

---

Test Case Title: SF-10105.23 — Regression (FR-9, AC1, TS1): Classic Payment Forms > EFT with HC FSA routes to FinOps - Payment & Deposits

Test Steps
1  Login to the QA sandbox as a Member Services agent
2  Create a Case with Record Type = Participant, Platform = Classic, Product = HC FSA, Primary Category = Payment Forms, Secondary Category = EFT
3  Enter Subject "Test Case 0023" and a test Contact "Test Contact 0001"
4  Save the Case with the active assignment rule applied
5  Check the Owner
6  Confirm that no change to this rule entry was made (compare with the baseline export)

Expected
Case Owner = FinOps - Payment & Deposits queue, unchanged from before the change.

---

Test Case Title: SF-10105.24 — Regression (FR-9, AC1, TS1): Classic Payment Forms > EFT routes for DC FSA, HRA and HPA

Test Steps
1  Login to the QA sandbox as a Member Services agent
2  Create a Case with Record Type = Participant, Platform = Classic, Product = DC FSA, Primary Category = Payment Forms, Secondary Category = EFT, Subject "Test Case 0024", and save
3  Check the Owner
4  Repeat steps 2 and 3 with Product = HRA and Subject "Test Case 0025"
5  Repeat steps 2 and 3 with Product = HPA and Subject "Test Case 0026"

Expected
Each of the three Cases is owned by the FinOps - Payment & Deposits queue, unchanged from before the change.

---

Test Case Title: SF-10105.25 — Data integrity (FR-10, AC1): No earlier entry catches the three combinations

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Case Assignment Rules and open CaseEnhancedRules
3  Review the entries top to bottom in order
4  For each combination (Classic Funding > Pending Claims, v5 Participant Maintenance > Documentation, Classic Account Maintenance > Documentation), find the first entry whose criteria match, using Record Type = Participant and each listed product
5  Confirm that the first match is the intended entry for that combination
6  Confirm the same result by the observed owner in SF-10105.8, .14 and .18

Expected
No earlier entry matches any of the three combinations before the intended entry.
The first matching entry for each combination is the intended entry, and observed routing agrees.

---

Test Case Title: SF-10105.26 — Regression (FR-10, AC2): Before/after export of CaseEnhancedRules differs only in the FR-6 to FR-8 entries

Test Steps
1  Obtain the before-change export of CaseEnhancedRules (baseline)
2  Login to the QA sandbox as a System Administrator and export or retrieve the current CaseEnhancedRules
3  Compare the two versions entry by entry using a file comparison tool
4  List every entry that differs
5  Map each difference to FR-6 (Classic Pending Claims), FR-7 (v5 POA) or FR-8 (Classic POA)

Expected
Only the entries described in FR-6 to FR-8 differ.
No other entry, and no entry order outside these changes, is altered.

---

Test Case Title: SF-10105.27 — Regression (FR-11, AC1, TS6): Classic Member HSA Account Closure > Death/Divorce still routes to Service Ops – Divorce, Death and POA

Test Steps
1  Get the exact record type and product criteria of the existing entry from the developer (see Assumptions)
2  Login to the QA sandbox as a Member Services agent
3  Create a Case with Platform = Classic, Product = HSA, Primary Category = Member HSA Account Closure, Secondary Category = Death/Divorce, Subject "Test Case 0027", and save
4  Check the Owner

Expected
Case Owner = Service Ops – Divorce, Death and POA queue, as before the change.

---

Test Case Title: SF-10105.28 — Regression (FR-11, AC2, TS7): WageWorks/Client Case, Recon and Complink examples route as before

Test Steps
1  Get the exact combinations (record type, platform, product, categories) of the existing WageWorks/Client Case, Recon and Complink examples for Funding/Recon and Payment & Deposits from the developer or Product Owner, with the before-change owner of each
2  Login to the QA sandbox as a Member Services agent
3  Create one Case for each combination with synthetic data, Subjects "Test Case 0028" onward, and save
4  Check the Owner of each Case
5  Compare each Owner with the before-change owner

Expected
Each Case routes to the same queue (Service Ops - Funding/Recon or FinOps - Payment & Deposits) as before the change.
No Case is captured by the new entries.

---

Test Case Title: SF-10105.29 — Regression (FR-11, AC3, TS8): Complink Participant Maintenance > Documentation still routes to Customer Operations - Participant

Test Steps
1  Get the exact record type, platform and product for the Complink combination from the developer or Product Owner
2  Login to the QA sandbox as a Member Services agent
3  Create a Case for the Complink combination with Primary Category = Participant Maintenance, Secondary Category = Documentation, Subject "Test Case 0031", and save
4  Check the Owner

Expected
Case Owner = Customer Operations - Participant queue, as before the change.
The Case is not routed to Service Ops – Divorce, Death and POA.

---

Test Case Title: SF-10105.30 — Positive (FR-12, AC1): Package is deployed to production through Gearset after QA completes FR-1 to FR-11

Test Steps
1  Confirm SF-10105.1 to SF-10105.29 are executed and Passed in the QA sandbox
2  Open the Gearset deployment record for this feature
3  Confirm that it contains the Case_Assignment_Mapping__mdt records and the CaseEnhancedRules changes only
4  Confirm the deployment to production completed successfully
5  Login to production as a System Administrator (no member data used)
6  Open Setup > Custom Metadata Types > Case Assignment Mappings and confirm the four records match Table 1
7  Open Setup > Case Assignment Rules > CaseEnhancedRules and confirm the entries match the sandbox

Expected
Deployment succeeds through Gearset after QA completion.
Production metadata matches the validated sandbox. No unrelated components are included.

---

Test Case Title: SF-10105.31 — Positive (FR-12, AC1): Production smoke test of the three new combinations

Test Steps
1  Agree with the team how test Cases are created and cleaned up in production (see Assumptions)
2  Login to production as a Member Services agent
3  Create a Case with Record Type = Participant, Platform = Classic, Product = HC FSA, Primary Category = Funding, Secondary Category = Pending Claims, Subject "Test Case 0032"
4  Check the Owner
5  Create a Case with Record Type = Participant, Platform = v5, Product = HC FSA, Primary Category = Participant Maintenance, Secondary Category = Documentation, Subject "Test Case 0033"
6  Check the Owner
7  Create a Case with Record Type = Participant, Platform = Classic, Product = HC FSA, Primary Category = Account Maintenance, Secondary Category = Documentation, Subject "Test Case 0034"
8  Check the Owner
9  Close or remove the test Cases as agreed

Expected
Classic Funding > Pending Claims routes to Service Ops - Funding/Recon.
v5 Participant Maintenance > Documentation and Classic Account Maintenance > Documentation route to Service Ops – Divorce, Death and POA.
All three route with no manual reassignment. The smoke test passes.
