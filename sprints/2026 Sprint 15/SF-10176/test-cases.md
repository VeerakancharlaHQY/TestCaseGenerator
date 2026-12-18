# SF-10176: Client Chat Transfers - Normalize 'Product' Values in CTI Flow — Test Cases

Source: Requirements (SF-10176-1: Acceptance Criteria AC1 to AC4 and Testing Strategy scenarios TS1 to TS3). The Requirement has no section titled Functional Requirements, so no FR-n numbers are cited. The mapping list that TS1 refers to is taken from the same Requirement. The Description / Business Requirement is context only.
Scope: Normalization of the Product value on Cases created from inbound Chat transfers by the CTI Flow: each of the 8 defined mappings, an unmapped value, manual edit of Product after creation, Voice cases unaffected, and the FinOps queue filter report regression. Out of scope: correcting legacy Cases created from July to October 2026, Chatbot-created Cases with no agent handover, Member Services impact, and the Knowledge article (all stated as open or out of scope in the Requirement).
Generated: 2026-12-15

Assumptions:
- Coverage key: AC1 = mapped value sets the standard Product value; AC2 = unmapped value passes through unchanged (not blank, not an error); AC3 = an agent can edit Product after creation; AC4 = Voice cases unaffected. TS1 = each of the 8 mappings verified individually; TS2 = at least one unmapped value passes through unchanged; TS3 = the FinOps queue filter report picks up newly normalized Cases.
- Names taken from the Requirement and used in steps: the CTI Flow, the Case Product field, the Custom Metadata Type Product_Value_Mapping__mdt (given as "e.g."), the Apex class casecreatefromamazonconnect, the source values healthsavings, flexiblespendingaccount, healthreimbursement, healthcarefexiblespending, lifestylespending, dependentcare, all, complink and cobra, and the target values HSA, FSA, HRA, HCFSA, LSA, DCFSA, all and COBRA. Verify the metadata type name, the Flow name and the Apex class name in the QA sandbox.
- The source value "healthcarefexiblespending" is spelled exactly as in the Requirement (with "fexible"). Confirm with the developer whether this misspelling is intended as the source string sent by the portal. If the portal sends "healthcareflexiblespending", SF-10176.4 will pass through unchanged and a mapping gap exists.
- The target values HCFSA, DCFSA, LSA, COBRA and all must exist on the Case Product picklist. The Requirement lists this as a confirmation item. Business testing comments show picklist values such as "HC FSA", "DC FSA", "FSA", "HSA", "HRA" and "COBRA". Compare the spelling of each target (for example HCFSA versus "HC FSA", DCFSA versus "DC FSA") against the actual picklist values in the QA sandbox before execution. A mismatch is an open question for the developer and Product Owner.
- Conflict on the "all" mapping: the Requirement says "all -> all (if selected, add all the values)", while the 2026-12-14 business test comment shows that a portal value of "All" produced a long multi-select list of products that the Product Owner called inaccurate. The business SME also questioned whether "all" should remain. A meeting on 2026-12-16 is to decide the handling. SF-10176.9 records the observed result and compares it with the Requirement. The expected result of that case must be updated after the decision.
- How the source value reaches the CTI Flow is not described (AWS Connect chat transfer from the client portal). Steps use "simulate an inbound Chat transfer from the client portal in the QA sandbox". Confirm with the developer how to send each source value (portal test client, AWS Connect test chat, or a Flow debug run) and whether a debug run is acceptable as evidence for TS1.
- Whether Product matching is case-sensitive or trimmed of spaces is not stated. SF-10176.12 records the observed behavior and raises it. No pass or fail is assumed beyond the Requirement text.
- Whether Product can receive a single value only or multiple values from the portal in one transfer is not stated. The Product field is described in the Description as multi-select. Cases here send one source value at a time, except SF-10176.9.
- The behavior when the portal sends no Product value is not stated. SF-10176.11 records the observed result and confirms the Case is still created (AC2 says an unmapped value must not cause an error).
- The Voice case path and how a Voice case is created in the QA sandbox are not described. Confirm the steps with the developer or Client Services before executing SF-10176.14.
- The FinOps queue filter report and the example Cases referenced in the PRD are not named in the Requirement. SF-10176.15 uses "the existing FinOps queue filter report" and synthetic Cases. Confirm the report name, its filter criteria on Product and the FinOps queue name with the Product Owner. Do not use real member data or the production example Cases.
- The Aha! status is Testing Failed and the Requirement approval status reads "Not yet submitted". The failing behavior recorded in the comments is the "all" result. Confirm what changed in the latest build before re-execution.
- A permission set for the specific custom metadata is mentioned under the proposed solution. It is not part of the Acceptance Criteria or Testing Strategy, so no case is written for it. Whether the CTI Flow and the chat integration user can read the metadata type is exercised indirectly by every mapping case.
- The QA sandbox used for testing is not named. Steps use "the QA sandbox". Test data is synthetic only (for example "Test Case 0001").

---

Test Case Title: SF-10176.1 — Positive (AC1, TS1): healthsavings is normalized to HSA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support agent test user
2  Simulate an inbound Chat transfer from the client portal for a test client, with Product source value = healthsavings (Subject "Test Case 0001")
3  Wait for the CTI Flow to create the Case and open the new Case
4  Check the Product field on the Case
5  Check that the Case saved without a Flow fault or error message
6  Check the Case Origin and channel details to confirm the Case came from the Chat inbound flow

Expected
Product = HSA.
The value "healthsavings" does not appear in the Product field, alone or together with HSA.
The Case is created successfully and no error is displayed.

---

Test Case Title: SF-10176.2 — Positive (AC1, TS1): flexiblespendingaccount is normalized to FSA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support agent test user
2  Simulate an inbound Chat transfer from the client portal for a test client, with Product source value = flexiblespendingaccount (Subject "Test Case 0002")
3  Wait for the CTI Flow to create the Case and open the new Case
4  Check the Product field on the Case

Expected
Product = FSA.
The value "flexiblespendingaccount" does not appear in the Product field.
The Case is created successfully.

---

Test Case Title: SF-10176.3 — Positive (AC1, TS1): healthreimbursement is normalized to HRA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support agent test user
2  Simulate an inbound Chat transfer from the client portal for a test client, with Product source value = healthreimbursement (Subject "Test Case 0003")
3  Wait for the CTI Flow to create the Case and open the new Case
4  Check the Product field on the Case

Expected
Product = HRA.
The value "healthreimbursement" does not appear in the Product field.
The Case is created successfully.

---

Test Case Title: SF-10176.4 — Positive (AC1, TS1): healthcarefexiblespending is normalized to HCFSA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support agent test user
2  Simulate an inbound Chat transfer from the client portal for a test client, with Product source value = healthcarefexiblespending, spelled exactly as in the Requirement (Subject "Test Case 0004")
3  Wait for the CTI Flow to create the Case and open the new Case
4  Check the Product field on the Case
5  Confirm that the value HCFSA exists on the Case Product picklist and compare its spelling with the value set by the Flow

Expected
Product = HCFSA, the value that exists on the Case Product picklist.
The value "healthcarefexiblespending" does not appear in the Product field.
The Case is created successfully.

---

Test Case Title: SF-10176.5 — Positive (AC1, TS1): lifestylespending is normalized to LSA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support agent test user
2  Simulate an inbound Chat transfer from the client portal for a test client, with Product source value = lifestylespending (Subject "Test Case 0005")
3  Wait for the CTI Flow to create the Case and open the new Case
4  Check the Product field on the Case

Expected
Product = LSA.
The value "lifestylespending" does not appear in the Product field.
The Case is created successfully.

---

Test Case Title: SF-10176.6 — Positive (AC1, TS1): dependentcare is normalized to DCFSA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support agent test user
2  Simulate an inbound Chat transfer from the client portal for a test client, with Product source value = dependentcare (Subject "Test Case 0006")
3  Wait for the CTI Flow to create the Case and open the new Case
4  Check the Product field on the Case
5  Confirm that the value DCFSA exists on the Case Product picklist and compare its spelling with the value set by the Flow

Expected
Product = DCFSA, the value that exists on the Case Product picklist.
The value "dependentcare" does not appear in the Product field.
The Case is created successfully.

---

Test Case Title: SF-10176.7 — Positive (AC1, TS1): complink is normalized to COBRA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support agent test user
2  Simulate an inbound Chat transfer from the client portal for a test client, with Product source value = complink (Subject "Test Case 0007")
3  Wait for the CTI Flow to create the Case and open the new Case
4  Check the Product field on the Case

Expected
Product = COBRA.
The value "complink" does not appear in the Product field.
The Case is created successfully.

---

Test Case Title: SF-10176.8 — Positive (AC1, TS1): cobra is normalized to COBRA

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support agent test user
2  Simulate an inbound Chat transfer from the client portal for a test client, with Product source value = cobra (Subject "Test Case 0008")
3  Wait for the CTI Flow to create the Case and open the new Case
4  Check the Product field on the Case

Expected
Product = COBRA.
The value "cobra" does not appear in the Product field.
The Case is created successfully.

---

Test Case Title: SF-10176.9 — Positive (AC1, TS1): all is handled as defined for the all mapping

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support agent test user
2  Check with the Product Owner whether the decision on the "all" behavior (meeting scheduled 2026-12-16) has been made, and note the agreed expected result in the test run
3  Simulate an inbound Chat transfer from the client portal for a test client, with Product source value = all (Subject "Test Case 0009")
4  Wait for the CTI Flow to create the Case and open the new Case
5  Read every value selected in the Product field and count them
6  Compare the selected values with the Requirement statement "all -> all (if selected, add all the values)" and with the agreed decision

Expected
Product contains the value "all" mapped as described in the Requirement.
The values selected in Product match the agreed decision. If the Case shows a long list of unrelated products and the decision is not yet made, record the list and raise it as an open issue, because the Product Owner called this result inaccurate.
The Case is created successfully with no error.

---

Test Case Title: SF-10176.10 — Negative (AC2, TS2): unmapped Product value passes through unchanged

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support agent test user
2  Simulate an inbound Chat transfer from the client portal for a test client, with a Product source value that is not in the mapping (for example "testproduct") (Subject "Test Case 0010")
3  Wait for the CTI Flow to create the Case and open the new Case
4  Check the Product field on the Case
5  Check that no Flow fault, error message or failed Case creation occurred

Expected
Product holds the original value unchanged ("testproduct" as sent), or the closest picklist behavior if the picklist rejects the value, and the observed behavior is recorded.
Product is not blank and not replaced with "Other" or another default.
The Case is created successfully with no error.

---

Test Case Title: SF-10176.11 — Boundary (AC2): Chat transfer with no Product value still creates the Case

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support agent test user
2  Simulate an inbound Chat transfer from the client portal for a test client with no Product value (Subject "Test Case 0011")
3  Wait for the CTI Flow to create the Case and open the new Case
4  Check the Product field and the other fields set by the Flow
5  Check that no Flow fault or error message occurred

Expected
The Case is created successfully with no error.
Product is blank or shows the value the Flow sets today, and no mapped value is invented.
The observed result is recorded and raised if it differs from the behavior before the change.

---

Test Case Title: SF-10176.12 — Boundary (AC1, AC2, TS1, TS2): Case and spacing variations of a source value

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support agent test user
2  Simulate inbound Chat transfers with the source value healthsavings written as "HealthSavings" (Subject "Test Case 0012")
3  Simulate a transfer with the source value " healthsavings " with a leading and trailing space (Subject "Test Case 0013")
4  Open each Case and check the Product field
5  Compare the results and record whether matching is case-sensitive and whether spaces are trimmed

Expected
Each Case is created successfully with no error.
Product is either HSA (value matched) or the original value unchanged (value not matched). Both are consistent with AC1 and AC2, and the observed behavior is recorded for the developer.
Product is never blank and never an error.

---

Test Case Title: SF-10176.13 — Positive (AC3): An agent can edit the Product field after the Case is created

Test Steps
1  Login to the QA sandbox as a Client Services Chat Support agent test user
2  Open the Case from SF-10176.1 (Product = HSA)
3  Click Edit on the Product field
4  Change the value to HRA and save
5  Check the Product field and the Case History or field history if tracked
6  Open the Case from SF-10176.10 (unmapped value) and edit its Product to a standard picklist value, then save
7  Check that the CTI Flow does not overwrite the edited value after save

Expected
The Product field is editable and the change saves without error.
The edited value is kept, and the CTI Flow does not reapply the mapping after the agent edit.
The agent profile used has edit access to the Product field, as stated in the Requirement.

---

Test Case Title: SF-10176.14 — Regression (AC4): Voice cases are unaffected by the Product normalization

Test Steps
1  Login to the QA sandbox as a Client Services agent test user
2  Create a Voice Case using the normal Voice path in the QA sandbox, with a Product value that matches a mapping source string where the Voice path allows free text, or with a standard Product value (Subject "Test Case 0014")
3  Open the Case and check the Product field
4  Compare the Product handling with a Voice Case created before the change, or with the baseline behavior
5  Check that no Voice Case receives a value set by the Product mapping

Expected
The Voice Case Product value is the value entered or set by the Voice path, with no normalization by the Chat inbound CTI Flow.
Voice behavior is the same as before the change.

---

Test Case Title: SF-10176.15 — Regression (TS3): FinOps queue filter report picks up newly normalized Cases

Test Steps
1  Obtain from the Product Owner the name of the existing FinOps queue filter report and the Product filter it uses (HSA)
2  Login to the QA sandbox as a FinOps test user with access to the report
3  Run the report and note the baseline Cases listed
4  Create an inbound Chat Case with Product source value = healthsavings (Subject "Test Case 0015") and confirm Product = HSA on the Case
5  Refresh and re-run the report
6  Check that the new Case appears in the report and in the FinOps queue view that filters on HSA
7  Check that the report does not show the value "healthsavings" for the new Case

Expected
The new Chat Case with Product = HSA is listed in the existing FinOps queue filter report and the filtered queue view.
No new Case shows the long-form value "healthsavings".
Cases listed before the change are unchanged.

---
