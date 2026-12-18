# SF-10058: Add a 'Case Closed Date' field to Article Feedback Cases — Test Cases

Source: Requirements (SF-10058-1, including Requirement 1, Requirement 2 and its Acceptance Criteria). The Description is background only.
Scope: New Case Closed Date field on the Article Feedback object, its automation when Feedback Status moves to and from Closed, page layout, field access, and availability in reports (filter, group, Average Time to Close). Out of scope: building the dashboards and reports themselves, and any change to Knowledge Case reporting. Knowledge Cases are checked for regression only.
Generated: 2026-11-13

Assumptions:
- Object and field names were checked in the Salesforce sandbox (read-only). The Article Feedback object is `afl__afl_Article_Feedback__c`. Feedback Status is `afl__Feedback_Status__c` with values New, Assigned, In Progress, Closed. Article Link is `afl__Article_Link__c`. The requirement text writes `Feedback_Status__c` and `Article_Link__c` without the `afl__` prefix. The sandbox names are used here. Confirm with the developer.
- In the sandbox, `Case_Closed_Date__c` already exists as a Date/Time field. Its description says it is set when the record is created or updated into Closed, cleared when it leaves Closed, unchanged on other saves, and maintained by the before-save flow `Knowledge_Article_Feedback_assign_to_queue`. This differs from the requirement in two ways: the requirement describes a flow "on update" only, and a flow dedicated to this field. Cases SF-10058.8 and SF-10058.13 check the sandbox behavior. Confirm the intended behavior with the PO and developer.
- The requirement says "set to TODAY" (a date) while also saying the field is Date/Time and AC2 says "today's date time." Steps record whether a time of day is stored and compare it to the real close time.
- "Case Created Date" is not defined. Steps use the standard Created Date unless the report type exposes a different field. Confirm which field the reports use.
- Page layouts, record types, report type names, profiles and permission sets for Article Feedback are not named. Steps say "the Article Feedback page layout" and "the appropriate profile or permission set." Obtain the names from the developer.
- No backfill of records closed before the release is stated. Records already Closed are expected to have a blank Case Closed Date unless the developer confirms a data load.
- The time zone used when the flow stores the value is not stated. Steps use the test user's own time zone and record any difference.
- Whether the field is editable by users on the layout is not stated. Steps record the actual behavior.
- Use test Article Feedback records only (for example "Test Article Feedback 0001"). Do not use production records or member data.

---

Test Case Title: SF-10058.1 — Salesforce-specific (Req 1, AC1): Case Closed Date field definition

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Article Feedback > Fields & Relationships
3  Search for Case Closed Date and open the field
4  Review the field label, API name, data type, description, help text, required setting and default value
5  Search the field list for any other field with a similar label (for example a second closed date field)

Expected
Case Closed Date exists once on the Article Feedback object.
The API name is Case_Closed_Date__c.
The data type is Date/Time, as the requirement states.
The field is not required and has no default value.
No duplicate or misspelled closed-date field exists.

---

Test Case Title: SF-10058.2 — UI (Req 1, AC3): Field is visible on the Article Feedback page layout

Test Steps
1  Login to the QA sandbox as a Knowledge/Support Services test user
2  Open an existing test Article Feedback record in Lightning Experience
3  Locate the Case Closed Date field on the record page
4  Click Edit and check the field in edit mode
5  Click New and check the field on the new record form
6  If Article Feedback has more than one record type or page layout, repeat steps 2 to 5 for each one
7  Login as a System Administrator, open the Article Feedback page layout in Setup and confirm the section where the field is placed

Expected
Case Closed Date appears on the Article Feedback record page with a clear label.
The edit-mode behavior (editable or read-only) is recorded and matches the design confirmed by the developer.
Every record type and layout in scope shows the field. Any layout without it is recorded.
The label is not truncated and the field sits in a section that is easy to find.

---

Test Case Title: SF-10058.3 — Positive (Req 2, AC2): Case Closed Date is populated when Feedback Status changes to Closed

Test Steps
1  Login to the QA sandbox as a Knowledge/Support Services test user
2  Create a test record "Test Article Feedback 0001" with Feedback Status = New
3  Open the record and confirm Case Closed Date is blank
4  Note the current date and time in the user's time zone
5  Change Feedback Status to Closed and click Save
6  Refresh the record and check Case Closed Date

Expected
Case Closed Date is populated after the save without any manual entry.
The value is the date and time at which the status was set to Closed.
The record saves with no error and no flow fault message.

---

Test Case Title: SF-10058.4 — Positive (Req 2, AC2): Closing from each open status populates the field

Test Steps
1  Login as a Knowledge/Support Services test user
2  Create three test records with Feedback Status set to New, Assigned and In Progress respectively
3  Set Feedback Status to Closed on each record, one at a time, and save
4  Open each record and check Case Closed Date

Expected
Case Closed Date is populated on all three records.
Each value matches the time the record was closed.
No error appears on save.

---

Test Case Title: SF-10058.5 — Positive (Req 2, AC2): Stored value includes the time of day and matches the close time

Test Steps
1  Login as a Knowledge/Support Services test user whose time zone is known
2  Close a test record and note the exact time in the user's time zone
3  Open the record and compare Case Closed Date (date and time) with the noted time
4  Login as a second test user in a different time zone and open the same record
5  Compare how the value is displayed to the second user
6  Close another test record shortly before midnight in the first user's time zone (if the sandbox allows adjusting the test user's time zone) and compare the stored date with the user's date

Expected
The value includes a time of day, as AC2 states, and is within one minute of the close time. If only a date is stored (time shown as 12:00 AM), record it and raise it with the PO.
The second user sees the same moment in their own time zone.
Any date difference near midnight between the flow time zone and the user time zone is recorded and raised.
The value is never in the future or before the close time.

---

Test Case Title: SF-10058.6 — Negative (Req 2): Moving between open statuses does not populate the field

Test Steps
1  Login as a Knowledge/Support Services test user
2  Create a test record with Feedback Status = New
3  Change Feedback Status to Assigned and save, then check Case Closed Date
4  Change Feedback Status to In Progress and save, then check Case Closed Date
5  Change Feedback Status back to New and save, then check Case Closed Date

Expected
Case Closed Date stays blank after every change to a status other than Closed.
No error appears on save.

---

Test Case Title: SF-10058.7 — Boundary (Req 2): Saving an already Closed record does not change the date

Test Steps
1  Login as a Knowledge/Support Services test user
2  Close a test record and note the Case Closed Date value
3  Wait at least 2 minutes
4  Edit another field on the record (for example Internal Notes) without changing Feedback Status, and save
5  Check Case Closed Date
6  Click Edit and Save again with no change, then check Case Closed Date
7  Change the Action Taken field and save, then check Case Closed Date

Expected
Case Closed Date keeps its original value after every save, because the automation acts only on the transition into Closed.
The date does not move to the time of the later saves.

---

Test Case Title: SF-10058.8 — Boundary (Req 2): Record created directly with Feedback Status = Closed

Test Steps
1  Login as a Knowledge/Support Services test user
2  Click New on Article Feedback and enter the required details
3  Set Feedback Status to Closed before the first save
4  Save the record and check Case Closed Date
5  Edit an unrelated field, save, and check Case Closed Date again

Expected
Case Closed Date is populated at creation, as the sandbox field description states (set when the record is created into Closed).
If the field is blank, record the difference. The requirement defines the flow "on update" only, so ask the PO whether this is accepted, because such a record would be missing from the Average Time to Close report.
Saving an unrelated field later does not change the value.

---

Test Case Title: SF-10058.9 — Positive (Req 2, reopen rule): Reopening a record clears Case Closed Date

Test Steps
1  Login as a Knowledge/Support Services test user
2  Close a test record and confirm Case Closed Date is populated
3  Change Feedback Status from Closed to In Progress and save
4  Open the record and check Case Closed Date
5  Repeat with a second closed record, reopening it to New
6  Check field history for Case Closed Date, if history tracking is enabled

Expected
Case Closed Date is blank after the status moves away from Closed, as the requirement states.
The record saves with no error.
If the field keeps its old value, record it as a defect against the reopen rule.

---

Test Case Title: SF-10058.10 — Positive (Req 2, reopen rule): Re-closing after a reopen sets a new Case Closed Date

Test Steps
1  Login as a Knowledge/Support Services test user
2  Close a test record and note the Case Closed Date
3  Reopen the record by setting Feedback Status to In Progress and save
4  Wait at least 2 minutes
5  Set Feedback Status to Closed again and save
6  Check Case Closed Date

Expected
Case Closed Date shows the time of the second closure, not the first.
The new value is later than the first value.
The automation runs again with no fault.

---

Test Case Title: SF-10058.11 — Boundary (Req 2): Repeated close and reopen cycles on one record

Test Steps
1  Login as a Knowledge/Support Services test user
2  Use one test record and repeat this cycle 3 times: set Closed and save, check Case Closed Date, set Assigned and save, check Case Closed Date
3  After the last cycle, set Feedback Status to Closed and save
4  Check Case Closed Date and field history, if enabled

Expected
After each Closed save the field holds the time of that closure.
After each reopen save the field is blank.
The final value is the time of the final closure, with no stale value from an earlier cycle.

---

Test Case Title: SF-10058.12 — Salesforce-specific (Req 2): Flow configuration review

Test Steps
1  Login as a System Administrator
2  Go to Setup > Flows and open the flow Knowledge_Article_Feedback_assign_to_queue (confirm with the developer that this is the flow that sets Case Closed Date)
3  Check the status is Active and note the object, trigger type (before save) and when it runs (create, update, or both)
4  Check the entry condition or decision for Feedback Status = Closed and for the prior value of Feedback Status
5  Check the logic that sets Case_Closed_Date__c and the logic that clears it when the status leaves Closed
6  In Setup > Flows, check there is only one active version, and no other active flow, process or trigger on Article Feedback that writes to Case Closed Date

Expected
The flow is active and runs on the Article Feedback object.
The set logic fires only on the transition into Closed. The clear logic runs when the status leaves Closed.
Only this flow writes to Case Closed Date.
Any difference from the requirement (for example set on every save while Closed, or no clear logic) is recorded and raised with the developer.

---

Test Case Title: SF-10058.13 — Regression (Req 2): Existing queue assignment still works on the combined flow

Test Steps
1  Login as a Knowledge/Support Services test user
2  Create a new test Article Feedback record with Feedback Status = New and the fields normally used for routing
3  Check the owner of the record after save
4  Change Feedback Status to Assigned and then In Progress and save after each change, checking the owner
5  Close the record and check the owner and Case Closed Date
6  Ask the developer for the routing rules and compare the owner against them

Expected
The record is routed to the appropriate queue or owner as it was before this feature.
The owner does not change unexpectedly when the record is closed or reopened.
Case Closed Date behaves as in SF-10058.3 and SF-10058.9 on the same records.

---

Test Case Title: SF-10058.14 — Positive (Req 2): Feedback created from a Knowledge article and then closed

Test Steps
1  Login as a test user who can rate or submit feedback on a Knowledge article (use a test article)
2  Submit feedback on the test article so an Article Feedback record is created
3  Login as a Knowledge/Support Services test user and open the new Article Feedback record
4  Check Feedback Status and Case Closed Date
5  Set Feedback Status to Closed and save
6  Check Case Closed Date

Expected
The Article Feedback record is created as before, with Case Closed Date blank while it is open.
After the status is set to Closed, Case Closed Date is populated.
No error appears and the article feedback process is not affected.

---

Test Case Title: SF-10058.15 — Bulk (Req 2): Closing and reopening many records at once

Test Steps
1  Login as a System Administrator
2  Create 200 test Article Feedback records with Feedback Status = New (Data Loader or sandbox import, using placeholder values such as HRS-TEST-0001)
3  Use Data Loader to update Feedback Status to Closed on all 200 records in one batch
4  Review the success and error files
5  Run a report or list view showing Feedback Status and Case Closed Date for these records
6  Update 100 of the records to In Progress in one batch and check the report again

Expected
All 200 records update with no flow or governor limit error.
Every record has Case Closed Date populated after the Closed update.
The 100 reopened records have a blank Case Closed Date. The other 100 keep their values.

---

Test Case Title: SF-10058.16 — Data integrity (Req 1): Records closed before the release

Test Steps
1  Login to the QA sandbox as a Knowledge/Support Services test user
2  Find an Article Feedback record that was Closed before the change was deployed (the developer can confirm one)
3  Open the record and check Case Closed Date
4  Edit an unrelated field, save, and check Case Closed Date again
5  Set Feedback Status to In Progress and save, then set it back to Closed and save

Expected
The older Closed record has a blank Case Closed Date unless the developer confirms a backfill.
Saving an unrelated field does not populate it.
After a reopen and re-close, the field holds the new closure time.
The lack of a backfill is recorded as a flag for the PO, because older closed records will be missing from Average Time to Close.

---

Test Case Title: SF-10058.17 — Negative (Req 2): Failed save does not leave a closed date

Test Steps
1  Login as a Knowledge/Support Services test user
2  With the developer or in Setup, list the validation rules and required fields on Article Feedback that apply when Feedback Status is Closed
3  Open a test record with a status other than Closed and a blank Case Closed Date
4  Set Feedback Status to Closed in a way that breaks one of those rules and click Save
5  Review the error message, then refresh the record without saving
6  Correct the data, set Feedback Status to Closed, and save

Expected
When the save fails, the record keeps its previous status and Case Closed Date stays blank.
After the data is corrected, the record saves and Case Closed Date is populated.
If no validation rule applies to the Closed status, mark the case as not applicable and note it.

---

Test Case Title: SF-10058.18 — Role-based / FLS (Req 1, AC3): Who can see and edit Case Closed Date

Test Steps
1  Ask the developer which profiles and permission sets need access, then check them in Setup > Object Manager > Article Feedback > Fields & Relationships > Case Closed Date > Set Field-Level Security
2  Login as a Knowledge/Support Services test user with edit access to Article Feedback, open a record and try to edit Case Closed Date by hand
3  Login as a user with read-only access to Article Feedback and open the same record
4  Login as a user with no access to Article Feedback and try to open the record and search for it
5  Login as a user who can edit Feedback Status but has no access to Case Closed Date, and close a test record

Expected
Users with access see the field as designed. Manual editing is allowed or blocked as the developer confirmed.
Read-only users can see the field but cannot edit it.
Users with no Article Feedback access cannot see the record or the field.
For the user without field access, the field stays hidden. Record whether the automation still sets it (it should if the flow runs in system context).
Field-level security is set on all intended profiles and permission sets.

---

Test Case Title: SF-10058.19 — Salesforce-specific (Req 2): Record ownership and sharing do not stop the automation

Test Steps
1  Ask the developer for the sharing model of Article Feedback
2  Login as the owner of a test record and close it
3  Login as a different user who has edit access through a queue, role or sharing rule and close another test record
4  Check Case Closed Date on both records

Expected
Case Closed Date is populated on both records, whichever user closed them.
No access or sharing error appears.
If the sharing model stops a user from closing a record, that user sees the normal access error and the field stays blank.

---

Test Case Title: SF-10058.20 — Reports (Req 1, AC4): Filter and group by Case Closed Date

Test Steps
1  Login as a test user who can build reports (for example a CRM/Reporting test user)
2  Create a new report and choose the report type tied to Article Feedback (ask the developer for its name)
3  Search for Case Closed Date and add it as a column
4  Add a filter on Case Closed Date (for example "This Month") and run the report
5  Group the report by Case Closed Date by day, then by month, and run it
6  As a System Administrator, check in Setup > Report Types that the field is in a layout section of the report type

Expected
Case Closed Date is available in the report type without a field access error.
The filter returns only records whose Case Closed Date is in the range.
Grouping by day and by month works.
Records with a blank Case Closed Date (open records) are handled according to the filter and are not counted as closed.

---

Test Case Title: SF-10058.21 — Reports (AC5): Average Time to Close for Article Feedback

Test Steps
1  Prepare 5 test Article Feedback records with known created and closed times (for example closed 1, 2, 3, 4 and 5 days after creation; the developer can set Created Date through a data load if needed)
2  Login as a report builder test user and create an Article Feedback report with Created Date and Case Closed Date columns
3  Add a row-level formula for Case Closed Date minus Created Date, in days
4  Add an average summary of the formula and group by Feedback Status or by month
5  Calculate the expected average by hand and compare it with the report
6  Add a filter so the report includes only Closed records

Expected
The formula can be created on the Article Feedback report type, which was not possible before this feature.
The average matches the hand calculation.
Open records with a blank Case Closed Date do not distort the average.
If the report type uses a custom Case Created Date field instead of Created Date, record this for the PO.

---

Test Case Title: SF-10058.22 — Reports: Average Time to Close changes when a record is reopened and closed again

Test Steps
1  Use the test report from SF-10058.21 and note the record count and average
2  Reopen one closed test record by setting Feedback Status to In Progress and refresh the report
3  Close the same record again and refresh the report

Expected
After the reopen, the record leaves the closed average and the count goes down by one.
After the re-close, the record returns with its new closure time and the average includes it.
The report shows no error for records with a blank Case Closed Date.

---

Test Case Title: SF-10058.23 — Regression (Description, out of scope): Knowledge Cases are not affected

Test Steps
1  Login as a Knowledge/Support Services test user
2  Open a test Knowledge Case (a Case record) and close it
3  Check the Case page layout and fields for any Case Closed Date field
4  Run an existing Knowledge Case report or dashboard that calculates time to close
5  In Setup, check the Case object for any new field or flow change linked to SF-10058

Expected
Knowledge Cases do not show or use the new Article Feedback field.
Existing Knowledge Case close handling, reports and dashboards give the same results as before.
No change was made to Knowledge Case reporting.

---

Test Case Title: SF-10058.24 — Regression: Existing Article Feedback functionality is unchanged

Test Steps
1  Login as a Knowledge/Support Services test user
2  Create a test Article Feedback record with the Article Link filled with a test article URL and save
3  Open the Article Link and confirm it reaches the test article
4  Update Action Taken, Internal Notes and Assigned To on the record and save after each change
5  Progress the record through New, Assigned, In Progress and Closed
6  Check the existing notifications, assignments and feed updates on Article Feedback fire as before (ask the developer for the list)
7  In Setup > Flows, check the other Article Feedback flows show no new fault

Expected
Create, edit, status change and assignment work as before.
Article Link keeps its URL and opens the article.
No new errors appear, and existing automation on Article Feedback behaves as before.
No field is overwritten by the changed flow.

---

Test Case Title: SF-10058.25 — Regression: Existing Article Feedback reports, list views and dashboards still run

Test Steps
1  Login as a Knowledge manager test user
2  Open the existing Article Feedback reports and list views, and the Knowledge dashboards that use Article Feedback data (ask the developer or the CRM/Reporting contact for the list)
3  Run each report and refresh each dashboard
4  Compare record counts and key values with the values from before the change, if available
5  Add Case Closed Date as a column to one Article Feedback list view and save the view

Expected
Existing reports and dashboards run without errors and show the same counts and values as before.
The new field can be added to a list view without errors.
Report owners are told of any report that needed a change.

---

Test Case Title: SF-10058.26 — UI (AC2, AC3): Case Closed Date display format in Lightning

Test Steps
1  Login as a Knowledge/Support Services test user
2  Close a test record and open it in Lightning Experience
3  Check how Case Closed Date shows in view mode on the record page
4  Check how it shows in a list view and in a report column
5  Check the help text for the field, if configured
6  Check the page at a narrow browser width

Expected
The value uses the user's locale date and time format on the record page, list view and report.
No raw or unformatted value, no truncated text, and no overlap with other fields.
Help text, if present, describes when the field is set.
