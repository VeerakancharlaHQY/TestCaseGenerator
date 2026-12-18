# SF-10180: Assign the Knowledge approval to the article owner, either a person or a queue. — Test Cases

Source: Requirements (SF-10180-1 owner routing, and SF-10180-2 Approver Type and Select Approver, including FR-01 to FR-05, AC-01 to AC-04, Business Rules, Data Model, Field-Level Security, Open Questions OQ-01 to OQ-03 and Risks). The Description / Business Requirement (UAT feedback from SF-9488) is background only.
Scope: Routing of the Knowledge article approval at Submit for Approval. Covers the Approver Type picklist (Owner, Select Approver) and its default, Owner routing to a user or to a queue, the Select Approver picker and its scope, queue member visibility and action, approve and reject, Field Level Security, role-based access, impact on the existing approval and Flow logic, and regression. Out of scope: building the final queue visibility mechanism (FR-04 is unresolved), changing who qualifies as a Knowledge approver (FR-05 is open), and Knowledge publishing logic outside the approval step (regression only). Cases are written generically where the Requirement leaves detail open.
Generated: 2026-11-23

Assumptions:
- SF-10180-1 (route to the article Owner, person or queue) and SF-10180-2 (Approver Type picklist and approver picker) overlap. SF-10180-2 includes the Owner branch of SF-10180-1 as its FR-02 and AC-01. The feature status says the work needs regrooming (new field and UI picker), and a comment dated 2026-11-03 says a regrooming meeting was planned for 2026-11-05. The outcome of the regrooming is not in the pull. Both requirements are covered. Owner routing is tested once in SF-10180.4 and SF-10180.5, which satisfy both. Confirm the final scope with the PO.
- Approver Type is listed as "Mandatory" in the Data Model, and the Business Rules and OQ-02 say it defaults to Owner. A field that always has a default and is required can never be empty. The Definition of Ready also lists "Owner vs. blank/forced choice" as unconfirmed. SF-10180.3 tests the default and the required setting and records the actual behavior.
- The location of Approver Type is not decided: a new picklist on Knowledge__kav, or a transient value on the submission screen or Flow variable. Steps say "the Approver Type control at Submit for Approval". SF-10180.21 checks whether the value is stored on the article.
- FR-04 (queue member visibility) is marked unresolved. OQ-03 says queue members will be able to access a list view for pending approvals. The name, location and filters of that list view and any notification are not given. Steps say "the pending approvals list view". Confirm the mechanism. The pull also has a risk (R-02) that this gap could block sign-off on the Owner branch.
- FR-05 is open: which profile or permission set defines "Knowledge approver" for the picker. OQ-01 refers to the list in the Solution Summary: Knowledge User checkbox, Read on Knowledge__kav (and Edit if needed), "Manage Articles", approver naming on the approval process step, queue membership for queue approvals, "API Enabled", and Field Level Security Read on the Owner field. Steps say "a user who holds Knowledge approver access (as defined by the developer)" and "a user who does not". The exact permission set name must be confirmed in the sandbox. The solution may need Apex to filter the picker by permission set (risk R-01).
- A comment on 2026-09-30 says the queue-based design for SF-9488 did not get sign-off due to maintainability concerns and that the business agreed to pivot back to individual assignment. The Requirement still includes queue routing (FR-02, FR-04, AC-01, AC-04), so queue cases are included. Confirm with the PO that queue routing stays in scope.
- The names of the approval process or Flow, the Knowledge Approval queue (the Description names a fixed queue as the existing behavior), the Knowledge team and Article Owner profiles or permission sets, and the Approver Type field API name are not confirmed. Verify in the sandbox. Steps use "the appropriate profile or permission set" and "a test queue".
- Behavior is not defined for: the Owner being the submitter, an inactive Owner, an Owner queue with no members, a rejected approval, recall of an approval, no approver selected, and approver notification. These cases (SF-10180.11, 14, 15, 17, 22) record the actual behavior and raise differences.
- Whether the picker excludes inactive users, and whether it includes the submitter, is not stated. Steps record the actual behavior.
- The Description example uses a real-looking person as the approver. Test cases use synthetic users only ("Test Knowledge Owner 0001", "Test Approver 0001", test.user@example.com) and test queues ("Test Approval Queue 0001"). Do not use real users, queues, article content or member data.
- The wireframe images and the example sandbox record link are not in the pull.
- Environment: the Description says the issue was found in Staging during business testing. Cases use the QA sandbox.

---

Test Case Title: SF-10180.1 — Salesforce-specific (FR-01, Data Model): Approver Type field definition

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Knowledge > Fields & Relationships (or the Flow where the Approver Type input is defined, if the developer confirms it is not a field)
3  Search for Approver Type and open it
4  Review the label, API name, data type, picklist values, default value, required setting and help text
5  Check the other field or Flow input with similar names (for example a second approver or approval type field)

Expected
Approver Type exists once, as a picklist (or a Flow screen input if the design is transient).
The values are exactly Owner and Select Approver, with no other values.
The default is Owner.
The required setting is recorded and compared with the "Mandatory" note in the Data Model.
No duplicate or misspelled approver field exists.

---

Test Case Title: SF-10180.2 — UI (FR-01, Business Rules): Approver Type shown at Submit for Approval with default Owner

Test Steps
1  Login to the QA sandbox as a Knowledge team test user (the user who can Submit for Approval)
2  Open a test draft article "Test Article 0001" in Lightning Experience
3  Click Submit for Approval
4  Check the Approver Type control on the screen that opens
5  Check the available values and the selected value
6  Check that the Select Approver picker is not shown while Approver Type = Owner

Expected
Approver Type is visible and editable at Submit for Approval.
The values are Owner and Select Approver. Owner is selected by default.
The picker is hidden while Owner is selected.
The label is clear and not truncated.

---

Test Case Title: SF-10180.3 — Validation (FR-01, OQ-02): Approver Type required and default behavior

Test Steps
1  Login to the QA sandbox as a Knowledge team test user
2  Open a test draft article "Test Article 0002" and click Submit for Approval
3  Try to clear Approver Type, or select a blank option (if the control allows it)
4  Try to continue without a value
5  Select Select Approver, then select Owner again, and continue
6  Open the Approver Type setting in Setup (as an administrator) and check the required setting and the default

Expected
Approver Type cannot be submitted blank. If a blank choice is possible, a clear error message is shown and the approval is not submitted.
The default is Owner when the screen opens.
The actual required setting and default are recorded and compared with the "Mandatory" and "default Owner" statements. Any conflict is raised with the PO.

---

Test Case Title: SF-10180.4 — Positive (AC-01, FR-02, SF-10180-1): Owner is an individual user, approval goes to that user

Test Steps
1  Login to the QA sandbox as a System Administrator and set the Owner of test draft article "Test Article 0003" to an individual test user "Test Knowledge Owner 0001" who holds Knowledge approver access
2  Login as a Knowledge team test user
3  Open "Test Article 0003" and click Submit for Approval
4  Leave Approver Type at its default (Owner) and do not change it
5  Complete the submission
6  Login as "Test Knowledge Owner 0001" and check Items to Approve (or the approval notification)
7  Open the approval request
8  As an administrator, open the approval history of the article and check the assigned approver

Expected
The approval is assigned to "Test Knowledge Owner 0001", the article Owner. It is not assigned to a fixed queue.
The Owner receives the request and sees the Approve and Reject actions.
The approval history shows the Owner as the assigned approver.
The submission completes with no error.

---

Test Case Title: SF-10180.5 — Positive (AC-01, FR-02, SF-10180-1): Owner is a queue, approval goes to that queue

Test Steps
1  Login to the QA sandbox as a System Administrator and set the Owner of test draft article "Test Article 0004" to the test queue "Test Approval Queue 0001" (the queue must support the Knowledge object and have at least one test member who holds Knowledge approver access)
2  Login as a Knowledge team test user
3  Open "Test Article 0004" and click Submit for Approval
4  Confirm Approver Type = Owner and complete the submission
5  As an administrator, open the approval history of the article and check the assigned approver

Expected
The approval is assigned to "Test Approval Queue 0001".
The submission completes with no error.
The approval is not assigned to any other queue or user.

---

Test Case Title: SF-10180.6 — Positive (AC-04, FR-04, OQ-03): Queue member can locate the approval request

Test Steps
1  Use the approval submitted for "Test Article 0004" (queue owned) from SF-10180.5
2  Login as a test user who is a member of "Test Approval Queue 0001"
3  Find the approval request using the pending approvals list view (see Assumptions), and the queue itself
4  Open the list view and check that the request is listed with the article name, submitter and submission date
5  Check Items to Approve, the home page, and any notification the queue member receives
6  Login as a user who is not a member of the queue and check the same places

Expected
The queue member can find the pending approval without help from an administrator.
The request shows in the pending approvals list view.
A user who is not a queue member does not see the request, unless they already have access through a role.
If the request is not visible to the queue member, the case fails and the gap in FR-04 / OQ-03 is raised.

---

Test Case Title: SF-10180.7 — Role-based access (AC-04, FR-04): Queue member can approve or reject, non-member cannot

Test Steps
1  Use the approval submitted for "Test Article 0004" from SF-10180.5
2  Login as a member of "Test Approval Queue 0001" who holds Knowledge approver access
3  Open the approval request and check for Approve and Reject buttons
4  Approve the request with a comment
5  Submit a second test article "Test Article 0005" owned by the same queue
6  Login as a user who is not a member of the queue and open the request directly (using the record link)
7  Check whether the Approve and Reject buttons show
8  Login as a queue member who does not hold Knowledge approver access (for example without the Knowledge User checkbox) and open the request

Expected
The queue member with approver access sees the buttons and can approve. The approval completes without error.
The non-member cannot see approve or reject actions.
The queue member without approver access is blocked, or the behavior is recorded and raised against the FR-05 definition.
This resolves the gap seen in UAT, where the buttons were not available to the queue team.

---

Test Case Title: SF-10180.8 — Positive (AC-02, FR-03): Select Approver shows a picker and routes to the selected user

Test Steps
1  Login to the QA sandbox as a Knowledge team test user
2  Open a test draft article "Test Article 0006" (owned by a different user or queue) and click Submit for Approval
3  Change Approver Type to Select Approver
4  Check that the approver picker appears
5  Search for and select "Test Approver 0001" (a user who holds Knowledge approver access)
6  Complete the submission
7  Login as "Test Approver 0001" and open Items to Approve
8  As an administrator, check the approval history

Expected
The picker appears only after Select Approver is chosen.
"Test Approver 0001" appears in the picker and can be selected.
The approval is assigned to "Test Approver 0001", and not to the article Owner.
The request shows the Approve and Reject actions for the selected user.
The submission completes with no error.

---

Test Case Title: SF-10180.9 — Negative (AC-03, FR-05): Users without Knowledge approver access are not selectable

Test Steps
1  Login to the QA sandbox as a System Administrator and prepare test users: "Test User 0002" with no Knowledge approver access at all, and users who are each missing one item from the list in the Solution Summary (for example no Knowledge User checkbox, no "Manage Articles", no Read on Knowledge__kav), as the developer confirms for FR-05
2  Login as a Knowledge team test user
3  Open a test draft article and click Submit for Approval, select Select Approver
4  Type the name of each of those test users in the picker search and scroll through the full list
5  Check that "Test Approver 0001" (with access) is still listed

Expected
None of the users without Knowledge approver access appear in the picker, in search results or in the scrolled list.
Users with access remain available.
The users that are or are not listed match the final FR-05 definition. Any difference is recorded and raised.

---

Test Case Title: SF-10180.10 — Boundary (AC-02, AC-03, FR-05): Picker includes approvers granted by profile and by permission set

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Prepare "Test Approver 0002", who gets Knowledge approver access only through a profile, and "Test Approver 0003", who gets it only through a permission set (use the names confirmed for FR-05)
3  Prepare "Test Approver 0004", who had the access and then lost it (remove the permission set), and "Test Approver 0005", who is inactive
4  Login as a Knowledge team test user and open Submit for Approval for a test article with Approver Type = Select Approver
5  Search for each of the four users in the picker
6  Add the permission set back to "Test Approver 0004" and search again

Expected
"Test Approver 0002" and "Test Approver 0003" are listed.
"Test Approver 0004" is not listed after losing access, and is listed again after access is restored.
The treatment of the inactive user "Test Approver 0005" is recorded (expected: not listed).
The picker follows the final definition in FR-05.

---

Test Case Title: SF-10180.11 — Negative (FR-03): Submit with Select Approver and no approver chosen

Test Steps
1  Login to the QA sandbox as a Knowledge team test user
2  Open a test draft article "Test Article 0007" and click Submit for Approval
3  Select Approver Type = Select Approver
4  Leave the picker empty and try to complete the submission
5  Check the article status and the approval history

Expected
A clear error message is shown and the submission is blocked until an approver is chosen. The message is recorded.
No approval request is created, no approval is assigned to the Owner by mistake, and the article status does not change.
If the submission goes through, the actual routing is recorded and raised.

---

Test Case Title: SF-10180.12 — Boundary (FR-01, FR-02, FR-03): Switching between Owner and Select Approver before submitting

Test Steps
1  Login to the QA sandbox as a Knowledge team test user
2  Open a test draft article "Test Article 0008" owned by "Test Knowledge Owner 0001" and click Submit for Approval
3  Select Select Approver and choose "Test Approver 0001" in the picker
4  Switch Approver Type back to Owner
5  Check the picker and the chosen approver on the screen
6  Complete the submission
7  Check the approval history and the approver who received the request
8  Repeat with a second article "Test Article 0009": choose Owner, switch to Select Approver, choose "Test Approver 0001", and submit

Expected
The picker hides when Owner is selected, and the earlier selection is cleared or ignored.
With Owner selected at submission, the approval goes to "Test Knowledge Owner 0001" and not to "Test Approver 0001".
With Select Approver selected at submission, the approval goes to "Test Approver 0001" and not to the Owner.
No stale value changes the routing and no error appears.

---

Test Case Title: SF-10180.13 — Boundary (FR-02, AC-01): Owner changed before submit, routing follows the current Owner

Test Steps
1  Login to the QA sandbox as a Knowledge team test user
2  Open a test draft article "Test Article 0010" owned by an individual user and change the Owner to the test queue "Test Approval Queue 0001"
3  Submit for Approval with Approver Type = Owner and check the assigned approver
4  Open a second draft article "Test Article 0011" owned by the test queue and change the Owner to an individual test user
5  Submit for Approval with Approver Type = Owner and check the assigned approver

Expected
Each approval is assigned to the Owner as it stands at submission time (the queue in the first case, the individual user in the second).
The previous Owner does not receive the request.
No error appears.

---

Test Case Title: SF-10180.14 — Boundary (FR-02, FR-03): Submitter is also the Owner or the selected approver

Test Steps
1  Login to the QA sandbox as a Knowledge team test user who also holds Knowledge approver access ("Test Knowledge Owner 0002")
2  Make "Test Knowledge Owner 0002" the Owner of draft article "Test Article 0012" and submit it with Approver Type = Owner
3  Check the approval history and whether the user can approve their own request
4  Submit draft article "Test Article 0013" with Approver Type = Select Approver and choose the same user in the picker (if the user appears)
5  Check the approval history

Expected
The actual behavior is recorded (approval assigned to the submitter, blocked, or listed in the picker).
No error or unassigned approval occurs.
Because the Requirement does not describe self-approval, any result is raised with the PO for a decision.

---

Test Case Title: SF-10180.15 — Negative (FR-02): Owner is an inactive user, or a queue with no members

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Set the Owner of test draft article "Test Article 0014" to an inactive test user (if the org allows it, or deactivate the Owner after assigning)
3  Login as a Knowledge team test user and submit "Test Article 0014" with Approver Type = Owner
4  Check the message shown, the approval history and the article status
5  Set the Owner of draft article "Test Article 0015" to a test queue with no members and submit with Approver Type = Owner
6  Check the same items

Expected
The actual result of each run is recorded (error message, approval created but unassigned, or blocked).
No silent failure occurs: the submitter is told what happened, or the approval is visible to an administrator.
The article does not move to an Approved state without an approval action.
Any gap is raised because the Requirement does not describe these cases.

---

Test Case Title: SF-10180.16 — Positive (User Journey Flow steps 5 and 6): Approve and publish

Test Steps
1  Submit test draft article "Test Article 0016" with Approver Type = Owner (individual Owner "Test Knowledge Owner 0001")
2  Login as "Test Knowledge Owner 0001", open the request, add a comment, and click Approve
3  Check the article status and approval history
4  Login as a Knowledge team test user and publish the article
5  Open the published article as a Knowledge user
6  Repeat steps 1 to 4 with Approver Type = Select Approver and "Test Approver 0001"

Expected
The approval completes and the article is ready to publish after approval.
The Knowledge team can publish the article. The published version shows the content that was approved.
The approval history shows the approver, action, date and comment.
No error appears in either branch.

---

Test Case Title: SF-10180.17 — Negative (User Journey Flow step 5): Reject and recall

Test Steps
1  Submit test draft article "Test Article 0017" with Approver Type = Owner
2  Login as the Owner and click Reject with a comment
3  Check the article status, the approval history and the notification to the submitter
4  Login as the Knowledge team test user and edit the article, then submit again with Approver Type = Select Approver and "Test Approver 0001"
5  As the submitter, recall the request (if the action is available) and check the status
6  Resubmit with Approver Type = Owner

Expected
The Reject action completes. The article returns to the status the existing process sets, and the submitter can resubmit.
Resubmission starts a new approval with the Approver Type chosen at that submission.
Recall (if available) removes the request from the approver and does not leave an open approval.
The actual behavior is recorded because the Requirement does not define reject or recall.

---

Test Case Title: SF-10180.18 — Field Level Security (FLS section): Approver Type and Owner field access

Test Steps
1  Login to the QA sandbox as a System Administrator and open the field access (Set Field-Level Security) of Approver Type, and of the Owner field on the article
2  Check Edit access for the Knowledge team profile or permission set that submits for approval
3  Check access for the approver profile or permission set (the Owner or Select Approver user)
4  Login as a Knowledge team test user, and submit an article, checking that Approver Type is editable
5  Login as an approver test user, open the approval request and the article, and check whether Approver Type is shown and whether it can be edited
6  Login as a test user with no Edit access to Approver Type and try to Submit for Approval (if the user can submit)

Expected
The Knowledge team can edit Approver Type, as the Requirement states. The approver does not have Edit access to it.
The approver has Read access to the Owner field, so the system can resolve the approver.
A user without Edit access cannot change Approver Type. If the field is still shown as editable, or the submission fails without a clear message, record it.

---

Test Case Title: SF-10180.19 — Role-based access (Business Feedback process, Solution Summary): Submit, publish and approve by role

Test Steps
1  Login as a Knowledge team test user and check that they can edit, Submit for Approval and publish test articles
2  Login as an Article Owner test user (not on the Knowledge team) and check that they can approve their requests but cannot Submit for Approval or publish
3  Login as a user with no Knowledge access (no Knowledge User checkbox) and try to open a draft article, to Submit for Approval, and to open an approval request link
4  Login as a Select Approver user who is not the Owner and open the draft article from the request
5  Check that each approver can read the article draft they are asked to approve

Expected
Knowledge team members can submit and publish.
Article Owners can approve but cannot submit or publish, if that is the profile set-up.
A user with no Knowledge access cannot submit or approve.
Approvers (Owner or selected) can read the article draft they are approving, through Read access to the Knowledge object or sharing.
Differences from the roles listed in the Description are recorded for the PO.

---

Test Case Title: SF-10180.20 — Flow / automation (Solution Summary, Key Design Decisions): Approval no longer goes to a fixed queue, and only one request is created

Test Steps
1  Login as a Knowledge team test user
2  Submit three test articles: one with an individual Owner (Approver Type = Owner), one with a queue Owner (Approver Type = Owner), and one with Select Approver
3  As an administrator, open the approval history of each article
4  Check whether any request is assigned to the fixed Knowledge Approval queue that was used before the change
5  Check the number of approval requests, tasks and processes created for each submission
6  Check Setup > Process Automation (Flow and Approval Processes) for flow fault emails or errors after each submission
7  Check any existing automation that runs on submission or approval (for example status changes and notifications) for each article

Expected
Each approval is assigned to the right approver for its branch and none is assigned to the old fixed queue unless that queue is the Owner.
Exactly one approval request is created per submission, with no duplicate tasks.
The existing status changes and notifications run as before.
No flow fault, error email or governor limit message appears.

---

Test Case Title: SF-10180.21 — Data integrity (Data Model, Definition of Ready): Approval history and Approver Type value

Test Steps
1  Submit three test articles, one per branch (individual Owner, queue Owner, Select Approver)
2  Open the approval history on each article and check approver, submitter, date and status
3  Open each article record and check whether Approver Type is stored on the article, and its value
4  Approve one article and publish it, then create a new draft version of the published article
5  Check Approver Type on the new draft version
6  Check the value on an article that has never been submitted
7  Check the field history, if tracked

Expected
The approval history shows the correct approver and the correct status for each branch.
If Approver Type is stored on the article, it shows the value chosen at submission. If it is a transient input, no value is stored, and this is recorded.
A new draft version does not carry a wrong approver. It starts with the default Owner.
The article content and Owner are not changed by the submission.

---

Test Case Title: SF-10180.22 — Notification (OQ-03, FR-04): Approver and queue members are told about the request

Test Steps
1  Submit a test article with an individual Owner (Approver Type = Owner) and check whether the Owner gets an email, in-app notification or a task
2  Submit a test article owned by a test queue (Approver Type = Owner) and check whether the queue members, or the queue email address if set, are notified
3  Submit a test article with Select Approver and check whether the selected approver is notified
4  Open each notification and follow the link to the request

Expected
The notification behavior for each branch is recorded. Each approver can reach the request from the notification.
For the queue, the way the team is told about the request is recorded, and compared with OQ-03 (list view only, or also a notification).
If no notification exists, this is raised because the UAT feedback asked how the queue team learns about a request.

---

Test Case Title: SF-10180.23 — Lightning UI (FR-01, FR-03): Submit screen behavior, picker search and cancel

Test Steps
1  Login to the QA sandbox as a Knowledge team test user
2  Open a test draft article and click Submit for Approval
3  Change Approver Type to Select Approver and type the first letters of an approver name in the picker, then a name that does not exist
4  Check how the picker shows results (search, scroll, selected value, remove selection)
5  Click Cancel (or close the screen) and check the article status and approval history
6  Open Submit for Approval again and check that the screen starts with the default value and an empty picker
7  Check the screen in a narrow browser window and with keyboard navigation

Expected
The picker finds users by name, shows a "no results" message when there is no match, and lets the user change or remove the selection.
Cancel does not submit anything and does not change the article.
Reopening the screen shows Approver Type = Owner and an empty picker.
The screen is usable in a narrow window and by keyboard, with no overlapping fields.

---

Test Case Title: SF-10180.24 — Boundary / Data integrity (Problem Statement): Several articles submitted in a row each reach their own approver

Test Steps
1  Login as a Knowledge team test user
2  Prepare five test draft articles: two with different individual Owners, two with different queue Owners, and one for Select Approver
3  Submit all five within a few minutes
4  As an administrator, check the approval history of each article
5  Login as each approver in turn and check that each sees only their own requests

Expected
Each article reaches its own approver and no request is mixed up between articles.
Individual Owners are no longer missed, as in the earlier fixed queue design.
No flow fault or duplicate request appears, and each approver sees only the requests that belong to them.

---

Test Case Title: SF-10180.25 — Regression (Related Systems): Feedback Case process, other approvals and Knowledge objects

Test Steps
1  Login as a Knowledge team test user and run the Knowledge feedback process: a test feedback case, article update, return to the content owner, and Submit for Approval
2  Check that the feedback case link and comments show as before
3  Open other approval processes in the org (not Knowledge) and submit one test record, if one exists
4  Open published Knowledge articles, search for articles, and edit and publish an article that does not go through approval (if such a path exists)
5  Run any existing report or dashboard on Knowledge articles or approvals
6  Check that the Knowledge page layout and other Knowledge fields are unchanged

Expected
The feedback process works as before, with the new Approver Type step added.
Other approval processes are not changed.
Knowledge search, publishing and page layout work as before.
Existing reports and dashboards run with no error.
