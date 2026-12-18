# SF-10454: INC0710199 Mass Update Function on Leads List View Defaulting to Disqualified — Test Cases

Source: Description (Expected Behavior, Actual Behavior, Steps to reproduce, Hypothesis and Notable Comments). No Requirements are linked to this feature.
Scope: No Requirements are linked, so these cases are built from the bug report Description. They verify that the Lead list view mass status update sets the status the user selects (Pursuing and the other values), and that it does not default to or switch to Disqualified. They cover reproduction, the three hypotheses (picklist order, mass action default, page layout or quick action), role-based access, history tracking and regression. In Sprint 14 this feature is root cause analysis (RCA) only. A fix is not committed for this sprint, so the cases that verify the fix are for execution once a fix is delivered. Cases SF-10454.1 to SF-10454.3 can be run in Sprint 14 to reproduce the issue and support the RCA. Out of scope: the manual single-record status change, and any redesign of the Lead Status values.
Generated: 2026-11-23

Assumptions:
- Sprint 14 is RCA only (comments dated 2026-11-16). No fix is expected in Sprint 14, and the timeline for the fix is to be aligned with QA after the RCA. Cases SF-10454.1 to SF-10454.3 are for reproduction and RCA support in the QA sandbox. All other cases verify the expected behavior and should be executed when a fix is delivered. Until then, they may fail by design.
- The cause is unknown. The report lists three hypotheses (a picklist value reorder with Disqualified moved to the default position, a change to the mass action default value, and a page layout or quick action update that affects Status in a bulk context). They are not confirmed. Cases check each area but do not assume any is the cause. The fix is not described.
- The mass action is named differently in the report: the Description says "Update Status" in the list view dropdown and the repro step says "Change Status" button. Steps say "the list view mass status action (Update Status / Change Status)". Confirm the real label and whether it is a standard list view feature, a custom quick action, a Flow or a custom component.
- The Lead Status picklist values are named only in part: Open, Pursuing and Disqualified. Other values, the record types, the page layout and the list views affected are not named. Steps say "another Lead Status value" and "the appropriate list view". Verify names in the sandbox.
- It is not stated whether the issue reproduces in the QA sandbox. The report is from Production, and the date it began (about 1 November 2026) suggests a change in a release or configuration around that date. A comparison of the QA sandbox, Staging and Production configuration (picklist order, quick actions, page layouts, flows) is part of SF-10454.2. Confirm which environments the tester can compare.
- The reported behavior includes transitions Open to Disqualified and Pursuing to Disqualified. The number of leads selected was 1 to 4 in the evidence, and "typically 3-5". The maximum selection size supported is not stated. Case SF-10454.6 tests several sizes.
- The profile or role of the affected users (Sales Managers, about 15 users) is not named. Steps use "the appropriate Sales user" and "the appropriate Sales Manager". Verify profiles, permission sets and sharing in the sandbox.
- Validation rules, flows or triggers on Lead that react to a status change (for example approval or field updates) are not described. Steps check for them generically. Confirm whether any automation runs when the Lead Status changes.
- The ticket mentions "Approval Not Yet Requested" next to the field change history. It is not clear whether this relates to Lead approval. Not tested. Confirm with the QA owner.
- A workaround exists (the report calls it tedious, and users move leads back manually). The workaround is not described. Not tested.
- All test data is synthetic (for example "Test Lead 0001", Test Company 0001). Do not use the real leads, users or client names in the report. The 31 Lead IDs and the links in the report are not used.

---

Test Case Title: SF-10454.1 — Positive / Reproduction (Expected Behavior, Steps to reproduce): Mass status change to Pursuing from the list view

Test Steps
1  Login to the QA sandbox as the appropriate Sales user
2  Create five Leads "Test Lead 0001" to "Test Lead 0005" with Lead Status = Open and assign them to the user's Lead queue
3  Open the Leads list view that shows the queue in Lightning Experience
4  Select the checkboxes for "Test Lead 0001" to "Test Lead 0003"
5  Click the dropdown arrow in the upper right of the list view and choose the mass status action (Update Status / Change Status)
6  Note the Status value that the dialog or action shows as the default or pre-selected value
7  Select Pursuing and confirm the action
8  Refresh the list view and open each of the three Leads to check Lead Status
9  Open the Lead History related list on each Lead

Expected
The three selected Leads have Lead Status = Pursuing.
The dialog does not preselect Disqualified.
The Lead History shows one change from Open to Pursuing on each selected Lead.
The two Leads that were not selected remain Open.
If Disqualified is applied instead, record the steps, the default shown in step 6 and the time, and attach them to the RCA.

---

Test Case Title: SF-10454.2 — Salesforce-specific / RCA (Hypothesis): Status picklist order, mass action default and layout configuration

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Lead > Fields & Relationships > Status and review the picklist values and their order, the default value, and the value sets per record type
3  Check whether Disqualified is first in the order or marked as default in any record type
4  Review the mass action: check Lead > Buttons, Links, and Actions, the list view button configuration, and any Flow or component linked to the Update Status / Change Status action, and note any default value set for Status
5  Review the Lead page layouts and Lightning page for the Status field and any quick action assigned
6  Use Setup > View Setup Audit Trail to list changes from 1 October 2026 to the present for Lead, the Status field, quick actions, layouts and Flows
7  Repeat steps 2 to 5 in Staging (or the environment where the defect is not seen) and compare the results

Expected
The configuration for each of the three hypotheses is documented with the order, defaults and changes by date.
Any change near 1 November 2026 that sets or moves Disqualified to the default position is identified and recorded.
Differences between environments are listed. No configuration is changed during this case.

---

Test Case Title: SF-10454.3 — Negative / Reproduction (Actual Behavior): Mass change to Pursuing does not default to Disqualified for Leads in Pursuing status or for varied selection

Test Steps
1  Login to the QA sandbox as the appropriate Sales user
2  Create three Leads with Lead Status = Pursuing
3  Select them on the list view and run the mass status action
4  Choose Pursuing again, then check the Lead Status
5  Create two Leads with Lead Status = Open and use the mass status action with no selection change in the dialog (accept the default value), and note the result
6  Cancel the dialog without saving on a further selection and check that the Lead Status is unchanged

Expected
Selecting Pursuing keeps the Leads in Pursuing and does not move them to Disqualified (the report shows Pursuing to Disqualified as one of the observed changes).
If the dialog is accepted with no selection, the behavior is recorded and the value used is not Disqualified, unless the business confirms that it is the intended default.
Cancelling makes no change to any Lead.

---

Test Case Title: SF-10454.4 — Positive (Expected Behavior): Each Lead Status value selected in the mass action is saved as selected

Test Steps
1  Login to the QA sandbox as the appropriate Sales user
2  Create Leads in Open status for each Lead Status value that the mass action offers (one group of 3 per value)
3  For each group, select the Leads on the list view, run the mass status action and choose a different value (for example Open to Pursuing, Pursuing to Open if allowed, and each remaining value including Disqualified)
4  Check Lead Status and Lead History after each action

Expected
Each group is updated to exactly the value chosen in the dialog.
Disqualified is saved only when the user chooses it and, if the process requires one, a reason or required field is requested.
The history records each change correctly with the right old and new value.

---

Test Case Title: SF-10454.5 — Validation rules: Disqualified requires its usual required fields and an invalid change shows a clear error

Test Steps
1  Login to the QA sandbox as the appropriate Sales user
2  Select three Open Leads on the list view and choose Disqualified in the mass status action
3  Check whether the action asks for a reason or required field and note any validation rule error message
4  Complete the required information (if requested) and save
5  Repeat with a Lead that has missing required fields for another status (if a validation rule applies to Pursuing)

Expected
Mass status changes obey the same validation rules as a single-record update.
Any rule failure shows a clear message and no Lead is updated silently, and no Lead is moved to a status the user did not choose.
Partial success behavior (some Leads updated and some not) is recorded, and the error lists the Leads that failed.

---

Test Case Title: SF-10454.6 — Boundary: Selection size from one Lead to the maximum supported

Test Steps
1  Login to the QA sandbox as the appropriate Sales user
2  Create 60 Open test Leads in the user's queue
3  Run the mass status action to Pursuing with a selection of 1 Lead, then 3 Leads, then 5 Leads, then 50 Leads, then all Leads shown on a page
4  After each run, check Lead Status and the count of Leads in each status
5  Try to select more Leads than the list view page size (select all across pages, if available) and run the action

Expected
Every selected Lead is updated to Pursuing for every selection size.
No Lead outside the selection is changed.
Any limit on the selection size is shown to the user with a clear message and is not silent.
No Lead ends in Disqualified.

---

Test Case Title: SF-10454.7 — Role-based access (Expected Behavior): Mass status action for Sales Managers, Sales users and users without Edit access

Test Steps
1  Login to the QA sandbox as the appropriate Sales Manager test user
2  Select three Leads they own or can edit and run the mass status action to Pursuing
3  Login as the appropriate Sales user and repeat on their own Leads
4  Login as a user with read-only access to Leads and open the list view
5  Login as a user from another team who cannot see these Leads and open the same list view
6  Check Lead Status and the visibility of the mass action for each user

Expected
Sales Managers and Sales users can update the Leads they can edit, and the status is the selected status (Pursuing).
The read-only user cannot run the action, or the update is rejected with a clear message.
A user who cannot see the Leads cannot select or update them.
The result is the same for all permitted profiles and permission sets, and none gets a Disqualified default.

---

Test Case Title: SF-10454.8 — Lightning UI: List views, mass action dialog and Status field options

Test Steps
1  Login to the QA sandbox as the appropriate Sales user
2  Open at least three Lead list views (the queue view, All Leads and another saved view) in Lightning Experience
3  Select Leads in each view and open the mass status action
4  Check the dialog title, the field label, the available values and their order, and the pre-selected value
5  Open the mass action from the list view in different browsers (the browsers used by Sales) and after clearing the cache
6  Check that the same Status values and the same order show when editing a single Lead

Expected
The dialog shows the same Status values on every list view and browser, and no value is preselected unless the design says so.
Pursuing is not replaced by Disqualified when the dialog opens.
The order of values in the dialog matches the Status picklist on the record.

---

Test Case Title: SF-10454.9 — Data integrity (Evidence from Lead History): History, last modified and related fields after the mass update

Test Steps
1  Login to the QA sandbox as the appropriate Sales user
2  Select three Open Leads and run the mass status action to Pursuing
3  Open the Lead History on each Lead and note the field, old value, new value, user and timestamp
4  Check Last Modified By and Last Modified Date on each Lead
5  Check that other fields on the Leads (owner, queue, source, converted status) have not changed
6  Run a Lead report with Lead History to list the Status changes from the test and confirm the three records share the same timestamp

Expected
The history shows one change per Lead from Open to Pursuing and the same timestamp for the mass update.
No Disqualified entry appears in the history.
Owner, queue and other fields are not changed.

---

Test Case Title: SF-10454.10 — Flow/automation: Automation that reacts to Lead Status does not move Leads to Disqualified

Test Steps
1  Login to the QA sandbox as a System Administrator
2  List the Flows, triggers, validation rules and approval processes on Lead that read or set Status (Setup > Flows, Apex Triggers, Object Manager > Lead)
3  Turn on a debug log for the test user
4  As the appropriate Sales user, select three Open Leads and run the mass status action to Pursuing
5  Review the debug log for automation that runs on the update and check whether any of it sets Status
6  Check the Lead Status after the automation completes

Expected
The final Lead Status is Pursuing.
No Flow, trigger or process changes the status to Disqualified in the same transaction or later.
Any automation that sets Disqualified is listed for the RCA with its name and trigger conditions.

---

Test Case Title: SF-10454.11 — Regression: Single-record status change, inline edit and Lead conversion are unaffected

Test Steps
1  Login to the QA sandbox as the appropriate Sales user
2  Open a Lead, change Status to Pursuing using the record page, and save
3  Use inline edit on the list view to change Status of one Lead to Pursuing
4  Edit a Lead through the Path (if used) to change Status
5  Convert a qualified Lead and check Status and the created records
6  Change a Lead to Disqualified on purpose and then back to Open or Pursuing, if allowed

Expected
Each method saves the status that was selected.
Lead conversion works as before.
No other Lead action is changed by the fix.

---

Test Case Title: SF-10454.12 — Reports/Dashboards: Lead Status reports after the correction

Test Steps
1  Login to the QA sandbox as the appropriate Sales Manager test user
2  Run an existing Lead report or dashboard that counts Leads by Status and by owner
3  Run the mass status action on test Leads to Pursuing and re-run the report
4  Check the Pursuing and Disqualified counts

Expected
The Pursuing count increases by the number of Leads updated, and the Disqualified count does not change.
Reports that count Disqualified Leads (for example for conversion rates) are not inflated by the test.
