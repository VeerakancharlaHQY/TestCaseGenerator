# SF-10212: SFMC Mandatory Login IP Allowlist – Enable Blocking Mode Before Salesforce Enforcement — Test Cases

Source: Requirements (SF-10212-1, Solution Design v0.1 Draft: Problem and Outcome, Key design decisions, Build Specification 4.1 to 4.4, Business Rules BR-1 to BR-7, Step-by-Step Build Plan steps 1 to 20, Acceptance Criteria AC-1 to AC-15, Risks and Change Management). SF-10212-2 (Overview Slides) has an empty body and was not used. The Description and Notable Comments are background only.
Scope: Verification of the SFMC Login IP Allowlist change: documentation of current mode and list source, the IP Allowlist Tracker, accepted and rejected Salesforce-recommended ranges, loaded ranges and Login Source per range, EID and BU inheritance, monitoring mode, the go/no-go gate, blocking mode for UI and API access, lockout safeguards and rollback, integration impact, Access Log evidence, access to Security Settings and the tracker, teammate communication and runbook, and the Salesforce enforcement date. Not covered: IP restrictions or login policies in Salesforce core or other clouds, cross-cloud IPs, SFMC outbound traffic allowlisting on HealthEquity systems, changes to integration business logic, client secrets or package scopes, and other SFMC security remediation (SF-10015). Flow, Field-Level Security, sharing, record type and page layout tests do not apply because the design is configuration only (sections 4.1 to 4.3). SF-10212.30 confirms that no core change occurs.
Generated: 2026-11-23

Assumptions:
- SF-10212-1 is a Draft (v0.1, November 10, 2026) and its Definition of Ready is not met because section 5 and other sections contain TBD owners and dates. The Aha! status is Grooming Complete. Cases are written as verification cases against the draft and will need review when the design is approved. All review decisions in section 9 are Pending.
- Timing: most acceptance criteria can only be executed after Sprint 14 (11/23/2026 to 12/11/2026). Targets in the design: step 1 by Nov 13, 2026; InfoSec approval (step 8) by Nov 25, 2026; monitoring mode (step 12) from Dec 1, 2026 for about six weeks; teammate communication at least 5 business days before blocking; blocking mode (step 19) target Jan 12, 2027, no later than Jan 21, 2027 or Salesforce's date, whichever is earlier; the feature title says enable before 1/27/27. Within Sprint 14, only the document and configuration checks for steps 1 to 12 (SF-10212.1 to SF-10212.13, SF-10212.27, SF-10212.28 and SF-10212.29) can be executed, and SF-10212.9 only after monitoring mode starts on Dec 1, 2026. The remaining cases are scheduled for execution at step 20 (after blocking mode) and in hypercare.
- Environment: PRODUCTION ONLY. The design states that SFMC has no sandbox for Security Settings and that all steps run in production. Cases that change or test enforcement carry a risk of locking out teammates and integrations. Run them only under the approved Standard Change, in the agreed window, with a second admin and the rollback path from the runbook available. Steps with a Production-only note are listed in the case. No QA sandbox steps exist for this feature.
- Tracker and runbook cases (SF-10212.2, SF-10212.3, SF-10212.6, SF-10212.7, SF-10212.10 to SF-10212.13, SF-10212.29) are document reviews, and SF-10212.1, SF-10212.4, SF-10212.8 and SF-10212.27 are read-only configuration reviews. They do not change SFMC.
- Test data: use only RFC 5737 documentation ranges (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24) in any example, ticket or result. Real egress, VPN and integration ranges stay in the restricted IP Allowlist Tracker and must not be written into test results, Aha! or chat. Record real IPs masked (for example the first two octets only). Access Log entries hold teammate login names and IPs (not member data), so record counts and masked values only.
- Credentials: AC-8 uses test package credentials from the vault. They are never written into steps, results or chat. If any credential is exposed, rotate it.
- Names used as they appear in the design and to be verified in SFMC: Security Settings, Login IP Allowlist, Access Log, Restrict Logins by IP Address (Disabled / Log Allowlist Violations / Log Violations and Deny Access), IP Allowlisting List Source (Enterprise 2.0), Login Source (Any / API / User Interface), Start IP, End IP, tracker tabs (Inventory, Salesforce Recommendations, Integrations, Weekly Review, Reconciliation, Hypercare), FreshService category SFMC-IP-Allowlist. The Description spells the blocking mode "Log Violation and Deny Access" and the Requirements "Log Violations and Deny Access". The Requirements wording is used.
- Unverified items in the design that these cases must confirm: which SFMC role is required to edit Security Settings; the maximum allowlist size; whether an allowlist entry has a description field; whether the login allowlist applies to Enhanced FTP inbound drops (Support case in step 1); whether public CloudPage and landing page traffic is affected (out of scope, unverified); whether a Security Settings change needs step-up authentication or MFA; whether Salesforce already enforced blocking on this account (a third-party report says enforcement began September 23, 2026); that the core org is on Hyperforce; that the account is Enterprise 2.0; and that unique ranges stay under 100.
- TBD or open items: the owner and backup admin for Security Settings edit (owner Angela Harvey, needed by Nov 20, 2026); retention period for monitoring findings (Information Security, by Dec 1, 2026); documentation location of the knowledge article (by Dec 15, 2026); long-term allowlist owner (InfoSec or SFMC Admin, by Dec 1, 2026); source IP, owner and status of data ingestion feeds, journey and automation triggers, middleware, reporting extracts, third-party lead pages, agencies and Enhanced FTP in section 4.4; integration egress remediation stories (owner Lee Anderson, by Dec 4, 2026); the monitor of the Salesforce enforcement email (by Nov 13, 2026); InfoSec approver and Network Engineering contact. BR-5 (no residential ISP range) is pending InfoSec confirmation. Cases that depend on these say so and record the result as open if the item is still TBD.
- The success metric baselines are not final ("Count from week 1 of monitoring", "TBD at step 1"). Cases record the observed value and do not assume a number.
- Requirements and Description differ on the monitoring window. The Description says at least two weeks. The Requirements (BR-6, AC-4) say zero unresolved legitimate denials for 14 consecutive days including at least one month-end, over about six weeks. The Requirements are followed.
- The message shown to a teammate or API caller when access is denied is not stated. Steps record the exact message.
- The Test type column in section 6 marks AC-1 to AC-6, AC-10, AC-14 and AC-15 as UAT, AC-7 to AC-9 as Integration, and AC-11 to AC-13 as Regression. Cases keep the AC reference so UAT and QA can split execution. The business sign-off roles are Business SMEs David Barksdale and Harley Erhman (per the design).
- Suspected malicious denials go to Information Security (infosec@healthequity.com), not to the allowlist. SF-10212.17 includes this path.

---

Test Case Title: SF-10212.1 — Configuration (AC-1, Step 1): Current mode and List Source documented for the Enterprise (EID) and every BU

Test Steps
1  Production-only: login to SFMC production as an SFMC Administrator with Security Settings access (read only for this case)
2  Open Setup > Security Settings at the EID level and record Restrict Logins by IP Address and IP Allowlisting List Source
3  Open the BU list and record, for every BU, whether it has its own Security Settings and the value of Restrict Logins by IP Address
4  Note any BU where a security setting was changed (such a BU stops inheriting from the EID)
5  Open the IP Allowlist Tracker (Inventory tab) as the reviewer
6  Compare the tracker entries with steps 2 to 4 for the EID and every BU
7  Check whether a Salesforce enforcement email has been received and record the date and the enforcement date it gives, if any
8  Check that a Support case is open for the Enhanced FTP question

Expected
The tracker shows mode and List Source for the EID and for every BU, with no blank row and no difference from SFMC.
BUs that no longer inherit are identified.
The enforcement date (target Nov 13, 2026) is known or recorded as not received.
The FTP Support case exists. Step 1 is complete ("Done when" in section 5).

---

Test Case Title: SF-10212.2 — Document review (Step 2, 4.1, 4.3): IP Allowlist Tracker structure and restricted access

Test Steps
1  Open the IP Allowlist Tracker in SharePoint as an Information Security reviewer
2  Check the tabs: Inventory, Salesforce Recommendations, Integrations, Weekly Review, Reconciliation, Hypercare
3  Check the Inventory columns: Range ID, Start/End IP, CIDR, Source type, Source owner, Login Source, Justification, InfoSec approver, Approval date, Date loaded, Next review
4  Open the sharing settings and list who has access
5  Try to open the tracker with a test teammate account that is not on the access list
6  Check that the tracker summary (step 15) shows all five success metrics: legitimate denials, integration failures, lockout tickets, ranges without an approved row, and Salesforce-applied changes

Expected
All six tabs and all listed columns exist.
Access is limited to the named SFMC admins, Information Security (read) and other approved reviewers, because the tracker holds network topology.
The unauthorized account cannot open the tracker.
The summary shows all five metrics (some may be N/A until blocking is on).
The tracker holds no member data.

---

Test Case Title: SF-10212.3 — Document review (AC-2, Steps 4 and 7): Salesforce-recommended ranges are accepted or rejected with rationale

Test Steps
1  Open the tracker's Salesforce Recommendations tab
2  Open SFMC Security Settings and view the Salesforce-recommended ranges at the EID level (count them)
3  Compare the list in SFMC with the tab: every recommendation must have a row
4  For each row, check the decision (accepted or rejected), the rationale and the inventory source that supports an accepted range
5  Check that no row is blank and that rejected rows (for example residential ISP ranges) have a reason
6  Record the number of unique ranges on the account

Expected
Every recommended range has a row with a decision and rationale.
Accepted ranges match a source in the inventory. Ranges without a source are rejected.
No blank recommendation rows remain (step 7 "Done when").
The unique range count is below 100 (assumption) or the lack of recommendations is recorded.

---

Test Case Title: SF-10212.4 — Data integrity (AC-3, BR-4, Step 11): Loaded allowlist matches the tracker 1:1

Test Steps
1  Production-only: login to SFMC production as an SFMC Administrator (read only)
2  Export or list every Login IP Allowlist entry at the EID level and any BU with its own list (Start IP, End IP, Login Source)
3  Open the tracker Reconciliation tab and the Inventory tab
4  Match each SFMC entry to a tracker row by Start/End IP and Login Source
5  Check each matched row for source owner, justification, InfoSec approver and approval date
6  List any SFMC entry with no tracker row (extra) and any tracker row marked loaded but missing in SFMC
7  Convert each CIDR in the tracker to a Start and End IP and compare it with SFMC

Expected
Every SFMC range has an approved tracker row with an owner, justification and InfoSec approval.
There are zero extra ranges in SFMC, and zero missing ranges. Start and End IP equal the CIDR in the tracker.
Metric: allowlist ranges without an approved inventory row = 0. Any extra range is raised as a defect against BR-4.

---

Test Case Title: SF-10212.5 — Process (After release #4, BR-4): Range add and remove through FreshService, InfoSec approval and tracker update

Test Steps
1  Production-only: submit a FreshService request in the SFMC-IP-Allowlist category to add a test documentation range (203.0.113.0/24) with a source, an owner and the Login Source API, marked as a test
2  Check that Information Security receives the request and approves or rejects it (for this test, obtain approval in advance from the InfoSec contact)
3  Before the range is added, check that the tracker has no row for it
4  As the SFMC admin, add the approved range and update the tracker row with approver, approval date, date loaded and next review
5  Check that the Reconciliation tab shows the range as matched
6  Submit a second request to remove the test range, follow the same approval, remove it in SFMC and mark it removed in the tracker
7  Submit a third request for another documentation range (198.51.100.0/24) and have it rejected by InfoSec
8  Check that the rejected range is not loaded in SFMC

Expected
Each range moves through FreshService request, InfoSec approval, admin load, and tracker update, in this order.
The approved test range is added, then removed, and the tracker is current at each step.
The rejected range is never loaded.
The test ranges do not remain in the allowlist.

---

Test Case Title: SF-10212.6 — Validation (AC-15, BR-5): No range has source type "residential"

Test Steps
1  Open the tracker Inventory tab
2  Filter the Source type column and list the distinct values
3  Check that no row has source type residential and that no row is an individual home IP
4  Compare each corporate and VPN row with the Network Engineering egress and VPN documentation
5  Record the InfoSec decision on BR-5 (pending in the draft)
6  Check the Salesforce Recommendations tab for rejected residential ISP ranges and their rationale

Expected
No range has source type residential and no home IP is allowlisted. Remote teammates use VPN.
BR-5 is confirmed by InfoSec or recorded as still pending.
Residential ranges from the Salesforce recommendations are rejected with a reason.

---

Test Case Title: SF-10212.7 — Validation (Key design decision, Step 8): Login Source per range follows least privilege

Test Steps
1  Open the tracker Inventory tab and list every row with its Login Source
2  Check integration egress rows = API
3  Check corporate and VPN rows = User Interface
4  List every row with Login Source = Any and check it has an InfoSec justification
5  Open SFMC Login IP Allowlist and confirm each entry's Login Source equals the tracker
6  Check that every row shows an approver and date (step 8 "Done when")

Expected
Integration ranges are API, corporate and VPN ranges are User Interface, and Any appears only with a recorded InfoSec justification.
SFMC and the tracker agree on Login Source for every range.
Any exception is raised for InfoSec review.

---

Test Case Title: SF-10212.8 — Configuration (Step 10, BR-3): EID list source and BU inheritance

Test Steps
1  Production-only: open SFMC Security Settings at the EID level and confirm IP Allowlisting List Source is set so BUs inherit the EID list
2  For each BU, check whether it inherits or has its own list, and compare with the tracker
3  For each BU with its own configuration, check the documented exception in the tracker
4  Confirm that Restrict Logins by IP Address at each BU with its own configuration will match the EID after cutover (required value for those BUs)
5  After the approved ranges are loaded at the EID level (step 11), open a child BU that inherits and check that the same ranges are visible

Expected
Every BU either inherits the EID list or has a documented exception.
A range added at the EID level applies to every inheriting BU (BR-3).
BUs with their own configuration are known and will be switched to the same mode.

---

Test Case Title: SF-10212.9 — Positive (Step 12): Monitoring mode is enabled and does not block anyone

Test Steps
1  Production-only: after step 12 (target Dec 1, 2026), open SFMC Security Settings at the EID and at each BU with its own configuration
2  Check Restrict Logins by IP Address = Log Allowlist Violations
3  Login to the SFMC UI with a designated test teammate account from a network that is not allowlisted (for example a non-corporate network, with the account owner's approval)
4  Check that login succeeds
5  Open the Access Log and find the attempt (date and time, IP, login name)
6  Check that the same applies to an API token request from a test host that is not allowlisted, using test package credentials from the vault
7  Confirm that the allowlisted corporate and VPN logins and integration calls still work

Expected
Mode is Log Allowlist Violations at the EID and at every BU with its own configuration.
Logins and API calls from non-allowlisted IPs succeed but are recorded as violations in the Access Log.
No teammate and no integration is blocked while monitoring.
Real IPs and names are masked in the test result.

---

Test Case Title: SF-10212.10 — Validation (AC-4, BR-6, Step 14): Zero unresolved legitimate denials in the last 14 days of monitoring, including a month-end

Test Steps
1  Open the tracker Weekly Review tab
2  Check that there is one entry for each week from the start of monitoring, including the weeks of Nov 30 and Dec 31
3  For each week, check the Access Log review notes, the legitimate IPs found, whether each was approved by InfoSec and added, and the date added
4  Open the SFMC Access Log for the final 14 days before the go decision and filter violations
5  Classify each violation as legitimate or not legitimate and check each legitimate one has been resolved
6  Count the legitimate denials left unresolved in the final 14 consecutive days
7  Check that at least one month-end falls inside the 14-day period or the monitoring period as a whole (per BR-6, and that quarterly or annual jobs were listed in step 6)

Expected
Every week has a review entry.
All legitimate violations are added to the allowlist through the process, with tracker rows.
Unresolved legitimate denials in the final 14 days = 0 (success metric target 0).
The metric baseline (count from week 1) is recorded. Any unresolved denial blocks the go decision.

---

Test Case Title: SF-10212.11 — Boundary (BR-6, Step 18): Go/no-go gate before blocking mode

Test Steps
1  Open the go/no-go record for step 18
2  Check each condition: BR-6 met, backup admin on a separate allowlisted network, InfoSec sign-off, and every integration row confirmed (step 13)
3  Check the dates: step 12 ran at least 14 days before step 19, and the planned blocking date is no later than Jan 21, 2027 or Salesforce's date, whichever is earlier
4  If the Salesforce enforcement email gives an earlier date, check that step 19 is planned at least 2 business days before it and that step 12 has run at least 14 days
5  Review a scenario with 13 consecutive days without legitimate denials and confirm that the decision is no-go
6  Review a scenario in which the month-end has not yet occurred and confirm that the decision is no-go
7  Check that the decision, decision date and approvers are recorded

Expected
Blocking mode is not enabled unless every condition is met.
13 days (or no month-end in the period) is a no-go.
An earlier Salesforce date moves step 19 to at least 2 business days before it only if monitoring has run at least 14 days. If it has not, the issue is escalated and recorded.
The decision is recorded by the Solution Architect (owner of step 18).

---

Test Case Title: SF-10212.12 — Integration (Steps 3, 5, 6, 9, 13; 4.4): Inventory complete, dynamic IPs moved to static egress, alerting confirmed

Test Steps
1  Open the tracker Integrations tab and the section 4.4 integration list
2  Check the SFMC user list and installed package (API) list in the tracker (step 3)
3  For each caller (Marketing Cloud Connect, data ingestion feeds, journey and automation triggers via API, middleware, reporting extracts, third-party lead pages and vendors, agencies with UI access, Enhanced FTP) check for a source IP or "dynamic", an owner and a status (no TBD)
4  Check that each integration owner lists its run frequency (including quarterly and annual jobs)
5  For each dynamic-IP integration, check the story or step to move it to static egress, the recorded static IP and its approval
6  Check that each row in section 4.4 is marked confirmed for auth-failure alerting (step 13)
7  Check that Network Engineering documented corporate egress and VPN ranges and full-tunnel or split-tunnel for SFMC domains (step 5)
8  Check that Marketing Cloud Connect's core org is on Hyperforce (assumption) with evidence

Expected
No integration row has TBD for IP, owner or status at go/no-go. Every row has an IP or "dynamic" and an owner.
Every dynamic-IP integration has an approved static egress IP before blocking mode.
Each owner confirms auth-failure alerting, so a denied call is noticed.
Open items at the time of the check are listed as blockers for step 19.

---

Test Case Title: SF-10212.13 — Document review (Steps 16 and 17, Change Management): Knowledge article, runbook and teammate communication

Test Steps
1  Open the knowledge article for SFMC teammates and check it says VPN is required and how to request access if denied
2  Open the admin runbook and check that it covers adding and removing ranges, the monthly Access Log review, lockout, rollback, the Support path, and the MFA method check
3  Check that the documentation location is recorded (TBD in the draft)
4  Open the teammate email and Teams post and check the send date
5  Count the business days between the send date and the planned blocking date (step 19)
6  Check that the backup admin had the 15-minute walkthrough
7  Check that the support handoff names the owner for the first 30 days and the long-term owner

Expected
Both documents are published and complete.
The communication was sent at least 5 business days before blocking mode (4 business days fails).
The backup admin walkthrough is recorded.
The long-term allowlist owner and the documentation location are recorded or flagged as open.

---

Test Case Title: SF-10212.14 — Positive (AC-5, BR-1): Teammate on VPN or corporate network can login after blocking mode

Test Steps
1  Production-only: confirm that blocking mode is on at the EID and any BU with its own configuration (Restrict Logins by IP Address = Log Violations and Deny Access)
2  Connect a designated test teammate to the corporate VPN and confirm the VPN egress is in a User Interface or Any range
3  Open the SFMC login page and login with the teammate account (and complete MFA)
4  Open a few pages (Email Studio, Journey Builder) as that teammate
5  Repeat from the corporate office network
6  Repeat on a second business unit the teammate can access

Expected
Login succeeds from VPN and from the office network, and the teammate can work normally in each BU.
No denial entry appears for these logins in the Access Log.
No lockout ticket is raised.

---

Test Case Title: SF-10212.15 — Negative (AC-6, BR-1): Login from a non-allowlisted network is denied and logged

Test Steps
1  Production-only: confirm that blocking mode is on and that a second admin is available
2  Disconnect the VPN of a designated test teammate (not an admin) and use a network that is not in the allowlist, with Information Security's approval
3  Try to login to SFMC with the test teammate account
4  Record the exact error message
5  Login as an admin from an allowlisted network and open the Access Log
6  Find the denied attempt and check date and time, IP and login name
7  Reconnect the VPN and login again

Expected
Login is denied with a message that is recorded.
The attempt appears in the Access Log with date and time, IP and login name.
After reconnecting to VPN, the login succeeds.
The test teammate can raise an access request through the documented process (SF-10212.17).

---

Test Case Title: SF-10212.16 — Boundary (BR-1): Start IP and End IP edges of a range

Test Steps
1  Open the Login IP Allowlist and choose a range loaded for a corporate or VPN source (the approved list from Network Engineering)
2  Write the Start IP and End IP in the test result in masked form
3  Convert the tracker CIDR to the first and last address and compare it with Start IP and End IP in SFMC
4  With Network Engineering, check whether test hosts exist at the first address, the last address, one address below the Start IP and one address above the End IP
5  If hosts exist, try a UI login (blocking mode on) from each of the four addresses with a designated test teammate
6  If no host exists, record that only the configuration comparison (steps 2 and 3) was done

Expected
Start IP and End IP equal the tracker CIDR boundaries.
Logins from the first and last address succeed. Logins from one address below and one above are denied and logged.
If edge hosts are not available, the gap is recorded and the case is marked partially executed.

---

Test Case Title: SF-10212.17 — Process (Success metric: UI lockouts; Change Management): Lockout ticket handling and suspected malicious denials

Test Steps
1  After blocking mode, open FreshService and list tickets in the SFMC-IP-Allowlist category for the first business day, the first week, and the first 30 days
2  For each ticket, check the date raised, the date resolved and the resolution (range added, VPN fix, rejected)
3  Count the tickets still unresolved after 1 business day
4  Submit a test access request for a teammate who is denied (use the case from SF-10212.15) and follow it to resolution
5  Check that a request that looks malicious (for example repeated denials from an unknown IP in the Access Log) is sent to Information Security (infosec@healthequity.com) and that no range is added
6  Check the monthly Access Log review entry and the quarterly allowlist review date in the tracker

Expected
Teammate UI lockout tickets unresolved after 1 business day = 0.
Each resolved ticket has a matching tracker update when a range was added.
Suspected malicious denials are routed to Information Security and not added to the allowlist.
The monthly and quarterly review dates are in the tracker.

---

Test Case Title: SF-10212.18 — Integration (AC-7, BR-2): Every scheduled integration runs successfully with blocking on

Test Steps
1  Production-only: after blocking mode is on, take the list of scheduled integrations from the tracker Integrations tab
2  For each integration, check the next scheduled run, or ask the owner to trigger a run in an approved window
3  After each run, check the integration result on the owner's side (success) and the SFMC Access Log for denials from the integration's source IP
4  Confirm each call comes from an allowlisted egress IP with Login Source API or Any
5  Record the results per integration in the Hypercare tab

Expected
Each integration call succeeds and there is no denial for an integration IP in the Access Log.
Each result is recorded in the tracker with the owner's confirmation.
Any failure caused by IP denial is raised, the IP is validated, and the range is added through the process (SF-10212.5).

---

Test Case Title: SF-10212.19 — Negative (AC-8, BR-2): API token request from a non-allowlisted host is denied and logged

Test Steps
1  Production-only: confirm that blocking mode is on
2  From a test host that is not in the allowlist (approved by Information Security), request an API token using the test package credentials retrieved from the vault (do not write the credentials in the result)
3  Record the error response (status and message)
4  Login as an admin from an allowlisted network and open the Access Log
5  Find the denied request and check date and time, IP and the API user or package
6  Repeat the same request from an allowlisted egress host

Expected
The token request from the non-allowlisted host is denied and the response is recorded.
The attempt appears in the Access Log.
The same request from the allowlisted host succeeds.
No credentials appear in the result.

---

Test Case Title: SF-10212.20 — Negative (AC-9, BR-1, BR-2): Login Source scope is enforced for UI and API

Test Steps
1  Production-only: choose a range with Login Source = User Interface (a test documentation range or an approved real range, as the InfoSec contact allows)
2  Request an API token from inside only that range
3  Check that it is denied and logged
4  Login to the SFMC UI from a host inside only that range
5  Choose a range with Login Source = API and attempt a UI login from inside only that range
6  Check that it is denied and logged
7  If a range with Login Source = Any exists, test both a UI login and an API token request from inside only that range

Expected
A User Interface range allows UI login and denies API token requests.
An API range allows API requests and denies UI login.
An Any range allows both, and only with InfoSec justification.
Every denial appears in the Access Log. A mismatch is raised as a defect against BR-1 or BR-2.

---

Test Case Title: SF-10212.21 — Negative (BR-7, Step 19): Admin lockout safeguard when saving blocking mode

Test Steps
1  Production-only: during step 19, the admin opens Security Settings to change Restrict Logins by IP Address
2  Before saving, confirm the admin's current IP is inside an allowlisted User Interface (or Any) range and record the check
3  Confirm that the backup admin is on a separate allowlisted network
4  Check whether a step-up authentication or MFA prompt appears when saving, and record the method
5  Save blocking mode at the EID and each BU with its own configuration
6  Keep the admin session open until the second admin logs in successfully and confirms
7  Check the runbook for the step when the current IP is not allowlisted (do not save)
8  Record the time, both admin names and the confirmation

Expected
Blocking mode is saved only after the current IP check and with the second admin confirming login before the first admin logs out.
If the current IP is not allowlisted, the admin does not save and follows the runbook.
The MFA or step-up requirement (unverified in the draft) is recorded.
The evidence is saved in the tracker.

---

Test Case Title: SF-10212.22 — Regression (AC-14, BR-7): Either admin can return to monitoring mode

Test Steps
1  Production-only: after the runbook is published, schedule a walkthrough with the backup admin and the primary admin
2  The backup admin follows the rollback steps in the runbook, from a separate allowlisted network
3  Confirm that the backup admin can open Security Settings and has the required role (unverified which role is needed)
4  In an approved window, switch Restrict Logins by IP Address to Log Allowlist Violations (or walk through the screens without saving if the Standard Change does not allow a switch)
5  Confirm with a test teammate login from a non-allowlisted network that access is allowed in monitoring mode, then switch back to blocking mode if the switch was done
6  Repeat steps 2 and 3 for the primary admin
7  Check the Support path in the runbook for a full lockout

Expected
Either admin can return to monitoring mode using the runbook.
The result of the walkthrough is recorded. If the switch was not done live, only the walkthrough is passed, and the live switch is recorded as not tested.
Blocking mode is restored after the test.

---

Test Case Title: SF-10212.23 — Regression (AC-10, BR-3): Child BU login with allowlisted and non-allowlisted IPs

Test Steps
1  Production-only: confirm that blocking mode is on at the EID and that the child BU inherits the EID list
2  Login to the child BU with a designated test teammate from an allowlisted IP (VPN)
3  Login to the same child BU from a non-allowlisted IP, with the approval of Information Security
4  Check the Access Log for the denied attempt
5  Repeat for each BU that has its own configuration, and compare with its documented exception
6  Repeat for a BU that was changed after the range load (if any)

Expected
Login to the child BU succeeds from allowlisted IPs and is denied from non-allowlisted IPs.
The denied attempt is in the Access Log.
BUs with their own configuration behave the same after the mode matches the EID.

---

Test Case Title: SF-10212.24 — Regression (AC-11): Marketing Cloud Connect sync and Salesforce-initiated send complete with blocking on

Test Steps
1  Production-only: confirm that blocking mode is on and that the core org is on Hyperforce (so Marketing Cloud Connect IPs are auto-allowed)
2  Trigger or wait for a Marketing Cloud Connect sync from the core org to SFMC and check the sync status in SFMC
3  Trigger a Salesforce-initiated send (for example a test send to test.user@example.com using test data) and check delivery status
4  Check the Access Log for denials from Marketing Cloud Connect
5  Check the Salesforce core integration user and error logs for failures

Expected
Both the sync and the Salesforce-initiated send complete successfully.
No Marketing Cloud Connect denial appears in the Access Log.
If the core org is not on Hyperforce, the missing ranges are recorded as a defect and added through the process.

---

Test Case Title: SF-10212.25 — Regression (AC-12, success metric): Zero integration failures from IP denial over a full business cycle

Test Steps
1  After blocking mode, open the tracker Hypercare tab
2  Check that the Access Log was reviewed daily for the first 2 weeks and weekly after that, for 30 days
3  Check that the first full business cycle includes a month-end
4  For each integration owner, check the confirmation that the owner saw no failure caused by IP denial
5  Open the Access Log for the period and filter API denials
6  Count the integration failures caused by IP denial

Expected
Integration failures caused by IP denial = 0 across the full business cycle, including a month-end.
Every daily and weekly review has an entry and every integration owner has confirmed.
Quarterly or annual jobs that did not run in the period are listed and watched when they run.

---

Test Case Title: SF-10212.26 — Regression (AC-13, Timing rule): Salesforce enforcement date passes with no Salesforce-applied changes

Test Steps
1  Before the Salesforce enforcement date, take a screenshot of the EID and BU mode, the List Source and the full allowlist (mask real IPs in anything shared)
2  Save the screenshot in the tracker as the pre-date record
3  After the enforcement date passes, take the same screenshots
4  Compare the allowlist, the mode at each level and the List Source before and after
5  Check the Salesforce enforcement email (if any) and the date it gives

Expected
No range is added by Salesforce and no mode change is applied by Salesforce.
Blocking mode was already on with the validated list before the date.
Metric: Salesforce-applied changes on the enforcement date = 0.

---

Test Case Title: SF-10212.27 — Configuration (Step 1, Risks, Assumptions): Account prerequisites and prior Salesforce enforcement

Test Steps
1  Production-only: open SFMC Security Settings (read only)
2  Check that IP Allowlisting List Source exists (Enterprise 2.0 account)
3  Count the unique ranges and check that Salesforce recommendations are available
4  Check whether the account has the maximum allowlist size and what it is (unverified)
5  Check whether an allowlist entry has a description field (unverified)
6  Check the Access Log and the enforcement email for signs that Salesforce already enabled blocking (reports state enforcement began September 23, 2026)
7  If blocking is already on, list every range Salesforce appended and validate each against the inventory, and prune those without a source

Expected
The account is Enterprise 2.0 and the assumptions are confirmed or recorded as not met.
If blocking was already enforced by Salesforce, the feature is treated as verification and pruning, and appended ranges without a source are removed through the process.
Unverified items are recorded as answered with the result.

---

Test Case Title: SF-10212.28 — Security (4.3, Users and Journey): Only the named admins can edit Security Settings

Test Steps
1  Production-only: login to SFMC as the primary admin and as the backup admin
2  Open Security Settings and check that both can view and edit the allowlist and the mode
3  Open the user list and filter users with the role that grants Security Settings edit (confirm the role name with the SFMC admin, unverified)
4  Compare that list with the approved owners (primary admin plus one backup)
5  Login as a designated test user with an existing SFMC role that is not an admin (Marketing Ops)
6  Try to open Security Settings, change the mode and add a range
7  Check the Information Security and Network Engineering users cannot edit in SFMC (Information Security has tracker read access only)

Expected
Only the primary admin and one backup admin can edit Security Settings.
The non-admin user cannot open or edit Security Settings and gets a permission message that is recorded.
Any additional editor is raised and removed or documented. The named backup is recorded (TBD in the draft).

---

Test Case Title: SF-10212.29 — Data governance (4.3, 4.1): Access Log exports and evidence handling

Test Steps
1  Open the tracker and the folder where Access Log exports are stored
2  Check that exports (teammate login names and IPs) are stored only in the restricted tracker location
3  Check that no export, real IP range, login name or screenshot is attached to Aha!, a chat message or an unrestricted folder
4  Check that the examples in tickets and Aha! use only documentation ranges (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24)
5  Check that the monitoring findings are retained as audit evidence for SF-10015 and record the retention period (TBD, Information Security)
6  Check that the tracker holds no member PHI or PII

Expected
Access Log exports exist only in the restricted tracker.
No real ranges or login names appear outside it.
The retention period is recorded or marked as open. No member data is in the tracker.
Any leak of real ranges or names is reported to Information Security (infosec@healthequity.com) immediately.

---

Test Case Title: SF-10212.30 — Regression (Out of scope; 4.1 to 4.3): No Salesforce core change and no impact outside the SFMC login allowlist

Test Steps
1  Login to the Salesforce core org (read only; the QA sandbox can be used for the metadata comparison) as a System Administrator
2  Check that no metadata, flow, Apex, permission set, profile, Network Access or login IP restriction changed for this feature (check the deployment history and Setup Audit Trail for the change period)
3  Login to Salesforce core with a test user from a network that is not in the SFMC allowlist
4  Open a public CloudPage or landing page (a test page) without logging in
5  Check whether a file drop to Enhanced FTP works from a non-allowlisted host with the test account (outcome from the Support case)
6  Check that outbound sends and HTTP calls from SFMC to HealthEquity systems still work
7  Check cross-cloud connections still work

Expected
No Salesforce core metadata or login policy changes were made. Salesforce core login is not affected.
Public CloudPage traffic is not blocked. Result for Enhanced FTP is recorded and the Support case answer is attached (unverified in the draft).
Outbound traffic and cross-cloud connections are unchanged.
