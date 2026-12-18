# SF-10105: Add/Update Case Assignment Matrix and Case Assignment Rule Entries — Test Cases

Source: Requirements (SF-10105-1 Solution Architect Delivery Template: FR-1 to FR-12, Table 1 Case Assignment Matrix records, Table 2 Functional requirements, and the Testing Strategy scenarios 1 to 8). The Description / Business Requirement is context only.
Scope: The edit of the Review_Reimbursement mapping description, the creation of the Pending_Claims, POA_Documentation_v5 and POA_Documentation_Classic mapping records in Case_Assignment_Mapping__mdt, matrix data formatting, the new and updated routing entries in the CaseEnhancedRules assignment rule (Classic Funding > Pending Claims, v5 Participant Maintenance > Documentation, Classic Account Maintenance > Documentation), confirmation of existing Classic Payment Forms > EFT routing, entry order and rule comparison, regression of existing routing, and deployment through Gearset with a production smoke test. Out of scope: a v5 Pending Claims matrix row (stated as a possible follow-up), the Knowledge article update, SLA/OLA adherence targets (no baseline is set), and any change to profiles, field-level security, page layouts or permission sets (the Requirements say there are none).
Generated: 2026-11-23

Assumptions:
- Names taken from the Requirements and used in steps: Case_Assignment_Mapping__mdt (Case Assignment Mappings custom metadata), the mapping DeveloperNames Review_Reimbursement, Pending_Claims, POA_Documentation_v5 and POA_Documentation_Classic, the CaseEnhancedRules assignment rule, the Participant record type, the queues "FinOps - Payment & Deposits", "Service Ops - Funding/Recon", "Service Ops – Divorce, Death and POA" and "Customer Operations - Participant", and the queue API names FinOps_Payment_Deposits, FinOps_Funding_Recon and Classic_OPS_Death_Divorce. Verify all of them in the QA sandbox (Setup > Queues, Setup > Custom Metadata Types, Setup > Case Assignment Rules).
- Queue name punctuation matters. The Requirements show a plain hyphen in "FinOps - Payment & Deposits" and "Service Ops - Funding/Recon" and an en dash in "Service Ops – Divorce, Death and POA". The Definition of Ready says the Product Owner will correct the queue name spelling in the BRD. Compare the sandbox queue names character by character and confirm which spelling is final.
- The API name Classic_OPS_Death_Divorce is used for the queue serving both the v5 and Classic POA mappings, as written in Table 1. Confirm this is the intended DeveloperName of the "Service Ops – Divorce, Death and POA" queue and not a leftover name.
- The way a Case is created for routing is not stated ("agent categorizes the case by Platform, Product, Primary Category and Secondary Category"). Steps use the normal agent categorization path in the QA sandbox and require the active assignment rules to be applied. Confirm whether Log-a-Call, New Case or another path should be used, and whether other creation paths (email, API) are in scope.
- API names and picklist values for Platform, Product, Primary Category and Secondary Category on Case are not given. Steps use the labels in the Requirements (Classic, v5, HC FSA, DC FSA, HRA, HPA, Incentive, Premium HRA, Funding, Pending Claims, Participant Maintenance, Account Maintenance, Documentation, Payment Forms, EFT). Verify each value exists on Case.
- The Requirements say "Product including ...". Whether Product on Case can hold more than one value is not stated. Case SF-10105.26 covers multiple values only if the field allows them.
- "HSA" is used as an example of a product outside the new entries' product lists, because the Requirements say the existing Death/Divorce entry uses HSA-only criteria. Confirm that HSA is a valid Product value.
- The existing sample cases for FR-11 (WageWorks/Client Case, Recon and Complink examples for Funding/Recon and Payment & Deposits, and Complink Participant Maintenance > Documentation) are not described in detail. The meaning of WageWorks/Client Case, Recon and Complink (client, platform or other) is not stated. Obtain the exact combinations of record type, platform, product and categories from the developer or Product Owner.
- A before-change export of Case_Assignment_Mapping__mdt and CaseEnhancedRules is needed as the baseline for SF-10105.2, SF-10105.8 and SF-10105.20. The developer is expected to take the export before the change, as FR-10 requires. If no baseline exists, those cases cannot be completed.
- The intended position of each new or updated entry in CaseEnhancedRules is not stated. FR-10 requires only that no earlier entry catches the three combinations. The developer verifies entry order at build time.
- The Classic criteria for Pending Claims use the same five products as the matrix row (HC FSA, DC FSA, HRA, HPA, Incentive). The Requirements say to confirm this during build.
- The existing v5 Pending Claims entry has no record type or product criteria. The new Classic criteria require the Participant record type. Cases SF-10105.11 and SF-10105.12 check this difference. Confirm with the developer that no record type or product criteria should be added to the v5 branch.
- Behavior for combinations that match no entry (default routing) is not described. Negative cases record the observed owner and compare it with the owner before the change. They do not assume a specific default queue.
- The "no other system reads the matrix metadata" statement is not independently verified (stated in the Requirements). Case SF-10105.30 checks for other consumers. Anything that reads the matrix and shows a recommended queue would need an extra check.
- FR-11 names the existing combination as "Classic Member HSA Account Closure > Death/Divorce". Steps in SF-10105.22 treat "Member HSA Account Closure" as the Primary Category and "Death/Divorce" as the Secondary Category. The record type and exact criteria of the existing entry are not given. Confirm them with the developer.
- The first-month report and dashboard (Case report grouped by Platform, Primary Category and Secondary Category showing the initial owner queue, Case History owner changes within 24 hours, and SLA/OLA adherence for the two queues) are listed under success metrics. The Requirements do not say they are delivered in this release. The report names and report types are not given. Case SF-10105.29 verifies that the data can be reported. Confirm with the Product Owner whether the report is a deliverable. Case History tracking for Owner must be enabled for the 24-hour check.
- FR-12 requires deployment to production and a production smoke test. Production steps in SF-10105.31 and SF-10105.32 are written as verification steps and depend on production access and agreement on how test Cases are created and cleaned up in production. Do not use real member data.
- Approval status in the Requirements is "Pending review (feature is In Solution Design)", estimates are TBD, "sandbox validation pending", and the Definition of Ready lists open items (estimates, dependency owner contacts). The Aha! status is Grooming Complete. Confirm the build is ready for QA before execution.
- Sprint 14 capacity and Gearset sandbox availability are listed as dependencies. The sandbox used for QA is not named. Steps use "the QA sandbox".
- The approved spreadsheet (Matrix updates_SF-10105.xlsx, referenced in the Description) is the stated final source of values. Table 1 in the Requirements is used as the expected result. If the spreadsheet differs from Table 1, raise it with the Product Owner.
- The Requirements state there is no PHI or PII in the configuration data. Test Cases use only synthetic values (for example "Test Case 0001" and "Test Contact 0001").

---

Test Case Title: SF-10105.1 — Positive (FR-1, AC1): Review_Reimbursement description is cleaned up

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Custom Metadata Types > Case Assignment Mappings and click Manage Records
3  Open the Review_Reimbursement record
4  Read the Description field in full, including after scrolling, and check for line breaks or extra spaces
5  Search the Description for the phrases "Claims stuck pending" and "Update EFT on scheduled claim"
6  Review the Label and the DeveloperName
7  Search the other mapping records for the same two phrases and note which records contain them

Expected
Description = "Review Reimbursement" exactly.
The phrases "Claims stuck pending" and "Update EFT on scheduled claim" do not appear in the Review_Reimbursement record.
The phrase "Claims stuck pending" appears only in the new Pending_Claims record, where it is required by FR-2.
Label is "Review Reimbursement" and the DeveloperName is Review_Reimbursement.

---

Test Case Title: SF-10105.2 — Data integrity (FR-1, AC2): Review_Reimbursement routing values are unchanged

Test Steps
1  Obtain the before-change export or screenshot of the Review_Reimbursement record (baseline)
2  Login to the QA sandbox as a System Administrator
3  Open the Review_Reimbursement record in Case Assignment Mappings
4  Compare Platform, Primary Category, Secondary Category, Products, Queue and Queue API with the baseline
5  Confirm against Table 1: Platform = Classic, Payment Forms > EFT, Products = HC FSA;DC FSA;HRA;HPA;Incentive, Queue = "FinOps - Payment & Deposits", Queue API = FinOps_Payment_Deposits
6  Check the record's last modified information to confirm the change was made once

Expected
All values except the Description are identical to the baseline and to Table 1.
No other field was altered.

---

Test Case Title: SF-10105.3 — Positive (FR-2): Pending_Claims mapping record is created with the specified values

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Custom Metadata Types > Case Assignment Mappings > Manage Records
3  Open the Pending_Claims record
4  Check Label, DeveloperName, Platform, Primary Category, Secondary Category, Products, Queue, Queue API and Description
5  Count the records named Pending_Claims

Expected
Label = "Pending Claims", DeveloperName = Pending_Claims, Platform = Classic, Primary = Funding, Secondary = Pending Claims.
Products = HC FSA;DC FSA;HRA;HPA;Incentive.
Queue = "Service Ops - Funding/Recon", Queue API = FinOps_Funding_Recon, Description = "Claims stuck pending".
Exactly one Pending_Claims record exists.

---

Test Case Title: SF-10105.4 — Positive (FR-3): POA_Documentation_v5 mapping record is created with the specified values

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Custom Metadata Types > Case Assignment Mappings > Manage Records
3  Open the POA_Documentation_v5 record
4  Check Label, DeveloperName, Platform, Primary Category, Secondary Category, Products, Queue, Queue API and Description
5  Count the records named POA_Documentation_v5

Expected
Label = "POA Documentation (v5)", DeveloperName = POA_Documentation_v5, Platform = v5, Primary = Participant Maintenance, Secondary = Documentation.
Products = HC FSA;DC FSA;HRA;Premium HRA.
Queue = "Service Ops – Divorce, Death and POA" (en dash), Queue API = Classic_OPS_Death_Divorce, Description = "POA documentation".
Exactly one POA_Documentation_v5 record exists.

---

Test Case Title: SF-10105.5 — Positive (FR-4): POA_Documentation_Classic mapping record is created with the specified values

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Custom Metadata Types > Case Assignment Mappings > Manage Records
3  Open the POA_Documentation_Classic record
4  Check Label, DeveloperName, Platform, Primary Category, Secondary Category, Products, Queue, Queue API and Description
5  Count the records named POA_Documentation_Classic

Expected
Label = "POA Documentation (Classic)", DeveloperName = POA_Documentation_Classic, Platform = Classic, Primary = Account Maintenance, Secondary = Documentation.
Products = HC FSA;DC FSA;HRA;HPA;Incentive.
Queue = "Service Ops – Divorce, Death and POA" (en dash), Queue API = Classic_OPS_Death_Divorce, Description = "POA documentation".
Exactly one POA_Documentation_Classic record exists.

---

Test Case Title: SF-10105.6 — Validation (FR-5, AC1): Products value format on new and edited records

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open the Products field of Review_Reimbursement, Pending_Claims, POA_Documentation_v5 and POA_Documentation_Classic in turn
3  For each, check that values are separated by semicolons with no line breaks
4  Check that there is no trailing semicolon and no leading or trailing space
5  Check for spaces around the semicolons and compare with an existing, unchanged mapping record to see the format in use
6  Export the four records (Data Loader export, Workbench or the Gearset comparison) and open the Products column in a text editor to reveal hidden characters
7  In the Manage Records list view confirm each Products value displays on one line

Expected
Products values use semicolons only as separators, with no line breaks, no trailing separator and no hidden characters.
The format matches the existing records, so the values display and match correctly.

---

Test Case Title: SF-10105.7 — Validation (FR-5, AC2): Queue and Queue API match the Salesforce queues exactly

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Queues and open "FinOps - Payment & Deposits", "Service Ops - Funding/Recon" and "Service Ops – Divorce, Death and POA"
3  Note the exact queue name and the queue Name (DeveloperName) for each
4  Open Review_Reimbursement, Pending_Claims, POA_Documentation_v5 and POA_Documentation_Classic
5  Compare the Queue value of each record with the queue name character by character (hyphen versus en dash, spaces, ampersand)
6  Compare the Queue API value of each record with the queue DeveloperName
7  Check that each queue is active and accepts the Case object

Expected
Queue equals the exact queue name and Queue API equals the queue DeveloperName listed in Table 1 for all four records.
The queue "Service Ops – Divorce, Death and POA" is spelled with an en dash and "Service Ops - Funding/Recon" and "FinOps - Payment & Deposits" with a hyphen, or any difference from the final spelling is recorded.
Each queue supports Case.

---

Test Case Title: SF-10105.8 — Data integrity (FR-1 to FR-4): Matrix has only the expected changes and matches the approved spreadsheet

Test Steps
1  Obtain the before-change export of all Case_Assignment_Mapping__mdt records and the approved spreadsheet (4 rows)
2  Login to the QA sandbox as a System Administrator and export all Case_Assignment_Mapping__mdt records after the change
3  Compare the two exports row by row
4  Confirm the number of records increased by exactly three
5  Confirm only Review_Reimbursement was edited and only its Description changed
6  Compare the four rows (Review_Reimbursement, Pending_Claims, POA_Documentation_v5, POA_Documentation_Classic) with the spreadsheet
7  Check for duplicate combinations of Platform, Primary Category and Secondary Category in the matrix

Expected
Three records are added, one record is edited, and all other records are unchanged.
The four rows match the approved spreadsheet (4 of 4).
No duplicate combination of Platform, Primary Category and Secondary Category is introduced.
Any difference between the spreadsheet and Table 1 is recorded.

---

Test Case Title: SF-10105.9 — Positive (FR-6, scenario 2): Classic Funding > Pending Claims routes to Service Ops - Funding/Recon for each listed product

Test Steps
1  Login to the QA sandbox as a Member Services agent test user
2  Create a Case with Record Type = Participant, Platform = Classic, Product = HC FSA, Primary Category = Funding, Secondary Category = Pending Claims (Subject "Test Case 0001") using the normal categorization path with active assignment rules applied
3  Save the Case and open it
4  Check the Case Owner and the Case History
5  Do not reassign the Case
6  Repeat steps 2 to 5 for Product = DC FSA, HRA, HPA and Incentive (Subjects "Test Case 0002" to "Test Case 0005")

Expected
Each of the five Cases is assigned to the queue "Service Ops - Funding/Recon" at creation.
No manual reassignment is needed and Case History shows a single owner entry at creation.
No error or flow fault appears on save.

---

Test Case Title: SF-10105.10 — Negative (FR-6): Classic Funding > Pending Claims with a product outside the list is not captured by the new entry

Test Steps
1  Record the owner that a Classic, Participant, Funding > Pending Claims Case with Product = HSA received before the change (from the baseline, or from a sandbox that does not yet have the change)
2  Login to the QA sandbox as a Member Services agent test user
3  Create a Case with Record Type = Participant, Platform = Classic, Product = HSA, Primary Category = Funding, Secondary Category = Pending Claims (Subject "Test Case 0006")
4  Save and check the Case Owner
5  Compare the owner with the baseline

Expected
The Case is not routed to "Service Ops - Funding/Recon" by the new Classic criteria, because the product is not in the list of five products.
The owner equals the baseline owner (existing behavior). If the baseline is not available, record the owner and raise it for confirmation.

---

Test Case Title: SF-10105.11 — Negative (FR-6, Key Design Decision): Classic Funding > Pending Claims without the Participant record type is not captured

Test Steps
1  Identify another Case record type available in the QA sandbox (not Participant) and the owner such a Case received before the change
2  Login as a Member Services agent test user with access to that record type
3  Create a Case with that record type, Platform = Classic, Product = HC FSA, Primary Category = Funding, Secondary Category = Pending Claims (Subject "Test Case 0007")
4  Save and check the Case Owner
5  Compare the owner with the baseline

Expected
The Case is not assigned to "Service Ops - Funding/Recon" by the new Classic criteria, because all new rule criteria require the Participant record type.
The owner equals the baseline owner.

---

Test Case Title: SF-10105.12 — Regression (FR-6, scenario 5): v5 Funding > Pending Claims still routes to Service Ops - Funding/Recon

Test Steps
1  Login to the QA sandbox as a Member Services agent test user
2  Create a Case with Record Type = Participant, Platform = v5, Primary Category = Funding, Secondary Category = Pending Claims, Product = HC FSA (Subject "Test Case 0008")
3  Save and check the Case Owner
4  Create the same Case with Product = HRA and then with Product = Premium HRA (Subjects "Test Case 0009" and "Test Case 0010")
5  Create the same Case with a record type other than Participant (Subject "Test Case 0011")
6  Check the Case Owner for each

Expected
All the v5 Cases are assigned to "Service Ops - Funding/Recon" exactly as before the change.
The v5 behavior does not depend on record type or product, because the existing v5 entry has no such criteria. Any difference from the baseline is a defect.

---

Test Case Title: SF-10105.13 — Positive (FR-7, scenario 3): v5 Participant Maintenance > Documentation routes to Service Ops – Divorce, Death and POA

Test Steps
1  Login to the QA sandbox as a Member Services agent test user
2  Create a Case with Record Type = Participant, Platform = v5, Primary Category = Participant Maintenance, Secondary Category = Documentation, Product = HC FSA (Subject "Test Case 0012") with active assignment rules applied
3  Save and check the Case Owner and Case History
4  Do not reassign the Case
5  Repeat steps 2 to 4 for Product = DC FSA, HRA and Premium HRA (Subjects "Test Case 0013" to "Test Case 0015")

Expected
Each of the four Cases is assigned to the queue "Service Ops – Divorce, Death and POA" at creation.
No manual reassignment is needed and Case History shows a single owner entry at creation.

---

Test Case Title: SF-10105.14 — Negative (FR-7): v5 Participant Maintenance > Documentation outside the criteria is not captured

Test Steps
1  Identify the baseline owner for each scenario below from the baseline or a sandbox without the change
2  Login as a Member Services agent test user
3  Create a Case with Record Type = Participant, Platform = v5, Participant Maintenance > Documentation and Product = HSA (Subject "Test Case 0016")
4  Create a Case with Record Type = Participant, Platform = v5, Participant Maintenance > Documentation and Product = Incentive (Subject "Test Case 0017")
5  Create a Case with a record type other than Participant, Platform = v5, Participant Maintenance > Documentation and Product = HC FSA (Subject "Test Case 0018")
6  Check the Case Owner of each and compare with the baseline

Expected
None of the three Cases is routed to "Service Ops – Divorce, Death and POA" by the new v5 entry, because each is outside the product list or lacks the Participant record type.
Each owner equals the baseline owner.

---

Test Case Title: SF-10105.15 — Positive (FR-8, scenario 4): Classic Account Maintenance > Documentation routes to Service Ops – Divorce, Death and POA

Test Steps
1  Login to the QA sandbox as a Member Services agent test user
2  Create a Case with Record Type = Participant, Platform = Classic, Primary Category = Account Maintenance, Secondary Category = Documentation, Product = HC FSA (Subject "Test Case 0019") with active assignment rules applied
3  Save and check the Case Owner and Case History
4  Do not reassign the Case
5  Repeat steps 2 to 4 for Product = DC FSA, HRA, HPA and Incentive (Subjects "Test Case 0020" to "Test Case 0023")

Expected
Each of the five Cases is assigned to the queue "Service Ops – Divorce, Death and POA" at creation.
No manual reassignment is needed and Case History shows a single owner entry at creation.
The routing uses the FSA/HRA product criteria and not the HSA-only criteria of the existing Death/Divorce entry.

---

Test Case Title: SF-10105.16 — Negative (FR-8): Classic Account Maintenance > Documentation outside the criteria is not captured

Test Steps
1  Identify the baseline owner for each scenario below from the baseline or a sandbox without the change
2  Login as a Member Services agent test user
3  Create a Case with Record Type = Participant, Platform = Classic, Account Maintenance > Documentation and Product = HSA (Subject "Test Case 0024")
4  Create a Case with Record Type = Participant, Platform = Classic, Account Maintenance > Documentation and Product = Premium HRA (Subject "Test Case 0025")
5  Create a Case with a record type other than Participant, Platform = Classic, Account Maintenance > Documentation and Product = HC FSA (Subject "Test Case 0026")
6  Check the Case Owner of each and compare with the baseline

Expected
None of the three Cases is routed to "Service Ops – Divorce, Death and POA" by the new Classic entry, because each is outside the product list or lacks the Participant record type.
Each owner equals the baseline owner. If an existing entry, not the new one, routes any of them, record it.

---

Test Case Title: SF-10105.17 — Boundary (FR-6, FR-7, FR-8): Near-miss platform and category combinations are not captured by the new entries

Test Steps
1  Take the baseline owners for the combinations below from the baseline or a sandbox without the change
2  Login as a Member Services agent test user
3  Create Participant Cases with Product = HC FSA for each combination: v5 with Funding > Pending Claims (covered in SF-10105.12), Classic with Participant Maintenance > Documentation, v5 with Account Maintenance > Documentation, Classic with Funding > Documentation, v5 with Participant Maintenance > Pending Claims
4  Check the Case Owner of each Case
5  Compare each owner with the baseline

Expected
Only the three combinations in FR-6, FR-7 and FR-8 are captured by the new or extended entries.
Every near-miss combination keeps its baseline owner.
Any Case that moves to Service Ops - Funding/Recon or Service Ops – Divorce, Death and POA unexpectedly is a defect.

---

Test Case Title: SF-10105.18 — Regression (FR-9, scenario 1): Classic Payment Forms > EFT still routes to FinOps - Payment & Deposits

Test Steps
1  Login to the QA sandbox as a Member Services agent test user
2  Create a Case with Record Type = Participant, Platform = Classic, Primary Category = Payment Forms, Secondary Category = EFT, Product = HC FSA (Subject "Test Case 0027") with active assignment rules applied
3  Save and check the Case Owner
4  Repeat for Product = DC FSA, HRA, HPA and Incentive (Subjects "Test Case 0028" to "Test Case 0031")
5  Confirm that no rule change was made for this entry by reviewing the rule entry in CaseEnhancedRules against the baseline

Expected
Each of the five Cases is assigned to "FinOps - Payment & Deposits", unchanged from before.
The existing rule entry for Classic Payment Forms > EFT is unchanged.
The Review_Reimbursement description change has no effect on routing.

---

Test Case Title: SF-10105.19 — Salesforce-specific (FR-10, AC1): No earlier CaseEnhancedRules entry matches the new combinations

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Case Assignment Rules and open CaseEnhancedRules
3  List the rule entries in order (sort order) from top to bottom with their criteria and assigned queue
4  Locate the entry used for Classic Funding > Pending Claims, the entry for v5 Participant Maintenance > Documentation and the entry for Classic Account Maintenance > Documentation
5  For each of the three combinations, review every entry above it and check whether its criteria could match a Case with the FR-6, FR-7 or FR-8 values (including entries with broad or blank criteria)
6  Compare the findings with the routing results from SF-10105.9, SF-10105.13 and SF-10105.15
7  Check each entry's position against the position the developer recorded at build time

Expected
No earlier entry matches the FR-6, FR-7 or FR-8 combinations before the intended entry.
The review result agrees with the Case routing tests.
The entry positions match the developer's build notes.
Any broad earlier entry that captures these combinations is raised as a defect.

---

Test Case Title: SF-10105.20 — Regression (FR-10, AC2): Only the FR-6 to FR-8 entries differ between CaseEnhancedRules before and after

Test Steps
1  Obtain the before-change export of CaseEnhancedRules (baseline)
2  Export CaseEnhancedRules from the QA sandbox after the change
3  Compare the two versions entry by entry (Gearset comparison or a file compare), including order, criteria, assigned queue and active flags
4  List every difference
5  Match each difference to FR-6 (Classic added to the existing v5 Funding / Pending Claims entry as a separate branch), FR-7 or FR-8
6  Confirm that the v5 criteria of the Pending Claims entry are unchanged and that no separate new Classic Pending Claims entry was created

Expected
Only the entries described in FR-6, FR-7 and FR-8 differ.
The v5 criteria are unchanged and the Classic criteria were added as a separate branch.
Entries for all other routing are identical, including their order.

---

Test Case Title: SF-10105.21 — Salesforce-specific (FR-10, FR-6, FR-7, FR-8): Assignment rule status and criteria structure

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Case Assignment Rules and check that CaseEnhancedRules is the active rule and that no second rule is active
3  Open each new or updated entry and check that Participant record type, Platform, Primary Category, Secondary Category and Product criteria are as in Table 1 and Table 2
4  Check that each new entry assigns to the correct queue and that "Do not reassign" or similar options are not set in a way that blocks assignment
5  Check each entry for typing errors in values (for example Premium HRA, Incentive, Account Maintenance)
6  Check that the Classic criteria for Pending Claims use the same five products as the Pending_Claims mapping record

Expected
CaseEnhancedRules is the only active rule and the new entries are active.
Criteria values and queues agree with Table 1 and Table 2.
All new criteria require the Participant record type.
The Pending Claims product list matches the matrix row. Any difference is raised.

---

Test Case Title: SF-10105.22 — Regression (FR-11, scenario 6): Classic Member HSA Account Closure > Death/Divorce still routes to Service Ops – Divorce, Death and POA

Test Steps
1  Login to the QA sandbox as a Member Services agent test user
2  Create a Case that matches the existing Death/Divorce entry: Platform = Classic, Primary Category = Member HSA Account Closure, Secondary Category = Death/Divorce, Product = HSA and the record type the existing entry requires (Subject "Test Case 0032")
3  Save and check the Case Owner
4  Create the same Case with each Product value the existing entry accepts
5  Create the same Case with a product outside the HSA-only criteria and compare the owner with the baseline

Expected
The HSA Cases are assigned to "Service Ops – Divorce, Death and POA", as before.
The case with a product outside the existing criteria keeps its baseline owner and is not captured by the new POA entries.
The new FSA/HRA POA criteria do not change the existing HSA behavior.

---

Test Case Title: SF-10105.23 — Regression (FR-11, scenario 7): WageWorks/Client Case, Recon and Complink examples still route as before

Test Steps
1  Obtain from the developer or Product Owner the existing sample combinations for WageWorks/Client Case, Recon and Complink examples that route to Funding/Recon and to Payment & Deposits, with their baseline owners
2  Login to the QA sandbox as a Member Services agent test user
3  Create a Case for each sample combination with synthetic data (Subjects "Test Case 0033" onward)
4  Check the Case Owner of each
5  Compare each owner with the baseline

Expected
Each Case routes exactly as before the change, to "Service Ops - Funding/Recon" or "FinOps - Payment & Deposits" as the baseline shows.
No Case moves to "Service Ops – Divorce, Death and POA".

---

Test Case Title: SF-10105.24 — Regression (FR-11, scenario 8): Complink Participant Maintenance > Documentation still routes to Customer Operations - Participant

Test Steps
1  Obtain from the developer or Product Owner the exact values (record type, platform, product, categories) of the Complink Participant Maintenance > Documentation example
2  Login to the QA sandbox as a Member Services agent test user
3  Create a Case with those values (Subject "Test Case 0040")
4  Save and check the Case Owner
5  Repeat with the other products used by the sample, if any
6  Compare with the new v5 Participant Maintenance > Documentation entry (FR-7) and confirm the Complink Case is not captured by it

Expected
The Case is assigned to "Customer Operations - Participant", as before.
The new FR-7 entry does not capture the Complink Case.
Any Complink Case that moves to "Service Ops – Divorce, Death and POA" is a defect and indicates entry order or criteria overlap.

---

Test Case Title: SF-10105.25 — Regression (FR-11): Sample of other existing routing entries is unchanged

Test Steps
1  Open the CaseEnhancedRules baseline and choose a sample of existing entries covering different queues (at least 10 entries, including entries near the changed entries in the order and entries with broad criteria)
2  For each sampled entry, prepare a synthetic Case that matches it
3  Login as a Member Services agent test user and create the Cases (Subjects "Test Case 0041" onward)
4  Check the Case Owner of each
5  Compare each owner with the baseline

Expected
Every sampled Case routes to the same queue as before the change.
No Case is captured by the new entries.
Any difference is raised as a defect against FR-11.

---

Test Case Title: SF-10105.26 — Data integrity (FR-6 to FR-8): Multiple products, categorization fields and owner history

Test Steps
1  Check whether the Product field on Case accepts more than one value. If it does not, mark steps 3 to 5 as Not Applicable
2  Login as a Member Services agent test user
3  Create a Participant Case with Platform = Classic, Funding > Pending Claims and Products = HC FSA and DC FSA (Subject "Test Case 0050")
4  Create a Participant Case with the same categories and Products = HC FSA and HSA (Subject "Test Case 0051")
5  Create a Participant Case with Platform = Classic, Account Maintenance > Documentation and Products = HRA and Incentive (Subject "Test Case 0052")
6  For all Cases opened in this and earlier routing tests, check that Platform, Product, Primary Category, Secondary Category and Record Type are unchanged after save
7  Check the Case History of each Case for owner changes within the first 24 hours (or after the time available in the sandbox)

Expected
Cases with only listed products route to the intended queue.
For the mixed product Case the observed owner is recorded and raised, because the Requirements say "Product including" without defining how a mix is evaluated.
Categorization fields are not changed by routing.
Case History shows no owner change after creation for correctly routed Cases.

---

Test Case Title: SF-10105.27 — Security (FR-6, FR-7, FR-8): Queue membership and Case visibility after routing

Test Steps
1  Create one routed Case for each of the three new combinations (from SF-10105.9, SF-10105.13 and SF-10105.15)
2  Login as a member of "Service Ops - Funding/Recon" and open the queue list view
3  Login as a member of "Service Ops – Divorce, Death and POA" and open the queue list view
4  Open each Case from the matching queue and take ownership of one Case
5  Login as an Operations user who is not a member of either queue and check whether each Case is visible and whether it can be accepted from the queue
6  Login as a Member Services agent and a lead who created the Cases and check whether they can still open them

Expected
Cases appear in the list view of the correct queue and members can open and accept them.
A user who is not a queue member cannot accept the Case from the queue and sees it only where sharing allows.
Agents and leads keep the access they had before the change.
No profile, permission set or sharing change is needed, as stated in the Requirements.

---

Test Case Title: SF-10105.28 — Security (FR-1 to FR-5): Access to maintain the matrix and no profile or field-level security change

Test Steps
1  Login as a Member Services agent test user and a lead test user
2  Try to open Setup > Custom Metadata Types > Case Assignment Mappings > Manage Records and try to edit a record
3  Login as a Salesforce admin test user and open and edit a record in a test copy of the sandbox, or open the record in view mode only
4  Open the Field Accessibility view for the fields on Case used in the routing criteria and compare with the baseline
5  Compare profiles and permission sets used by the Member Services and Operations teams with the baseline, if the baseline is available

Expected
Only users with the metadata and setup permissions can maintain matrix records. Agents and leads cannot.
No new fields were added and no field-level security, profile, permission set or page layout changed, as the Requirements state.

---

Test Case Title: SF-10105.29 — Reports (Success metrics): Case reporting for the three combinations and owner changes

Test Steps
1  Create or use the Cases from SF-10105.9, SF-10105.13 and SF-10105.15 and a few reassigned Cases (reassign one Case manually within the first minutes)
2  Login as a Product Owner or report user
3  Build or open a Case report grouped by Platform, Primary Category and Secondary Category and showing the initial owner queue for the three combinations
4  Check that each of the three combinations shows its queue
5  Build or open a Case report using Case History to list Cases from those combinations whose owner changed within 24 hours of creation
6  Confirm that the manually reassigned Case is listed and correctly routed Cases are not
7  Check that SLA/OLA adherence can be reported for "Service Ops - Funding/Recon" and "Service Ops – Divorce, Death and POA" with the data available

Expected
The Case report shows the initial owner queue for each of the three combinations.
The Case History report lists only Cases whose owner changed within 24 hours.
SLA/OLA data can be reported for both queues. No baseline value is expected.
If the reports are not delivered in this release, this case is marked Not Applicable.

---

Test Case Title: SF-10105.30 — Regression (Assumption): No other component reads the matrix metadata

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open Setup > Custom Metadata Types > Case Assignment Mappings and use "Where is this used" or the dependency view for the object and its fields
3  Search Flows, Apex classes and triggers, Lightning components, formulas and reports for Case_Assignment_Mapping__mdt
4  For each consumer found, record its purpose and whether it depends on Description, Queue, Queue API or Products
5  If a consumer exists, run its scenario for the four mapping records and compare with the baseline

Expected
Either no consumer other than the assignment rule is found, as the Requirements state, or each consumer is identified and its behavior is correct for the new and edited records.
A consumer that depended on the old Review_Reimbursement description is raised as a defect.

---

Test Case Title: SF-10105.31 — Deployment (FR-12): Gearset package contains only the intended metadata

Test Steps
1  Open the Gearset deployment (comparison) from the QA sandbox to the target environment
2  Review the list of components selected
3  Confirm it contains the Review_Reimbursement edit, the three new Case_Assignment_Mapping__mdt records and the CaseEnhancedRules assignment rule changes
4  Confirm no other components (fields, profiles, flows, layouts, other rule entries) are included
5  Run the validation (check only) and review the result
6  After deployment to the target, repeat SF-10105.1 to SF-10105.8 and SF-10105.19 to SF-10105.21 in the target and compare results with the QA sandbox

Expected
The package contains only the components the Requirements describe and validates with no error.
After deployment the target has the same matrix records and rule entries as the QA sandbox.
FR-1 to FR-11 results are repeated before production release, as FR-12 requires QA to complete them first.

---

Test Case Title: SF-10105.32 — Smoke test (FR-12): Production smoke test of the three new combinations

Test Steps
1  Production verification step: only after the Gearset deployment to production, and with an approved way to create synthetic test Cases (Subjects "Test Case Smoke 0001" onward)
2  Login to production as a Member Services test user
3  Create a Participant Case for Classic Funding > Pending Claims with Product = HC FSA
4  Create a Participant Case for v5 Participant Maintenance > Documentation with Product = HC FSA
5  Create a Participant Case for Classic Account Maintenance > Documentation with Product = HC FSA
6  Check the Case Owner of each Case
7  Close and clean up the test Cases as agreed

Expected
The Classic Pending Claims Case is owned by "Service Ops - Funding/Recon".
The v5 Participant Maintenance > Documentation and Classic Account Maintenance > Documentation Cases are owned by "Service Ops – Divorce, Death and POA".
No real member data is used. Note: this case is a production verification step and is listed under Assumptions.

---

Test Case Title: SF-10105.33 — Regression (Risk mitigation): Rollback is ready and restores the baseline routing

Test Steps
1  Confirm that the before-change export of CaseEnhancedRules and the matrix is available and stored by the developer
2  In a sandbox copy, apply the rollback (restore the Review_Reimbursement description, remove the three new mapping records and restore the previous CaseEnhancedRules)
3  Create one Case for each of the three new combinations and for the EFT combination
4  Check the Case Owner of each
5  Redeploy the changes and repeat

Expected
After rollback the rule behaves as it did before the change: the three new combinations no longer route to the new queues automatically and EFT is unchanged.
After redeployment the new routing works again.
The rollback restores the previous rule without affecting other routing.
