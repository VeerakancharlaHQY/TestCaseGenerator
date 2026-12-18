# SF-10044: Partner Account Page Fields & Picklist Updates — Test Cases

Source: Requirements (SF-10044-1: Functional Requirements 1 to 9, Non-Functional Requirements 1 to 5, Acceptance Criteria AC1 to AC10, Testing Scenarios TS01 to TS13). The Description / Business Requirement section is background only. Its extra criteria (11 to 13) and scenarios (TS14 to TS24) were not used as test input.
Scope: Partner Account (Account object) changes: view and edit access to User Can Generate; label rename of Partnership ID, Integrated Partner and the Non_Int_HRA_FSA_Prdct_Details field; help text on Partner Contracted; new values in Type, Business Type and Partner Support Model; deactivation of three Type values; data update of existing records from those values to Reselling Partner; validation on the ID fields; regression of existing Partner Account behavior. Out of scope: creating record types, sharing rule or ownership changes, API name changes, new integrations, and any field not listed in the requirement. Production execution of the data update is not covered here (see Assumptions).
Generated: 2026-11-23

Assumptions:
- The Requirement lists Functional Requirements 1 to 9 and 10 Acceptance Criteria, but its Testing Scenarios stop at TS13 (User Can Generate access, Partnership ID label, Type values, Type data update, PEO and FMO). No scenario is written for Choice Arrangements, Respond Only, the Partner Contracted rename and help text, or the Non-Integrated Product Details rename. This file covers those through AC6 to AC10 and FR6 to FR9. The QA owner should ask the PO whether the missing scenarios were left out on purpose.
- The Description lists TS01 to TS24 and 13 acceptance criteria. The Requirement has 10. The extra Description items (unauthorized user, regression, reconciliation, inline and mass-update entry points, record types) are not used as sources. The related Requirement items that are covered instead: Non-Functional Requirements 1 to 5 (regression, no data loss, field access only for specified users, visibility after deployment) and TS03 (unauthorized users).
- The Requirement heading says "Validation need to be included on the ID fields". No validation rule is described: no format, length, uniqueness, required or error message is stated, and "the ID fields" is not defined. Partnership ID (renamed Classic Partner ID) is the only ID field named in the requirement. Cases SF-10044.7 and SF-10044.8 record the actual behavior and expected messages must be supplied by the PO or developer before pass or fail can be decided.
- The Requirement names four users (Rebecca Decker, Pam Staskus, Virginia Hannon, Tiffany Simpson) who need view and edit access to User Can Generate. Their profiles, roles and permission sets are not stated. Steps say "each of the four named users" and "the appropriate profile or permission set". How access is granted (permission set, profile or field-level security) is not stated. Use sandbox copies of these users or test users assigned the same profile and permission sets. Do not log in as real users in production.
- Whether other users keep their current access to User Can Generate is not stated. Non-Functional Requirement 4 says access may only be granted to the specified users. Case SF-10044.4 records which other profiles and permission sets can see or edit the field and asks the PO to confirm the expected list.
- "Partner Account" is not defined as a record type or a filter. Steps use a test Account that the QA team treats as a Partner Account. Record type names, page layout names and the Business Type and Partner Support Model field API names are not given. Verify them in the QA sandbox.
- The Requirement does not say whether the Partnership ID, Integrated Partner and Non_Int_HRA_FSA_Prdct_Details renames change the label only or the API name too. AC10 refers to Non_Int_HRA_FSA_Prdct_Details__c as if it were the displayed name. The pulled text shows it with backslash escapes ("Non\_Int\_HRA\_FSA\_Prdct\_Details\_\_c"). Verify the real API name and the current label in the sandbox. Cases check that the label changed and record the API name as found.
- The data type of Integrated Partner / Partner Contracted is not stated. Steps say "the field value".
- The wording of the help text differs slightly between FR8 (which ends "...to the Partner Contracted field") and AC9. AC9 is used as the expected text: "Allows mass client order record activation for HSA, HRA, FSA on Classic without client signature." Which "Classic" is meant (Salesforce Classic or a business process) is not stated. Confirm capitalization and punctuation with the PO.
- Exact capitalization of PEO, FMO and Choice Arrangements is taken from the requirement text. Not confirmed by the business.
- How and where the data update from Association, Bank and Record Keeper to Reselling Partner is run (script, Data Loader, flow, admin) is not stated. The order of deactivation and conversion is not stated. Records with a deactivated value can only be created in the QA sandbox before deactivation, by an API load, or by cloning an existing record. Case SF-10044.12 lists the pre-conditions that must be prepared before the change is deployed to the QA sandbox.
- No audit file, rollback plan or record counts are given in the Requirement. Non-Functional Requirement 3 only says no data loss. Case SF-10044.14 compares counts and field values before and after the update.
- The Requirement does not list the reports, flows, validation rules, integrations or page layouts that reference the affected fields. Regression cases use "the existing reports / flows / validation rules / integrations that reference the field", to be identified from the dependency analysis. No names are invented.
- Whether the Type picklist is a restricted picklist, and whether any picklist is dependent on another field, is not stated. This affects whether inactive Type values can still be written through the API or data tools. Case SF-10044.11 records the result.
- Record types: the Requirement does not mention record types. Case SF-10044.17 checks the new values on each Partner Account record type and layout that exists in the QA sandbox, based on Non-Functional Requirement 1.
- Environment is not named. Cases use the QA sandbox. Test data must be synthetic: "Test Partner Account 0001", HRS-TEST-0001, test.user@example.com. Do not copy production Partner Account data.

---

Test Case Title: SF-10044.1 — Security (FR1, AC1, TS01): Each named user can view User Can Generate

Test Steps
1  Login to the QA sandbox as the first of the four named users (see FR1) or as a test user with the same profile and permission sets
2  Open an existing test Account "Test Partner Account 0001" that the user can access, in Lightning Experience
3  Locate the User Can Generate field on the record page
4  Note the field label and the current value
5  Log out and repeat steps 1 to 4 for each of the other three named users
6  As a System Administrator, open the field in Setup > Object Manager > Account > Fields & Relationships > User Can Generate and select Set Field-Level Security
7  Confirm the Visible setting for the profile or permission set of each named user

Expected
Each of the four named users sees User Can Generate on the Partner Account record page with its value.
The field is visible in the detail view without a "no access" message.
Field-level security shows the field as visible for each named user's access source.

---

Test Case Title: SF-10044.2 — Positive (FR1, AC1, TS02): Each named user can edit User Can Generate and the value is saved

Test Steps
1  Login to the QA sandbox as the first of the four named users or as a test user with the same profile and permission sets
2  Open "Test Partner Account 0001"
3  Click the pencil icon next to User Can Generate, or click Edit
4  Change the value to a different valid value and click Save
5  Refresh the page and confirm the new value
6  Change the value back to the original and click Save
7  Repeat steps 1 to 6 for each of the other three named users, on a different test Partner Account where possible
8  As the System Administrator, check the field history or Last Modified By on the record to confirm which user made each change

Expected
Each named user can edit and save User Can Generate with no error message.
The saved value persists after refresh.
No other field on the record changes.
Last Modified By shows the user who made the change.

---

Test Case Title: SF-10044.3 — Negative (NFR4, TS03): A user who is not named cannot edit User Can Generate

Test Steps
1  Login to the QA sandbox as a test user who is not one of the four named users and who has edit access to Partner Account records (for example a general Partner Account Management test user)
2  Open "Test Partner Account 0001"
3  Locate User Can Generate and hover over the pencil icon or click Edit
4  Try to change the value and save
5  Repeat steps 1 to 4 as a test user with read-only access to Account records
6  Repeat steps 1 to 4 as a test user whose profile does not appear in the permission setup for the field

Expected
The unauthorized users cannot edit User Can Generate. The field is either read-only or not shown, as defined by the existing access for that profile.
No error stack trace is shown.
The field value is unchanged on the record.
Record-level access to the Account is not affected.

---

Test Case Title: SF-10044.4 — Security (NFR4): Field access was granted only to the specified users

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Account > Fields & Relationships > User Can Generate
3  Click Set Field-Level Security and note which profiles have Visible and Read-Only set
4  Go to Setup > Permission Sets and check which permission sets include User Can Generate with Read and Edit
5  Check the profile and permission sets assigned to each of the four named users and confirm they match the access found in steps 3 and 4
6  Check one test user who is in the same profile as a named user but is not named in FR1
7  Compare the findings with the field access recorded before the change (from the pre-deployment screenshot or baseline)

Expected
Edit access to User Can Generate is limited to the four named users plus any access that existed before this change.
No other user or profile has gained access because of this change.
Any profile or permission set with broad access is recorded and sent to the PO and Security for review.
Existing access for other users is unchanged unless the PO states otherwise.

---

Test Case Title: SF-10044.5 — UI (FR2, AC2, TS04): Partnership ID is displayed as Classic Partner ID

Test Steps
1  Login to the QA sandbox as a Partner Account Management test user
2  Open "Test Partner Account 0001" in Lightning Experience
3  Locate the field that was Partnership ID in the detail view
4  Click Edit and check the label in edit mode
5  Click New on Account for a Partner Account and check the label on the new record form
6  Search the record page for the text "Partnership ID"
7  As a System Administrator, open Setup > Object Manager > Account > Fields & Relationships and search for "Partnership ID" and for "Classic Partner ID"
8  Open the field and record the Field Label and Field Name (API name)
9  Open the Account page layout in Setup and confirm the label shown there

Expected
The field is labeled "Classic Partner ID" in view, edit and new record modes.
The text "Partnership ID" no longer appears on the record page.
Setup shows one field with the label Classic Partner ID and none with the label Partnership ID.
The API name is recorded. If it changed, report it to the developer because the requirement describes a label rename.
The label is not truncated.

---

Test Case Title: SF-10044.6 — Data integrity (FR2): Existing Partnership ID values are kept after the rename

Test Steps
1  Before the deployment, note the Partnership ID value on three test Partner Accounts (for example HRS-TEST-0001, HRS-TEST-0002, and a blank value)
2  After the deployment, open each of the three records in the QA sandbox
3  Compare the Classic Partner ID value with the value noted in step 1
4  Check the Last Modified Date on each record

Expected
Each Classic Partner ID value is identical to the value before the rename.
A blank value stays blank.
The rename did not change Last Modified Date or any other field on the records.

---

Test Case Title: SF-10044.7 — Validation (FR heading "Validation on the ID fields"): Valid values are accepted in Classic Partner ID

Test Steps
1  Login to the QA sandbox as a Partner Account Management test user
2  Create or edit a test Partner Account and enter a synthetic ID value in Classic Partner ID, for example HRS-TEST-0001
3  Click Save
4  Edit the record and replace the value with a second synthetic ID, for example HRS-TEST-0002, and click Save
5  Clear the value, click Save, and note whether the field is required
6  Obtain the allowed format, length and uniqueness rule from the PO or developer and enter a value at the minimum and maximum length

Expected
Valid synthetic IDs are accepted and saved without error.
Whether the field is required or optional is recorded.
Values at the minimum and maximum allowed length save successfully.
The rules actually enforced (format, length, uniqueness, required) are written down and compared with the design. The requirement does not define them, so the expected result must be confirmed by the PO.

---

Test Case Title: SF-10044.8 — Negative (FR heading "Validation on the ID fields"): Invalid values in Classic Partner ID show a clear error

Test Steps
1  Login to the QA sandbox as a Partner Account Management test user
2  Open a test Partner Account in edit mode
3  Enter a value that breaks the rule confirmed by the PO (for example too long, containing special characters, or only spaces) in Classic Partner ID and click Save
4  Enter an ID value already used on another test Partner Account (HRS-TEST-0001) and click Save
5  Enter a value one character over the maximum length, then one character under the minimum length, and click Save for each
6  Try the same invalid value through a list view inline edit
7  Check the Classic Partner ID field for each error

Expected
Invalid values are rejected or flagged according to the confirmed rule, with an error message that names the field and states what is wrong.
No invalid value is saved on the record.
The error appears on the field in the page and inline edit, and not only in a generic banner.
If no validation exists in the QA sandbox, record this as a gap against the requirement heading and report it to the PO.

---

Test Case Title: SF-10044.9 — Positive (FR3, AC3, TS05): Super Partner is available in the Type picklist

Test Steps
1  Login to the QA sandbox as a Partner Account Management test user
2  Open "Test Partner Account 0001" and click Edit
3  Open the Type picklist and look for Super Partner
4  Select Super Partner and click Save
5  Refresh the record and confirm the Type value
6  Click New on Account for a Partner Account, open the Type picklist, select Super Partner, complete the required fields, and save
7  Check the spelling and capitalization of the value in the list

Expected
Super Partner appears in the Type picklist on edit and on new records and can be saved.
The saved value shows exactly "Super Partner".
No error appears on save.

---

Test Case Title: SF-10044.10 — Negative (FR4, AC4, TS06, TS07, TS08): Association, Bank and Record Keeper are not selectable for a new Partner Account

Test Steps
1  Login to the QA sandbox as a Partner Account Management test user
2  Click New on Account for a Partner Account and open the Type picklist
3  Look for Association, Bank and Record Keeper in the list
4  Check that the other active values (including Reselling Partner and Super Partner) are still shown
5  As a System Administrator, open Setup > Object Manager > Account > Fields & Relationships > Type and review the picklist values and their Active / Inactive status

Expected
Association, Bank and Record Keeper are not shown as selectable values in the new record form.
Reselling Partner and the other required values are still available.
In Setup, the three values appear as inactive (or are no longer in the active values list), and they were not deleted if the requirement design says deactivate.

---

Test Case Title: SF-10044.11 — Negative (FR4, AC4): Deactivated Type values cannot be selected when editing, in inline edit, or through other entry points

Test Steps
1  Login to the QA sandbox as a Partner Account Management test user
2  Open an existing test Partner Account with a Type of Reselling Partner and click Edit
3  Open the Type picklist and confirm Association, Bank and Record Keeper are not listed
4  Open an Account list view that shows Type and inline-edit the Type for a test record. Confirm the three values are not listed
5  Open the record in a different page layout or record type, if one exists, and check the Type picklist
6  Using the approved sandbox tool (for example Data Import Wizard or Data Loader), try to load one test record with Type = Association
7  Repeat step 6 for Bank and Record Keeper
8  Open each loaded record and check the Type value

Expected
The three values are not selectable in the record edit page, inline edit or any layout.
If the data tool rejects the values, the error message names the invalid picklist value.
If the data tool accepts an inactive value, record it with the picklist setting (restricted or not) and raise it with the developer. The requirement states the values must not be available for new selection.

---

Test Case Title: SF-10044.12 — Pre-condition (FR5, AC5): Test records with deprecated Type values are prepared before the update

Test Steps
1  Before the Type values are deactivated in the QA sandbox, login as a System Administrator
2  Create three test Partner Accounts: "Test Partner Account 0101" with Type = Association, "Test Partner Account 0102" with Type = Bank, "Test Partner Account 0103" with Type = Record Keeper
3  Create a fourth record "Test Partner Account 0104" with Type = Reselling Partner and a fifth "Test Partner Account 0105" with Type = Super Partner (if already available)
4  Add one further record with a blank Type
5  Fill the same set of other fields on all records (Classic Partner ID, Business Type, Partner Support Model, Partner Contracted) with synthetic values
6  Export the six records with all those fields as the baseline (do not use real data)

Expected
Six test records exist with the intended Type values.
The baseline export is saved with the test team for the comparison in SF-10044.13 and SF-10044.14.
If the three deprecated values are already inactive, the records were created through the approved load method and this is recorded.

---

Test Case Title: SF-10044.13 — Positive (FR5, AC5, TS09, TS10, TS11): Existing records with Association, Bank and Record Keeper are converted to Reselling Partner

Test Steps
1  Run the data update that converts deprecated Type values in the QA sandbox, as supplied by the developer
2  Login as a Partner Account Management test user
3  Open "Test Partner Account 0101" (formerly Association) and check Type
4  Open "Test Partner Account 0102" (formerly Bank) and check Type
5  Open "Test Partner Account 0103" (formerly Record Keeper) and check Type
6  Open "Test Partner Account 0104" (Reselling Partner) and "Test Partner Account 0105" (Super Partner) and check Type
7  Open the record with the blank Type
8  Run an Account report or list view filtered on Type = Association, then Bank, then Record Keeper

Expected
The Association, Bank and Record Keeper test records all show Type = Reselling Partner.
Records that were already Reselling Partner or Super Partner are unchanged.
The record with a blank Type stays blank.
The filter searches for the three deprecated values return no Partner Account records.
No error or failed row is reported by the update tool.

---

Test Case Title: SF-10044.14 — Data integrity (FR5, NFR3, AC5): Record counts reconcile and no other data changes during the conversion

Test Steps
1  Before the update, count the Partner Accounts by Type (Association, Bank, Record Keeper, Reselling Partner, other) and save the count with the baseline export from SF-10044.12
2  After the update, count the Partner Accounts by Type again
3  Confirm that (Association + Bank + Record Keeper + Reselling Partner) before the update equals Reselling Partner after the update
4  Confirm that the total Partner Account count did not change
5  Export the same test records after the update and compare every other field with the baseline (Classic Partner ID, Business Type, Partner Support Model, Partner Contracted, Name, Owner, related contacts)
6  Check the update tool log for failed or skipped records

Expected
The counts match with zero failed and zero unaccounted-for records.
The total number of Partner Accounts is unchanged.
Only the Type field (and system fields such as Last Modified Date) differ from the baseline.
No record was deleted, merged or reassigned to a different owner.

---

Test Case Title: SF-10044.15 — Flow/automation (FR5, NFR2): The Type data update does not break existing flows, validation rules or related records

Test Steps
1  As a System Administrator, identify the existing flows, validation rules and other automation on Account that read or write Type (from the dependency analysis; do not guess names)
2  Run the data update on the three test records converted in SF-10044.13, or on fresh test records, with the automation active
3  Check the Flow error emails or Setup > Flow Error / Apex Exception logs for faults during the update
4  Check the records for fields that the automation may change (for example owner, status or related task) and compare them with the baseline
5  Edit the converted records manually and save to confirm that validation rules still allow a valid save
6  Check related records (Contacts, Opportunities, Agreements or other related lists that exist on the Partner Account) for unexpected changes

Expected
No flow fault or validation error is raised by the update.
Automation behaves as it did before for records whose Type is now Reselling Partner.
Related records are unchanged.
Records with a converted Type can be edited and saved with no new validation error.

---

Test Case Title: SF-10044.16 — Positive (FR6, AC6, TS12, TS13): PEO, FMO and Choice Arrangements are available in Business Type

Test Steps
1  Login to the QA sandbox as a Partner Account Management test user
2  Open "Test Partner Account 0001" and click Edit
3  Open the Business Type picklist and look for PEO, FMO and Choice Arrangements
4  Select PEO and click Save. Refresh and confirm the value
5  Repeat step 4 with FMO, then with Choice Arrangements
6  If Business Type allows multiple values, select all three values together and save
7  Check the existing Business Type values are still listed
8  Check spelling and capitalization of the three new values

Expected
PEO, FMO and Choice Arrangements are available, can be saved and are shown exactly as written in the requirement.
Existing Business Type values remain available and unchanged.
No error appears on save.

---

Test Case Title: SF-10044.17 — Record types and layouts (FR3, FR6, FR7, NFR1): New picklist values are available on every Partner Account record type and layout

Test Steps
1  As a System Administrator, list the Account record types and page layouts used for Partner Accounts in the QA sandbox
2  For each record type, login as a test user who can use it and click New on Account (or change the record type of a test record)
3  Open the Type picklist and check for Super Partner
4  Open the Business Type picklist and check for PEO, FMO and Choice Arrangements
5  Open the Partner Support Model picklist and check for Respond Only
6  Repeat for each page layout assigned to a profile used by the testers
7  In Setup > Record Types, check the picklist value assignment for each record type for these fields

Expected
The new values are available on every record type that currently uses the field.
Record types that do not use the field are not changed.
No record type shows Association, Bank or Record Keeper as selectable.
Any record type or layout missing a new value is recorded. The requirement does not name the applicable record types, so the expected list must be confirmed by the PO.

---

Test Case Title: SF-10044.18 — Positive (FR7, AC7): Respond Only is available in Partner Support Model

Test Steps
1  Login to the QA sandbox as a Partner Account Management test user
2  Open "Test Partner Account 0001" and click Edit
3  Open the Partner Support Model picklist and look for Respond Only
4  Select Respond Only and click Save
5  Refresh the record and confirm the value
6  Check that the existing Partner Support Model values are still listed and unchanged on existing test records
7  Click New on Account for a Partner Account and check the picklist on the new record form

Expected
Respond Only is available in the picklist on edit and on new records, saves correctly and shows as "Respond Only".
Existing values and existing record data are unchanged.
No error appears on save.

---

Test Case Title: SF-10044.19 — UI (FR8, AC8): Integrated Partner is displayed as Partner Contracted

Test Steps
1  Login to the QA sandbox as a Partner Account Management test user
2  Open "Test Partner Account 0001" in Lightning Experience and locate the field that was Integrated Partner
3  Click Edit and check the label in edit mode
4  Click New on Account for a Partner Account and check the label
5  Search the record page for the text "Integrated Partner"
6  As a System Administrator, open Setup > Object Manager > Account > Fields & Relationships and search for "Integrated Partner" and "Partner Contracted"
7  Record the Field Label, API name and data type of the field
8  Open the page layouts that include the field and confirm the label there

Expected
The field is labeled "Partner Contracted" in view, edit and new modes.
The text "Integrated Partner" no longer appears on the page.
Setup shows one field named Partner Contracted and none named Integrated Partner.
The API name is recorded. If it changed, report it to the developer.

---

Test Case Title: SF-10044.20 — Data integrity (FR8): Existing Partner Contracted values are kept after the rename

Test Steps
1  Before the deployment, note the Integrated Partner value on test records "Test Partner Account 0001", "Test Partner Account 0002" and one record with a blank value
2  After the deployment, open the same records in the QA sandbox
3  Compare the Partner Contracted value with the value noted in step 1
4  Edit the field on one record, save, and change it back

Expected
Every Partner Contracted value matches the value before the rename.
A blank value stays blank.
The field can still be edited and saved by a user who had edit access before the change.

---

Test Case Title: SF-10044.21 — UI (FR8, AC9): Help text on Partner Contracted shows the approved wording

Test Steps
1  Login to the QA sandbox as a Partner Account Management test user
2  Open "Test Partner Account 0001" in Lightning Experience
3  Locate Partner Contracted and find the help (i) icon next to the label
4  Hover over the icon, or click it, and read the help text
5  Click Edit and check that the icon and text also appear in edit mode
6  Compare the text character by character with: "Allows mass client order record activation for HSA, HRA, FSA on Classic without client signature."
7  As a System Administrator, open Setup > Object Manager > Account > Fields & Relationships > Partner Contracted and check the Help Text field
8  Check whether the help icon shows on the other layouts that include Partner Contracted

Expected
A help icon is shown next to Partner Contracted and the help text matches AC9 exactly, including capitalization, commas and the closing period.
The text is not truncated and is readable.
Setup shows the same text.
Any difference (for example the extra words "to the Partner Contracted field" in FR8) is recorded for the PO.

---

Test Case Title: SF-10044.22 — UI (FR9, AC10): Non_Int_HRA_FSA_Prdct_Details is displayed as Non-Integrated Product Details

Test Steps
1  Login to the QA sandbox as a Partner Account Management test user
2  Open "Test Partner Account 0001" in Lightning Experience and locate the field
3  Click Edit and check the label in edit mode
4  Search the page for the old label
5  As a System Administrator, open Setup > Object Manager > Account > Fields & Relationships and search for "Non-Integrated Product Details" and "Non_Int_HRA_FSA_Prdct_Details"
6  Record the Field Label, API name and data type
7  Check an existing test record that has a value in this field, before and after the deployment

Expected
The field is displayed as "Non-Integrated Product Details" in view and edit modes.
The existing value is shown unchanged.
The API name is recorded and matches the one named in the requirement. If the API name differs from the requirement text, report it to the developer.
No second field with a similar label exists.

---

Test Case Title: SF-10044.23 — Regression (FR2, FR8, FR9, NFR2): Renamed labels appear in list views, reports and layouts that reference the fields

Test Steps
1  Login to the QA sandbox as a Partner Account Management test user
2  Open an Account list view that shows Classic Partner ID, Partner Contracted or Non-Integrated Product Details as columns and check the column headers
3  Open an existing report that includes any of the three fields and check the column header and any filter
4  Open an existing dashboard component that uses such a report, if one exists
5  Check the related list, compact layout and search results layout on Account if they display the fields
6  Search the Lightning page and the Account page layout for the old labels

Expected
Every place that shows the field uses the new label because the labels changed on the field.
Reports and list views still return data and no column is blank because of the rename.
Any custom report label, saved filter or text that still shows an old label is recorded for the PO. Training materials and job aids are outside this test.

---

Test Case Title: SF-10044.24 — Regression (NFR2): Existing reports that use Type, Business Type and Partner Support Model still run

Test Steps
1  As a System Administrator, identify the existing reports and dashboards that use Type, Business Type, Partner Support Model or the three renamed fields (from the dependency analysis)
2  Login as a Partner Account Management test user
3  Run each report in the QA sandbox and note the result and any error
4  Run any report filtered on Type with the deprecated values and note the row count
5  Run a report grouped by Type and check the group for Reselling Partner and Super Partner
6  Open the related dashboards and refresh them

Expected
Every report runs and returns results with no error.
Filters on the deprecated values return no rows once the data update is done. Reports that need updating are listed for the report owner.
Grouping by Type shows the converted records under Reselling Partner.
Dashboards refresh with no error.

---

Test Case Title: SF-10044.25 — Flow/automation (NFR2): Existing flows and validation rules on Account still work after the field and picklist updates

Test Steps
1  As a System Administrator, list the active flows, validation rules and any other automation on Account that reference User Can Generate, Classic Partner ID, Type, Business Type, Partner Support Model, Partner Contracted or Non-Integrated Product Details
2  Create a new test Partner Account using the new values and save
3  Edit the record, change each of the referenced fields in turn, and save
4  Test one validation rule failure and one validation rule pass for each affected rule
5  Check Flow fault emails and the debug logs for errors
6  Check that any field updates or tasks created by the flows still occur

Expected
Flows and validation rules run as before and no fault or unexpected error occurs.
Validation rules fire only for the conditions they were built for, and error messages are unchanged.
The new picklist values do not cause a flow decision or validation formula to fall through to a wrong result. Any rule that does not account for the new values is recorded.

---

Test Case Title: SF-10044.26 — Regression (NFR2): Integrations that reference the affected fields still work

Test Steps
1  Obtain from the developer the list of integrations that read or write User Can Generate, Classic Partner ID, Type, Business Type, Partner Support Model, Partner Contracted or Non-Integrated Product Details
2  In the QA sandbox, update a test Partner Account so that the integration is triggered (or run the integration job with test data)
3  Check the integration log or the target system test environment for the record and field values
4  Repeat with a test record using each new picklist value (Super Partner, PEO, FMO, Choice Arrangements, Respond Only)
5  Check for rejected records or mapping errors

Expected
The integration processes the test records without error.
Field values arrive in the target system with the expected API names and values.
The new picklist values are accepted or ignored as designed. Any rejected value is recorded for the integration owner.
If no integration refers to these fields, record this in the test result.

---

Test Case Title: SF-10044.27 — Regression (NFR1, NFR5): Existing Partner Account functionality and page performance are unchanged

Test Steps
1  Login to the QA sandbox in a new browser session as a Partner Account Management test user, without clearing the cache
2  Open an existing Partner Account and confirm the page loads, and the changes (labels, help text and new picklist values) are visible
3  Create a new Partner Account with all required fields and save
4  Edit and save the record, and add and remove a related record (for example a Contact)
5  Open an Account list view and a related list on the Partner Account
6  Note the page load time and compare it with the same page on an Account in a non-updated area (or a baseline)
7  Repeat steps 1 to 4 for a user with a different profile

Expected
All existing Partner Account functions work as before.
The changes are visible immediately after the deployment, with no manual refresh job needed.
Page load time is in line with the baseline and standard Lightning performance.
No new errors, missing fields or layout problems appear.
