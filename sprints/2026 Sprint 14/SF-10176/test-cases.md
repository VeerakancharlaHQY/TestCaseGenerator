# SF-10176: Client Chat Transfers - Normalize 'Product' Values in CTI Flow — Test Cases

Source: Requirements (SF-10176-1, including the Business Rules mapping, Acceptance Criteria AC1 to AC4, Solution Summary steps 1 to 5, Field-Level Security/Validations, Testing Strategy and Open Questions). The Description / Business Requirement is background only.
Scope: Normalizing the Product value on Cases created from an inbound chat transfer by the CTI Flow, using a Custom Metadata Type lookup. Covers each of the defined mappings, pass-through of unmapped values, manual edit by agents, Voice and other channels unaffected, access to the mapping data, maintaining the mapping without a deployment, impact on existing automation and reports, and regression. Out of scope: correcting legacy Case data created before go-live (Open Question 1), changing chatbot-created Case logic (Open Question 2, checked for regression only), AWS Connect and portal changes, and Member Services impact (open question, not decided). Voice and other channels are checked for regression only.
Generated: 2026-11-23

Assumptions:
- AC1 to AC4 and the nine business rules are taken from SF-10176-1. Where the Description lists a different set, the Requirement is followed. The Description's Functional Requirement 3 lists "HSA, FSA, LSA, HRA, DCFSA, COBRA, Commuter and all" and omits HCFSA. The Requirement lists HSA, FSA, HRA, HCFSA, LSA, DCFSA, COBRA and all. Commuter has no mapping in the Requirement and is not tested. Confirm with the PO.
- Several source values are pulled with spelling that looks wrong. The mapping for HCFSA is written "healthcarefexiblespending", which looks like a typo of a "flexible spending" string. Source values also appear capitalized in one table ("Healthsavings") and lowercase in another ("healthsavings"). These strings are not treated as confirmed real values. Case SF-10176.7 checks the Source Value saved in the mapping record against the string actually sent by the chat source. Confirm the exact spellings with the developer and the business SME before execution. Steps below name each mapping by its target value, and use the confirmed source string.
- The "all" mapping is unclear. The Requirement writes "all -> all (if selected, add all the values)". A comment on 2026-09-23 says the business SME thinks the value "all" should be removed, and that leadership confirmation is pending. The "all" mapping may be dropped. Case SF-10176.11 is written to the Requirement as pulled. If the mapping is dropped, SF-10176.11 changes to an unmapped pass-through check. The meaning of "add all the values" is not defined (store the single value "all", or store every product value). The step records the actual result.
- The mapping "Complink or cobra -> COBRA" is written as "complink/cobra" in the Testing Strategy. It is not clear whether this is two separate source values or one. Cases SF-10176.9 and SF-10176.10 test each string separately.
- The Testing Strategy and Success Metrics refer to "8 source strings". The mapping list can be read as nine source strings, because "complink" and "cobra" are two strings. Confirm the count.
- The Description describes Product as a multi-select picklist ("multi-select values"). The Requirement does not state the field type. The business problem describes an agent adding HSA while healthsavings stayed selected, which implies a multi-select. How a chat source sends more than one Product value (delimiter, order) is not stated. Case SF-10176.14 records the actual behavior. Confirm with the developer.
- The object field names are not confirmed. The Requirement writes "Case.Product" and the Custom Metadata Type as "Product_Value_Mapping__mdt (e.g.)" with "Source Value" and "Target Value" fields. The CTI Flow name, the Apex class (casecreatefromamazonconnect), the permission set name, and the running user of the flow are not given. Verify all names in the sandbox. Steps use "the CTI Flow", "the mapping Custom Metadata Type" and "the permission set for the mapping metadata".
- The Requirement says "Salesforce Profiles: N/A, no profile/permission changes" and also lists "Create a permission set to allow access to the specific custom metadata". These conflict. Case SF-10176.20 tests the permission set and records which users or integration user need it. Confirm the intended design.
- Solution Review & Approval shows "Not yet submitted". The solution classification still has an open To-Do: confirm with the developer whether the Apex class needs a change. Another source mentions the solution review as completed on 2026-11-02, but no such comment appears in the pulled feature. Test cases follow the Requirement as written. Confirm the approval status and the Apex scope.
- The method for simulating an inbound chat transfer in the QA sandbox is not stated. Steps say "create an inbound chat-transfer Case through the CTI Flow using the agreed QA sandbox method" (for example a test chat transfer or a flow debug run). The two example Cases and the FinOps queue report referenced in the PRD are placeholders in the pull. Use test Cases and a test copy of the report only.
- The existing report or queue filter used by FinOps is not named. Steps say "the existing report that filters on Product" and "the FinOps queue view filter". Obtain the names from the developer.
- Case sensitivity, leading and trailing spaces in the source value are not specified. Case SF-10176.13 records the actual behavior and raises any difference with the PO.
- Behavior when the mapping data cannot be read (for example missing access) is not specified. The Requirement only says unmapped values pass through. Case SF-10176.20 records the actual behavior.
- Member Services impact is an open question (pending response from the Member Services contact) and is not tested. The Definition of Ready lists Sprint 12 as the target; the feature is in Sprint 14.
- Test data is synthetic only (for example "Test Chat Case 0001", HRS-TEST-0001, test.user@example.com). Do not use production Cases or member data. The Open Question to "check PROD for existing values for chatbot-created cases" is a production-only check. It is written in SF-10176.23 as a verification step only, with the Case data masked.

---

Test Case Title: SF-10176.1 — Salesforce-specific (Solution Summary step 1): Mapping Custom Metadata Type definition

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Custom Metadata Types
3  Open the Custom Metadata Type used for the Product mapping
4  Review the label, API name, and fields (Source Value and Target Value)
5  Review the field data types, required settings and any uniqueness setting
6  Click Manage Records and review the list of mapping records

Expected
The Custom Metadata Type exists once, with a Source Value field and a Target Value field.
The API name and the field names are recorded and match the names the developer confirmed.
Mapping records exist for every source value in the Requirement (HSA, FSA, HRA, HCFSA, LSA, DCFSA, COBRA, all). The "all" record is present or missing as the PO decided.
No record has a blank Source Value or Target Value.
No duplicate Source Value exists.

---

Test Case Title: SF-10176.2 — Validation (Field-Level Security/Validations, AC1): Case Product picklist contains all target values

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Case > Fields & Relationships > Product
3  Review the picklist values
4  Check that HSA, FSA, HRA, HCFSA, LSA, DCFSA, COBRA and all each exist, and that the spelling and case match the Target Value of each mapping record
5  Check whether the field is a single-select or a multi-select picklist, and record it
6  Check whether the picklist is restricted to the defined values
7  Compare the values in the Case record types used for chat Cases (if more than one record type exists)

Expected
All eight target values exist on the Case Product picklist and are available to the chat Case record type.
Each Target Value in the mapping records matches a picklist value exactly (including case).
The field type (single or multi-select) is recorded.
If any target value is missing or spelled differently, the case fails and the gap is raised before mapping tests start.

---

Test Case Title: SF-10176.3 — Positive (AC1, Business Rule): healthsavings maps to HSA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user
2  Create an inbound chat-transfer Case "Test Chat Case 0001" through the CTI Flow, using the agreed QA sandbox method, with the source Product value "healthsavings"
3  Open the new Case in Lightning Experience
4  Check the Product field
5  Check the Case Origin, Status, Subject and other fields the CTI Flow sets today
6  Check the Case history (field history, if enabled) for the Product field

Expected
Product shows HSA.
Product does not show "healthsavings" at any point after creation (including in field history, if tracked).
The Case is created successfully, with the other CTI Flow fields set as they are today.
No error appears and no flow fault is raised.

---

Test Case Title: SF-10176.4 — Positive (AC1, Business Rule): flexiblespendingaccount maps to FSA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user
2  Create an inbound chat-transfer Case "Test Chat Case 0002" through the CTI Flow with the source Product value "flexiblespendingaccount"
3  Open the new Case
4  Check the Product field

Expected
Product shows FSA.
The raw source value is not stored.
The Case is created with no error.

---

Test Case Title: SF-10176.5 — Positive (AC1, Business Rule): healthreimbursement maps to HRA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user
2  Create an inbound chat-transfer Case "Test Chat Case 0003" through the CTI Flow with the source Product value "healthreimbursement"
3  Open the new Case
4  Check the Product field

Expected
Product shows HRA.
The raw source value is not stored.
The Case is created with no error.

---

Test Case Title: SF-10176.6 — Positive (AC1, Business Rule): lifestylespending maps to LSA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user
2  Create an inbound chat-transfer Case "Test Chat Case 0004" through the CTI Flow with the source Product value "lifestylespending"
3  Open the new Case
4  Check the Product field

Expected
Product shows LSA.
The raw source value is not stored.
The Case is created with no error.

---

Test Case Title: SF-10176.7 — Positive (AC1, Business Rule): HCFSA mapping uses the confirmed source string

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open the mapping record whose Target Value is HCFSA and note its Source Value
3  Compare the Source Value with the string confirmed by the developer or business SME as the real value sent by the chat source (see Assumptions on the spelling in the pulled text)
4  Login as a Client Services Chat Support test user
5  Create an inbound chat-transfer Case "Test Chat Case 0005" through the CTI Flow using the confirmed source string
6  Open the new Case and check the Product field
7  Create a second Case "Test Chat Case 0006" using the spelling exactly as written in the pulled requirement, only if it differs from the confirmed string, and check the Product field

Expected
The Source Value in the mapping record equals the confirmed source string, with no spelling error.
Product shows HCFSA for the confirmed string.
If the pulled spelling differs from the confirmed string, the second Case shows the unmapped source value unchanged (pass-through), and the difference is reported to the PO as a requirement text error.

---

Test Case Title: SF-10176.8 — Positive (AC1, Business Rule): dependentcare maps to DCFSA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user
2  Create an inbound chat-transfer Case "Test Chat Case 0007" through the CTI Flow with the source Product value "dependentcare"
3  Open the new Case
4  Check the Product field

Expected
Product shows DCFSA.
The raw source value is not stored.
The Case is created with no error.

---

Test Case Title: SF-10176.9 — Positive (AC1, Business Rule): complink maps to COBRA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user
2  Create an inbound chat-transfer Case "Test Chat Case 0008" through the CTI Flow with the source Product value "complink"
3  Open the new Case
4  Check the Product field

Expected
Product shows COBRA.
The raw source value is not stored.
The Case is created with no error.

---

Test Case Title: SF-10176.10 — Positive (AC1, Business Rule): cobra maps to COBRA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user
2  Create an inbound chat-transfer Case "Test Chat Case 0009" through the CTI Flow with the source Product value "cobra"
3  Open the new Case
4  Check the Product field
5  Open the mapping Custom Metadata Type records and check whether "complink" and "cobra" are two records or one record

Expected
Product shows COBRA.
The raw source value is not stored.
The number of mapping records for COBRA is recorded and matches the design confirmed by the developer.

---

Test Case Title: SF-10176.11 — Positive (AC1, Business Rule): all maps to all (open item)

Test Steps
1  Confirm with the PO whether the "all" mapping is still in scope (see Assumptions). If the mapping was dropped, run this case as an unmapped pass-through check instead
2  Login to the QA sandbox as a Client Services Chat Support test user
3  Create an inbound chat-transfer Case "Test Chat Case 0010" through the CTI Flow with the source Product value "all"
4  Open the new Case
5  Check the Product field and record whether it shows the single value "all" or every product value
6  Check the mapping Custom Metadata Type for an "all" record

Expected
Product shows "all", as the Requirement states, and the actual stored value (single value or all values) is recorded.
The Case is created with no error.
Any difference from the final PO decision on "all" is recorded.

---

Test Case Title: SF-10176.12 — Negative (AC2): Unmapped Product value passes through unchanged

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user
2  Create an inbound chat-transfer Case "Test Chat Case 0011" through the CTI Flow with a source Product value that is not in the mapping (for example "testproductvalue")
3  Open the new Case
4  Check the Product field
5  Check the Case for a flow fault, error message or missing fields
6  Create a second Case "Test Chat Case 0012" with a different unmapped value (for example "testproductvalue2") and check the Product field

Expected
Product holds the original source value exactly as sent. It is not blank, not "Other", and not an error.
If the picklist is restricted and does not accept the value, record the actual result (Case saved without Product, or an error) and raise it. The Requirement expects the value to be visible on the Case.
The Case is created in both runs, and no flow fault is raised.

---

Test Case Title: SF-10176.13 — Boundary (AC1, AC2): Case sensitivity and spaces in the source value

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user
2  Create an inbound chat-transfer Case with the source Product value "HealthSavings" (different capitalization from the mapping record) and check the Product field
3  Create a Case with the source value "healthsavings " (with a trailing space) and check the Product field
4  Create a Case with the source value " healthsavings" (with a leading space) and check the Product field
5  Create a Case with the source value "health savings" (space inside the word) and check the Product field

Expected
The actual result of each run is recorded (mapped to HSA, or passed through unchanged).
No run causes an error, a blank Product or a failed Case creation.
If capitalization or spacing changes whether the value maps, raise it with the PO because the Requirement does not define matching rules.

---

Test Case Title: SF-10176.14 — Boundary (AC1, AC2): More than one Product value in the same chat transfer

Test Steps
1  Confirm with the developer how a chat transfer sends more than one Product value (delimiter and format)
2  Login to the QA sandbox as a Client Services Chat Support test user
3  Create an inbound chat-transfer Case "Test Chat Case 0013" with two mapped source values (for example the healthsavings and flexiblespendingaccount values) in that format
4  Open the Case and check the Product field
5  Create a Case "Test Chat Case 0014" with one mapped and one unmapped source value and check the Product field
6  Create a Case "Test Chat Case 0015" with the same mapped value sent twice and check the Product field

Expected
Each mapped value is converted to its target value (for example HSA and FSA both selected).
In the mixed run, the mapped value is converted and the unmapped value passes through unchanged.
The same value sent twice does not create duplicate or invalid selections.
If the Product field is single-select or the source cannot send more than one value, record it and mark the case not applicable.
The Case is created with no error in every run.

---

Test Case Title: SF-10176.15 — Boundary (AC2): Blank or missing Product value

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user
2  Create an inbound chat-transfer Case "Test Chat Case 0016" through the CTI Flow with a blank Product value
3  Create an inbound chat-transfer Case "Test Chat Case 0017" through the CTI Flow with no Product value sent at all
4  Open both Cases and check the Product field

Expected
The Case is created in both runs.
Product stays blank. No default value such as "Other" and no error is applied.
No flow fault is raised.

---

Test Case Title: SF-10176.16 — Positive (AC3): Agent can edit Product after the Case is created

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user
2  Open "Test Chat Case 0001" (Product = HSA from SF-10176.3)
3  Click Edit on the Product field, change the value to FSA, and click Save
4  Check the Product field after the save
5  Edit the Product field again and select an additional value (or clear the value, if the field allows it) and save
6  Open "Test Chat Case 0011" (Product holds an unmapped value from SF-10176.12), remove the unmapped value, select HSA, and save
7  Check the Product field and the Case history

Expected
Every edit saves without an error.
The Product field keeps the value the agent chose. The CTI Flow does not run again and does not change it back.
The unmapped value on "Test Chat Case 0011" can be removed and replaced.
The edit is recorded in the Case history if field history is enabled for Product.

---

Test Case Title: SF-10176.17 — Negative (AC4): Voice Case Product handling is unchanged

Test Steps
1  Login to the QA sandbox as a Client Services test user
2  Create a Case through the Voice inbound flow, using the agreed QA sandbox method, with a source Product value that is in the chat mapping (for example "healthsavings")
3  Open the Voice Case and check the Product field
4  Create a Voice Case with a Product value that is already a standard picklist value (for example HSA) and check the Product field
5  Compare the results with the behavior recorded before the release (if a baseline exists)

Expected
The Product value on the Voice Case is handled exactly as before the release: the mapping is not applied.
No new error appears on Voice Case creation.
If no Voice test method exists in the QA sandbox, record it and mark the case blocked.

---

Test Case Title: SF-10176.18 — Regression (AC4): Other Case creation channels do not apply the mapping

Test Steps
1  Login to the QA sandbox as a Client Services test user
2  Create a Case manually through the standard New Case action, and set Product to HSA
3  Create a Case through Email-to-Case or Web-to-Case (if available in the QA sandbox) with a Product source value that is in the mapping
4  Open each Case and check the Product field

Expected
Manual Cases keep the value the agent selected.
Other channels are not changed by the mapping.
No new error appears when saving or creating these Cases.

---

Test Case Title: SF-10176.19 — Salesforce-specific (Process Design, Trigger Conditions): CTI Flow only changes the Product value

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open the CTI Flow in Flow Builder and check that the active version is the new one
3  Review the new Get Records element for the mapping Custom Metadata Type and the decision for "match found" and "no match"
4  Check that the entry or trigger conditions are the same as before (inbound chat transfer only)
5  Review whether the Flow, or the Apex class it calls, sets Product
6  Create an inbound chat-transfer Case with a mapped value and compare all other fields set by the CTI Flow (for example Case Origin, Status, Subject, Owner, Contact and Account linkage) with a Case created before the release or with the documented behavior

Expected
One new version of the CTI Flow is active, with a mapping lookup and a pass-through path for no match.
Trigger conditions are unchanged.
The Apex change (if any) is documented and Product is set in one place only.
All other fields set by the CTI Flow match the previous behavior.
The Product value is set once and is not overwritten later in the flow.

---

Test Case Title: SF-10176.20 — Role-based access (Solution Summary step 1, Profiles): Permission set for the mapping metadata

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Find the permission set created for access to the mapping custom metadata and review its settings (Setup > Permission Sets)
3  Confirm that it grants read access to the mapping Custom Metadata Type only and no other object, field or system permission
4  Identify the user or integration user that runs the CTI Flow and check whether the permission set is assigned
5  Create an inbound chat-transfer Case with a mapped value and check the Product field
6  Remove the permission set from that running user (QA sandbox only), create another chat-transfer Case with a mapped value, and check the Product field and any flow fault emails or logs
7  Reassign the permission set and confirm the mapping works again

Expected
The permission set exists, is limited to the mapping metadata, and is assigned to the user that runs the CTI Flow.
With the permission set, the mapping is applied.
Without the permission set, the actual result is recorded (Case created with the raw value, or a fault). The Case creation is not blocked, as the Requirement states for error handling. If it is blocked, raise it.
No extra access is granted to other metadata or objects.

---

Test Case Title: SF-10176.21 — Role-based access (User Personas): Chat Support agent experience and access

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user (the appropriate profile or permission set)
2  Open a normalized chat-transfer Case and check the page layout, the Product field and its position
3  Check that there are no new fields, buttons or sections on the Case page
4  Try to open the mapping Custom Metadata Type records (Setup, or the object list) as this user
5  Login as a user from another Case team that uses the Product field and open the same Case
6  Check Field Level Security for the Product field for both users

Expected
The agent sees the Product field as before, and the normalized value is shown. No page layout change is visible.
The agent cannot view or change the mapping records unless the role is meant to have that access.
Field Level Security for Product is the same as before for both users.

---

Test Case Title: SF-10176.22 — Positive (Key Design Decisions): Mapping can be added and changed without a deployment

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open the mapping Custom Metadata Type and click Manage Records
3  Click New and create a test mapping record with a new Source Value (for example "testnewsource") and a Target Value that exists on the Case Product picklist (for example HRA)
4  Save the record
5  Create an inbound chat-transfer Case "Test Chat Case 0018" with the source value "testnewsource" and check the Product field
6  Edit the test record and change the Target Value to another picklist value (for example FSA), save, and create another Case "Test Chat Case 0019" with the same source value
7  Try to save a record with a Target Value that is not on the picklist
8  Delete the test mapping record, create another Case "Test Chat Case 0020" with the same source value, and check the Product field

Expected
A new mapping applies to new Cases right after saving the record, with no deployment or flow change.
After the Target Value edit, new Cases use the new target. Existing Cases do not change.
If a Target Value that is not on the picklist can be saved, record it. The Case then shows the actual result and the gap is raised.
After deletion, the source value passes through unchanged.
Test records are removed from the QA sandbox at the end of the run.

---

Test Case Title: SF-10176.23 — Regression (Open Questions 1 and 2): Legacy Cases and chatbot-created Cases are not changed

Test Steps
1  Login to the QA sandbox as a Client Services test user
2  Find three test Cases created before the release that carry a long-form Product value (such as "healthsavings"), and note the Product value of each
3  After the release is deployed to the QA sandbox, open the same Cases and check the Product value
4  Create a Case through the chatbot API path (a chat handled fully by the chatbot, with no agent handover), if a QA sandbox test method exists, and check whether the Case is created, and its Product value
5  Production verification only (do not use production member data in this test, record counts only): after go-live, a teammate with production access checks the existing Product values on chatbot-created Cases in the existing report, as listed in Open Question 2

Expected
Legacy Cases are not changed by the release. Correcting them is out of scope for this feature.
A chatbot-created Case is still created with no new error. Its Product value is recorded, and it is expected to follow the existing behavior because chatbot logic is out of scope.
The production check result is recorded for the PO. No member data is copied.

---

Test Case Title: SF-10176.24 — Data integrity / Bulk (Frequency and volume): Several chat transfers in a short time

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user
2  Create at least eight inbound chat-transfer Cases within a few minutes, each with a different source value (the mapped values and one unmapped value), using the agreed QA sandbox method
3  Open each Case and check the Product field against its source value
4  If a bulk test method exists, create 20 or more chat-transfer Cases in one batch with a mix of mapped and unmapped values
5  Check the results and any flow fault emails or logs

Expected
Every Case has the Product value that belongs to its own source value. No Case receives another Case's value.
Mapped values are converted and unmapped values pass through unchanged, in both single and batch runs.
No Case is missing, duplicated or in error. No governor limit or flow fault message appears.

---

Test Case Title: SF-10176.25 — Data integrity (Business Rules): Duplicate or conflicting mapping records

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Create a test mapping record that has the same Source Value as an existing record but a different Target Value
3  Save the record and note any error or warning
4  Create an inbound chat-transfer Case with that source value and check the Product field
5  Create a test mapping record with a blank Target Value (if the field allows it), create a Case with its Source Value, and check the Product field
6  Delete the test records

Expected
If duplicates are blocked, a clear error appears and no record is saved.
If duplicates can be saved, record the result: the Case receives one consistent value, the Case is created with no error, and the risk is raised with the developer.
A mapping with a blank Target Value does not blank the Product field. The behavior is recorded and raised if the Case loses its source value.
Test records are removed at the end of the run.

---

Test Case Title: SF-10176.26 — Reports (Testing Strategy, Success Metrics): FinOps queue filter and Product reports pick up normalized Cases

Test Steps
1  Login to the QA sandbox as a test user with access to the existing report that filters on Product, or to the FinOps queue view
2  Create an inbound chat-transfer Case with the source value "healthsavings" and classify it so that it would belong in the FinOps queue view (using the process that applies today)
3  Run the existing report (or open the queue view) with the Product filter set to HSA
4  Check whether the new Case appears
5  Run the existing report that lists stray long-form values (the interim report from the 2026-09-23 comment) and check whether the new Case appears
6  Group a Case report by Product and check the count for each target value for Cases created after the release

Expected
The new Case appears in the report and the queue view filtered on HSA.
The new Case does not appear in the long-form value report.
For Cases created after the release, the eight known source strings do not show in the Product grouping.
Existing report filters and dashboards still run without error.

---

Test Case Title: SF-10176.27 — Regression (Automation Components): Existing Case automation and assignment still run on normalized Cases

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support test user
2  Create inbound chat-transfer Cases with mapped values (HSA, FSA and COBRA)
3  Check each Case for the automation that runs on Case creation today (for example owner or queue assignment, entitlement, status, notifications, and any flow or trigger that reads Product)
4  Compare the results with a chat-transfer Case created before the release, or with the documented behavior
5  Check Case sharing: confirm the same users can see the Cases as before

Expected
Existing automation runs as before. Assignment and routing that depend on Product use the normalized value and no longer see the long-form string.
No new fault, duplicate Case or unexpected owner change appears.
Sharing and visibility of the Cases are unchanged.
