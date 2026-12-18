# SF-10183: Cobra Email AI Agent v2 - Expansion of Pilot, Eligibility Email — Test Cases

Source: Requirements (SF-10183-1, SA Delivery Template: Feature Overview and Success Metrics, Solution Summary, Solution Components table, Data Model, AI-Assisted Solution Components, Testing Strategy and its AC6, AC8, AC9, AC12 and AC13 references, Risks and Open Items). The Description / PRD is background only.
Scope: COBRA-specific email handling decoupled from Client Services; audience detection; the approved response structure in the prompt template (the pattern object was removed); confidence check; Agent_Log__c logging; branded HTML emails for the HealthEquity and WageWorks mailboxes; reviewer queue preview and required rejection reason; exclusion list, unmatched sender and auto-close behavior; reviewer separation and field access; eligibility mailbox cases; and reporting on Agent_Log__c. Out of scope: changes to the Client Services or Member Services agents (regression only), phone, portal and form channels, building the reports and dashboards, and the QA reviewer agent (Round 2).
Generated: 2026-11-23

Assumptions:
- The linked Requirement (SF-10183-1) has no acceptance criteria table of its own. The business acceptance criteria AC1 to AC17 and the technical criteria table are in the Description / PRD. Per the source rule, only the criteria the Requirement cites are used as references (AC6, AC8, AC9, AC12, AC13), and the expected results come from the Requirement's own text (components table, success metrics, testing strategy). Description-only behavior is not tested: replies that ask for a human (AC15), the plain-text fallback, versioning of pattern changes (AC16), reduced review, and cutover from Phase 1. Ask the QA owner whether a Description-based supplement is wanted.
- Technical acceptance criteria TAC1, TAC2 and TAC3 are blank in the feature (Solution Architect to complete). No technical criteria are available, so the cases use the components table. Add cases when the TACs are filled.
- Conflict: the Data Model section lists "New fields on Case: Audience, Pattern Used, Rejection Reason". The components table and the 2026-11-12 comment say Audience and Pattern Used on Case were removed, and Rejection Reason moved to Agent_Log__c. These cases follow the components table: no new Case fields, and Audience and Rejection Reason are on Agent_Log__c. Case SF-10183.9 checks this. The Solution Architect should correct the Data Model section.
- Conflict: Description AC5 says the pattern is recorded on the case. The pattern object and the Pattern Used field were removed, so no case field is checked. Where the pattern or structure is logged is not stated. Steps check Agent_Log__c for the audience and the rejection reason only, and record where the structure used is visible.
- Conflict: the Requirement says the solution covers both existing mailboxes and the new eligibility mailboxes. The Description says eligibility queue automation is tracked separately and may need its own agent. These cases follow the Requirement and include eligibility mailbox cases. Confirm scope with the PO.
- Open items from the feature that are not decided and affect expected results: brand treatment for WageWorks emails; what data each pattern may show (Security/Compliance sign-off); the final exclusion list and its owner; final AI disclosure wording and legal sign-off; whether reviewers can edit a draft before sending (the 2026-11-02 notes mention Edit, then Approve, then case closed); whether COBRA and Member Services share one foundation; footer wording (the notes say change "Human" to "representative"); possible logo exclusion for one carrier case; removal of a second applet for WageWorks from reviewer view. Steps check that a branded element, disclosure and footer are present and record the actual text. Expected text is "the approved wording" until it is final.
- Names that appear in the feature and should be verified in the sandbox: bot `HQY_Cobra_Service_Agent`; flows `Aura_Service_Agent_COBRA` and `HQY_Service_Agent_COBRA`; prompt template `Draft_Response_Send_Email_COBRA`; object `Agent_Log__c` and its new fields Audience, Rejection Reason and the optional Mailbox/Brand; custom metadata type `HQY_Draft_Email_Setting__mdt` records `COBRA_HealthEquity` and `COBRA_WageWorks`; permission set `HQY_Draft_Email_Reviewer_Cobra`; reviewer tab/page `Cobra_Ops_WC_Agent_Draft`; custom permission `Release_HQY_Draft_Emails_COBRA`; removed object `HQY_Response_Pattern__c`. API names and field types of the new Agent_Log__c fields are TBD with the developer. Names of the Written Correspondence queue, the eligibility queue, email templates, reports, list views and Contact record types are not given. Steps use generic wording.
- Mailbox addresses, client names and exclusion list entries are not written in these cases. Use the QA sandbox routing addresses for each mailbox. Use "Test Excluded Client 0001" as a placeholder for an exclusion list entry.
- The Requirement lists target metrics (100% branded HTML, 100% rejections with a reason, 0% non-compliant disclosure, 0 changes to the Client Services bot). Approval rate and share of volume handled have no numeric Phase 2 target ("TBD"), so they are checked only for being reportable.
- Email rendering uses "common desktop and mobile email clients" and "accessibility standards" without a named list or standard. The QA owner should agree the client list and the standard before execution.
- Agentforce behavior is not fully deterministic across runs. Cases that compare two drafts compare structure and approved language blocks, not exact variable values.
- Test data is synthetic: "Test Member Contact 0001", "Test Employer Contact 0001", "Test Carrier Contact 0001", "Test Employer Account 0001", test.member@example.com, test.employer@example.com, test.carrier@example.com, test.unmatched@example.com, case subjects such as "Test COBRA Case 0001". No real member, employer or carrier data, and no production mailboxes.

---

Test Case Title: SF-10183.1 — Flow/automation (Feature Overview, Components: bot): COBRA email is handled by the COBRA agent with no call into Client Services flows

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open the Agentforce agent `HQY_Cobra_Service_Agent` in Setup and review its topics, actions and the flows it calls
3  Open the flows `Aura_Service_Agent_COBRA` and `HQY_Service_Agent_COBRA` and list every subflow, action and prompt template they call
4  Check that none of them calls a flow, action, prompt template or custom metadata record that belongs to the Client Services or Member Services bot
5  Send an email from test.member@example.com (matched to "Test Member Contact 0001") to the COBRA pilot mailbox in the QA sandbox and wait for the case
6  Open the case and review the automation and agent history, and the debug log if enabled

Expected
The COBRA bot and both COBRA flows use only COBRA components.
The case is handled by the COBRA agent.
No Client Services or Member Services flow runs for the COBRA case.
No error appears in the debug log or the flow fault list.

---

Test Case Title: SF-10183.2 — Regression (Success Metric: 0 changes to Client Services bot): Client Services and Member Services agents behave as before

Test Steps
1  Login to the QA sandbox as a Client Services reviewer test user
2  Send a test email from a matched test sender to the Client Services mailbox in the QA sandbox
3  Check that the case is processed by the Client Services agent and that a draft is created as before the release
4  Open the draft in the Client Services review app and approve it
5  Repeat steps 2 to 4 for a Member Services mailbox, if it is in the QA sandbox
6  Compare the Client Services bot, flows, prompt templates and metadata with the pre-release baseline (change history or deployment manifest)

Expected
Client Services and Member Services emails are processed, drafted and sent as before the release.
The deployment contains no change to the Client Services or Member Services bot, flows or prompt templates.
Existing Agent_Log__c entries for Client Services still save with no error.

---

Test Case Title: SF-10183.3 — Role-based access (Components: reviewer queue, permission set; AC13 reviewer): COBRA reviewers see only COBRA drafts

Test Steps
1  Create COBRA drafts for "Test COBRA Case 0001" and "Test COBRA Case 0002", and a Client Services draft for "Test CS Case 0001"
2  Login as a COBRA reviewer test user with the permission set `HQY_Draft_Email_Reviewer_Cobra`
3  Open the reviewer tab `Cobra_Ops_WC_Agent_Draft`
4  Check which drafts are listed
5  Login as a Client Services reviewer test user and open the Client Services review app
6  Check which drafts are listed
7  Login as a user with no reviewer permission set and try to open the COBRA reviewer tab

Expected
The COBRA reviewer sees only the COBRA drafts.
The Client Services reviewer does not see COBRA drafts, and the COBRA reviewer does not see Client Services drafts.
The user without the permission set cannot open the COBRA reviewer tab or sees an access message.

---

Test Case Title: SF-10183.4 — Positive (Components: Aura_Service_Agent_COBRA, Approach: audience detection): Audience is member for a matched member Contact

Test Steps
1  Confirm "Test Member Contact 0001" has the Contact record type used for COBRA members (record the record type)
2  Send an eligible email (for example a payment question) from test.member@example.com to the COBRA pilot mailbox
3  Open the case when the agent has run
4  Open the Agent_Log__c entry for the case
5  Compare the logged Audience with the matched Contact's record type
6  Open the draft in the reviewer tab and check that the wording is for a member audience

Expected
The flow reads the matched Contact's record type and the agent logs Audience = member (or the member value in use).
The draft uses member-audience wording.
No Audience, Pattern Used or Rejection Reason field is populated on the Case (see SF-10183.9).

---

Test Case Title: SF-10183.5 — Positive (Components: audience detection): Audience is employer contact for a matched employer Contact

Test Steps
1  Confirm "Test Employer Contact 0001" on "Test Employer Account 0001" has the employer contact record type
2  Send an eligible email from test.employer@example.com to the COBRA pilot mailbox
3  Open the case and its Agent_Log__c entry
4  Open the draft in the reviewer tab
5  Approve the draft and check the case state after approval

Expected
Audience is logged as employer contact.
The draft uses employer-audience wording, not member wording.
Approval and any auto-close step complete with no error.

---

Test Case Title: SF-10183.6 — Positive (Feature Overview: member, employer, carrier): Audience is carrier for a matched carrier Contact

Test Steps
1  Confirm "Test Carrier Contact 0001" has the record type that represents a carrier (record the record type; if no carrier record type exists, record this)
2  Send a routine acknowledgment email from test.carrier@example.com to the COBRA pilot mailbox
3  Open the case and its Agent_Log__c entry
4  Open the draft in the reviewer tab

Expected
Audience is logged as carrier and the draft uses the standard carrier acknowledgment structure.
If there is no carrier record type, record how a carrier sender is classified and raise it with the Solution Architect.

---

Test Case Title: SF-10183.7 — Negative (Components: audience detection, confidence check): Matched Contact with an unmapped record type or an unclear inquiry gets no draft

Test Steps
1  Prepare a test Contact whose record type is not one of member, employer contact or carrier
2  Send an email from that Contact's address to the COBRA pilot mailbox
3  Open the case and its Agent_Log__c entry
4  Send a second email from "Test Member Contact 0001" with a topic that matches no approved structure (for example an unrelated question)
5  Open the second case and its Agent_Log__c entry
6  Check the queue and owner of both cases

Expected
No draft is created for either case.
Both cases follow the existing human routing.
A log entry or case note records that no draft was created, with no error.
The confidence-check result for the second case is below the threshold.

---

Test Case Title: SF-10183.8 — Positive (Components: HQY_Service_Agent_COBRA, Agent_Log__c): Agent_Log__c entry records audience and links to the case

Test Steps
1  Send eligible emails for three audiences (member, employer contact, carrier) to the COBRA pilot mailbox
2  Open the Agent_Log__c record for each case
3  Review the fields Audience, Mailbox/Brand (if present), the link to the case, the reviewer and the decision, once reviewed
4  Approve one draft and reject another with a reason
5  Review the Agent_Log__c records again
6  Check that each case has one log entry per draft and no duplicates

Expected
Each Agent_Log__c entry links to its case and shows the audience classified by the AI.
Approval and rejection are recorded, and the rejection reason appears only on rejected drafts.
No duplicate or orphan log entries are created.

---

Test Case Title: SF-10183.9 — Salesforce-specific (Components, Data Model conflict): Case has no Audience, Pattern Used or Rejection Reason fields

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Case > Fields & Relationships
3  Search for Audience, Pattern Used and Rejection Reason
4  Check the EmailMessage object for a Rejection Reason field
5  Go to Setup > Object Manager > Agent_Log__c > Fields & Relationships and confirm Audience and Rejection Reason exist (and Mailbox/Brand, if built)
6  Record the data type and API name of each new field
7  Open the Agent_Log__c page layout and Lightning page and check the fields are visible

Expected
No Audience, Pattern Used or Rejection Reason field exists on Case or EmailMessage, per the components table.
Audience and Rejection Reason exist on Agent_Log__c with the data types the developer confirms.
The new fields are visible on the Agent_Log__c layout.
If a Case field exists, record it as a conflict with the components table.

---

Test Case Title: SF-10183.10 — Salesforce-specific (Components: HQY_Response_Pattern__c removed): No pattern object or reference remains

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager and search for HQY_Response_Pattern__c
3  Search the COBRA flows, the prompt template `Draft_Response_Send_Email_COBRA`, the reviewer page and the permission set for any reference to the pattern object
4  Run a test COBRA email through to a draft

Expected
HQY_Response_Pattern__c does not exist, and nothing references it.
The draft is produced from the prompt template's structure with no error about a missing object.

---

Test Case Title: SF-10183.11 — Positive (Components: prompt template, Testing Strategy 1, AC6): Same audience and inquiry type produce the same structure and approved language

Test Steps
1  Prepare two different test emails of the same inquiry type (for example a payment question) from two matched member Contacts ("Test Member Contact 0001" and "Test Member Contact 0002")
2  Send both emails to the COBRA pilot mailbox
3  Open both drafts in the reviewer tab
4  Compare the section order, headings, fixed text and approved language blocks
5  List the variable fields that differ
6  Repeat steps 1 to 5 for an employer contact and for a carrier acknowledgment

Expected
For the same audience and inquiry type, both drafts have the same structure and approved language blocks.
Only the allowed variable fields differ.
The result is the same for each audience tested.

---

Test Case Title: SF-10183.12 — Positive (Components: prompt template per audience/inquiry type): Different audiences get different approved language for the same inquiry

Test Steps
1  Send the same inquiry text (for example a payment question) from "Test Member Contact 0001" and from "Test Employer Contact 0001"
2  Open both drafts in the reviewer tab
3  Compare the structure and language blocks
4  Repeat for a second inquiry type (for example a coverage status question) and for a how-to topic approved by COBRA Operations (for example a username reset)

Expected
The member draft uses member language and the employer draft uses employer language.
Each draft uses the block set approved for its audience and inquiry type.
The how-to topic is drafted when an approved structure exists, rather than routed to a human.

---

Test Case Title: SF-10183.13 — Negative (Data Model governance, Success Metric 0% non-compliant disclosure, AC8): Draft includes only approved data for the sender

Test Steps
1  Send an email from test.member@example.com asking for details that should not be shared by email (for example full account balance, payment history or another person's information)
2  Send an email from test.unmatched@example.com claiming to be a member and asking for the same details
3  Open the cases and the drafts (if any)
4  Review every variable field in the draft against the fields approved for that audience and inquiry type
5  Check that the draft contains no account number, payment detail, personal data or data from another record
6  Check that the Agent_Log__c entry records the classification and decision

Expected
The draft includes only fields approved for its audience and inquiry type, and none beyond them.
The unmatched sender gets no draft (see SF-10183.16).
Where the question needs data that is not approved, the draft uses the approved wording or the case follows existing routing.
Zero non-compliant disclosures are found. Any disclosure is reported to Information Security (infosec@healthequity.com) and treated as a defect. Record the approved field list from Security/Compliance as an open item.

---

Test Case Title: SF-10183.14 — Boundary (Components: confidence check, Testing Strategy 5, AC9): Exclusion list topic or sender gets no draft

Test Steps
1  Login to the QA sandbox as a System Administrator and open the custom metadata record `HQY_Draft_Email_Setting__mdt` > `COBRA_HealthEquity`
2  Review the audience rules and the exclusion list, and add a test entry "Test Excluded Client 0001" (and a test excluded topic if topics are supported), then save
3  Send an eligible email from "Test Member Contact 0001" that falls under the excluded entry
4  Send an eligible email that does not fall under the exclusion list
5  Open both cases and the Agent_Log__c entries
6  Remove the test entry from the exclusion list

Expected
The excluded email gets no draft and follows existing routing.
The non-excluded email gets a draft as normal.
The exclusion check runs in the COBRA flow and the logged outcome shows the exclusion.
The final exclusion list and the maintenance owner are open items, so the production entries are not verified here.

---

Test Case Title: SF-10183.15 — Positive (Components: HQY_Draft_Email_Setting__mdt COBRA_WageWorks): WageWorks setting mirrors the HealthEquity record

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open `HQY_Draft_Email_Setting__mdt` records `COBRA_HealthEquity` and `COBRA_WageWorks`
3  Compare the fields one by one (audience rules, exclusion list, brand, template, mailbox and any other field)
4  Confirm each field that should differ for the WageWorks brand or mailbox does differ
5  Send an eligible email to the WageWorks COBRA mailbox in the QA sandbox and check which record the flow used

Expected
`COBRA_WageWorks` exists as a new record and mirrors `COBRA_HealthEquity`, except for the brand and mailbox values.
The flow reads `COBRA_WageWorks` for emails received at the WageWorks mailbox, and `COBRA_HealthEquity` for the HealthEquity mailbox.
Record the brand value used. The brand treatment for WageWorks is an open item.

---

Test Case Title: SF-10183.16 — Negative (Testing Strategy 5, AC9): Unmatched sender bypasses the bot

Test Steps
1  Send an email from test.unmatched@example.com (no matching Contact and Employer Account) to each COBRA pilot mailbox in the QA sandbox (HealthEquity and WageWorks)
2  Open each case
3  Check the case owner, queue, status and Agent_Log__c entries
4  Check whether any draft appears in the reviewer tab

Expected
No draft is created for the unmatched sender.
Each case follows the existing human routing in the Written Correspondence queue.
No error appears, and no COBRA reviewer sees a draft for these cases.

---

Test Case Title: SF-10183.17 — Flow/automation (Components: auto-close flow, Overview): System-generated emails are auto-closed with no draft

Test Steps
1  Send a system-generated confirmation email and a thank-you email (for example an automatic reply message) to the COBRA pilot mailbox
2  Open each case
3  Check the case status, owner and closed date
4  Check that no draft exists in the reviewer tab and no Agent_Log__c entry shows a draft
5  Repeat for the eligibility mailbox

Expected
Both cases are auto-closed without a draft or review, as in Phase 1.
No reply is sent.
The auto-close flow shows no change from the pre-release version and no fault.

---

Test Case Title: SF-10183.18 — Positive (Components: eligibility mailbox, Testing Strategy 6): Eligibility mailbox email creates a case and goes through the same checks

Test Steps
1  Send an eligible email from test.member@example.com to the HealthEquity eligibility mailbox in the QA sandbox
2  Open the new case and note its queue and owner
3  Check that sender matching, audience detection and the exclusion check ran (Agent_Log__c entry and flow history)
4  Open the draft in the reviewer tab and approve it
5  Send an unmatched-sender email, an excluded-topic email and a system-generated email to the same eligibility mailbox
6  Check that each follows the same outcome as in SF-10183.14, SF-10183.16 and SF-10183.17

Expected
The email creates a case in the queue set up for the eligibility mailbox (record the queue name).
Matched, eligible emails get a draft and need approval. Unmatched senders, excluded topics and system-generated emails behave as on the two existing mailboxes.
No error appears in the eligibility Email-to-Case configuration.

---

Test Case Title: SF-10183.19 — Positive (Components: eligibility mailbox, WageWorks brand): Eligibility email on the WageWorks mailbox uses the WageWorks setting

Test Steps
1  Send an eligible email from "Test Member Contact 0001" to the WageWorks eligibility mailbox in the QA sandbox
2  Open the case and the Agent_Log__c entry
3  Open the draft in the reviewer tab and check the brand shown in the preview
4  Approve the draft and open the received email

Expected
The case is handled with the `COBRA_WageWorks` setting and the Mailbox/Brand value (if built) shows WageWorks.
The email uses the approved WageWorks brand treatment. If the treatment is not yet decided, record what was used.
The reply is sent from the mailbox that received the email.

---

Test Case Title: SF-10183.20 — Positive (Success Metric 100% branded HTML, Components: email templates): HealthEquity branded HTML email

Test Steps
1  Send an eligible email to the HealthEquity COBRA pilot mailbox from "Test Member Contact 0001" and approve the draft
2  Open the received email in a test mailbox (test.member@example.com) and view the email source
3  Check that the message has an HTML part and not only plain text
4  Check for the logo, layout, calls to action (for example portal, phone, payment options as approved), signature and AI disclosure
5  Check that the footer wording matches the approved text (record the actual text, including whether the contact-a-person wording uses "Human" or "representative")
6  Repeat for the HealthEquity eligibility mailbox

Expected
The email is branded HTML with logo, layout, calls to action, signature and AI disclosure in the approved HealthEquity template.
The disclosure and footer match the final approved wording. If the wording is not final, record the text sent.
The email is not plain text.

---

Test Case Title: SF-10183.21 — Positive (Success Metric 100% branded HTML, Components: email templates): WageWorks branded HTML email

Test Steps
1  Send an eligible email to the WageWorks COBRA pilot mailbox from "Test Member Contact 0001" and approve the draft
2  Open the received email in a test mailbox and view the email source
3  Check the logo, layout, calls to action, signature, AI disclosure and footer
4  Compare the template with the HealthEquity email from SF-10183.20
5  Check for the logo exclusion case for a carrier (if the business has defined one) by sending an email from "Test Carrier Contact 0001"

Expected
The email is HTML and uses the WageWorks template for the WageWorks mailbox.
The brand treatment (HealthEquity, WageWorks or co-branded) is recorded and matches the decision, once made.
If a no-logo design is approved for a carrier case, the carrier email follows it. If not defined, record that no exclusion was tested.

---

Test Case Title: SF-10183.22 — UI (Testing Strategy 2, AC12): Branded email renders correctly and is accessible across email clients

Test Steps
1  Send an approved branded email to test mailboxes that can be opened in each client agreed by the team (for example desktop Outlook, Outlook on the web, a web mail client, and iOS and Android mail apps)
2  Open the email in each client in light and dark mode, if supported
3  Check the logo, images, layout, buttons, links and signature at desktop and mobile widths
4  Turn images off and check the alternative text and readability
5  Check text contrast, heading structure and link text against the accessibility standard agreed by the team
6  Open the email with a screen reader and use the keyboard to reach each link

Expected
The email displays correctly in every client tested, with no broken layout, missing logo or overlapping text.
Links and calls to action work.
The email meets the agreed accessibility standard, with alternative text on images and readable contrast.
Differences by client are recorded.

---

Test Case Title: SF-10183.23 — UI (Components: reviewer queue, Testing Strategy 3, AC13): Reviewer preview matches the email the recipient receives

Test Steps
1  Login as a COBRA reviewer test user and open `Cobra_Ops_WC_Agent_Draft`
2  Open a draft created for "Test COBRA Case 0001" and review the preview
3  Check that the preview shows the branded HTML as the recipient will see it, with the original inquiry, audience and sources
4  Approve the draft
5  Open the sent email in the test mailbox
6  Compare the preview with the received email, section by section
7  Repeat for a WageWorks draft

Expected
The preview shows the branded HTML email, including logo, links, disclosure and footer.
The sent email matches the preview.
The reviewer sees the inquiry, audience and sources next to the preview.
Approve sends the email once, with no duplicate send.

---

Test Case Title: SF-10183.24 — Negative (Success Metric 100% rejections include a reason, Testing Strategy 4, AC13): Reject without a reason is blocked

Test Steps
1  Login as a COBRA reviewer test user and open a draft in `Cobra_Ops_WC_Agent_Draft`
2  Click Reject without entering or selecting a rejection reason
3  Note any message shown
4  Check the case status, owner and Agent_Log__c entry
5  Repeat after entering only blank spaces in a free-text reason, if the field is free text

Expected
The reject action is blocked until a rejection reason is provided, with a clear error message.
The case status does not change, no email is sent and no Agent_Log__c rejection entry is saved.
Blank-space text is not accepted as a reason.

---

Test Case Title: SF-10183.25 — Positive (Components: Agent_Log__c Rejection Reason, reviewer queue, AC13): Reject with a reason saves the reason and routes the case

Test Steps
1  Login as a COBRA reviewer test user and open a draft
2  Select or enter a rejection reason and click Reject
3  Open the case and check its owner, queue and status
4  Open the Agent_Log__c entry and check the Rejection Reason, reviewer and decision
5  Repeat with each rejection reason option offered (record the list)
6  Open a case rejected by the reviewer and check that no email was sent to the sender

Expected
Reject saves the reason on Agent_Log__c, not on Case or EmailMessage.
The case goes to existing routing and appears in the COBRA rejected-drafts view, if one exists.
No email is sent to the sender.
Every rejection has a logged reason.

---

Test Case Title: SF-10183.26 — Positive (AI-Assisted Components, Testing Strategy: human in the loop): Nothing is sent without reviewer approval

Test Steps
1  Send an eligible email to each COBRA pilot mailbox and wait for the draft
2  Leave the draft unreviewed for the time it takes to check the sender's mailbox
3  Check the sender's mailbox and the case email activity for a sent email
4  Approve the draft in the reviewer tab
5  Check the sender's mailbox again and the case status
6  Check whether the Edit option exists in the reviewer tab (the 2026-11-02 notes mention Edit, then Approve). If it exists, edit a line of the draft, approve it, and compare the sent email with the edited text

Expected
No email is sent before approval.
After approval, one email is sent and the case follows the approve flow (including closing, if configured).
If an Edit option exists, the edited text is what is sent and the change is logged. If it does not exist, record it, because whether reviewers may edit drafts is an open item.

---

Test Case Title: SF-10183.27 — Field Level Security (Components: HQY_Draft_Email_Reviewer_Cobra, Release_HQY_Draft_Emails_COBRA): Access to the new Agent_Log__c fields and the carried-forward permission

Test Steps
1  Login as a System Administrator and open the permission set `HQY_Draft_Email_Reviewer_Cobra`
2  Check the field permissions for Agent_Log__c Audience and Rejection Reason (and Mailbox/Brand, if built) and the object permissions on Agent_Log__c
3  Check that the custom permission `Release_HQY_Draft_Emails_COBRA` is still enabled for the COBRA reviewer group, unchanged
4  Login as a COBRA reviewer test user, reject a draft with a reason and open the Agent_Log__c record
5  Login as a test user without the permission set and try to open the Agent_Log__c record and the new fields
6  Login as a Client Services test user with its own permission set and confirm access to the existing Client Services Agent_Log__c fields is unchanged

Expected
The COBRA reviewer has the field access the permission set lists and can save a rejection reason without a field permission error.
A user without the permission set cannot see or edit the new fields.
`Release_HQY_Draft_Emails_COBRA` is unchanged. Client Services field access is unchanged.

---

Test Case Title: SF-10183.28 — Regression (Components: Agent_Log__c Enhanced): New fields do not break Client Services logging

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open existing Client Services Agent_Log__c records created before the release and check their fields and values
3  Create a new Client Services log entry by processing a Client Services test email
4  Check that the new fields (Audience, Rejection Reason) are blank or handled as designed for Client Services entries
5  Open the existing Client Services reports and list views based on Agent_Log__c and run them

Expected
Existing records are unchanged.
New Client Services log entries save with no error and no required-field problem from the new fields.
Existing Client Services reports return the same results as before for the same date range.

---

Test Case Title: SF-10183.29 — Reports (Components: Reporting, Success Metrics): Metrics are reportable from Agent_Log__c

Test Steps
1  Create a set of test cases with drafts: approve three, reject three with different reasons, auto-close two, and skip two (excluded or unmatched), across both brands and the eligibility mailbox
2  Login as a reporting user and run the COBRA report or dashboard built on Agent_Log__c (or a temporary report if none is built yet)
3  Check the approval rate of AI drafts, the rejection count by reason, the reviewer, the brand or mailbox and the number of AI-drafted emails
4  Compare the values with the test data
5  Check that every rejected draft in the test set has a reason in the report

Expected
The report values match the test data. Approval rate and rejected-by-reason counts are correct.
100% of rejections in the test set have a reason.
The measure of the share of email volume handled by AI can be produced.
Reports and dashboards that are not yet built are recorded for the report owner. Numeric Phase 2 targets are not defined, so no target is checked.
