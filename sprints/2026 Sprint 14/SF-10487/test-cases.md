# SF-10487: [Shark Tank] – QA/UAT: Knowledge "Flag for Review" Flow — Test Cases

Source: Requirements (SF-10487-1, including AC1 to AC5). The Description carries the same AC1 to AC5 table and is background only.
Scope: QA testing of the custom Flag for Review Flow on Salesforce Knowledge articles: initiating the flag, the review date, the reviewer list view, and the reviewer review and publish action. Also covered: eligibility, access by role, article versions and publishing states, data integrity, impact on existing automation, and regression of Knowledge. Out of scope (stated in the feature): new development or redesign of the recommendation solution, the other requirements from SF-9767, Einstein Knowledge recommendations and recommendation-generation logic (SF-9742), and enhancements beyond defects found in QA/UAT. UAT sign-off is covered only as an exit check (SF-10487.14).
Generated: 2026-11-23

Assumptions:
- Conflict between the Requirement and the Description. The requirement SF-10487-1 says "no custom build required" and refers to a "new flow" from the original phase 1 requirements. The Description says the original solution assumed the capability was available out of the box, but a custom Flow was built (development is complete). Per the source rule, the cases follow the Requirement (AC1 to AC5). Cases test the Flow as delivered. Confirm with the PO whether the Flow is custom or the native Flag for Review, because it changes what to deploy and what to check in SF-10487.1.
- The Description also calls the Flow "Flag for Follow" up in one place and "Flag for Review" elsewhere. Steps use "Flag for Review". Confirm the Flow name and its label in the UI.
- Struck-through requirements: none appear in the feature.
- The Flow name, the object and fields that store the review date, the reviewer list view name, the dashboard, the user action (button, quick action or screen) that starts the Flow, the publish action, the article types and the data categories are not named. Steps use generic wording ("the Flag for Review action", "the review date field", "the configured reviewer list view"). Verify names in the sandbox.
- "Eligible" Salesforce Knowledge article is not defined. Steps assume an eligible article is a Published article (latest version) the tester can access, and test non-eligible states (Draft, Archived, already flagged) to record the behavior. Confirm the eligibility rule.
- "The appropriate review date" is not defined (for example flagged date, a set number of days ahead, or a manual date). Steps record the value and calculation and compare it with the design that the developer or PO confirms. The time zone and date or date/time type are not stated.
- "Authorized reviewer" is not defined. Profiles, permission sets, roles, queues or public groups that give the reviewer access are not named. Steps use "the appropriate reviewer" and "a user who is not a reviewer".
- "Publish directly from the dashboard" (requirement) vs "from the configured review experience" (AC4) vs "dashboard/list-view experience" (Description). It is not clear whether the publish is done on a dashboard, a list view or the article record. Steps follow the configured review experience and record where the publish action is available.
- What happens to the flag after the review or publish is completed (clearing, status values, history) is not stated. Case SF-10487.9 records the actual behavior. Confirm the expected result.
- Whether a Flow fault or error screen text is defined is not stated. Cases record the messages.
- Whether users can start the Flag for Review on multiple articles at once, or on an article that has a draft version in progress, is not stated. Cases SF-10487.7 and SF-10487.8 record the behavior.
- The AC5 criterion (QA and UAT pass with no blocking defects) is covered as a sign-off check, not a functional test. UAT participants are not named.
- Related items SF-9742 (Einstein Knowledge Gap Recommendations) and SF-9767 (original requirements) are context only and are not tested.
- All test data is synthetic (for example "Test Article 0001"). Do not use production articles. Do not copy article content that contains member or client data.

---

Test Case Title: SF-10487.1 — Salesforce-specific (SF-10487-1): Flow is present, active and configured in the QA sandbox

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Flows and search for the Flag for Review Flow
3  Open the Flow and note its type, status (Active), version, trigger or entry point (button, quick action or screen) and the objects and fields it reads or updates
4  Confirm that the Flow is exposed to Knowledge articles (the button, quick action or page layout used)
5  Open the reviewer list view configuration (Knowledge list views) and note its name, filters and columns
6  Check for any other Flow with a similar name that is also active (for example a second Flag for Follow up flow)

Expected
One active version of the Flag for Review Flow exists and the entry point is available to Knowledge users.
The Flow updates the review date field and the flag status as the requirement states.
The reviewer list view exists and shows flagged articles.
No duplicate or conflicting active Flow is found. Any difference between the Requirement and the Description is recorded (see Assumptions).

---

Test Case Title: SF-10487.2 — Positive (AC1): User initiates Flag for Review on an eligible article and the Flow completes

Test Steps
1  Login to the QA sandbox as the appropriate Knowledge user
2  Create or open a Published Knowledge article "Test Article 0001" that has not been flagged
3  Open the article in Lightning Experience
4  Click the Flag for Review action
5  Complete any screen the Flow shows (for example a reason or comment) with test text
6  Click the final button or Finish
7  Note the confirmation message or screen
8  Refresh the article and check its flag or review status

Expected
The Flow completes with no error or fault message.
A confirmation is displayed to the user.
The article is flagged for review (flag or status shows it).
The article remains available to readers according to its publish status.

---

Test Case Title: SF-10487.3 — Positive (AC2): Review date is populated on first flag

Test Steps
1  Login to the QA sandbox as the appropriate Knowledge user
2  Open a Published article "Test Article 0002" with an empty review date field
3  Note the current date and time and the user's time zone
4  Run Flag for Review and complete the Flow
5  Refresh the article and check the review date field
6  Compare the value with the design confirmed by the developer (for example flagged date or a date in the future)

Expected
The review date is populated after the Flow completes.
The value matches the design and is in the correct format (date or date and time).
No manual entry was needed.

---

Test Case Title: SF-10487.4 — Positive (AC2): Review date is updated when an article with an existing review date is flagged again

Test Steps
1  Login to the QA sandbox as the appropriate Knowledge user
2  Open a Published article "Test Article 0003" with an existing review date (for example from an earlier flag, then reviewed)
3  Note the existing review date value
4  Run Flag for Review again and complete the Flow
5  Check the review date field after the Flow
6  Open the article field history (if tracked) and confirm the change

Expected
The review date is updated to the new appropriate value.
The old value is not left in place, unless the design says to keep the earlier date.
The history, if tracked, shows the change.

---

Test Case Title: SF-10487.5 — Positive (AC3): Flagged article is visible in the configured reviewer list view for an authorized reviewer

Test Steps
1  Flag "Test Article 0001" and "Test Article 0002" using SF-10487.2 and SF-10487.3
2  Login to the QA sandbox as the appropriate reviewer
3  Go to Knowledge and open the configured reviewer list view
4  Locate the two flagged articles
5  Check the columns shown (title, review date, status, flagged by, if configured) and the sort order
6  Open one article from the list view
7  Check that the list view does not show an article that has not been flagged (for example "Test Article 0004")

Expected
Both flagged articles appear in the list view and are available for the reviewer to act on.
The columns show the data for the article and the review date.
Unflagged articles do not appear.
The reviewer can open the article from the list.

---

Test Case Title: SF-10487.6 — Negative (AC3): Users who are not authorized reviewers cannot use the reviewer view or review actions

Test Steps
1  Login to the QA sandbox as a Knowledge user who is not a reviewer (for example the article author profile)
2  Open the Knowledge list views and look for the reviewer list view
3  If it is visible, open it and try to open and publish a flagged article
4  Login as a user with no Knowledge access and check that the Flow and article are not available
5  Login as the appropriate System Administrator and check the list view sharing and the profile or permission set that grants the reviewer access

Expected
A user who is not authorized does not see the reviewer list view, or cannot see and act on the flagged articles in it.
A user without Knowledge access cannot see the articles or start the Flow.
Access follows the profile, permission set, role or sharing setup that grants reviewer rights, and the setup is recorded.

---

Test Case Title: SF-10487.7 — Negative (AC1): Articles that are not eligible cannot be flagged, or the behavior is clear

Test Steps
1  Login to the QA sandbox as the appropriate Knowledge user
2  Open a Draft article and try to run Flag for Review
3  Open an Archived article and try to run Flag for Review
4  Open an article that is already flagged and run Flag for Review again
5  Open an article in a language or channel not supported by the Flow, if one exists
6  Record the message shown or that the action is not available

Expected
The Flow does not flag an article that is not eligible, or shows a clear message that explains why.
The user does not see a technical error or a Flow fault.
The article data is not changed by the failed attempt.
The result for each state is recorded and compared with the eligibility rule from the PO.

---

Test Case Title: SF-10487.8 — Boundary (AC1, AC2): Article with a draft or newer version in progress, and several articles in a row

Test Steps
1  Login to the QA sandbox as the appropriate Knowledge user
2  Open a Published article "Test Article 0005" that also has a Draft version in progress, then run Flag for Review
3  Check which version carries the flag and the review date
4  Flag three different articles one after the other without refreshing between them
5  Check the flag and the review date on each article
6  If the Flow can be started for several selected articles from a list view, select three and run it

Expected
The flag and the review date are set on the article version defined by the design, and the draft version is not published or lost.
Each article gets its own flag and review date.
No article is skipped and none gets another article's date.
The behavior for multiple selection is recorded.

---

Test Case Title: SF-10487.9 — Positive (AC4): Reviewer reviews and publishes a flagged article from the configured review experience

Test Steps
1  Login to the QA sandbox as the appropriate reviewer
2  Open the configured reviewer list view and select the flagged article "Test Article 0001"
3  Open the article and review the content
4  Complete the review using the intended action (for example publish from the dashboard or list view, or the publish action on the article)
5  Confirm any publish dialog and note the message shown
6  Refresh the article and check Publication Status, Version, Last Published Date and the flag and review date
7  Go back to the reviewer list view and check whether the article is still listed

Expected
The reviewer can complete the intended publish action with no error.
The article shows the correct publish status and version.
The flag and review date are cleared, kept or updated as defined by the design, and the actual result is recorded.
The article leaves the reviewer list view, or stays only if the design says so.

---

Test Case Title: SF-10487.10 — Negative (AC4): Reviewer cannot publish without the required permission, and errors are handled

Test Steps
1  Login to the QA sandbox as a user who can open the reviewer list view but does not have the permission to publish Knowledge articles (if such a profile exists)
2  Open a flagged article and try to publish it
3  Login as the appropriate reviewer and try to publish an article with a required field missing or a validation rule failure
4  Record the messages shown

Expected
The user without the publish permission cannot publish and sees a clear message or no publish action.
A validation failure shows a clear message and the article is not published or changed.
No Flow fault or unhandled error appears.

---

Test Case Title: SF-10487.11 — Flow/automation: Flow fault handling and impact on existing Knowledge automation

Test Steps
1  Login to the QA sandbox as a System Administrator and turn on debug logging for the test user
2  As the appropriate Knowledge user, run Flag for Review on an article and review the debug log
3  Check Setup > Process Automation > Paused and Failed Flow Interviews and the Flow error emails for any fault
4  List other Flows, triggers and approval processes on Knowledge articles (publish, review, status change) and note whether any runs on the flag update
5  Run Flag for Review while another automation (for example an article publish notification) is active and check that both complete

Expected
No Flow fault or error is recorded for the successful run.
Existing Knowledge automation still runs as before, and no automation is blocked or duplicated by the Flag for Review update.
Any fault path of the Flow shows a user-friendly message (see SF-10487.7).

---

Test Case Title: SF-10487.12 — Salesforce-specific (AC1, AC2): Field-level security and page layout for the flag and review date fields

Test Steps
1  Login to the QA sandbox as the appropriate Knowledge user and open an article
2  Check that the flag status and review date fields are visible on the article page layout and that they can or cannot be edited by hand
3  Login as the appropriate reviewer and repeat the check
4  Login as a user who is not a reviewer and repeat the check
5  Login as the System Administrator and open the field-level security of the review date and flag fields in Setup
6  Try to change the review date by hand on an article and save

Expected
The fields are visible to the roles that need them and read-only (or editable) as designed.
The Flow can update the fields for the user who runs it, even where the user cannot edit them by hand, or the Flow runs in a mode that allows the update, as designed.
A manual change is allowed or blocked according to the design, and the actual behavior is recorded.

---

Test Case Title: SF-10487.13 — Data integrity (AC2, AC4): Article content, versions and history are unchanged by the flag and review

Test Steps
1  Login to the QA sandbox as the appropriate Knowledge user
2  Note the title, URL name, article body, data categories, version number and publication status of "Test Article 0006"
3  Run Flag for Review
4  Compare the values noted in step 2 with the article after the Flow
5  Complete the review and publish as the reviewer
6  Compare the values again and check the article version history

Expected
Only the flag and the review date (and the publish status after the publish) change.
The title, body and data categories are not changed.
A new version is created only if the design or the publish action requires one.
No duplicate article or orphan record is created.

---

Test Case Title: SF-10487.14 — Reports/Dashboards (AC3, AC4): Reviewer dashboard or report shows flagged articles

Test Steps
1  Login to the QA sandbox as the appropriate reviewer
2  Open the dashboard or report that the review experience uses (if one is configured)
3  Flag two test articles and refresh the dashboard or report
4  Publish one flagged article and refresh again
5  Check the counts and the article rows

Expected
The dashboard or report lists the flagged articles with the review date, and the count is correct.
After the publish, the published article is removed or marked according to the design.
If no dashboard exists, record that the reviewer list view is the only review experience.

---

Test Case Title: SF-10487.15 — Regression: Knowledge article authoring, publishing and search are unaffected

Test Steps
1  Login to the QA sandbox as the appropriate Knowledge user
2  Create a new article, save it as Draft, edit it and submit it for publishing through the normal process
3  Publish, archive and restore an article that was never flagged
4  Search for the flagged and unflagged articles in Knowledge search and in the Service Console
5  Check that the flag has no effect on how articles appear to members or in the agent view

Expected
Normal authoring and publishing works as before, with no new errors.
Search results and article visibility are unchanged by the flag.
Articles that were never flagged are not affected.

---

Test Case Title: SF-10487.16 — QA / UAT exit (AC5): All acceptance criteria pass with no blocking defects

Test Steps
1  After SF-10487.1 to SF-10487.15 are executed, list the result of each case against AC1, AC2, AC3 and AC4
2  List any open defects and their severity
3  Ask the UAT participants named by the PO to run the Flag for Review and review and publish steps on their own test articles
4  Record the UAT result and the sign-off

Expected
AC1 to AC4 pass in QA with no blocking defects.
UAT confirms the same result, and the sign-off is recorded before the deployment.
Any blocking defect is fixed and retested first. Only defects found in QA or UAT are in scope for fixes (enhancements are out of scope).
