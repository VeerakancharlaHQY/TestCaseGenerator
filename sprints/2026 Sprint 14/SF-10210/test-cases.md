# SF-10210: Calendly Integration for HSA Retention Team - Build/QA/UAT/GO Live - Emergency Deploy on 12/15/26 — Test Cases

Source: Requirements (SF-10210-1 US-1, SF-10210-2 US-2, SF-10210-3 US-3, SF-10210-4 US-4, SF-10210-5 US-5, including all their Acceptance Criteria). The Description / Business Requirement is context only. Where a Requirement lists a BRD number as covered but its Acceptance Criteria are silent (BRD 12 accessibility, BRD 31 signature verification, BRD 32 retry and dead-letter), one case is written for it and marked as such.
Scope: Retention step page behavior and the Calendly scheduler (US-1); creation and in-place maintenance of the Salesforce Event record from the Calendly booking lifecycle, including field access and views (US-2); exception handling and Contact association for unmatched appointments (US-3); the supervisor team view, No-show handling and suppression of Salesforce emails (US-4); the retention funnel report, analytics events, manual outcome statuses and the daily reconciliation job (US-5). Out of scope: write-back of reschedule or cancel from Salesforce to Calendly (marked as a fast follow, not in the initial release), the portal logic that decides who reaches the retention step, account value evaluation, the closure and distribution processing itself, non-HSA products, and custom Calendly email templates. Regression of existing Event and Contact behavior is checked only as it relates to the new fields and automation.
Generated: 2026-11-23

Assumptions:
- Timing: the feature title gives an emergency deploy date of 12/15/26, which is after Sprint 14 (11/23/2026 - 12/11/2026). Cases are written for all five requirements as requested. Execution of the Calendly-dependent cases depends on the Calendly admin license and event type setup (a comment dated 2026-11-19 says the license purchase order approval is pending). Confirm which cases can run in Sprint 14.
- Environments: Salesforce steps use the QA sandbox. The member web (portal) test environment, the Calendly test account and event type, the integration middleware or native connector, and the analytics platform are not named in feature.md. Steps use generic wording ("the member web test environment", "the Calendly test event type", "the analytics platform"). Obtain the names and test URLs from the developer.
- Calendly sends real emails. Test bookings must use a QA-controlled test mailbox written here as test.member@example.com. Use a mailbox the tester can read. No real member or teammate data is used.
- Test data is synthetic: "Test Contact 0001" with MemberID MBR-TEST-0001. The MemberID format is only shown as an example (MBR-XXXXXX) in the background text and is not confirmed. Confirm the real format and how a test Contact is matched on MemberID.
- Names taken from the Requirements and used in steps: Event (standard object, per the Description), Calendly_Status__c, Calendly_Event_UUID__c, Cancellation_Timestamp__c, Cancellation_Actor__c, Cancellation_Reason__c, Calendly_Reschedule_URL__c. Verify all of them in the sandbox, including data types, whether Calendly_Event_UUID__c is an External ID with the Unique attribute, and the API names of the MemberID field and any cancel URL field (these are not named in the Requirements).
- The status values Scheduled, Rescheduled, Cancelled, Completed and No-show come from the Requirements and the Description (requirement 22). Verify the exact picklist labels and API values, including the spelling of "No-show".
- Not named in feature.md, so steps use generic wording: the Event page layout and record type, the exception record or exception queue object, the alert mechanism for the specialist Retention team, the team view and teammate view (list view, calendar or dashboard component), the retention funnel report and its report type, profiles, permission sets, roles and public groups for the Retention teammate, specialist, supervisor and Product Owner. Obtain names from the developer.
- Structure of the exception record is unclear. US-3 says an "exception record" is created and also that "the existing Event" is later linked to the Contact. Steps assume the Event exists without a Contact and a separate or flagged exception record points to it. Confirm with the developer whether the exception is a separate record, a status on the Event, or a queue-owned Event.
- The behavior of an Event for an unmatched booking (owner, related Contact blank, visibility in the teammate day view) is not stated. Steps record the actual behavior.
- Behavior not defined in the Requirements, so cases record the observed result and raise it with the PO: host not mapped to a Salesforce User; reschedule or cancel notification that arrives before the booking notification; a status set manually to Completed or No-show followed by a later Calendly notification; the "actor" values stored in Cancellation_Actor__c; whether a member can book again after cancelling.
- How a rescheduled Calendly booking is matched to the existing Event (same UUID or a new identifier) is not stated. US-2 AC3 says the existing Event is updated in place. Confirm which key the integration uses for reschedule.
- The hours M-F 7 AM-7 PM MT come from US-1 AC2. Whether the last bookable slot starts at or ends by 7 PM MT, the event duration, the booking lead time and the booking window (a comment mentions a possible 30-day limit) are not confirmed. Steps record the observed first and last slots.
- Open business questions in the 2026-11-19 comment are unresolved and may change expected results: limit scheduling to 30 days out, minimum booking lead time, reminder timing (24 hours preferred), one active appointment per member, Salesforce case behavior and SLA impact when an appointment is rescheduled, HealthEquity branding on Calendly emails.
- Open questions OQ-1 (volume and capacity) and OQ-2 (Calendly subscription tier, seats, vendor security review) are not testable and do not change expected results. OQ-2 could block webhooks, hidden pre-fill fields or the Salesforce integration. If any is unavailable, the related cases are Blocked.
- The exception resolution job aid and the retention teammate list are not yet delivered (unchecked in the supporting materials). Cases SF-10210.26 and SF-10210.29 cannot be completed until the job aid exists.
- No-show process steps (outbound call, voicemail with the Member Services callback number) are manual process steps, not system functions. Steps treat them as preconditions. Whether Salesforce enforces any precondition before No-show can be set is not stated. Steps record the behavior.
- Salesforce sending no email to the member is verified with the test mailbox, email logs and the Event notification setting. The exact setting name is not given in feature.md.
- The retention step phone number 866-346-5800 is the number written in US-1 AC1 (published member-facing number). The Member Services callback number used for No-show voicemail is not given.
- Signature verification, retry with backoff, dead-letter alerting and the reconciliation job depend on the middleware or connector. How to simulate an invalid signature, a transient failure and an exhausted retry in the QA sandbox must be agreed with the developer. If it cannot be simulated, run the case with the developer and record the evidence.
- "Account value retained" and "save rate" in the funnel report (US-5 AC1) have no defined source fields in the Requirements. Steps record which fields feed these measures. Confirm the formulas with the PO.
- The analytics events listed in US-5 AC2 have no event names or attribute list. Steps use the labels from the Requirements. Confirm the event naming and how captured events can be viewed in QA.
- Requirement 23 (reschedule or cancel from Salesforce with write-back to Calendly) is marked Could and is not in the initial release. It is not tested. Case SF-10210.19 only checks the stored Calendly management link.
- Requirements 2 (retire the callback control and process), 3 and 4 in the Description are covered only as far as the Acceptance Criteria state. Retirement of in-flight callback requests is a business process and is not tested here.
- Use test records only. Do not use production Contacts, Events, MemberIDs or emails.

---

Test Case Title: SF-10210.1 — UI (US-1, AC1): Retention step page shows the three options and no callback

Test Steps
1  Open the member web test environment and sign in as a test member who the portal places in the retention step ("Test Contact 0001")
2  Start an HSA closure request and continue until the retention step page loads
3  Review the page content and the labels of every control and link
4  Confirm the "Schedule an appointment" option is present
5  Confirm the phone number 866-346-5800 is shown
6  Confirm the "Keep my HSA open" exit is present
7  Search the page for any "Request a callback" control or callback form
8  Review the page copy for a statement that the closure is completed with a Member Services teammate
9  Repeat on a second browser and on a mobile-width window

Expected
The page shows "Schedule an appointment", the phone number 866-346-5800 and a "Keep my HSA open" exit.
No callback option or callback request form is present.
The layout is correct on both browsers and the mobile-width window.
Any copy difference from the approved design is recorded.

---

Test Case Title: SF-10210.2 — Negative (US-1, AC1): "Keep my HSA open" exit creates no appointment

Test Steps
1  Sign in to the member web test environment as a test member in the retention step
2  Note the number of Events in the QA sandbox that carry a Calendly_Event_UUID__c value
3  Click "Keep my HSA open" on the retention step page
4  Observe where the member lands and whether the closure request is still pending
5  Wait 5 minutes and recount Events with a Calendly_Event_UUID__c value in the QA sandbox
6  Return to the retention step page as the same member

Expected
The member leaves the closure path as designed and no closure is completed.
No Calendly booking and no Event are created.
The retention step page still shows the same three options when the member returns.
No error message is shown.

---

Test Case Title: SF-10210.3 — Positive (US-1, AC2): Calendly opens with name and email pre-filled

Test Steps
1  Sign in to the member web test environment as test member "Test Contact 0001" whose name and email are known
2  On the retention step page, click "Schedule an appointment"
3  Wait for Calendly to open (embedded or new window)
4  Check the Name field and the Email field
5  Edit the Email field to a different test address and confirm the field accepts the change
6  Close the scheduler without booking and click "Schedule an appointment" again

Expected
Name and email are pre-filled with the signed-in test member's values.
The member does not have to type them again.
The scheduler opens each time without an error.
No booking is created when the scheduler is closed.

---

Test Case Title: SF-10210.4 — Security (US-1, AC2): MemberID is hidden and no balance is transmitted

Test Steps
1  Sign in to the member web test environment as test member "Test Contact 0001" with MemberID MBR-TEST-0001
2  Click "Schedule an appointment" and open the browser developer tools Network tab before Calendly loads
3  Read the full address of the scheduler (address bar or iframe source) and search it for MBR-TEST-0001 and for any MemberID parameter
4  Search the visible page text and the scheduler form for MBR-TEST-0001
5  Search the page source for the value in visible form fields and in links
6  Review the request sent to Calendly and confirm which values are transmitted (name, email, MemberID)
7  Search the same request and page for any account balance, dollar amount or health information
8  Copy the scheduler address and open it in a private window

Expected
MemberID is not visible in the address, on the page or in the scheduler form.
Any use of MemberID is as a hidden field that Calendly stores on the invitee record.
No balance, dollar amount or health information is sent to Calendly. Only name, email and MemberID are sent.
The copied address does not carry the member's identity.

---

Test Case Title: SF-10210.5 — Boundary (US-1, AC2): Only M-F 7 AM-7 PM MT slots, shown in the member's local time zone

Test Steps
1  Open the scheduler as a test member with the device time zone set to Mountain Time
2  Review the available days for the next two weeks and note the earliest and latest slot on a weekday
3  Check that no Saturday or Sunday slots are shown
4  Check that no slot starts before 7 AM MT or is offered after 7 PM MT
5  Change the device time zone to Eastern Time, reload the scheduler and note the earliest and latest slot
6  Change the device time zone to Pacific Time, reload and note the earliest and latest slot
7  Compare the three lists after converting every slot to Mountain Time
8  Check a US federal holiday and a day on which the time zone changes between standard and daylight time, if they fall in the booking window

Expected
Slots appear only Monday to Friday between 7 AM and 7 PM MT.
Times are displayed in the member's local time zone and the converted lists match.
The first and last slot of the day are recorded and match the hours the Calendly host calendars are set to.
Any holiday or daylight-time difference is recorded and raised with the PO.

---

Test Case Title: SF-10210.6 — Positive (US-1, AC3): Confirmation email comes from Calendly only

Test Steps
1  Open the scheduler as a test member whose email is a QA-controlled test mailbox (test.member@example.com)
2  Select an available slot and confirm the booking
3  Note the confirmation screen
4  Wait up to 5 minutes and check the test mailbox for emails from Calendly and from Salesforce
5  Review the sender, subject and appointment details of the Calendly email
6  Check the Salesforce Event created for the booking and confirm no email was logged for it
7  Check Setup > Email Log Files (or the available email log) for any message sent to the test mailbox around the booking time

Expected
The member receives one Calendly confirmation email with the correct date, time and host.
No email from Salesforce (invitation, confirmation or reminder) is received.
The email log shows no Salesforce message to the member for this booking.

---

Test Case Title: SF-10210.7 — Negative (US-1, AC4): Calendly unavailable shows only the phone option

Test Steps
1  Make Calendly unavailable for the test member (disable the test event type or block the scheduler endpoint; agree the method with the developer)
2  Sign in to the member web test environment as a test member in the retention step
3  Load the retention step page
4  Review the options and the message shown
5  Look for a "Schedule an appointment" button or link, and for any other scheduling mechanism
6  Restore Calendly and reload the page

Expected
Only the phone option is shown, and the member is directed to call the specialist line.
No scheduling option, error screen or broken embed is shown.
No other fallback scheduling mechanism is offered.
After Calendly is restored, the "Schedule an appointment" option returns.

---

Test Case Title: SF-10210.8 — Boundary (US-1, AC5): Member with an open appointment sees it with manage and reschedule links

Test Steps
1  Book an appointment for test member "Test Contact 0001" and wait for the Salesforce Event to be created
2  Sign in to the member web test environment as the same member and load the retention step page
3  Review the page for the existing appointment date, time and links
4  Click the manage link and the reschedule link and confirm both open the Calendly page for that booking
5  Check for any option to book a new appointment
6  Count the Events for this member in the QA sandbox
7  Cancel the appointment in Calendly, wait for the Event to show Cancelled, and reload the retention step page
8  Record whether a new booking option appears

Expected
The page shows the existing appointment with manage and reschedule links and no new booking option.
The links open the correct booking.
Only one Event exists for the member.
After cancellation the page behavior is recorded. Because AC5 refers to an open appointment, a new booking option is expected once the appointment is cancelled. Confirm with the PO.

---

Test Case Title: SF-10210.9 — Accessibility (US-1, BRD 12 listed as covered): Retention step page and scheduler meet WCAG 2.1 AA

Test Steps
1  Open the retention step page in the member web test environment
2  Navigate the page using only the keyboard (Tab, Shift+Tab, Enter, Space, Escape) and confirm every control can be reached and used
3  Confirm the visible focus indicator on every control
4  Open the scheduler with the keyboard and select a date, a time and complete the booking form
5  Run an automated accessibility scan (for example a browser extension agreed with the team) on the page and on the scheduler view
6  Use a screen reader to read the page and the scheduler and confirm labels, headings and the booking confirmation are announced
7  Check text contrast and zoom the page to 200 percent

Expected
All controls on the page and the scheduler can be used with the keyboard and show a clear focus indicator.
Automated scan reports no critical WCAG 2.1 AA failure on the page. Any Calendly widget failure is recorded separately because the widget is third-party.
The screen reader announces labels and the confirmation.
Content stays readable at 200 percent zoom.
Note: the detail of this case is based on the BRD wording because the Requirement cites only the BRD number.

---

Test Case Title: SF-10210.10 — Positive (US-2, AC1): Event created from a matched booking

Test Steps
1  Make sure test Contact "Test Contact 0001" with MemberID MBR-TEST-0001 exists in the QA sandbox and note the Retention teammate who is the Calendly host for the slot
2  Book an appointment through the scheduler as that test member
3  Wait for the integration to process the notification (up to 5 minutes)
4  In the QA sandbox, search Events for the booking date and open the new Event
5  Check Owner, the related Contact (Name), Calendly_Event_UUID__c and Calendly_Status__c
6  Compare the start and end date and time with the Calendly confirmation, in the user's time zone
7  Check the Event on the Contact's activity timeline
8  Check that no exception record was created for this booking

Expected
One Event exists, owned by the hosting Retention teammate.
The Event is linked to "Test Contact 0001" through the MemberID match.
Calendly_Event_UUID__c holds the Calendly event identifier and Calendly_Status__c = Scheduled.
Start and end time match the booking.
No exception record is created for a matched booking.

---

Test Case Title: SF-10210.11 — Salesforce-specific (US-2, AC1, AC2, AC3, AC4, AC6): Event field and picklist definitions

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Event > Fields & Relationships
3  Open Calendly_Event_UUID__c and review the data type, External ID and Unique settings, case sensitivity and required setting
4  Open Calendly_Status__c and review the data type and picklist values
5  Open Cancellation_Timestamp__c, Cancellation_Actor__c, Cancellation_Reason__c and Calendly_Reschedule_URL__c and review the data types
6  Open the MemberID field on Event and review its data type
7  Search the Event field list for duplicate or misspelled Calendly fields
8  Review the Event page layout(s) and confirm where the new fields are placed
9  Review the validation rules and record types on Event

Expected
Calendly_Event_UUID__c is a unique external identifier, as required for the upsert.
Calendly_Status__c is a picklist with Scheduled, Rescheduled, Cancelled, Completed and No-show.
The cancellation fields and Calendly_Reschedule_URL__c exist with data types that fit their content (timestamp, actor, reason text, URL).
No duplicate or misspelled Calendly field exists.
The fields are on the Event page layout that the Retention team uses.
No validation rule blocks the integration or the manual status values.

---

Test Case Title: SF-10210.12 — Negative (US-2, AC2): Duplicate booking notification creates one Event

Test Steps
1  Book an appointment for test member "Test Contact 0001" and wait for the Event to be created
2  Note the Event Id and the count of Events with that Calendly_Event_UUID__c
3  Resend the same booking notification (replay from the middleware or Calendly webhook delivery log) three times
4  Send the same notification twice at the same moment, if the test tooling allows
5  After each replay, count the Events with that Calendly_Event_UUID__c
6  Open the Event and check that no field changed except as expected
7  Try to insert a second Event with the same Calendly_Event_UUID__c manually (Data Import or Developer Console, agreed with the developer)

Expected
Exactly one Event exists for the Calendly_Event_UUID__c after every replay (upsert on the UUID).
The Event Id is unchanged and field values are not corrupted.
The manual duplicate insert is rejected with a duplicate value error.
No integration error is logged for the replays.

---

Test Case Title: SF-10210.13 — Positive (US-2, AC3): Reschedule updates the existing Event in place

Test Steps
1  Book an appointment as test member "Test Contact 0001" and note the Event Id, start time, Owner and Calendly_Status__c
2  Reschedule the booking in Calendly to a different day and time, and to a slot with a different host
3  Wait for the integration to process the change
4  Open the same Event and check start and end time, Owner and Calendly_Status__c
5  Count the Events linked to the Contact and the Events with the Calendly_Event_UUID__c
6  Check the Event History or field audit if enabled
7  Reschedule the booking a second time and check the Event again

Expected
The same Event record (same Id) is updated with the new date, time and host (owner).
Calendly_Status__c = Rescheduled.
No new Event is created and no original Event is left behind.
After the second reschedule the status remains Rescheduled and the data reflects the latest slot.
The Event is not duplicated on the Contact timeline.

---

Test Case Title: SF-10210.14 — Positive (US-2, AC4): Cancellation retains the Event with cancellation details

Test Steps
1  Book an appointment as test member "Test Contact 0001" and wait for the Event to be created
2  Cancel the booking in Calendly as the member and enter a cancellation reason ("Test reason 0001")
3  Wait for the integration to process the cancellation
4  Open the Event and check Calendly_Status__c, Cancellation_Timestamp__c, Cancellation_Actor__c and Cancellation_Reason__c
5  Compare Cancellation_Timestamp__c with the time of cancellation
6  Search for the Event in the QA sandbox and in the Recycle Bin
7  Count the Events for the Contact

Expected
The Event still exists and is not deleted.
Calendly_Status__c = Cancelled.
Cancellation_Timestamp__c holds the cancellation time, Cancellation_Actor__c identifies who cancelled, and Cancellation_Reason__c = "Test reason 0001".
The Event count for the Contact is unchanged.
The record does not appear in the Recycle Bin.

---

Test Case Title: SF-10210.15 — Boundary (US-2, AC4): Cancellation with no reason, and cancellation by the host

Test Steps
1  Book an appointment as test member "Test Contact 0001" and wait for the Event to be created
2  Cancel the booking in Calendly as the member without entering a reason
3  Wait for processing and open the Event
4  Check Calendly_Status__c, Cancellation_Timestamp__c, Cancellation_Actor__c and Cancellation_Reason__c
5  Book a second appointment, then cancel it as the host in Calendly with a reason
6  Open the second Event and check the same four fields
7  Enter a very long cancellation reason (at the Calendly limit) in a third booking and check how it is stored

Expected
With no reason, the Event is Cancelled, timestamp and actor are populated and Cancellation_Reason__c is blank. No error is logged.
For the host cancellation, Cancellation_Actor__c identifies the host (the stored value is recorded and confirmed with the PO).
A long reason is stored in full or truncated cleanly, and the integration does not fail. Any truncation is recorded.

---

Test Case Title: SF-10210.16 — Negative (US-2): Reschedule or cancel notification for an Event that is not yet in Salesforce

Test Steps
1  Prepare a reschedule notification and a cancel notification for a Calendly_Event_UUID__c that has no Event in the QA sandbox (replay tooling agreed with the developer)
2  Send the cancel notification first, then send the original booking notification
3  Check the Event(s) that exist after both
4  In a second run, cancel a booking in Calendly, then replay the older booking notification afterward
5  Check Calendly_Status__c and the integration error log after each run

Expected
The result is recorded, because the Requirements do not state the behavior. The expected safe outcome is a single Event per UUID, no duplicate, no deleted data, and a late or older notification does not move the Event back from Cancelled to Scheduled.
Any unhandled error or lost update is logged as a defect and raised with the PO and developer.

---

Test Case Title: SF-10210.17 — Negative (US-2, AC1): Host not mapped to a Salesforce User

Test Steps
1  Ask the developer to confirm how Calendly hosts are mapped to Salesforce Users
2  Use a test Calendly host that has no Salesforce User mapping, or temporarily remove the mapping for a test host
3  Book a slot with that host as test member "Test Contact 0001"
4  Check whether an Event is created and who owns it
5  Check the integration error log, any alert and the exception records
6  Confirm the booking and the Calendly confirmation email were not affected
7  Restore the mapping

Expected
The Calendly booking succeeds and the confirmation email is sent.
The behavior in Salesforce is recorded. The Requirements state that the Event is owned by the hosting teammate but do not say what happens without a mapping. The outcome should be visible (error log or alert) and not silent.
No Event is lost without a trace.

---

Test Case Title: SF-10210.18 — Positive (US-2, AC5): Teammate sees own appointments for the day and the week

Test Steps
1  Create three test bookings for a Retention teammate with member "Test Contact 0001": one today, one later this week and one next week (use another host for a fourth booking)
2  Login to the QA sandbox as the Retention teammate
3  Open the day appointment view and check the listed appointments
4  Open the week appointment view and check the listed appointments
5  For each appointment, check the member name, the Contact link and the appointment time
6  Click the Contact link
7  Boundary check: add an appointment at the first hour and at the last hour of the day, and one on the last day of the week, and check they appear in the correct view
8  Cancel one appointment and check how it appears in both views
9  Check that the other host's appointment is not listed as the teammate's own

Expected
The day view shows today's appointments and the week view shows the current week's appointments for the logged-in teammate.
Each row shows member name, a working Contact link and the appointment time in the teammate's time zone.
Edge-of-day and edge-of-week appointments appear in the correct view.
Cancelled appointment display is recorded and matches the design confirmed by the PO.
The other teammate's appointments are not shown in the teammate's own view.

---

Test Case Title: SF-10210.19 — Positive (US-2, AC6): Calendly reschedule link on the Event is present and works

Test Steps
1  Book an appointment as test member "Test Contact 0001" and wait for the Event to be created
2  Login to the QA sandbox as the Retention teammate who owns the Event
3  Open the Event and locate Calendly_Reschedule_URL__c on the page
4  Click the link
5  Confirm it opens the Calendly management page for this booking and for no other booking
6  Reschedule the booking from that page as the teammate
7  Wait for processing and reopen the Event
8  Check that the link is still present and works
9  Open an Event that was not created from Calendly and check the field

Expected
Calendly_Reschedule_URL__c is present on the Event layout and opens the correct booking's management page.
The teammate can reschedule on behalf of the member from that page, and the Event is updated in place as in SF-10210.13.
The link continues to work after the update.
The field is blank for non-Calendly Events and shows no error.

---

Test Case Title: SF-10210.20 — Security (US-2, BRD 31 listed as covered): Unsigned or invalid webhook payload is rejected

Test Steps
1  Obtain a valid booking payload for a test booking (Calendly delivery log)
2  Send the payload to the integration endpoint with no signature header
3  Send it again with an invalid signature
4  Send a valid payload with a signature that is too old (replay), if the tooling supports it
5  Send the valid, correctly signed payload
6  After each send, check for a new Event, an integration log entry and any alert

Expected
Unsigned, invalid or replayed payloads are rejected and no Event or exception record is created.
The rejection is logged.
The valid signed payload creates the Event as in SF-10210.10.
Note: the detail of this case is based on the BRD wording because the Requirement cites only the BRD number.

---

Test Case Title: SF-10210.21 — Negative (US-2, BRD 32 listed as covered): Retry with backoff and dead-letter handling

Test Steps
1  Agree with the developer how to force a transient failure in the QA sandbox (for example temporarily making the Salesforce target unavailable to the integration)
2  Book an appointment as test member "Test Contact 0001" during the simulated failure
3  Check the integration log for retry attempts and their intervals
4  Restore the target before the retries are exhausted and confirm the Event is created once
5  Repeat the booking with the failure kept until all retries are used
6  Check the dead-letter queue and any alert
7  Restore the target and reprocess the dead-lettered message
8  Count the Events for the booking

Expected
Transient failures are retried with increasing delay and the Event is created once when the target recovers.
When retries are exhausted the message is placed in the dead-letter queue and an alert is raised.
Reprocessing the dead-lettered message creates exactly one Event.
The Calendly confirmation email is unaffected.
Note: the detail of this case is based on the BRD wording because the Requirement cites only the BRD number.

---

Test Case Title: SF-10210.22 — Security (US-2, US-3, US-4, US-5): Field Level Security, sharing and role-based access

Test Steps
1  Login to the QA sandbox as a System Administrator and note the profiles, permission sets, roles and public groups that apply to the Retention teammate, the specialist, the supervisor and the Product Owner
2  For each test user (Retention teammate, specialist, supervisor, Product Owner and a Member Services user outside the Retention team), open an Event created from Calendly
3  Record for each user whether the Event is visible, which Calendly fields are visible or editable (Calendly_Status__c, Calendly_Event_UUID__c, the cancellation fields, Calendly_Reschedule_URL__c) and whether the Contact link opens
4  Try to change Calendly_Event_UUID__c and the cancellation fields as a teammate
5  Try to delete a Calendly Event as a teammate
6  Check the retention funnel report and the team view for each user (visible, runnable, folder access)
7  Check that Calendly_Status__c can be edited by the Retention teammate and the specialist to Completed and No-show
8  Check Setup > Field Accessibility for the Calendly fields

Expected
The Retention teammate can see own appointments and set the allowed statuses.
Supervisor and specialist can see team appointments as designed.
Calendly_Event_UUID__c and the cancellation fields are read-only for users, or the actual access is recorded and confirmed with the developer.
Users outside the Retention team cannot see Calendly Events unless sharing is designed to allow it.
Deleting a Calendly Event is blocked for teammates, or the actual behavior is raised, because cancelled records must be retained.
Report and view access matches the role.

---

Test Case Title: SF-10210.23 — Regression (US-2): Non-Calendly Events, existing automation and Contact timeline are unaffected

Test Steps
1  Login to the QA sandbox as a Member Services teammate
2  Create, edit and delete a regular test Event (not from Calendly) on "Test Contact 0001"
3  Create a regular Event with a blank Calendly_Event_UUID__c and another with a blank MemberID
4  Check that the save succeeds with no validation error, flow fault or duplicate error
5  Open the Contact activity timeline and the Activities related list and confirm both regular and Calendly Events display
6  Review Setup > Flows, Apex Triggers and Process Automation Settings for automation on Event and check Flow Error emails for the test period
7  Run an existing Event or Activity report used by the team and confirm it still runs and the totals are unchanged for non-Calendly Events
8  Open the Event calendar view for the teammate and check that regular Events and Calendly Events show together

Expected
Regular Events behave as before and the new fields do not block any save.
No automation fault or flow error email is raised.
The Contact timeline, Activities list, existing reports and the calendar show regular and Calendly Events correctly.

---

Test Case Title: SF-10210.24 — Positive (US-3, AC1): Unmatched booking succeeds and the member email is unaffected

Test Steps
1  Choose a MemberID that has no Contact in the QA sandbox (MBR-TEST-9999) and agree with the developer how to pass it as the hidden field in the Calendly test booking
2  Book an appointment as a test invitee with the test mailbox test.member@example.com
3  Confirm the booking screen in Calendly shows no error
4  Check the test mailbox for the Calendly confirmation email
5  Wait for processing and check the QA sandbox for an Event with the booking's Calendly_Event_UUID__c
6  Confirm that no new Contact was created for MBR-TEST-9999

Expected
The booking succeeds with no error shown to the invitee.
The Calendly confirmation email is received as normal.
The unmatched booking is held in Salesforce for the exception process and no Contact is created.

---

Test Case Title: SF-10210.25 — Positive (US-3, AC2): Exception record content and alert to the specialist Retention team

Test Steps
1  Create an unmatched booking as in SF-10210.24 for a test invitee "Test Invitee 0001" with email test.member@example.com
2  Login to the QA sandbox as a specialist Retention team user
3  Open the exception queue and locate the new exception record
4  Review the record for MemberID, name, email, appointment details (date, time, host), failure reason and timestamp
5  Check that the failure reason explains the unmatched MemberID
6  Check how the specialist team is alerted (as built, for example a notification or email to the team) and confirm the alert was received
7  Check that the alert contains no data beyond what the specialist needs

Expected
The exception record contains MemberID, name, email, appointment details, a failure reason and a timestamp.
An alert reaches the specialist Retention team once for the record.
The record gives the specialist what is needed to identify the member without leaving Salesforce.

---

Test Case Title: SF-10210.26 — Positive (US-3, AC3): Specialist finds the Contact using the documented search order

Test Steps
1  Obtain the exception resolution job aid (job aid is a precondition)
2  Create three unmatched bookings, each with synthetic data: one where the Contact can be found by MemberID, one where only the email matches, and one where only last name plus a second identifier matches
3  Login to the QA sandbox as a specialist Retention team user and open the first exception record
4  Follow the job aid: search by MemberID first and identify the Contact
5  Open the second exception record and follow the job aid: search by MemberID, then by email, and identify the Contact
6  Open the third exception record and follow the job aid: search by MemberID, then email, then last name with the second identifier
7  Confirm each search was done in Salesforce without opening another system

Expected
The specialist can identify the correct Contact for each record following the documented order (MemberID, then email, then last name with a second identifier).
No step requires leaving Salesforce.
Any gap or unclear step in the job aid is recorded.
Note: this case cannot be completed until the job aid is delivered.

---

Test Case Title: SF-10210.27 — Positive (US-3, AC4): Association links the existing Event to the selected Contact

Test Steps
1  Create an unmatched booking and note the Event Id, Owner, start and end time, Calendly_Event_UUID__c and Calendly_Status__c
2  Login to the QA sandbox as a specialist Retention team user and open the exception record
3  Select the correct test Contact ("Test Contact 0001")
4  Trigger the association action
5  Open the Event and check the related Contact, Owner, start and end time, Calendly_Event_UUID__c and Calendly_Status__c
6  Count the Events for the Contact and the Events with the Calendly_Event_UUID__c
7  Check the Event on the Contact's activity timeline

Expected
The existing Event is linked to "Test Contact 0001".
No duplicate Event is created.
Booking details (date, time), Owner, Calendly_Event_UUID__c and status are unchanged.
The Event appears on the Contact's timeline.

---

Test Case Title: SF-10210.28 — Positive (US-3, AC5): Resolution is stamped and the record leaves the exception queue

Test Steps
1  Open an exception record for an unmatched booking as a specialist Retention team user (specialist A)
2  Select the correct Contact, trigger the association action and click Save
3  Check the resolution fields for the resolving user and the timestamp
4  Compare the timestamp with the time of the save in the user's time zone
5  Open the exception queue and confirm the record is no longer listed
6  Login as a second specialist (specialist B) and confirm the record is not in the queue and that the stamp shows specialist A
7  Search for the record with a report or list view that includes resolved exceptions

Expected
The record is stamped with specialist A's name and the date and time of resolution.
The record is removed from the exception queue and is still retrievable as a resolved record.
The stamp is identical for every user who views it.

---

Test Case Title: SF-10210.29 — Negative (US-3, AC6): Multiple candidate Contacts or no Contact — job aid followed and no Contact created

Test Steps
1  Obtain the exception job aid (job aid is a precondition)
2  Create two test Contacts with the same last name and the same email (synthetic duplicates), and an unmatched booking whose details match both
3  Create a second unmatched booking whose details match no Contact
4  Login as a specialist Retention team user and work the first record using the search order in the job aid
5  Follow the job aid instruction for multiple candidates and record what it says to do
6  Work the second record and follow the job aid instruction for no match
7  Check the page and the exception record for any option to create a Contact from the booking data
8  Count the Contacts before and after

Expected
For both situations the job aid gives a clear next step.
There is no option to create a Contact from the Calendly payload. The Contact count is unchanged.
The record is not associated with a guessed Contact.
Note: this case cannot be completed until the job aid is delivered.

---

Test Case Title: SF-10210.30 — Negative (US-3, AC4, AC5): Association validation and error handling

Test Steps
1  Open an unresolved exception record as a specialist Retention team user
2  Trigger the association action without selecting a Contact
3  Select a record that is not a Contact (for example an Account), if the lookup allows it
4  Select the correct Contact and associate it
5  Reopen the resolved record and trigger the association action again
6  Using a second browser session, open the same unresolved record as another specialist and associate both sessions at nearly the same time
7  Review each error message for clarity

Expected
Association without a Contact is blocked with a clear error message and nothing is saved.
Only Contacts can be selected.
A resolved record cannot be re-associated, or the actual behavior is recorded.
A simultaneous association results in one resolution stamp and one Event, with a clear message for the second user.
No data is lost or duplicated.

---

Test Case Title: SF-10210.31 — Boundary (US-3, US-2 AC3, AC4): Reschedule or cancel of an unmatched appointment

Test Steps
1  Create an unmatched booking and confirm it is in the exception queue
2  Reschedule the booking in Calendly and wait for processing
3  Check the Event, the number of Events with that Calendly_Event_UUID__c and the exception queue
4  Cancel the booking in Calendly and wait for processing
5  Check Calendly_Status__c, the cancellation fields and the exception queue
6  Associate the cancelled record to the correct Contact as a specialist and check the Event

Expected
The reschedule updates the same Event in place with Rescheduled status, and no second Event or second exception entry is created.
The cancellation sets Cancelled with the cancellation details and the record is retained.
The behavior of the exception entry for a cancelled booking is recorded and confirmed with the PO.
Association of the cancelled record keeps the status and booking details unchanged.

---

Test Case Title: SF-10210.32 — Security (US-3): Exception queue access by role

Test Steps
1  Login as a specialist Retention team user and open the exception queue
2  Login as a Member Services supervisor and open the exception queue
3  Login as a Retention teammate who is not a specialist and open the exception queue
4  Login as a user outside Member Services
5  For each user, try to open an exception record, view the MemberID and email, and trigger the association action
6  Check the Field Level Security of the resolution stamp fields for each user

Expected
Specialists can open and work the exception queue.
The supervisor can see the queue and its records as designed.
Users who are not part of the specialist team or supervisors cannot work the records, and users outside Member Services cannot see them.
The resolution stamp cannot be edited manually.

---

Test Case Title: SF-10210.33 — Positive (US-4, AC1): Supervisor team view shows all upcoming appointments for today and this week

Test Steps
1  Create bookings for at least three different Retention teammates: two today, three later this week, one next week, and one cancelled
2  Login to the QA sandbox as a Member Services supervisor
3  Open the team appointment view
4  Check the appointments listed for today and for this week
5  Compare the list with the Events in the QA sandbox filtered by the same dates and teammates
6  Check that each row shows the teammate, member name and appointment time
7  Check that appointments outside the Retention team are not included
8  Refresh the view after adding a new booking and after a reschedule

Expected
The view shows all upcoming Retention appointments for today and this week across the team, and none from outside the team.
The list matches the Events found by direct search.
Cancelled and next-week appointments follow the view's design and are recorded.
The view updates after a new booking and after a reschedule.

---

Test Case Title: SF-10210.34 — Positive (US-4, AC2): Exception records visible in the team view with queue age

Test Steps
1  Create two unmatched bookings, one now and one ahead of time that can be aged (adjust test data in the QA sandbox if the tooling permits)
2  Login as a supervisor and open the team appointment view
3  Locate the unmatched records and read the queue age for each
4  Wait one hour (or a period agreed with the developer) and refresh the view
5  Associate one of the records to its Contact as a specialist
6  Refresh the team view

Expected
Unmatched records appear in the team view together with the queue age.
The queue age increases with time and matches the time since the exception record was created.
After association the record leaves the queue and is no longer shown with a queue age.
The unit of the age (minutes, hours, days) is recorded.

---

Test Case Title: SF-10210.35 — Positive (US-4, AC3): No-show status is set manually and shows in the team view

Test Steps
1  Book an appointment for test member "Test Contact 0001" with a start time in the past (use a test booking that can be moved to the past in the QA sandbox)
2  Login to the QA sandbox as a specialist Retention team user
3  Perform the manual precondition: attempt an outbound call to the test member and leave a voicemail with the Member Services callback number (process step, not system)
4  Open the Event, set Calendly_Status__c to No-show and save
5  Check the Event for any error message and for the saved status
6  Login as a supervisor, open the team view and find the Event
7  Run the retention funnel report and look for the Event under no-shows
8  Open an Event that is still Scheduled and set the status to Completed, then check the team view and report

Expected
The specialist can set No-show and Completed and the record saves with no error.
The No-show status is visible in the team view for the supervisor.
The Event is included in the retention funnel report as a no-show.
Whether Salesforce enforces the call and voicemail precondition is recorded.

---

Test Case Title: SF-10210.36 — Negative (US-4, AC4, US-1 AC3): No email from Salesforce on any create or update of a retention Event

Test Steps
1  Use a QA-controlled test mailbox as the member and teammate email (test.member@example.com)
2  Book an appointment and check the mailbox for any Salesforce email
3  Reschedule the booking and check the mailbox
4  Cancel a booking and check the mailbox
5  Login as a specialist and associate an unmatched Event to the Contact, then set the status to Completed on one Event and No-show on another
6  Edit the Event Subject, Description and Owner as a teammate
7  Check the test mailbox, the Event invite notification setting and the email log after each action

Expected
The member receives no invitation, confirmation or reminder email from Salesforce for any of these actions.
Only the Calendly emails are received.
The email log shows no Salesforce message sent to the member's address.

---

Test Case Title: SF-10210.37 — Reports (US-5, AC1): Retention funnel report shows the required measures

Test Steps
1  Prepare synthetic Events in the QA sandbox: 5 Scheduled, 2 Rescheduled, 2 Cancelled, 3 Completed and 2 No-show, with known account value retained for the Completed records (as the report defines it)
2  Login to the QA sandbox as the Product Owner
3  Run the retention funnel report
4  Check the values for appointments booked, show rate, cancellations, reschedules, save rate and account value retained
5  Recalculate each value from the test data
6  Filter the report by date range and by teammate
7  Change one Event status and rerun the report
8  Run the report as a user without access

Expected
The report shows all six measures and the values match the manual calculation.
Filters work and the report reflects the status change.
Rates are shown to the expected precision with no divide-by-zero error when there are no records.
A user without access cannot run the report.

---

Test Case Title: SF-10210.38 — Analytics (US-5, AC2): Funnel events are captured

Test Steps
1  Open the analytics platform and the way to view captured events for the member web test environment (agree with the developer)
2  Sign in as a test member and reach the retention step
3  Book an appointment, reschedule it and cancel it
4  Book another appointment, let a specialist mark it Completed after the appointment time, and in another case mark it No-show
5  Complete a closure with a specialist for one test member and start a closure but leave it without completing it for another
6  Check the captured events for each action
7  Reload the retention step page twice and check whether duplicate events are created
8  Check the content of each event for the data sent

Expected
Events are captured for retention step reached, appointment booked, rescheduled, cancelled, attended, no-show, closure completed and abandoned.
Each event is captured once per action with a timestamp.
The events contain no account balance and no data beyond what the analytics design allows.
Any event that is missing or has no clear trigger is recorded and raised.

---

Test Case Title: SF-10210.39 — Data integrity (US-5, AC3): Manual Completed and No-show are reportable and the status lifecycle holds

Test Steps
1  Book an appointment as test member "Test Contact 0001" and wait for the Event
2  Login as a specialist Retention team user and set Calendly_Status__c to Completed and save
3  Run the retention funnel report and check that the Event is counted as attended or completed
4  Book a second appointment and set it to No-show, then rerun the report
5  On the Completed Event, replay a Calendly reschedule or cancel notification for the same booking
6  Check Calendly_Status__c afterwards
7  Change a No-show Event back to Scheduled and then to Completed and check for errors
8  Check the Calendly_Status__c picklist for the values available to users

Expected
Manually set Completed and No-show are saved and appear in the report.
The status picklist shows Scheduled, Rescheduled, Cancelled, Completed and No-show.
The behavior after a later Calendly notification on a Completed Event is recorded. A manual outcome should not be overwritten silently. Raise the actual result with the PO.
Status changes made manually produce no error and no duplicate Event.

---

Test Case Title: SF-10210.40 — Flow/Automation (US-5, AC4): Daily reconciliation detects Calendly and Salesforce discrepancies

Test Steps
1  Confirm with the developer that the reconciliation job is scheduled daily and check the schedule in Setup > Scheduled Jobs (or the middleware scheduler)
2  Make sure Calendly and Salesforce are in sync for a set of test bookings and run the job
3  Check the run result and any report
4  Create discrepancies: a Calendly booking with no Salesforce Event (block the notification), an Event with no Calendly booking (create one with a made-up Calendly_Event_UUID__c), and a booking whose date differs from its Event
5  Run the job again (or wait for the next schedule)
6  Check the discrepancy report or alert for the three cases
7  Check that the discrepancies are reported with the information needed to investigate (identifier, type of mismatch)
8  Check that the job does not create or delete Events on its own

Expected
The job runs on the daily cadence.
With synced data it reports no discrepancy.
Each of the three discrepancies is detected and reported for investigation.
The report contains the identifier and type of each mismatch.
The job reports only. It does not change or delete records (the Requirements say discrepancies are detected and reported).
