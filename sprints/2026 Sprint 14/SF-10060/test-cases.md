# SF-10060: Field updates to Knowledge article classification meta-data to support optimization (no code) — Test Cases

Source: Requirements (SF-10060-1: FR-01 to FR-08, AC-01 to AC-04, Key Design Decisions, Business Rules, Risks and Open Questions). The Description / Business Requirement and the comments are background only. Where the Description says the Product, Platform and Intents text fields are converted to picklists, the Requirement overrides it (see Assumptions).
Scope: New Article Sub-Type and Audience Group fields, three new parallel picklist fields for Product, Platform and Intents, the Flow that copies the new picklist values into the legacy text fields, removal of Vendor Partner from the Knowledge page layout, the pre-change export, the backfill of existing articles, field-level security, and reporting by Audience Group and Article Sub-Type. Existing text fields and legacy fields are checked for no change. Out of scope: Data Categories, building the baseline or 30-day adoption reports and dashboards, AI Knowledge recommendation logic itself (only the text-field inputs are checked), and Knowledge authoring training material. Production execution of the export and import is covered only as sandbox rehearsal and verification steps.
Generated: 2026-11-23

Assumptions:
- Conflict between Description and Requirement: the Description asks to convert the Products, Platforms and Intents text fields to picklists and says old data may be removed. The Requirement (and the 11/4 comment) says to keep the old text fields unchanged and add parallel new picklist fields, with a Flow copying the new values back. The Requirement is followed. Cases check that the legacy fields keep their type and values. No case tests an in-place data type conversion.
- New field names are not final. The Requirement shows the new Audience field as "Audience" with a suggestion to call it "Audience Group" and gives no API name. Steps use "Audience Group". The existing Audience (Audience__c, Internal / External) must not be reused. The API names for Article Sub-Type and Audience Group are not stated. Verify them in the QA sandbox.
- Typo in the pulled text: the Intents new-field API name is written "Intents_2))c". This is not a valid API name and is not used in any step. It most likely means Intents_2__c, following the other two names shown (Product_2__c, Platform_2__c). Verify the real name in the sandbox. Steps say "the new Intents field".
- The Requirement lists the legacy API names Products__c, Platforms__c, Intents__c, Vendor_Partner__c, Audience__c and Type_of_Article__c, and the new names Product_2__c and Platform_2__c. These came from a production schema review. Confirm them in the QA sandbox.
- The text in FR-08 says "Value in Product_2__c should save to Product__c". The existing field is named Products__c. Treated as a typo; confirm the target field is Products__c.
- Open question 3: whether Article Sub-Type is a dependent picklist is not decided. Case SF-10060.2 records whether any dependency exists. The expected result for dependency must be confirmed by the PO.
- Open question 4: how legacy free-text values that do not map to a new picklist option are handled (left unmapped, defaulted to "Not Applicable", or manual review) is not decided. Risk mitigation says to flag them for manual review rather than guess. Case SF-10060.23 follows that mitigation and records what the actual process does.
- Open question 6 and FR-07: the profiles and permission sets for Knowledge authors and admins are not named. Steps say "the Knowledge author profile or permission set" and "the appropriate profile or permission set". Obtain names from the developer.
- Open question 7: whether the legacy text fields stay visible and editable on the layout is not decided. Case SF-10060.17 records the actual state and the behavior if an author edits a legacy text field by hand.
- Open question 8: the taxonomy spreadsheet may hold more detail than the values in the ticket. Picklist values in the cases are taken from the Requirement tables. Differences with the spreadsheet are to be sent to the PO.
- Open question 2: whether Type of Article (Type_of_Article__c) is deprecated or hidden is not decided. The Requirement table notes "field to be hidden" next to it, while the Business Rules do not list it. Case SF-10060.31 records its actual layout state.
- The Flow name, trigger (create, update, publish), and the separator format are not stated. FR-08 and implementation step 8 only say a comma separates multiple values. Whether it is "," or ", " (comma and space) is not stated. The Flow behavior when a new field is cleared is not stated either. Cases record the actual behavior.
- Field length limits for the legacy text fields are stated in the Requirement: Products (150), Platforms (200), Intents (50). By the values listed, the 14 Product values total about 128 characters before separators, so a comma and space separator would exceed 150 when all values are chosen. Count the exact length in the sandbox. Case SF-10060.15 tests this.
- Knowledge article versioning, record types, the page layout names (including the "Training page layout") and the report type used for Knowledge reports are not named. Steps use "the Knowledge article page layout", "the Training page layout" and "the Knowledge report type".
- AI Knowledge recommendation is not accessible to the test team by name. Case SF-10060.20 checks the text fields it reads and, if the recommendation tool is available, the recommendation result. Mark the second part as not run if it is unavailable.
- The Requirement says validation is done in the sandbox against "a copy of PROD data" and the backfill is repeated in production. Use test or de-identified articles only for documented results. Production steps are verification-only and must be done by the deployment team.
- The Requirement states no PHI or member data is involved. Use test articles only (for example "Test Article 0001").

---

Test Case Title: SF-10060.1 — Salesforce-specific (FR-01): Article Sub-Type field definition

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Knowledge > Fields & Relationships
3  Search for Article Sub-Type and open the field
4  Record the field label, API name, data type, required setting, default value, and the picklist values
5  Search the field list for a second field with a similar label

Expected
Article Sub-Type exists once on the Knowledge object (Knowledge__kav).
The data type is a single-select picklist.
The values are exactly: Procedure, Reference, Form & Documentation Guide, Policy & Compliance, Escalation & Routing, Quick Reference. No extra values and no spelling differences.
The field is not required and has no default value unless the PO says otherwise.
The API name is recorded.

---

Test Case Title: SF-10060.2 — Positive (FR-01, AC-01): Article Sub-Type can be selected and saved, one value only

Test Steps
1  Login to the QA sandbox as a Knowledge author test user
2  Create a draft article "Test Article 0001" and open it in edit mode
3  Open the Article Sub-Type drop-down and check that it allows only one selection
4  Select each of the six values in turn, save the article, refresh, and confirm the value
5  Select Procedure and, with that selected, select any Intents value and any Product value, then save
6  Change Intents and Product to a different value and check whether the available Article Sub-Type values change
7  Clear Article Sub-Type and save

Expected
Only one Article Sub-Type value can be held at a time and each of the six values saves and displays correctly.
Article Sub-Type can be left blank.
The available Article Sub-Type values do not change based on other fields (the picklist is independent). If a dependency exists, record it. Open question 3 in the requirement is unresolved, so the PO must confirm the expected behavior.
No error appears on save.

---

Test Case Title: SF-10060.3 — Salesforce-specific (FR-02): Audience Group field definition and no conflict with the existing Audience field

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Knowledge > Fields & Relationships
3  Find the new Audience Group field and record its label, API name, data type, required setting and values
4  Find the existing Audience field and record its API name, data type and values
5  Check that no two fields share the same API name and that the labels are easy to tell apart on the layout

Expected
The new field is a multi-select picklist with exactly six values: Member Services, Client Services, Broker Services, Operations/Internal, Management/Leadership, Training/Facilitation.
Its API name is different from Audience__c.
The existing Audience field is still a picklist with the values Internal and External and its API name is unchanged.
The new field label is not confusable with the old one (for example "Audience Group" versus "Audience").

---

Test Case Title: SF-10060.4 — Positive (FR-02, AC-01): Audience Group accepts one or several values

Test Steps
1  Login as a Knowledge author test user
2  Open the draft article "Test Article 0001" in edit mode
3  In Audience Group, select one value (Member Services) and save
4  Edit the article and select two values (Member Services and Client Services) and save
5  Edit the article and select all six values and save
6  Deselect all values and save
7  Refresh after each save and check the stored values

Expected
Audience Group accepts any number of values from one to six and shows the chosen values after each save.
Clearing all values is allowed unless the field is required by design.
No error appears on save.
The old Audience field value is not changed by any of these edits.

---

Test Case Title: SF-10060.5 — Salesforce-specific (FR-03): New Product field definition

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Knowledge > Fields & Relationships and open the new Product field (Product_2__c per the requirement)
3  Record the label, API name, data type and the picklist values
4  Open the legacy Products field and record its type and length

Expected
The new Product field is a multi-select picklist.
The values are exactly: HSA, HCFSA, DCFSA, LPFSA, HRA, LSA, Commuter - Transit, Commuter - Parking, Cobra, Direct Bill, State Continuation, Cash Card, Marketplace, Not Applicable (14 values).
The legacy Products field is still a Text field with length 150 and is a separate field.

---

Test Case Title: SF-10060.6 — Salesforce-specific (FR-03): New Platform field definition

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Knowledge > Fields & Relationships and open the new Platform field (Platform_2__c per the requirement)
3  Record the label, API name, data type and the picklist values
4  Open the legacy Platforms field and record its type and length

Expected
The new Platform field is a multi-select picklist.
The values are exactly: Classic, V5, Complink, FEDs, Salesforce, Platform Agnostic (6 values).
The legacy Platforms field is still a Text field with length 200 and is a separate field.

---

Test Case Title: SF-10060.7 — Salesforce-specific (FR-03): New Intents field definition

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Knowledge > Fields & Relationships and open the new Intents field
3  Record the label, API name, data type and the picklist values
4  Compare the API name with the legacy Intents field and with the "Intents_2))c" text in the requirement
5  Open the legacy Intents field and record its type and length

Expected
The new Intents field is a single-select picklist.
The values are exactly: Account Setup & Maintenance, Eligibility & Enrollment, Contributions, Claims & Reimbursements, Card & Payments, Distributions & Investments, COBRA / Direct Bill / State Continuation, Commuter Benefits, Compliance & Regulatory, Communications & Outreach, Portal & Login / Authentication, EDI & File Integration, Reporting, Escalation & Routing, Salesforce / Tools & Systems (15 values).
The API name is a valid name that is different from Intents__c. The requirement text "Intents_2))c" is a typo and must not exist as an API name.
The legacy Intents field is still a Text field with length 50.

---

Test Case Title: SF-10060.8 — UI (AC-01, FR-01, FR-02, FR-03, FR-04): Knowledge article page layout shows the five new fields and not Vendor Partner

Test Steps
1  Login to the QA sandbox as a Knowledge author test user
2  Open an existing test article in Lightning Experience and view the layout
3  Locate Article Sub-Type, Audience Group, Product, Platform and Intents
4  Click Edit and confirm each field shows as a drop-down (Article Sub-Type, Intents) or a multi-select list (Audience Group, Product, Platform)
5  Search the page for Vendor Partner
6  Click New to create a draft article and check the same fields on the new article form
7  As a System Administrator, open the Knowledge article page layout in Setup and check the section placement of the five fields and that Vendor Partner is not on the layout
8  If more than one Knowledge record type or layout exists, repeat steps 2 to 5 for each

Expected
All five fields are on the layout, with the correct input type and clear labels, in view, edit and new modes.
Vendor Partner is not shown on the Knowledge article layout.
The new fields are not confused with the legacy Audience, Products, Platforms or Intents fields.
Any layout that is missing the fields (or still shows Vendor Partner) is recorded, except the Training layout covered in SF-10060.9.

---

Test Case Title: SF-10060.9 — UI (FR-04): Vendor Partner stays on the Training page layout

Test Steps
1  As a System Administrator, open the Training page layout for Knowledge in Setup
2  Confirm Vendor Partner is on the layout
3  Login as a user assigned the Training layout and open a training article
4  Locate Vendor Partner in view and edit modes
5  Select each value (All, Conduent, Teleperformance) and save
6  On the same layout check whether the five new fields are shown (the requirement is silent)

Expected
Vendor Partner is still on the Training page layout and can be viewed and edited.
All three values save correctly.
Whether the five new fields should also be on the Training layout is recorded and sent to the PO.

---

Test Case Title: SF-10060.10 — Data integrity (FR-04): Vendor Partner field and its data are untouched

Test Steps
1  Before the layout change, note the Vendor Partner value of three test articles (one each for All, Conduent, Teleperformance) and one with a blank value
2  After the change, as a System Administrator open Setup > Object Manager > Knowledge > Fields & Relationships > Vendor Partner and check the values and field-level security
3  Run a Knowledge report that includes Vendor Partner as a column and compare the values for the same four articles
4  Check the Last Modified Date on the four articles

Expected
Vendor Partner still exists as a picklist with the values All, Conduent and Teleperformance.
Every article keeps its original Vendor Partner value. A blank stays blank.
The field is still available in reports.
The layout change did not modify article records.

---

Test Case Title: SF-10060.11 — Regression (FR-03, Business Rules, AC-03): Legacy text fields keep type, length and existing values after deployment

Test Steps
1  Before any field work, export Products, Platforms and Intents values for five test articles, covering a value in each field, a blank value and a value at the field length limit
2  After deployment to the QA sandbox, check the data type and length of the three legacy fields in Setup
3  Open the same five articles (without editing them) and compare the three legacy field values with the export
4  Query or export the same articles again and compare all values for the three fields
5  Check Last Modified Date and version number of the articles

Expected
Products (Text, 150), Platforms (Text, 200) and Intents (Text, 50) are unchanged in type and length.
All legacy values are identical to the pre-change export, including blanks.
Opening the articles did not change them.
No article version or data was changed only because of the field deployment.

---

Test Case Title: SF-10060.12 — Flow (FR-08): Selected Product values are copied into the legacy Products field

Test Steps
1  Login as a Knowledge author test user
2  Create a draft article "Test Article 0002" and leave the legacy Products field blank
3  In the new Product field select one value (HSA) and save
4  Open the article and read the legacy Products field
5  Edit the article and select two values (HSA, HRA) and save, then read the legacy field
6  Select three values (HSA, HRA, Cobra) and save, then read the legacy field
7  Record whether the values are separated by a comma only or by a comma and a space

Expected
After saving one value the legacy Products field shows "HSA".
With several values selected, the legacy field shows all of them separated by a comma, as FR-08 requires (for example HSA,HRA).
The values are exact copies of the picklist values with no extra characters.
The record saves without an error or Flow fault message.

---

Test Case Title: SF-10060.13 — Flow (FR-08): Platform values are copied into the legacy Platforms field

Test Steps
1  Login as a Knowledge author test user
2  Open the draft article "Test Article 0002" in edit mode
3  In the new Platform field select one value (Classic) and save, then read the legacy Platforms field
4  Select two values (Classic and V5) and save, then read the legacy field
5  Select all six Platform values and save, then read the legacy field
6  Select Platform Agnostic alone and save, then read the legacy field

Expected
The legacy Platforms field always matches the selected Platform values, comma separated for multiple values.
All six values fit within the 200-character limit and no value is cut off.
The record saves with no error.

---

Test Case Title: SF-10060.14 — Flow (FR-08): Every Intents value is copied into the legacy Intents field without truncation

Test Steps
1  Login as a Knowledge author test user
2  Open the draft article "Test Article 0002" in edit mode
3  Select the first Intents value (Account Setup & Maintenance) and save, then read the legacy Intents field
4  Repeat step 3 for each of the other 14 Intents values, reading the legacy field each time
5  Pay attention to the longest value (COBRA / Direct Bill / State Continuation) and to values with special characters (/, &)

Expected
The legacy Intents field shows the exact selected value for all 15 values.
No value is truncated by the 50-character limit and special characters are kept as typed.
The record saves with no error.

---

Test Case Title: SF-10060.15 — Boundary (FR-08): All Product values selected against the 150-character limit of the legacy field

Test Steps
1  Login as a Knowledge author test user
2  Open the draft article "Test Article 0003" in edit mode
3  Select all 14 Product values and click Save
4  Read the legacy Products field and count the characters
5  Note the separator used (comma, or comma and space) and whether the Flow reported an error or the text was cut off
6  Deselect one value at a time and save until the save succeeds without truncation, noting the number of values that fit
7  Repeat steps 3 to 6 on the Platforms field with all six values selected

Expected
The legacy Products field holds all 14 values within 150 characters, or the Flow handles the limit with a clear, documented result. The listed values total about 128 characters before separators, so a comma only fits and a comma with a space does not.
No silent truncation: if the text would not fit, the record shows a clear error or a documented outcome, and the new picklist values are not lost.
Platforms with all six values fits within 200 characters.
The result is sent to the developer if the text is truncated or the save fails.

---

Test Case Title: SF-10060.16 — Flow (FR-08): Changing or clearing the new picklist updates the legacy text field

Test Steps
1  Open the draft article "Test Article 0002" that has Product = HSA, HRA and Platform = Classic, V5 and an Intents value
2  Deselect HRA in the new Product field and save, then read the legacy Products field
3  Change the Intents value to a different value and save, then read the legacy Intents field
4  Clear all values in the new Platform field and save, then read the legacy Platforms field
5  Re-select values in the new field and save, then read the legacy field again
6  Clear the new Intents field and save, then read the legacy Intents field

Expected
The legacy field always matches the current new field after each save (a removed value is removed, a changed value is replaced).
When the new field is cleared, the legacy field behavior (cleared or kept) is recorded. The requirement does not define it, so the result must be confirmed by the PO. AI Knowledge recommendation needs current data.
No error appears on save.

---

Test Case Title: SF-10060.17 — Negative (FR-08, Open Question 7): Legacy text fields on the layout and manual edits

Test Steps
1  Login as a Knowledge author test user and open a draft article with Product values selected in the new field
2  Check whether the legacy Products, Platforms and Intents fields are shown on the layout and whether they are editable or read-only
3  If a legacy field is editable, type a different value (for example "Test manual value") and save
4  Read the legacy field and the new picklist field
5  Edit another field on the article, save, and read the legacy field again
6  Change the new picklist field and save, and read the legacy field

Expected
The layout state of the legacy fields (visible, hidden or read-only) is recorded and matches the decision from the PO.
When the new picklist is changed, the legacy field is overwritten with the picklist value.
If a manual edit of the legacy field is allowed, the result (kept or overwritten at the next save) is recorded. The requirement does not decide this, so the expected result must be confirmed.
No error appears on save.

---

Test Case Title: SF-10060.18 — Flow (FR-08): Flow runs on create, edit, publish and new version of an article

Test Steps
1  Login as a Knowledge author test user
2  Create a new draft article with Product, Platform and Intents selected in the new fields and save. Read the legacy fields
3  Edit the draft, change a new field value, save, and read the legacy fields
4  Publish the article and read the legacy fields on the published version
5  Edit the published article to create a new draft version, change a new field value, save, and read the legacy fields
6  Publish the new version, and check the legacy fields on the new published version
7  Archive the published article and check the archived version values
8  As a System Administrator, check Setup > Flows for the Flow that updates the legacy fields and for any Flow fault emails

Expected
The legacy fields are populated on create, on every edit and on the new version, and equal the new fields at each step.
Publishing does not blank or change the legacy values.
No Flow fault or error appears.
The Flow trigger (when it runs) is recorded for the PO because the requirement does not state it.

---

Test Case Title: SF-10060.19 — Flow (FR-08, Risks R-01): Existing flows, validation rules and automation on Knowledge are not broken

Test Steps
1  As a System Administrator, use the dependency scan results to list the flows, validation rules, workflows and other automation on Knowledge that reference Products, Platforms, Intents or Vendor Partner (do not guess names)
2  Create and edit a test article that triggers each of these automations, with the new fields populated
3  Check that the new Flow and the existing flows do not run into each other (for example a loop, a double update or a conflicting field update)
4  Check Flow fault emails and debug logs
5  Save an article with all new fields blank and save one with all new fields filled

Expected
Existing automation behaves as before and no validation rule fails because of the new fields or the removal of Vendor Partner from the layout.
There is no Flow loop, duplicate update or fault.
Articles with blank new fields save without error.
Any automation that references a field in a way that breaks is recorded.

---

Test Case Title: SF-10060.20 — Integration/Regression (AC-03): Legacy text fields stay populated for AI Knowledge recommendation

Test Steps
1  Take a published test article with Product, Platform and Intents selected in the new fields and confirm the legacy fields show the same values
2  Open a published article that existed before the release and was not edited and check its legacy fields
3  If AI Knowledge recommendation is available in the QA sandbox, run it for a test case that matches the article (for example by Product or Intent)
4  Check that the recommendation uses the article and its metadata
5  Edit the article's new fields, publish, and check that the recommendation uses the updated values

Expected
Products, Platforms and Intents are populated exactly as before for articles that existed before the release, and are populated from the new fields for newly tagged articles.
AI Knowledge recommendation reads the text fields and returns articles with no errors, if it can be run.
If the recommendation tool is not available in the QA sandbox, this part is recorded as not run and must be checked in an environment that has it.

---

Test Case Title: SF-10060.21 — Pre-condition (FR-05): Pre-change export of legacy values exists before any field work

Test Steps
1  Ask the developer or admin for the export file taken before the field or layout changes (use the sandbox copy of the export; do not open a production file)
2  Check that the file includes the Article ID, Products, Platforms and Intents values and, for reference, Audience and Type of Article
3  Compare the number of rows in the file with the number of Knowledge articles (all versions in scope) in the sandbox
4  Check the file date and time against the date of the field build
5  Spot-check five articles in the sandbox against the file

Expected
The export file was created before any new field or layout change.
The row count matches the article count and the five spot-checked articles match.
The file is stored in an approved location and contains no member data.

---

Test Case Title: SF-10060.22 — Data integrity (FR-06, AC-02): Backfilled values trace back to the original free-text values with no silent data loss

Test Steps
1  Obtain the approved old-value to new-picklist mapping and the backfill file for the QA sandbox
2  Run the import into the new Product, Platform and Intents fields as supplied by the developer (QA sandbox only)
3  Record the number of rows loaded, succeeded, and failed from the load result
4  For ten test articles chosen from different mapping rows, compare the legacy text value from the export, the mapping row, and the new picklist value
5  Compare the number of articles with a value in the legacy field before and after, and the number with a value in the new field after
6  Check the legacy text fields of the same articles are unchanged after the import

Expected
Each new picklist value traces back to the original free-text value through the mapping.
Rows loaded = succeeded + failed, with zero rows unaccounted for.
The number of articles with a legacy value equals the number of articles with a new-field value, plus the articles flagged as unmapped in SF-10060.23.
The legacy text fields are unchanged by the import.
Article Sub-Type and Audience Group are not backfilled because there was no prior data (blank on existing articles).

---

Test Case Title: SF-10060.23 — Negative (FR-06, Risk R-03, Open Question 4): Legacy values that do not map to a picklist option

Test Steps
1  Prepare three test articles with legacy values that do not match any new option, for example Products = "Test Unmapped Product", Platforms = "Test Unmapped Platform" and Intents = "Test Unmapped Intent"
2  Include them in the backfill file with a blank mapping, and also one row with an invalid picklist value
3  Run the import in the QA sandbox
4  Check the load result for each of these rows
5  Open the three articles and check the new fields and the legacy fields
6  Check the unmapped list produced for manual review

Expected
Unmapped legacy values are flagged for manual review and are not guessed or mapped to a different value.
The row with an invalid picklist value is rejected with an error message that names the field and the value.
The legacy text value of these articles is kept.
The new fields stay blank for the unmapped values unless the PO decides on a default (such as Not Applicable). Record what actually happens.

---

Test Case Title: SF-10060.24 — Flow (FR-06, FR-08, AC-03): Backfill import does not overwrite legacy text values

Test Steps
1  Choose three test articles: one with a legacy value that maps to a new value, one with an unmapped legacy value, and one with a legacy value and no mapping row
2  Note the legacy text values before the import
3  Run the backfill import into the new fields (QA sandbox) with the Flow active
4  Read the legacy fields of the three articles after the import
5  Check whether the Flow ran for the imported rows (Flow interviews or fault emails)
6  Repeat the import with the Flow deactivated if the deployment plan uses that approach, and compare

Expected
After the import the legacy text fields show the same text as before for articles whose new value is only a mapped copy of the legacy value, or a copy of the mapped picklist value that the business has approved.
A legacy value is never blanked or replaced because the new field was blank or unmapped.
Any change made by the Flow during the import is recorded and discussed with the developer. AC-03 says the legacy fields must be populated exactly as before.

---

Test Case Title: SF-10060.25 — Field Level Security (FR-07): Knowledge authors and admins can view and edit all five new fields

Test Steps
1  Login to the QA sandbox as a Knowledge author test user (appropriate profile or permission set)
2  Open an article and confirm Article Sub-Type, Audience Group, Product, Platform and Intents are visible and editable
3  Edit each field, save, and check the saved value
4  Login as a System Administrator and open Set Field-Level Security for each of the five fields
5  Confirm Visible and Read-Only settings for the author and admin profiles and permission sets
6  Login as a Knowledge admin test user and repeat steps 2 and 3

Expected
Authors and admins can view and edit all five fields with no "insufficient access" message.
Field-level security matches the access decided by the PO. The profiles and permission sets are recorded.
Each of the five fields is configured; none was missed.

---

Test Case Title: SF-10060.26 — Negative (FR-07): Users without the access cannot see or edit the new fields

Test Steps
1  Login as a test user with a profile that has read-only access to Knowledge but is not a Knowledge author
2  Open a published article and check the five new fields
3  Try to edit the fields (if the profile allows the edit page to open)
4  Login as a test user whose profile has no field access to the new fields and open the same article
5  Run a Knowledge report as that user and check whether the new fields can be added as columns or filters
6  Check that Vendor Partner and the legacy fields show the same access as before the change

Expected
Users without the access either see the fields read-only or do not see them, as decided by the PO.
They cannot edit the fields and no error stack trace is shown.
The new fields are not available in reports for users with no field access.
Access to existing fields is unchanged.

---

Test Case Title: SF-10060.27 — Reports (AC-04, Success Metrics): Report grouped and filtered by Audience Group returns correct articles

Test Steps
1  Login to the QA sandbox as a user with report access
2  Create test articles: "Test Article 0101" with Audience Group = Member Services, "Test Article 0102" with Client Services, "Test Article 0103" with both Member Services and Client Services, and "Test Article 0104" with no value
3  Create a Knowledge Articles report using the Knowledge report type
4  Group the report by the new Audience Group field and run it
5  Filter the report with Audience Group includes Member Services and run it
6  Filter with Audience Group includes Client Services and run it
7  Compare the counts with the articles created in step 2

Expected
The report can use Audience Group as a group and as a filter.
Articles tagged Member Services are returned by the "includes Member Services" filter (articles 0101 and 0103) and the count equals the test data.
Articles tagged Client Services are returned by "includes Client Services" (0102 and 0103).
Multi-select grouping may show combined values such as "Member Services;Client Services" as a separate group. The result is recorded, and the filter on a single value is used to count per group.
The article with no value is shown as blank.

---

Test Case Title: SF-10060.28 — Reports (Success Metrics, AC-04): Report by Article Sub-Type and baseline counts

Test Steps
1  Before the release, run the Knowledge Articles report grouped by Article Sub-Type and Audience Group and note the counts (baseline, expected to be about zero populated)
2  After the release and the backfill, create test articles with each of the six Article Sub-Type values
3  Run the same report grouped by Article Sub-Type and then by Article Sub-Type and Audience Group
4  Add the new Product, Platform and Intents fields as columns and filter on one value of each
5  Compare the report counts with the articles created in step 2

Expected
The report groups by Article Sub-Type and shows one row per used value with the correct counts.
The baseline before the release shows blank or zero populated values for Article Sub-Type and Audience Group.
Product, Platform and Intents values are available as columns and filters.
Counts equal the test data and match a SOQL or list view check.

---

Test Case Title: SF-10060.29 — Regression (Risks R-01, FR-03, FR-04): Existing reports, list views and integrations that use the legacy fields still work

Test Steps
1  As a System Administrator, identify existing Knowledge reports, report types, list views and integrations that use Products, Platforms, Intents, Audience, Type of Article or Vendor Partner (from the dependency scan)
2  Run each report and open each list view in the QA sandbox
3  Check that Vendor Partner can still be added to a report even though it is off the layout
4  Trigger each integration with a test article (or review the integration log) and check the values for the legacy fields
5  Check any Experience Cloud or Knowledge search page that displays or filters by those fields

Expected
All reports and list views run with the same columns, filters and counts as before the change.
Integrations read the legacy text fields as before.
No report, list view or integration breaks because Vendor Partner was removed from the layout or because the new fields were added.
If no integration refers to these fields, record this in the test result.

---

Test Case Title: SF-10060.30 — Regression (FR-03, FR-04): Knowledge article lifecycle and page behavior after the layout update

Test Steps
1  Login as a Knowledge author test user
2  Create a draft article with all required fields and the new fields filled and save
3  Submit or publish the article using the standard publishing steps
4  Open the published article, create a new version, and check the new fields and the legacy fields are carried over
5  Search for the article in Knowledge search with a keyword from its title
6  Open the article in a different Lightning app or page that shows Knowledge articles, and check the page loads
7  Create a draft article with no new fields filled and publish it
8  Check page load, field order and layout alignment on desktop

Expected
Article create, publish, new version and search work as before.
Values of the new fields are carried to the new version.
Articles can be saved and published with the new fields blank.
No layout, missing section or loading problem appears after the update.

---

Test Case Title: SF-10060.31 — Regression (Open Question 2): Existing Audience and Type of Article fields keep their values and behavior

Test Steps
1  As a System Administrator, open the existing Audience field and the Type of Article field in Setup and record their data types and values
2  Open a test article that has values in both fields before and after the deployment and compare
3  Login as a Knowledge author test user and check whether Audience and Type of Article are visible and editable on the layout
4  Edit the old Audience value (Internal or External) and save
5  Check that the new Audience Group and Article Sub-Type fields are not changed by edits to the old fields, and the other way round
6  Run an existing report that uses the old Audience or Type of Article

Expected
Audience still holds Internal or External and Type of Article still holds Client Service Pages, Member Service Pages, and Client and Partner Pages, with all existing values intact.
The layout state of both fields (visible, hidden, or deprecated) is recorded and matches the decision from the PO. The requirement notes that Type of Article is to be hidden but no decision is final.
The old and new fields are independent of each other.
Existing reports that use them still run.
