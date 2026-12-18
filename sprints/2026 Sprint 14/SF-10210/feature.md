# SF-10210 — Calendly Integration for HSA Retention Team - Build/QA/UAT/GO Live - Emergency Deploy on 12/15/26

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10210 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | In Progress |
| POD | POD Team 1 (World Class Service, Servicing & Ops) |
| QA owner | Veera Kancharla |
| Dev owner | Vasavi Nimmalla |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-10210 |

## Requirements

<!-- One block per linked requirement. If there are none, write "None linked." -->

### SF-10210-1 — US-1: Member self-schedules appointment via Calendly on retention step page

**User Story**

As a member with a high-balance HSA, I want to pick an appointment time that works for me so that I can move forward rather than waiting for a callback.

**Acceptance Criteria**

1. Given I reach the retention step, when the page loads, then I see "Schedule an appointment," a phone number (866-346-5800), and a "Keep my HSA open" exit. No callback option is present.
2. Given I select "Schedule an appointment," when Calendly opens, then my name and email are pre-filled; MemberID is not visible in the URL or on the page; only M–F 7 AM–7 PM MT slots are shown in my local time zone.
3. Given I confirm a booking, when confirmation is complete, then I receive a Calendly confirmation email and no email from Salesforce.
4. Given Calendly is unavailable, when I reach the retention step, then I see only the phone option and am directed to call the specialist line.
5. Given I already have an open retention appointment, when I return to the retention step page, then I see my existing appointment with manage and reschedule links — not a new booking option.

**BRD Requirements covered:** 1, 2, 3, 4, 5, 6, 7, 8, 10, 11, 12, 13

### SF-10210-2 — US-2: Salesforce Event record created and maintained from Calendly booking lifecycle

**User Story**

As a Member Services Retention teammate, I want scheduled appointments to appear in Salesforce against the member Contact record so that I can prepare before the call rather than gather information cold.

**Acceptance Criteria**

1. Given a member confirms a booking, when Salesforce processes the Calendly event, then a meeting record is created: owned by the hosting teammate, linked to the member Contact via MemberID, stamped with the Calendly UUID, Calendly\_Status\_\_c = Scheduled.
2. Given the same booking notification arrives more than once, when Salesforce processes it, then exactly one Event record exists (UUID-based upsert on Calendly\_Event\_UUID\_\_c).
3. Given a member reschedules in Calendly, when Salesforce processes the event, then the existing Event is updated in place with new date/time/host; Calendly\_Status\_\_c = Rescheduled; no new record created.
4. Given a member cancels in Calendly, when Salesforce processes the event, then Event Calendly\_Status\_\_c = Cancelled with Cancellation\_Timestamp\_\_c, Cancellation\_Actor\_\_c, and Cancellation\_Reason\_\_c populated; record is not deleted.
5. Given I open my Salesforce day or week appointment view, then I see my appointments with member name, Contact link, and appointment time.
6. Given a member calls to reschedule, when I open the Event record, then the Calendly management link (Calendly\_Reschedule\_URL\_\_c) is present and functional.

**BRD Requirements covered:** 14, 15, 16, 17, 18, 19, 20, 21, 22, 31, 32, 34

### SF-10210-3 — US-3: Exception queue and Contact association for unmatched appointments

**User Story**

As a specialist handling an unmatched appointment, I want a clear procedure for finding the right Contact and attaching the meeting so that the record is correct before I speak with the member.

**Acceptance Criteria**

1. Given a MemberID cannot be resolved to a Salesforce Contact, when Calendly notifies Salesforce, then the member booking succeeds and the member receives their Calendly confirmation email unaffected.
2. Given an unmatched booking, when the exception record is created, then it contains MemberID, name, email, appointment details, failure reason, and timestamp; an alert fires to the specialist Retention team.
3. Given I follow the documented search procedure (MemberID first, then email, then last name + secondary identifier), then I can identify the correct Contact without leaving Salesforce.
4. Given I select the correct Contact, when I trigger the association action, then the existing Event is linked to that Contact without creating a duplicate or changing booking details or owner.
5. Given I complete the association, when I save, then the record is stamped with my name and a timestamp and removed from the exception queue.
6. Given search returns multiple candidate Contacts or no Contact, when I work the exception, then the documented job aid tells me how to proceed; I do not create a new Contact from the Calendly payload.

**BRD Requirements covered:** 24, 25, 26, 27, 28, 29, 30

### SF-10210-4 — US-4: Supervisor team appointment view with exception queue visibility and no-show handling

**User Story**

As a Member Services supervisor, I want a view of all upcoming retention appointments across the team so that I can confirm coverage and follow up on no-shows.

**Acceptance Criteria**

1. Given I open the team appointment view in Salesforce, then I see all upcoming appointments across the Retention team for today and this week.
2. Given unmatched records are in the exception queue, then they are visible in the team view with queue age shown.
3. Given a specialist sets an Event status to No-show after attempting an outbound call and leaving a voicemail at the MS callback number, then that status is visible in the team view and included in retention funnel reports.
4. Given Salesforce processes any create or update for a retention Event, then no email is sent to the member from Salesforce.

**BRD Requirements covered:** 18, 19, 35, 38

### SF-10210-5 — US-5: Retention funnel reporting, analytics instrumentation, and reconciliation

**User Story**

As a Product Owner, I want appointment and outcome data captured in Salesforce so that I can measure whether the retention conversation is working.

**Acceptance Criteria**

1. Given reporting needs, when I run the retention funnel report, then I can see appointments booked, show rate, cancellations, reschedules, save rate, and account value retained.
2. Given analytics instrumentation is in place, then the following funnel events are captured: retention step reached, appointment booked, rescheduled, cancelled, attended, no-show, closure completed, abandoned.
3. Given a teammate manually sets an Event status to Completed or No-show, then that outcome is reportable in Salesforce.
4. Given the reconciliation job runs on its scheduled cadence (daily), then any discrepancy between Calendly appointments and Salesforce Events is detected and reported for investigation.

**BRD Requirements covered:** 33, 36, 37, 39

## Description / Business Requirement

<!-- Context only when Requirements exist. This is the test source only when "Requirements" above says "None linked." -->

## Business Requirements

_For Product Owners → Solution Architects handoff_

| Story / Epic Title                                         | HSA Closure Request — Member Services Retention Appointment Scheduling (Calendly / Salesforce Integration)                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Story ID                                                   | [SF-10170](https://healthequity.aha.io/records/SF-10170?reference-class=Feature&visible-fields=icon%2Cref%2Cname%2Cstatus)                                                                                                                                                                                                                                                                                                                                                                                                                           |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Business Area                                              | Member Services — Retention; Digital Member Experience (HSA account servicing)                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Business SME                                               | Lauren Godfrey                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Product Owner                                              | Robyn Brand                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Date                                                       | September 15, 2026                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Target Release / Sprint                                    | October 2026, by end of month. Aligns to 2026 Sprint 12 (10/12/2026 – 10/30/2026).                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Is AI-centric solution approved?                           | No — no AI/ML components in scope for this story                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Platform(s)                                                | Authenticated member web (HSA closure flow); Salesforce; Calendly (third-party SaaS)                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Dependencies on other projects, features or business teams | Initial launch of the HSA closure request page (callback version), owned by Aaron Jenson — determines who reaches the retention step and sees the scheduling option. Upon Calendly setup completion, provide the Calendly event URL to Aaron Jenson (portal PO) to update the link on that page. Salesforce platform team (Event object fields, permissions, views, queue); Member Services Retention team — provision of the teammate list and Calendly host calendars; Information Security and Vendor Management review of the Calendly data flow. |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

* * *

## 1. Business Context

### Problem statement

HealthEquity currently allows members to close an HSA through a self-service digital flow with no differentiated handling based on account value. High-balance accounts represent a disproportionate share of assets under administration, and closures in this segment are frequently driven by causes a Member Services teammate can resolve, such as a misunderstanding of fees after leaving an employer, an unawareness of investment or transfer options, or a belief that the account must be closed when coverage ends. Today those closures complete without any opportunity to have that conversation, and the asset outflow is unrecoverable once the distribution is processed.

The new HSA closure request page introduces a retention step for high-value accounts: the member must speak with a Member Services specialist to complete the closure. The portal page determines who reaches that step. Its initial launch offers a callback request and a phone number. This story delivers the next increment — self-scheduling through Calendly, with the resulting appointments flowing automatically into Salesforce so that the specialist team can work them like any other member interaction.

Self-scheduling matters because the callback-only model puts the burden of connecting on Member Services and gives the member no control over timing. A member who is already deciding to leave is unlikely to wait through phone tag. Letting them choose a slot raises the odds the conversation actually happens, and pushing the appointment into Salesforce means the teammate arrives prepared rather than cold.

**Scope note:** this feature owns full Calendly configuration (event type, pooled availability, hidden pre-fill, out-of-the-box emails) and all Salesforce / integration work. Once Calendly is configured, the event URL is handed to Aaron Jenson (portal PO) to replace the callback link on the closure request page.

### Business objective / success metric

**Objective:** make the required retention conversation easy to schedule and reliably tracked, so that more of the high-value closure requests result in a completed conversation and more of those conversations retain the account.

Proposed measures (targets to be set with Member Services):

- **Primary:** account value retained — dollars that remain under administration following a retention appointment.
- **Save rate** — percentage of members who keep the HSA open after the appointment.
- **Booking rate** — percentage of members reaching the retention step who schedule an appointment.
- **Show rate** — percentage of scheduled appointments attended, and reduction in phone tag versus the callback baseline.
- **Operational** — percentage of appointments landing in Salesforce correctly matched to a Contact on the first attempt, and exception queue age.
- **Guardrail** — closure-flow abandonment, complaint and escalation volume, and inbound call volume related to appointment management.

### Requesting stakeholders / sponsor

Executive sponsor: Wes Griffith. Requested by Member Services Retention leadership in partnership with Digital Member Experience. Lauren Godfrey is the business SME for requirements; Robyn Brand is the Product Owner.

### Priority / urgency

Internal efficiency and asset retention. No regulatory deadline. The sequencing constraint is the initial launch of the HSA closure request page: this story replaces the callback control on a page that will already be live, so the longer the gap, the longer Member Services carries the manual callback load.

* * *

## 2. Users & Use Case

### Primary users of this feature

- **Member** — an authenticated HSA account holder whom the portal page has placed in the retention step.
- **Member Services Retention teammate** — conducts the appointment and works the record in Salesforce.
- **Member Services supervisor** — monitors coverage, the exception queue, and outcomes.
- **Specialist working the exception queue** — the same Retention team locates the member’s Contact and associates the meeting record when automatic matching fails.

### User stories

- As a member with a high-balance HSA, I want to pick an appointment time that works for me, so that I can get the conversation over with and move forward rather than waiting for a callback.
- As a Member Services Retention teammate, I want scheduled appointments to appear in Salesforce against the member’s Contact record, so that I can prepare rather than spend the call gathering information.
- As a specialist handling an unmatched appointment, I want a clear procedure for finding the right Contact and attaching the meeting to it, so that the record is correct before I speak with the member.
- As a Member Services supervisor, I want a view of all upcoming retention appointments for the day and week, so that I can confirm coverage and follow up on no-shows.
- As a Product Owner, I want appointment and outcome data captured in Salesforce, so that we can measure whether the retention conversation is working.

### Current-state workflow

At initial launch, a member who reaches the retention step can either request a callback or call Member Services directly. There is no self-scheduling, no appointment record, and no automated link between the request and Salesforce. Member Services works callbacks manually and the specialist has no advance context on the member or the reason for closure. Prior to the closure page release, high-value closures completed self-service with no retention touchpoint at all.

### Desired future-state workflow

1. The member signs in and initiates an HSA closure request. Because the flow is authenticated, MemberID is known to the page.
2. The portal page determines whether the retention step applies and, if so, displays the scheduling option. That determination is upstream of this story.
3. The member reaches the retention step, which explains that a Member Services expert will complete the closure with them and offers ways to connect.
4. The member selects “Schedule an appointment” and the Calendly scheduler opens with their name and email pre-filled and MemberID carried as a hidden field. Alternatively they call the number shown, or exit by choosing to keep the HSA open.
5. The member selects a time from the pooled availability of the pre-defined Retention teammates and confirms.
6. Calendly sends the confirmation and subsequent reminders to the member. Salesforce sends nothing.
7. Calendly notifies Salesforce, which creates a meeting record owned by the hosting teammate and related to the Contact matched on MemberID.
8. If MemberID cannot be matched, the appointment still stands and the record goes to the exception queue worked by the specialist team. The specialist follows the documented search procedure, identifies the Contact, and associates the meeting record to it before the appointment occurs.
9. The teammate sees the appointment in their day or week view in Salesforce, with member context attached.
10. If the member reschedules or cancels in Calendly, the same Salesforce record is updated in place. Cancelled appointments are retained with status and reason, not deleted.
11. If the member calls Member Services to reschedule, the teammate updates the appointment via the Calendly management link stored on the record. (Salesforce write-back is a fast follow — Requirement 23.)
12. The appointment occurs. The specialist records the outcome, and the member either keeps the account open or the specialist completes the closure on their behalf.
13. If the member does not attend, the specialist calls out, leaves a voicemail with the Member Services callback number, and sets the meeting to No-show.

### Frequency & volume

Still to be provided by the business (OQ-1). Required inputs: the monthly count of members reaching the retention step, seasonality (closures cluster around coverage changes and year-end), and the resulting appointment demand measured against specialist team capacity in the stated business hours. Because the retention step is a hard gate, available capacity directly determines how long a member waits to close their account, which makes the capacity question a member-experience and complaint-risk question, not just a staffing one.

* * *

## 3. Functional Requirements

### A. Scheduling experience on the retention step page
| #  | Requirement                                                                                                                                                                | Priority | Notes                                                                                                                                                                                                                    |
|----|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1  | The retention step page presents a Calendly scheduling entry point labeled “Schedule an appointment,” replacing the “Request a callback” control used at initial launch.   | Must     | Phased delivery: the approved mock reflects the pre-Calendly launch. This story delivers the replacement. The Calendly event URL is provided to Aaron Jenson (portal PO) to update the link on the closure request page. |
| 2  | At cutover the callback request control and its supporting process are retired. Scheduling and the published phone number become the only two ways to connect.             | Must     | Confirm with Member Services that any in-flight callback requests are worked before the control is removed.                                                                                                              |
| 3  | The Calendly scheduler opens with member name and email pre-filled so the member does not re-enter them.                                                                   | Must     | Member is already authenticated; these values are available to the page.                                                                                                                                                 |
| 4  | MemberID is passed to Calendly as a hidden pre-fill field so that it is stored on the Calendly invitee record. It is not rendered as a visible or shareable URL parameter. | Must     | MemberID is the match key for the Salesforce Contact. The requirement governs how it is transmitted, not whether it is used.                                                                                             |
| 5  | MemberID is returned to HealthEquity in every Calendly event payload for the appointment — created, rescheduled, and cancelled.                                            | Must     | Without this on every event, reschedules and cancellations cannot be matched back to the member.                                                                                                                         |
| 6  | No account balance, dollar amount, or health information is transmitted to Calendly. Member data sent is limited to name, email, and MemberID.                             | Must     | Limits the vendor data footprint to what scheduling and matching require.                                                                                                                                                |
| 7  | Calendly availability is limited to Retention team working hours and displays times in the member’s local time zone.                                                       | Must     | Current stated hours: Monday–Friday, 7 AM–7 PM MT.                                                                                                                                                                       |
| 8  | Appointments are offered across the pre-defined list of Member Services Retention teammates configured as Calendly hosts, using pooled or round-robin availability.        | Must     | The business provides the teammate list for Calendly setup. No skills-based or value-based assignment logic is in scope.                                                                                                 |
| 9  | A business administrator can add or remove teammates from the host list without a code change or release.                                                                  | Should   | Retention team composition will change.                                                                                                                                                                                  |
| 10 | The page retains the existing “Call us now” phone option and the “Keep my HSA open” exit path.                                                                             | Must     | Per approved design. The phone option also serves as the degraded-state path: if Calendly is unavailable, the member is directed to call the specialist line and scheduling is not available until service is restored.  |
| 11 | Page copy states plainly that the closure is completed with a Member Services teammate, so the member understands the appointment or call is required.                     | Must     | Sets expectations for the hard gate and reduces complaint and abandonment risk.                                                                                                                                          |
| 12 | The page and the embedded or linked scheduler meet WCAG 2.1 AA.                                                                                                            | Must     | Validate the Calendly widget specifically; third-party embeds are a common gap.                                                                                                                                          |
| 13 | If the member already has an open retention appointment, the page shows the existing appointment with manage and reschedule links instead of offering a new booking.       | Should   | Prevents duplicate appointments and duplicate Salesforce records.                                                                                                                                                        |

### B. Salesforce record creation
| #  | Requirement                                                                                                                | Priority | Notes                                                                                                                              |
|----|----------------------------------------------------------------------------------------------------------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------|
| 14 | When an appointment is booked in Calendly, a corresponding meeting record is created in Salesforce automatically.          | Must     | Event-driven via Calendly webhook or the native Calendly–Salesforce integration.                                                   |
| 15 | The Salesforce meeting record is owned by the hosting Member Services teammate and related to the member’s Contact record. | Must     | Requires a maintained mapping from Calendly host to Salesforce User.                                                               |
| 16 | The Calendly event identifier is stored on the Salesforce record as a unique external identifier.                          | Must     | Idempotency key; prevents duplicates on webhook retries.                                                                           |
| 17 | Field mapping follows the mapping table in Section 5.                                                                      | Must     | Extend or correct during solution design.                                                                                          |
| 18 | Salesforce does not send any invitation, confirmation, or reminder email to the member for these records.                  | Must     | Suppress event notification on create and update.                                                                                  |
| 19 | All member-facing confirmation and reminder communications for the appointment are sent by Calendly.                       | Must     | Single sender avoids duplicate and conflicting messages. Out-of-the-box Calendly email configuration is used; no custom templates. |

### C. Reschedule and cancellation
| #  | Requirement                                                                                                                                                     | Priority | Notes                                                                                                                      |
|----|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|----------------------------------------------------------------------------------------------------------------------------|
| 20 | When a member reschedules in Calendly, the existing Salesforce meeting record is updated in place with the new date, time, and host.                            | Must     | No new record; no orphaned original.                                                                                       |
| 21 | When a member cancels in Calendly, the Salesforce record is retained with a Cancelled status, cancellation timestamp, actor, and any reason captured.           | Must     | Cancellations are retention signal; do not delete.                                                                         |
| 22 | The meeting record supports a defined status lifecycle: Scheduled, Rescheduled, Cancelled, Completed, No-show.                                                  | Must     | Completed and No-show are set by the teammate or by follow-up automation.                                                  |
| 23 | A Member Services teammate can reschedule or cancel the appointment from within Salesforce, and that change writes back to Calendly on the same meeting record. | Could    | Fast follow; not in the initial release. Until delivered, teammates use the Calendly management link stored on the record. |

### D. Exception handling — MemberID cannot be matched to a Contact
| #  | Requirement                                                                                                                                                                                                                                                               | Priority | Notes                                                                                                                                                                                                                                            |
|----|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 24 | If MemberID cannot be resolved to a Salesforce Contact, the appointment is still created in Calendly and the member still receives confirmation. The member is never blocked or shown an error.                                                                           | Must     | Member experience must not depend on back-office matching.                                                                                                                                                                                       |
| 25 | Unmatched appointments are written to an exception queue in Salesforce, worked by the specialist Retention team, with the full inbound payload (MemberID, name, email, appointment details), timestamp, and failure reason.                                               | Must     | The record must carry everything the specialist needs to identify the member without leaving Salesforce.                                                                                                                                         |
| 26 | A documented procedure tells the specialist how to locate the member’s Contact: search on MemberID first, then email address, then last name combined with a second identifier. The procedure also states what to do when the search returns multiple candidate Contacts. | Must     | Deliverable is a job aid, referenced in Section 9. Search order matters — name-only matching on a duplicate-prone dataset is how the wrong member gets associated.                                                                               |
| 27 | The exception record provides a single action to associate the meeting to a selected Contact. The association sets the relationship on the existing record without recreating it and without altering the booking details or owner.                                       | Must     | Keeps the original booking audit trail intact.                                                                                                                                                                                                   |
| 28 | Each resolution is stamped with the resolving specialist and a timestamp, and the record is removed from the exception queue.                                                                                                                                             | Should   | Needed to show the queue was worked and by whom.                                                                                                                                                                                                 |
| 29 | Specialists do not create a Salesforce Contact from the Calendly payload. Every authenticated member has an existing Contact, so an unmatched MemberID is escalated as a suspected data or integration defect for investigation.                                          | Must     | Per Member Services, a missing Contact is not a valid scenario. An unmatched record signals a defect — a MemberID format or mapping issue, a stale sync, or a payload problem — and should be investigated, not papered over with a new Contact. |
| 30 | Exception records are worked before the appointment start time, within a service level agreed with Member Services.                                                                                                                                                       | Should   | The specialist needs the Contact attached before the conversation, not after. SLA is a Member Services process decision, not a build requirement.                                                                                                |
| 31 | Inbound Calendly webhook payloads are signature-verified before processing.                                                                                                                                                                                               | Must     | Reject unsigned or replayed payloads.                                                                                                                                                                                                            |
| 32 | Webhook processing retries with backoff on transient failure and routes exhausted attempts to a dead-letter queue with alerting.                                                                                                                                          | Must     | Silent integration failures would strand appointments outside Salesforce.                                                                                                                                                                        |
| 33 | A scheduled reconciliation job compares Calendly appointments to Salesforce records and reports discrepancies.                                                                                                                                                            | Should   | Daily is a reasonable starting cadence.                                                                                                                                                                                                          |

### E. Views and reporting
| #  | Requirement                                                                                                                                                | Priority | Notes                                                                                                                      |
|----|------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|----------------------------------------------------------------------------------------------------------------------------|
| 34 | A Member Services teammate can see all of their own upcoming appointments for the current day and the current week in Salesforce.                          | Must     | Delivered as a list view, calendar view, or dashboard component.                                                           |
| 35 | The specialist team and their supervisor can see upcoming appointments across the team, including unassigned records and the exception queue with its age. | Must     | Required for coverage, exception service levels, and no-show follow-up. The specialist team works its own exception queue. |
| 36 | Reporting is available on appointments booked, show rate, cancellations, reschedules, save rate, and account value retained.                               | Should   | Supports the success metrics in Section 1.                                                                                 |

### F. Completing the closure and no-show handling
| #  | Requirement                                                                                                                                                                                                | Priority | Notes                                                                                    |
|----|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|------------------------------------------------------------------------------------------|
| 37 | A member who has entered the retention step cannot complete the HSA closure self-service. The closure is completed by Member Services following the conversation.                                          | Must     | Hard gate, cleared with Compliance.                                                      |
| 38 | When a member does not attend a scheduled appointment, the specialist attempts an outbound call, leaves a voicemail with the Member Services callback number, and then sets the meeting status to No-show. | Must     | Manual process performed by the specialist. Automated no-show detection is not in scope. |
| 39 | Member actions in this flow (retention step reached, appointment booked, rescheduled, cancelled, appointment attended, no-show, closure completed or abandoned) are captured for analytics.                | Should   | Needed to measure drop-off, show rate, and save rate.                                    |

### Business rules / logic

- Entry into the retention step is determined by the portal page and is upstream of this story. The scheduling option is shown only to members the page has already identified.
- All closure reasons are in scope. No reason is excluded from the retention step.
- **Hard gate:** a member in the retention step cannot complete the closure self-service. Closure is completed by Member Services. This has been cleared with Compliance.
- MemberID is the primary key for matching the appointment to a Salesforce Contact. Email is a secondary fallback; name alone is never sufficient.
- One open retention appointment per member per closure request. Booking a second while one is active is prevented; rescheduling the existing one is the supported path.
- Calendly is the sole sender of member-facing appointment communications, using out-of-the-box configuration.
- A failure to match MemberID to a Contact never blocks or degrades the member’s booking.
- Cancelled appointments are retained as records with a Cancelled status; they are not deleted.
- Appointment availability is drawn only from the pre-defined list of Retention teammates and constrained to their working hours, currently Monday through Friday, 7 AM to 7 PM Mountain Time.
- **Degraded state:** if Calendly is unavailable, the member is directed to call the specialist line. Online scheduling is not available during a Calendly outage; no other fallback scheduling mechanism is built.

### Inputs required

- Arrival of an identified member on the retention step page, as determined by the portal page.
- MemberID, available from the authenticated session.
- The business-provided list of Retention teammates, and their availability and host calendars in Calendly.
- Calendly event notifications for created, rescheduled, and cancelled appointments, each carrying MemberID.

### Outputs / deliverables

- Configured Calendly event type with pooled availability, hidden MemberID pre-fill, and out-of-the-box member emails. Calendly event URL provided to Aaron Jenson (portal PO) for placement on the closure request page.
- A Salesforce meeting record owned by the hosting teammate and related to the member Contact, updated in place on reschedule and cancellation.
- Day and week appointment views for teammates, and a team-level view plus exception queue for supervisors.
- Exception records for unmatched appointments, with alerting, and a documented resolution procedure.
- Reporting on booking, show, cancellation, save rate, and account value retained.
- An audit log of appointment lifecycle events, including no-show dispositions.

* * *

## 4. Data Considerations

Reminder: this document describes data at the field and category level only. No real member data, account numbers, or identifiers are included. Any examples shown are synthetic placeholders such as MBR-XXXXXX.

### Data elements involved

- MemberID, passed from the authenticated session to Calendly as a hidden field and returned in event payloads as the Contact match key.
- Member name and email address, used for the appointment, the confirmation, and fallback matching.
- Appointment metadata: event identifier, date and time, duration, host, status, join details, cancellation reason, timestamps.
- Salesforce relationship data: owning User, related Contact, exception resolution actor and timestamp, no-show disposition.

### Data sensitivity

**Yes — flag for Information Security and Compliance review.** This feature transmits personally identifiable information (name, email, MemberID) to a third-party SaaS vendor by design.

MemberID is the only reliable unique identifier available behind login and is required to match the appointment to a Salesforce Contact, so its use is in scope and intentional. Review should focus on the transmission mechanism (a hidden pre-fill field rather than a visible URL parameter, so the identifier is not left in browser history, referrer headers, or shared links), Calendly’s data retention and subprocessor posture, and whether the existing vendor agreement covers this use. Account balance, claims, diagnoses, and provider data are not sent to the vendor, and account value is not evaluated within this story at all.

### Data sources / systems of record

- **HSA closure portal page** — determines retention step eligibility; upstream of this story.
- **Salesforce** — system of record for the member Contact, the meeting record, and appointment outcomes.
- **Calendly** — system of record for availability, the booking itself, and member-facing appointment communications.
- **Member web platform** — authentication, session context, MemberID, and the retention step page.

### Retention / reporting needs

No new tax reporting obligation is created by this story. Account closure itself produces a distribution that flows into existing 1099-SA reporting, but that processing is unchanged and out of scope here. Appointment and outcome records follow the same retention schedule as the Salesforce Case object. Cancelled appointments are retained rather than purged, per Requirement 21.

* * *

## 5. Integration & Dependencies

### Upstream / downstream systems affected

- **HSA closure portal page (Aaron Jenson, PO)** — upstream dependency; determines who reaches the retention step. Upon Calendly configuration, this story provides the event URL to Aaron Jenson for placement on the page.
- **Calendly** — full event type configuration owned by this story: pooled availability across the pre-defined host list, hidden MemberID pre-fill, out-of-the-box email configuration, and outbound event notifications to Salesforce.
- **Salesforce** — standard Event object plus custom fields, host-to-user mapping, Contact matching, exception queue, notification suppression, list and calendar views, reporting. Full Salesforce and integration work is owned by this story.
- **Integration middleware or the native Calendly connector** — signature verification, retry, dead-letter handling, reconciliation.
- **Analytics platform** — event capture for the funnel from closure request through outcome.

### Calendly to Salesforce field mapping (draft for architect refinement)

The meeting is held on the standard Salesforce Event (meeting) object. Standard Event carries owner, related Contact, subject, times, location, and description natively; the Calendly event identifier, MemberID, status, management URLs, and cancellation details require custom fields on Event.

| Calendly element                      | Salesforce destination                                  | Notes                                                                       |
|---------------------------------------|---------------------------------------------------------|-----------------------------------------------------------------------------|
| Event identifier (UUID)               | Custom external ID field on Event                       | Unique, indexed; idempotency key (Requirement 16)                           |
| MemberID (hidden pre-fill field)      | Custom member identifier field on Event                 | Primary match key for WhoId resolution; format e.g. MBR-XXXXXX              |
| Event start / end date-time           | StartDateTime / EndDateTime                             | Store in UTC; display in user time zone                                     |
| Host (Calendly user)                  | OwnerId (Salesforce User)                               | Requires host-to-user mapping for the pre-defined teammate list             |
| Invitee name and email                | WhoId (Contact); email retained as fallback match value | Email used only if MemberID match fails                                     |
| Event type name                       | Subject                                                 | e.g. “HSA closure consultation”                                             |
| Join / location details               | Location                                                | Phone or video link as configured                                           |
| Cancel and reschedule URLs            | Custom URL fields on Event                              | Specialist reschedule path until Requirement 23 is delivered                |
| Status (active / cancelled)           | Custom status picklist on Event                         | Standard Event has no status field; maps to the lifecycle in Requirement 22 |
| Cancellation reason, actor, timestamp | Custom cancellation fields on Event                     | Retained per Requirement 21                                                 |

### Known dependencies

- Initial launch of the HSA closure request page (Aaron Jenson, PO). This story cannot ship before it. Upon Calendly setup, this story delivers the event URL to Aaron Jenson for the page link update.
- Salesforce platform team capacity for object, permission, view, queue, and notification changes.
- Calendly subscription tier supporting webhooks, hidden pre-fill fields, and the Salesforce integration, plus licensed host seats for every teammate on the list (OQ-2).
- Provision of the Retention teammate list by Member Services, and setup of their Calendly host calendars and working hours.
- Vendor Management and Information Security review of the Calendly data flow, specifically the transmission of MemberID.
- Publication of the exception resolution job aid and training for whoever works the queue.

### Third-party / vendor involvement

Calendly is the only external system in scope. It handles scheduling, availability, and all member-facing appointment communications, and it initiates the notifications that drive Salesforce record creation and updates. Because the retention step is a hard gate, a vendor outage blocks members from progressing their closure request. The defined degraded state is that the member is directed to call the specialist line; no alternative scheduling mechanism is built. The phone option on the page serves as the permanent fallback.

* * *

## 6. Business Acceptance Criteria

- **Given** a member the portal page has placed in the retention step, **when** the page loads, **then** they see “Schedule an appointment,” the phone option, and the option to keep the HSA open, and the copy states the closure is completed with a specialist.
- **Given** the scheduling option is live, **when** a member reaches the retention step, **then** no callback request control is presented.
- **Given** a member in the retention step, **when** they open the scheduler, **then** their name and email are pre-filled, MemberID is carried as a hidden field, and no account balance is transmitted.
- **Given** the scheduler is open, **when** the member views available times, **then** only the working hours of the pre-defined Retention teammates are offered, displayed in the member’s local time zone.
- **Given** a member confirms an appointment, **when** the booking completes, **then** they receive a confirmation email from Calendly and no email from Salesforce.
- **Given** a member confirms an appointment, **when** Salesforce processes the notification, **then** a meeting record is created, owned by the hosting teammate, related to the Contact matched on MemberID, and stamped with the Calendly event identifier.
- **Given** the same booking notification is delivered more than once, **when** Salesforce processes it, **then** exactly one meeting record exists.
- **Given** a booked appointment, **when** the member reschedules in Calendly, **then** the existing Salesforce record reflects the new date, time, and host, and no additional record is created.
- **Given** a booked appointment, **when** the member cancels in Calendly, **then** the Salesforce record is retained with a Cancelled status, the cancellation timestamp, and any reason provided.
- **Given** a member whose MemberID cannot be matched to a Salesforce Contact, **when** they book an appointment, **then** the booking succeeds, the confirmation is sent, and an exception record carrying MemberID, name, email, and appointment details is placed in the queue with an alert.
- **Given** an exception record, **when** a teammate follows the documented search procedure and selects the correct Contact, **then** the existing meeting record is associated to that Contact without creating a duplicate, without altering the booking details or owner, and the resolution is stamped with the teammate and timestamp.
- **Given** an exception record where the search returns multiple candidate Contacts or none, **when** the teammate works it, **then** the job aid tells them how to proceed and they are not left to create a Contact from the vendor payload on their own judgement.
- **Given** a Member Services teammate with appointments scheduled, **when** they open their appointments view in Salesforce, **then** they see their own appointments for today and for the current week with member context attached.
- **Given** a supervisor, **when** they open the team view, **then** they see upcoming appointments across the Retention team plus the exception queue and its age.
- **Given** a member who calls Member Services to reschedule, **when** the teammate opens the meeting record, **then** the Calendly management link is available for the teammate to reschedule on behalf of the member.
- **Given** a member in the retention step, **when** they attempt to finish the closure without speaking to Member Services, **then** self-service completion is not available and they are directed to schedule an appointment or call.
- **Given** a scheduled appointment the member does not attend, **when** the specialist has attempted an outbound call and left a voicemail with the callback number, **then** they can set the meeting status to No-show and that disposition is reportable.
- **Given** Calendly is unavailable, **when** a member reaches the retention step, **then** the page presents the phone option and the member is directed to call the specialist line.

* * *

## 7. Scope Boundaries

### In scope

- Full Calendly event type configuration: pooled availability across the business-provided teammate list, hidden pre-fill of MemberID, out-of-the-box member-facing emails. Delivery of the Calendly event URL to Aaron Jenson (portal PO) for the page link update.
- Full Salesforce and integration work: automated meeting record creation, reschedule and cancellation sync, notification suppression, exception queue, Contact matching, views, and reporting.
- Retirement of the callback request control and its supporting process.
- Exception queue, Contact search and association procedure, and the supporting job aid.
- Manual no-show disposition on the meeting record.
- Reporting and analytics instrumentation for the retention funnel.

### Out of scope

- Reschedule and cancellation initiated in Salesforce with write-back to Calendly. Fast follow (Requirement 23); not in the initial release.
- Any self-service path for a member in the retention step to complete the closure without Member Services. The hard gate is intentional and cleared with Compliance.
- Account value evaluation and the decision about who enters the retention step. Upstream of this story.
- The account closure and distribution processing itself, including tax reporting. Unchanged by this story.
- Skills-based, value-based, or geography-based assignment of appointments to specific teammates. Availability is pooled across the provided list.
- Retention scripting, talking points, offers, or incentives used during the appointment. Business process, not system scope.
- Any change to the closure experience for members the portal page does not place in the retention step.
- Non-HSA products: FSA, HRA, COBRA, and commuter closures.
- Exclusions by closure reason. All reasons go through the retention step.
- Unauthenticated closure requests, and closure requests taken by phone or paper form.
- Outbound win-back campaigns for closures already completed.
- Automated no-show detection, automated follow-up email, or dialer integration. No-show handling is manual per Requirement 38.
- Custom Calendly email templates. Out-of-the-box Calendly configuration is used.
- Naming a Compliance reviewer of record for the hard gate. The overall closure process review sits with Member Services leadership and is tracked as part of Aaron Jenson’s portal page work.
- Exception queue SLA. The SLA for working exception records before appointment start is a Member Services process decision, not a build requirement.

* * *

## 8. Assumptions & Open Questions

### Decisions already made

- The retention step is a hard gate. A member who reaches it contacts HealthEquity to close the account; there is no self-service completion path. Cleared with Compliance. The named reviewer for the overall closure process is tracked in Aaron Jenson’s portal page work, not here.
- Member-facing appointment communications come from Calendly using out-of-the-box configuration. No custom templates; no Marketing approval cycle.
- The specialist team is pre-defined. Member Services will provide the list of teammate names for Calendly setup; no routing logic is being built.
- Entry into the retention step is determined by the HSA closure portal page, not by this story.
- All closure reasons go through the retention step. There are no exclusions by reason.
- The meeting is held on the standard Salesforce Event object. Retention follows the same schedule as the Salesforce Case object.
- The callback option retires when scheduling goes live.
- No-show handling is manual: outbound call, voicemail with the callback number, then set the meeting to No-show.
- The exception queue is worked by the specialist Retention team.
- A Salesforce Contact always exists for an authenticated member. An unmatched MemberID is a defect to investigate, not a prompt to create a new Contact.
- Salesforce write-back of teammate-initiated reschedules is a fast follow, not part of the initial release.
- Degraded state: if Calendly is unavailable, members are directed to call the specialist line. No alternative scheduling mechanism is built.
- Target release is October 2026, by end of month, aligned to 2026 Sprint 12 (10/12 – 10/30). The HSA closure request page (Aaron Jenson) is confirmed to ship in October, enabling this story to follow within the same month.

### Assumptions

- The closure flow is fully authenticated, so a reliable MemberID is available to the page without the member entering it.
- The portal page reliably identifies which members reach the retention step. This story does not re-check eligibility.
- MemberID resolves to exactly one Salesforce Contact. The exception queue is a safety net and should stay near-empty in steady state; persistent volume indicates an integration or data defect.
- The current Calendly subscription supports pooled availability, hidden pre-fill fields, outbound event notifications, and the Salesforce integration. If not, a license change becomes a dependency (OQ-2).
- Salesforce is the system of record for the appointment and its outcome; Calendly is the system of record for availability and member communications.
- The specialist team will be staffed and licensed such that appointment availability exists within a reasonable window of the request.
- The teammate list is maintained manually by the business; no HR-system-driven provisioning is assumed.

### Open questions
| ID   | Open question                                                                                                                                                                                                                                                                                                 | Owner                                                                  |
|------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| OQ-1 | What is the expected monthly volume of members reaching the retention step, and can the specialist team meet it within stated business hours? Because the retention step is a hard gate, the first open appointment slot determines how long a member waits to close their account.                           | Member Services / Analytics (Lauren Godfrey)                           |
| OQ-2 | Does the current Calendly subscription tier include webhooks, hidden pre-fill fields, pooled availability, and the Salesforce integration? Does every teammate on the host list require a licensed seat? Confirm alongside whether a vendor security review or data processing agreement is already in place. | Solution Architect, with Vendor Management / InfoSec for the agreement |

OQ-2 is on the critical path for the October EOM target. If the current Calendly tier does not cover webhooks, hidden pre-fill fields, and the Salesforce integration, a license change plus vendor review will not clear inside Sprint 12.

* * *

## 9. Supporting Materials

- [ ] Persona journey map attached
- [ ] Process flow diagram attached — recommended, covering the booking path, the exception path, and the no-show path
- [ ] Sample data / field mapping attached (de-identified) — draft in Section 5; to be confirmed by the Solution Architect
- [ ] Exception resolution job aid — Contact search order, association steps, and defect escalation path (Requirements 26 and 29); to be drafted with Lauren Godfrey
- [ ] Retention teammate list for Calendly host setup — to be provided by Member Services
- [ ] Related stories / epics linked — including the initial HSA closure request page story
- [x] Compliance review status — hard gate cleared with Compliance. Named reviewer and sign-off tracked in Aaron Jenson’s portal page work; not tracked on this story.
- [x] Approved page design for the retention step (“An expert will help with your closure”), reflecting the pre-Calendly launch state

_Template usage: the Product Owner completes Sections 1–5 and 7–9 before requesting Solution Architecture time. Section 6 carries business acceptance criteria for handoff; the Solution Architect adds technical acceptance criteria. If requirements change mid-design, update this document and re-confirm sign-off rather than relaying changes verbally._

## Notable Comments

<!-- Only comments that change scope, acceptance or testing. Mask names and data. -->

- 2026-09-23 — Namrata Singhal: proof of concept added to Sprint 11 with this build to follow in Sprint 12; feature set to Blocked and moved to Ready for Planning, requirement completion ETA 10/7.
- 2026-10-21 — Namrata Singhal: kept Blocked until the Sprint 12 proof of concept completes (ETA 10/28); update to SR fields pending.
- 2026-11-19 — Robyn Brand: proof of concept demo delivered 11/18/26; build can proceed and the Blocked status is removed. Developer is waiting on a Calendly admin license (purchase order approval pending). Open business questions to confirm: limit scheduling to 30 days out; minimum booking lead time; reminder timing configurable with 24 hours preferred; limit members to one active appointment and route to reschedule; Salesforce case behavior and SLA impact when an appointment is rescheduled; HealthEquity branding and messaging on Calendly emails; Teams/video integration as a future-state item, not an MVP blocker; clean up POC/mockup wording.
- 2026-11-19 — Robyn Brand: 20 Calendly licenses approved per the PO; developer advised to submit her admin license request.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
