# SF-10212 — SFMC Mandatory Login IP Allowlist – Enable Blocking Mode Before Salesforce Enforcement - Enable in Production before 1/27/27(Standard Change)

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10212 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Grooming Complete |
| POD | POD Team 3 (SFMC, Grow the Core Pillar 1 and 4) |
| QA owner | Lucia Pomoli |
| Dev owner | Gaurav Thakur |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-10212 |

## Requirements

### SF-10212-1 — Solution Design — SFMC Mandatory Login IP Allowlist

Design status: Draft (v0.1, November 10, 2026). Definition of Ready not yet met: §5 contains TBD owners/dates.

##### 0. Header
| Feature name         | SFMC Mandatory Login IP Allowlist – Enable Blocking Mode Before Salesforce Enforcement                                                           |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| Aha! record          | [SF-10212](https://healthequity.aha.io/records/SF-10212?reference-class=Feature)                                                                |
| Product owner        | Angela Harvey                                                                                                                                    |
| Solution architect   | Kendall Mathewson                                                                                                                                |
| Business stakeholder | David Barksdale, Harley Erhman (Business SMEs); sponsors: Information Security, SFDC Tech Team                                                   |
| Related systems      | Salesforce Marketing Cloud Engagement (SFMC); Marketing Cloud Connect / Salesforce core; all inbound SFMC API callers; corporate network and VPN |
| Solution type        | Config (plus network-side egress remediation for any dynamic-IP integration)                                                                     |
| Executed by          | Both — Developer (Gaurav Thakur) executes SFMC config; SA coordinates inventory and approvals                                                    |
| Design status        | Draft                                                                                                                                            |
| Version & date       | v0.1 — November 10, 2026                                                                                                                         |

##### 1. Problem & Outcome

**Problem statement**

- Salesforce requires every SFMC account to run the Login IP Allowlist in blocking mode ("Log Violations and Deny Access"), with no opt-out and all accounts mandated by January 2027. ([005387198](https://help.salesforce.com/s/articleView?id=005387198&type=1))
- If HealthEquity has not enabled it, Salesforce will enable it, using our existing list plus Salesforce-recommended ranges. ([005387198](https://help.salesforce.com/s/articleView?id=005387198&type=1))
- The allowlist governs both UI login and API access, so an unvalidated list can lock out teammates and break every inbound integration whose source IP is missing. ([Login IP Allowlist](https://help.salesforce.com/s/articleView?id=mktg.mc_overview_ip_allowlist.htm&type=5))

**Expected outcome**

- Blocking mode is enabled at the EID and every BU, on HealthEquity's timeline, with a list Information Security has approved range by range.
- Every allowlisted range traces to a documented source, owner, and approval.
- A named owner reviews the allowlist and Access Log on a fixed cadence after go-live.

**Success metrics**

| Metric                                                                                                             | Baseline                        | Target                            | Measured in                                               | Owner                             |
|--------------------------------------------------------------------------------------------------------------------|---------------------------------|-----------------------------------|-----------------------------------------------------------|-----------------------------------|
| Legitimate denials in Access Log, final 14 days of monitoring mode                                                 | Count from week 1 of monitoring | 0                                 | IP Allowlist Tracker — Weekly Review tab                  | Gaurav Thakur                     |
| Inbound API integration failures caused by IP denial, first full business cycle after blocking (incl. a month-end) | N/A — blocking not yet on       | 0                                 | Tracker — Hypercare tab (Access Log + owner confirmation) | Integration owners / Lee Anderson |
| Teammate UI lockout tickets after blocking                                                                         | N/A                             | 0 unresolved after 1 business day | FreshService, SFMC-IP-Allowlist category                  | SFMC Admin                        |
| Allowlist ranges without an approved inventory row                                                                 | TBD at step 1                   | 0                                 | Tracker — Reconciliation tab                              | Gaurav Thakur                     |
| Salesforce-applied changes to our allowlist on the enforcement date                                                | N/A                             | 0                                 | Tracker — before/after screenshot comparison              | SFMC Admin                        |

##### 2. Solution at a Glance

**Approach** — This is a configuration change in SFMC Setup (Security Settings and Login IP Allowlist); no Salesforce core metadata or code is deployed. We build one approved IP inventory (corporate egress, VPN, integration egress, vendors), reconcile it against Salesforce's recommended ranges, and load approved ranges at the Enterprise (EID) level with the narrowest Login Source each source needs. We run monitoring mode ("Log Allowlist Violations") for about six weeks, spanning month-end and year-end, reviewing the Access Log weekly. HealthEquity enables blocking mode after the holiday period and before Salesforce's instance-specific date. Integrations with dynamic source IPs move to static egress before blocking.

**Key design decisions**

| Decision                      | Chosen                                                                                        | Alternative                  | Why                                                                              | Help article                                                                                                          |
|-------------------------------|-----------------------------------------------------------------------------------------------|------------------------------|----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| Where the list lives          | One EID-level list; all BUs inherit                                                           | Separate list per BU         | One list to maintain and audit; recommendations exist only at EID level          | [Define IP Allowlist Source](https://help.salesforce.com/s/articleView?id=sf.mc_overview_define_allowlist.htm&type=5) |
| Login Source per range        | Integration egress = API; corporate/VPN = User Interface; Any only with InfoSec justification | Any for every range          | Least privilege                                                                  | [Add IP Addresses](https://help.salesforce.com/s/articleView?id=sf.mc_overview_allowlist_ip.htm&type=5)               |
| Salesforce-recommended ranges | Accept only ranges matching an inventory source; reject the rest with rationale               | Accept all                   | Recommendations reflect observed logins and can include residential ISP ranges   | [Login IP Allowlist](https://help.salesforce.com/s/articleView?id=mktg.mc_overview_ip_allowlist.htm&type=5)           |
| Remote teammate access        | Require corporate VPN for SFMC UI                                                             | Allowlist home IPs           | Home IPs change and cannot be governed; VPN is a Salesforce-documented strategy  | [005387198](https://help.salesforce.com/s/articleView?id=005387198&type=1)                                            |
| Dynamic-IP integrations       | Static egress (gateway, NAT, or Elastic IP)                                                   | Allowlist broad cloud ranges | Broad ranges defeat the control                                                  | [005387198](https://help.salesforce.com/s/articleView?id=005387198&type=1)                                            |
| Who enables blocking mode     | HealthEquity, early January 2027                                                              | Salesforce auto-enforcement  | Controls timing; avoids unreviewed appended ranges; staff available for rollback | [005387198](https://help.salesforce.com/s/articleView?id=005387198&type=1)                                            |
| Monitoring window             | ~6 weeks (Dec 1, 2026 → Jan 2027)                                                             | 2-week minimum               | Must observe month-end and year-end jobs                                         | [005387198](https://help.salesforce.com/s/articleView?id=005387198&type=1)                                            |

**Out of scope**

- IP restrictions, login policies, or Network Access in Salesforce core or other clouds.
- Cross-cloud IPs (Salesforce states they are not affected).
- SFMC outbound traffic allowlisting on HealthEquity systems (sends, file transfers, HTTP GET/POST).
- Public visitor traffic to CloudPages/landing pages — not a login. _Unverified; confirm in step 1._
- Changes to integration business logic, client secrets, or installed package scopes.
- Other SFMC security remediation (see [SF-10015](https://healthequity.aha.io/records/SF-10015?reference-class=Feature)).

##### 3. Users & Journey
| Role                                           | What they do                                                           | Access held                                                                               |
|------------------------------------------------|------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| SFMC Administrator (Gaurav Thakur + 1 backup)  | Inventory config, load ranges, switch modes, review Access Log         | SFMC Administrator role with Security Settings edit (_Unverified which role is required_) |
| Information Security                           | Approve every range; decide residential/VPN policy; governance         | Tracker read access                                                                       |
| Network Engineering                            | Provide egress and VPN ranges; confirm VPN routing                     | None in SFMC                                                                              |
| Integration owners (Lee Anderson coordinating) | Supply source IPs; remediate dynamic egress                            | None in SFMC                                                                              |
| Marketing Ops / David Barksdale                | Identify agencies, vendors, third-party pages that log in or call APIs | Existing SFMC roles                                                                       |
| SFMC teammates                                 | Log in from VPN or office after cutover                                | No change                                                                                 |
| API integration accounts                       | Authenticate from allowlisted egress                                   | No change                                                                                 |
| # | Today                                  | After release                                                                      |
| 1 | Teammate logs in from any network      | **Teammate must be on corporate network or VPN**                                   |
| 2 | Integration calls SFMC API from any IP | **Integration calls from an allowlisted static egress IP**                         |
| 3 | Login from unknown IP succeeds         | **Login from unknown IP is denied and recorded in Access Log**                     |
| 4 | No process to add/remove ranges        | **FreshService request → InfoSec approval → admin adds range and updates tracker** |
| 5 | No periodic review                     | **Named owner reviews allowlist and Access Log on fixed cadence**                  |

**Wireframes** — N/A: no new UI; standard SFMC Setup screens only.

##### 4. Build Specification

###### 4.1 Data model

Platform: SFMC Engagement Setup (configuration only). No Salesforce core objects or fields change.

| Object                            | New/existing         | Field                                                                                                                                           | Type                                                                           | Required             | Purpose                         | PHI/PII?                                                |
|-----------------------------------|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|----------------------|---------------------------------|---------------------------------------------------------|
| Security Settings (EID)           | Existing             | Restrict Logins by IP Address                                                                                                                   | Picklist: Disabled / Log Allowlist Violations / Log Violations and Deny Access | Yes                  | Enforcement mode                | No                                                      |
| Security Settings (EID)           | Existing             | IP Allowlisting List Source                                                                                                                     | Picklist (Enterprise 2.0)                                                      | Yes                  | BUs inherit EID list            | No                                                      |
| Security Settings (each BU)       | Existing             | Restrict Logins by IP Address                                                                                                                   | Picklist                                                                       | If BU has own config | Must match EID after cutover    | No                                                      |
| Login IP Allowlist entry          | Existing             | Start IP, End IP, Login Source                                                                                                                  | IPv4; picklist Any / API / User Interface                                      | Yes                  | Allowed range and scope         | No                                                      |
| Access Log                        | Existing (read-only) | Date/time, IP, login name                                                                                                                       | System                                                                         | —                    | Evidence of violations          | **Yes — teammate login names and IPs (not member PHI)** |
| IP Allowlist Tracker (SharePoint) | New                  | Range ID, Start/End IP, CIDR, Source type, Source owner, Login Source, Justification, InfoSec approver, Approval date, Date loaded, Next review | Text/date                                                                      | Yes                  | System of record for each range | No member data; restrict access (network topology)      |

- Tracker tabs: Inventory, Salesforce Recommendations, Integrations, Weekly Review, Reconciliation, Hypercare.
- Use RFC 5737 documentation ranges (e.g., 203.0.113.0/24) in examples and tickets; never paste real ranges into Aha! or chat.
- Recommendations are only offered when the account has fewer than 100 unique ranges; maximum allowlist size is _Unverified_.
- A BU stops inheriting security settings once any of its own security settings has been changed ([Security Settings](https://help.salesforce.com/s/articleView?id=mktg.mc_overview_security_settings.htm&type=5)). Step 1 checks every BU.
- The allowlist entry has no confirmed description field (_Unverified_); the tracker carries justification.

###### 4.2 Automation & business rules

Automation: N/A — config-only; no Flow, Apex, or Automation Studio activity is built.

- **BR-1** In blocking mode, a UI login from an IP outside every range with Login Source "User Interface" or "Any" is denied and appears in the Access Log. ([Enable and Configure](https://help.salesforce.com/s/articleView?id=sf.mc_overview_enable_allowlisting.htm&type=5))
- **BR-2** In blocking mode, an API authentication from an IP outside every range with Login Source "API" or "Any" is denied and appears in the Access Log.
- **BR-3** A range added at EID level applies to every BU set to inherit the EID list.
- **BR-4** No range is loaded unless the tracker has a row with source owner, justification, and InfoSec approval.
- **BR-5** No residential ISP range is loaded; remote teammates use VPN. _Pending InfoSec confirmation._
- **BR-6** Blocking mode is not enabled until the Access Log shows zero unresolved legitimate denials for 14 consecutive days, including at least one month-end.
- **BR-7** Before saving blocking mode, the admin confirms their current IP is in an allowlisted UI range and stays logged in until a second admin confirms login.

###### 4.3 Security & access
| Profiles / permission sets | N/A in Salesforce core. In SFMC, limit Security Settings edit to Gaurav Thakur plus one backup admin (TBD — owner: Angela Harvey, needed by: Nov 20, 2026)                                                                                                                                                    |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Field-level security       | N/A — no fields added                                                                                                                                                                                                                                                                                         |
| Sharing / OWD              | N/A — no core objects touched                                                                                                                                                                                                                                                                                 |
| Page layouts               | N/A                                                                                                                                                                                                                                                                                                           |
| Data governance            | Access Log exports contain teammate login names and IPs: store only in the restricted tracker. Retain monitoring findings as audit evidence for [SF-10015](https://healthequity.aha.io/features/SF-10015?reference-class=Feature); retention period TBD — owner: Information Security, needed by: Dec 1, 2026 |

###### 4.4 Integrations

No data moves in this feature, but every inbound SFMC API caller is affected. Existing patterns and authentication are unchanged; only source egress may change. Denied integrations fail authentication; owners confirm auth-failure alerting before cutover. Monitoring: Access Log weekly during monitoring, daily for 2 weeks after blocking. Field mapping: N/A.

| Integration / caller                  | Source IP static?                                                                                        | Owner           | Status                                                                            |
|---------------------------------------|----------------------------------------------------------------------------------------------------------|-----------------|-----------------------------------------------------------------------------------|
| Marketing Cloud Connect (core → SFMC) | Hyperforce IPs auto-allowed ([005388930](https://help.salesforce.com/s/articleView?id=005388930&type=1)) | SFDC Tech Team  | Confirm core org is on Hyperforce — owner: Gaurav Thakur, needed by: Nov 20, 2026 |
| Data ingestion feeds                  | TBD                                                                                                      | TBD             | Open                                                                              |
| Journey / automation triggers via API | TBD                                                                                                      | TBD             | Open                                                                              |
| Middleware                            | TBD                                                                                                      | Lee Anderson    | Open                                                                              |
| Reporting extracts                    | TBD                                                                                                      | TBD             | Open                                                                              |
| Third-party lead pages / vendors      | TBD                                                                                                      | David Barksdale | Confirm whether they call SFMC APIs                                               |
| Agencies with UI access               | TBD                                                                                                      | Marketing Ops   | Open                                                                              |
| Enhanced FTP inbound file drops       | TBD                                                                                                      | TBD             | _Unverified whether the login allowlist applies to FTP; Support case in step 1_   |

###### 4.5 Code & reusable components

N/A — configuration only. No AI-assisted components.

###### 4.6 Proof of concept

N/A — monitoring mode serves as the production validation.

##### 5. Step-by-Step Build Plan

SFMC has no sandbox for Security Settings; all steps run in production. Monitoring mode blocks no one, so steps 10–12 are safe before the holidays.

| #  | Step                                                                                                                                | Type        | Owner                                        | Depends on | Done when                                                                                                                          |
|----|-------------------------------------------------------------------------------------------------------------------------------------|-------------|----------------------------------------------|------------|------------------------------------------------------------------------------------------------------------------------------------|
| 1  | Record current mode and List Source at EID and every BU; check for Salesforce enforcement email; open Support case for FTP question | Config      | Gaurav Thakur                                | —          | Mode per level documented; enforcement date known (target Nov 13, 2026)                                                            |
| 2  | Create IP Allowlist Tracker in restricted SharePoint                                                                                | Data        | Gaurav Thakur                                | —          | Workbook exists; access limited                                                                                                    |
| 3  | Pull SFMC user list and installed package (API) list                                                                                | Data        | Gaurav Thakur                                | 2          | Lists in tracker                                                                                                                   |
| 4  | Export Salesforce-recommended ranges into tracker                                                                                   | Data        | Gaurav Thakur                                | 1, 2       | Every recommendation has a row                                                                                                     |
| 5  | Obtain corporate egress and VPN ranges; confirm full- vs split-tunnel for SFMC domains                                              | Data        | Network Engineering                          | 2          | Ranges and tunnel mode documented                                                                                                  |
| 6  | Obtain source IPs for every integration and vendor in §4.4                                                                          | Data        | Lee Anderson; David Barksdale; Marketing Ops | 3          | Every row has an IP or "dynamic"                                                                                                   |
| 7  | Reconcile recommendations against inventory; accept/reject with rationale                                                           | Data        | Kendall Mathewson                            | 4, 5, 6    | No blank recommendation rows                                                                                                       |
| 8  | InfoSec approval of list, Login Source per range, and BR-5                                                                          | Config      | Information Security                         | 7          | Approver and date on every accepted row                                                                                            |
| 9  | Move each dynamic-IP integration to static egress (one step per integration)                                                        | Integration | Integration owner                            | 6          | Static IP recorded and approved                                                                                                    |
| 10 | Set List Source so BUs inherit EID (or document exceptions)                                                                         | Config      | Gaurav Thakur                                | 8          | Every BU inherited or documented                                                                                                   |
| 11 | Load approved ranges with Login Source                                                                                              | Config      | Gaurav Thakur                                | 8, 10      | Allowlist matches tracker 1:1                                                                                                      |
| 12 | Enable monitoring mode at EID and any BU with own config                                                                            | Config      | Gaurav Thakur                                | 11         | Mode = Log Allowlist Violations (target Dec 1, 2026)                                                                               |
| 13 | Integration owners confirm auth-failure alerting                                                                                    | Integration | Integration owners                           | 6          | Each §4.4 row marked confirmed                                                                                                     |
| 14 | Weekly Access Log review; add approved legitimate IPs (through cutover, incl. Nov 30 and Dec 31)                                    | Data        | Gaurav Thakur                                | 12         | Weekly entry for each week                                                                                                         |
| 15 | Build tracker summary for §1 metrics                                                                                                | Data        | Gaurav Thakur                                | 2          | All five metrics shown                                                                                                             |
| 16 | Write knowledge article and admin runbook                                                                                           | Config      | Gaurav Thakur                                | 8          | Published                                                                                                                          |
| 17 | Teammate communication: VPN required for SFMC from cutover                                                                          | Config      | Angela Harvey                                | 16         | Sent ≥ 5 business days before step 19                                                                                              |
| 18 | Go/no-go: BR-6 met, backup admin on separate allowlisted network, InfoSec sign-off                                                  | Config      | Kendall Mathewson                            | 9, 14      | Decision recorded                                                                                                                  |
| 19 | Enable blocking mode at EID and any BU with own config; follow BR-7                                                                 | Config      | Gaurav Thakur                                | 18         | Mode = Log Violations and Deny Access (target Jan 12, 2027; no later than Jan 21, 2027 or Salesforce's date, whichever is earlier) |
| 20 | Execute §6 tests; 30-day hypercare with daily Access Log check for 2 weeks                                                          | Config      | Lucia Pomoli; Gaurav Thakur                  | 19         | All AC rows pass                                                                                                                   |

Timing rule: if Salesforce's enforcement email sets an earlier date, move step 19 to at least 2 business days before it, provided step 12 has run ≥ 14 days.

##### 6. Acceptance Criteria & Test Scenarios
| ID           | Given                                            | When                                                           | Then                                                 | Test type   |
|--------------|--------------------------------------------------|----------------------------------------------------------------|------------------------------------------------------|-------------|
| AC-1         | Step 1 complete                                  | Reviewer opens tracker                                         | Mode and List Source documented for EID and every BU | UAT         |
| AC-2         | Recommendations exported                         | Reviewer opens Recommendations tab                             | Every range accepted or rejected with rationale      | UAT         |
| AC-3 (BR-4)  | Ranges loaded                                    | Allowlist compared to tracker                                  | Every range has an approved row; zero extras         | UAT         |
| AC-4 (BR-6)  | Monitoring ≥ 14 days incl. month-end             | Final Access Log review                                        | Zero unresolved legitimate denials                   | UAT         |
| AC-5 (BR-1)  | Blocking on                                      | Teammate logs in on VPN                                        | Login succeeds                                       | UAT         |
| AC-6 (BR-1)  | Blocking on                                      | Tester logs in with VPN off from non-allowlisted network       | Denied; attempt in Access Log                        | UAT         |
| AC-7 (BR-2)  | Blocking on                                      | Each scheduled integration runs                                | Calls succeed                                        | Integration |
| AC-8 (BR-2)  | Blocking on; test package credentials from vault | Token request from non-allowlisted host                        | Denied; attempt in Access Log                        | Integration |
| AC-9         | Range with Login Source = User Interface         | API token request from inside only that range                  | Denied                                               | Integration |
| AC-10 (BR-3) | Blocking on                                      | Login to child BU from allowlisted and non-allowlisted IPs     | Allowed and denied respectively                      | UAT         |
| AC-11        | Blocking on                                      | Marketing Cloud Connect sync and Salesforce-initiated send run | Both complete                                        | Regression  |
| AC-12        | Blocking on                                      | Full business cycle incl. month-end                            | Zero integration failures from IP denial             | Regression  |
| AC-13        | Salesforce enforcement date passes               | Allowlist compared to pre-date screenshot                      | No Salesforce-added ranges or mode changes           | Regression  |
| AC-14 (BR-7) | Runbook published                                | Backup admin walks through rollback steps                      | Either admin can return to monitoring mode           | UAT         |
| AC-15 (BR-5) | Ranges loaded                                    | Tracker source types reviewed                                  | No range has source type "residential"               | UAT         |

**Dependent user stories**

- [SF-10015](https://healthequity.aha.io/records/SF-10015?reference-class=Feature) — relates; shares audit evidence.
- Integration egress remediation stories — TBD, one per dynamic-IP integration; owner: Lee Anderson, needed by: Dec 4, 2026.

**Definition of Ready** — Not yet met: §5 contains TBDs and design status is Draft.

##### 7. Risks, Dependencies, Assumptions
| Type       | Description                                                                                                                                                                     | Impact | Mitigation / validation                                                      | Owner                |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|------------------------------------------------------------------------------|----------------------|
| Risk       | Salesforce may already have enforced blocking on our account; a third-party report states enforcement began for affected accounts Sept 23, 2026 (_Unverified for our instance_) | H      | Step 1 this week; if enforced, validate and prune Salesforce-appended ranges | Gaurav Thakur        |
| Risk       | Unlisted integration IP breaks a feed or journey trigger                                                                                                                        | H      | Steps 6, 13, 14; window spans month-end and year-end                         | Lee Anderson         |
| Risk       | Admin lockout when switching to blocking                                                                                                                                        | H      | BR-7; backup admin on separate allowlisted network; Support path in runbook  | Gaurav Thakur        |
| Risk       | Split-tunnel VPN sends SFMC traffic out home ISPs                                                                                                                               | H      | Step 5; route SFMC domains through tunnel before step 19                     | Network Engineering  |
| Risk       | Quarterly/annual jobs do not run during monitoring                                                                                                                              | M      | Owners list run frequency in step 6; owner-confirmed                         | Integration owners   |
| Risk       | Holiday freeze and reduced staff delay steps 14–18                                                                                                                              | M      | Monitoring starts Dec 1; blocking after holidays                             | Angela Harvey        |
| Risk       | Security Settings change may require step-up authentication (_Unverified_)                                                                                                      | L      | Admin confirms MFA method before step 19                                     | Gaurav Thakur        |
| Dependency | InfoSec approval of every range and BR-5                                                                                                                                        | H      | Step 8 by Nov 25, 2026                                                       | Information Security |
| Dependency | Network Engineering egress and VPN ranges                                                                                                                                       | H      | Step 5                                                                       | Network Engineering  |
| Dependency | Salesforce enforcement email for our instance                                                                                                                                   | H      | Named monitor TBD — owner: Angela Harvey, needed by: Nov 13, 2026            | Angela Harvey        |
| Assumption | Core org is on Hyperforce, so MC Connect IPs are auto-allowed                                                                                                                   | M      | Verify in step 1                                                             | Gaurav Thakur        |
| Assumption | Account is Enterprise 2.0 (List Source setting exists)                                                                                                                          | M      | Verify in step 1                                                             | Gaurav Thakur        |
| Assumption | Unique ranges stay under 100                                                                                                                                                    | L      | Count in step 4                                                              | Gaurav Thakur        |
| Assumption | No member PHI is processed by this feature                                                                                                                                      | L      | Access Log holds teammate data only                                          | Kendall Mathewson    |

##### 8. Change Management
| Knowledge article required? | Yes — (1) SFMC teammates: VPN required, how to request access if denied; (2) SFMC admins: runbook for adding/removing ranges, monthly Access Log review, lockout and rollback                                                                                                                                                                                               |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Documentation location      | TBD — owner: Angela Harvey, needed by: Dec 15, 2026                                                                                                                                                                                                                                                                                                                         |
| Training or communication   | Teammate email and Teams post ≥ 5 business days before cutover; 15-minute walkthrough for backup admin                                                                                                                                                                                                                                                                      |
| Support handoff             | First 30 days: Gaurav Thakur and backup admin. Long-term allowlist owner TBD (InfoSec vs. SFMC Admin) — owner: Angela Harvey, needed by: Dec 1, 2026. Cadence: monthly Access Log review, quarterly allowlist review, quarterly recheck of [Salesforce's published SFMC IPs](https://help.salesforce.com/s/articleView?id=mktg.mc_es_ip_addresses_for_inclusion.htm&type=5) |

Suspected malicious denials go to Information Security (infosec@healthequity.com), not the allowlist.

##### 9. Review & Approval
| Reviewer                            | Role                          | Decision | Date |
|-------------------------------------|-------------------------------|----------|------|
| Angela Harvey                       | Product Owner                 | Pending  | —    |
| Kendall Mathewson                   | Solution Architect            | Pending  | —    |
| Information Security (approver TBD) | Range approval and governance | Pending  | —    |
| Network Engineering (contact TBD)   | Egress / VPN ranges           | Pending  | —    |
| Gaurav Thakur                       | Developer / SFMC Admin        | Pending  | —    |
| Lucia Pomoli                        | QA                            | Pending  | —    |
| David Barksdale, Harley Erhman      | Business SMEs                 | Pending  | —    |

### SF-10212-2 — Overview Slides

(Requirement body is empty in Aha!.)

## Description / Business Requirement

### Business Requirements – PO → Solution Architect Handoff

#### Header Metadata

**Story / Epic Title:** SFMC Mandatory Login IP Allowlist – Enable Blocking Mode Before Salesforce Enforcement  
**Business Area:** Marketing Technology / Salesforce Marketing Cloud Engagement (SFMC)  
**Business SMEs:** TBD – Information Security, Network Engineering, Marketing Ops  
**Product Owner:** Angela Harvey  
**Date:** September 23, 2026  
**Target Release / Sprint:** Must complete before Salesforce enforcement (mandated by January 2027; instance-specific enforcement date arrives via email)  
**Is AI-centric Solution approved?** No (not AI-centric)  
**Platform(s):** Salesforce Marketing Cloud Engagement  
**Dependencies on other projects, Features, or Business Teams:** Information Security (IP range validation and approval); Network Engineering (egress IP inventory, VPN/proxy/NAT ranges); all teams owning API integrations into SFMC (integration source IPs must be allowlisted before blocking mode)

#### 1. Business Context

**Problem statement:** Salesforce is mandating that all Marketing Cloud Engagement accounts run the login IP allowlist in blocking mode (“Log Violation and Deny Access”). Enforcement is phased, with all accounts mandated by January 2027; Salesforce will automatically enable blocking mode on accounts that have not enabled it themselves. If HealthEquity does not proactively validate its allowlist, Salesforce-applied enforcement could block legitimate teammate UI logins and break API integrations (data feeds, journey triggers, middleware calls) originating from non-allowlisted IPs. There is no opt-out.

**Business objective / success metric:** Enable blocking mode on our own timeline with a fully validated IP allowlist, achieving zero teammate login disruptions and zero API integration failures attributable to IP denial. Secondary metric: at least two weeks of monitoring-mode log review completed with all legitimate denied IPs remediated before blocking mode is enabled.

**Requesting stakeholder(s) / sponsor:** Salesforce vendor mandate (no opt-out); internally sponsored by Information Security and the SFDC Tech Team as part of SFMC security posture work.

**Priority / urgency:** Vendor-mandated deadline with phased enforcement completing by January 2027. The enforcement date for our instance will be communicated by email; preparation must begin now to allow the recommended two-plus week monitoring window.

#### 2. Users & Use Case

**Primary user(s):** SFMC administrators (configuration), all SFMC teammates (UI login), API integration/service accounts (system access), Information Security (validation and ongoing governance).

**User story:** As an SFMC administrator, I want to validate and enable the login IP allowlist in blocking mode before Salesforce’s enforcement date, so that teammate access and API integrations continue without disruption and the account meets the mandated security control.

**Current-state workflow:** To be confirmed — the allowlist at our Enterprise (EID) and business unit (MID) levels is presumed disabled or in monitoring-only mode. Salesforce’s mandate applies to accounts not already in blocking mode; accounts already in blocking mode see no change.

**Desired future-state workflow:** (1) Admin inventories current allowlist configuration at EID and each configured BU. (2) Admin reviews and accepts Salesforce-recommended baseline IP ranges (generated from six months of successful authentications, available only when the total is under 100 unique ranges; provided at EID level only). (3) Admin compiles the complete inventory of legitimate access sources: corporate egress ranges, VPN ranges, remote-access paths, and every API integration’s source IPs. (4) Enable “Log Allowlist Violations” (monitoring mode) for at least two weeks. (5) Review the Access Log regularly and add legitimate denied IPs. (6) Enable “Log Violations and Deny Access” (blocking mode) at EID and applicable BU levels. (7) Stand up an ongoing maintenance process for allowlist review.

**Frequency & volume:** One-time enablement effort followed by ongoing periodic allowlist maintenance. Affects every UI login and every API call into SFMC, continuously.

#### 3. Functional Requirements
| # | Requirement                                                                                                                                                                                            | Priority (Must/Should/Could) | Notes                                                                                                                                                                                         |
|---|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | Inventory current IP allowlist configuration and mode at the Enterprise (EID) level and every BU (MID) with a BU-level configuration                                                                   | Must                         | Determines which Salesforce auto-enforcement scenario applies; BUs without their own configuration inherit the EID list                                                                       |
| 2 | Review, validate, and accept Salesforce-recommended baseline IP ranges                                                                                                                                 | Must                         | Recommendations are EID-level only, based on six months of successful authentications, only available if the total is under 100 unique ranges, and do not override existing configured ranges |
| 3 | Compile a complete inventory of legitimate access sources: corporate egress, VPN, remote teammate access paths, and all API integration source IPs                                                     | Must                         | Requires Network Engineering and integration owners; the highest-risk gap is unlisted API integration source IPs                                                                              |
| 4 | Enable monitoring mode (“Log Allowlist Violations”) for a minimum of two weeks                                                                                                                         | Must                         | Salesforce-recommended validation window to surface legitimate IPs missing from the list without blocking anyone                                                                              |
| 5 | Review the Access Log during the monitoring window and add legitimate denied IPs to the allowlist                                                                                                      | Must                         | Repeat until no legitimate denials remain                                                                                                                                                     |
| 6 | Enable blocking mode (“Log Violations and Deny Access”) at the EID level and applicable BU levels before the Salesforce enforcement date                                                               | Must                         | Applies to both UI login and API access; cross-cloud IPs are not impacted                                                                                                                     |
| 7 | Establish static egress for any API traffic currently originating from dynamic cloud IPs (static egress IP, proxy/API gateway, VPN routing, centralized cloud NAT, or smallest appropriate CIDR range) | Should                       | Only needed if integration traffic sources are dynamic; strategies are Salesforce-documented mitigations                                                                                      |
| 8 | Define ongoing allowlist maintenance: named owner, review cadence, and process for adding/removing ranges and reviewing Access Log denials                                                             | Should                       | Prevents post-enablement lockouts as network topology changes                                                                                                                                 |
| 9 | Document a runbook covering allowlist configuration, escalation path for lockouts, and how to request new IP additions                                                                                 | Could                        | Operational hygiene for admins and support                                                                                                                                                    |

**Business rules / logic:** In blocking mode, only allowlisted IPs can access SFMC via UI or API. Salesforce recommendations are provided at EID level only and only when under 100 unique ranges. Salesforce auto-enforcement rules if we take no action: an EID/BU already in blocking mode is unchanged; an EID in monitoring mode is switched to blocking with its existing list kept and Salesforce-recommended ranges appended; an EID with allowlisting disabled or no list gets blocking mode with Salesforce-recommended baseline ranges; a BU in monitoring mode is switched to blocking with recommended ranges appended; a BU with allowlisting disabled is switched to blocking using the enterprise-level list source; BUs without their own configuration inherit the EID configuration. Cross-cloud IPs are exempt. No customer opt-out exists.

**Inputs required:** Salesforce-recommended baseline IP list; SFMC Access Log data; network egress IP inventory (corporate, VPN, cloud); API integration source IP inventory from integration owners.

**Outputs / deliverables:** Validated, enforced IP allowlist in blocking mode at EID and applicable BU levels; monitoring-window findings log; ongoing maintenance process and runbook.

#### 4. Data Considerations

**Data elements involved:** IP addresses and CIDR ranges (infrastructure metadata); authentication/access log entries (timestamp, source IP, allow/deny outcome); integration service account identifiers. No member data elements are directly involved.

**Data sensitivity:** No PHI/PII/payment data is processed by this feature itself; however, the control protects an environment containing member contact data, so this is a security-relevant change. Flag for Information Security review (validation of accepted IP ranges).

**Data sources / systems of record:** SFMC Security Settings (allowlist configuration); SFMC Access Log; corporate network documentation (Network Engineering); integration architecture documentation.

**Retention / reporting needs:** None regulatory. Recommend retaining monitoring-window Access Log findings as evidence of validation for audit purposes.

#### 5. Integration & Dependencies

**Upstream/downstream systems affected:** Every system that calls SFMC APIs (data ingestion feeds, journey/automation triggers, middleware, reporting extracts) — after blocking mode, calls from non-allowlisted IPs will be denied. UI access for all teammates is also affected.

**Known dependencies:** Network Engineering (authoritative egress IP ranges); Information Security (approval of accepted ranges and governance model); integration owners (source IP confirmation per integration); Salesforce’s instance-specific enforcement date (communicated by email — must be tracked).

**Third-party/vendor involvement:** Salesforce (mandate owner and recommended IP list provider). Any third-party vendors or agencies that access SFMC directly (UI or API) must have their source IPs identified and allowlisted.

#### 6. Business Acceptance Criteria

- Given the current allowlist configuration has been inventoried, when the EID and each configured BU are reviewed, then the mode (disabled / monitoring / blocking) is documented for every level.
- Given Salesforce-recommended IP ranges are available, when an admin reviews them, then each range is validated against the known-legitimate access inventory and accepted or rejected with rationale.
- Given monitoring mode has been enabled for at least two weeks, when the Access Log is reviewed, then all legitimate denied IPs have been added to the allowlist and no legitimate denials remain.
- Given blocking mode is enabled, when a teammate logs in from an allowlisted IP, then access succeeds; when a login is attempted from a non-allowlisted IP, then access is denied and the attempt is recorded in the Access Log.
- Given blocking mode is enabled, when all scheduled API integrations execute over a full business cycle, then zero integration failures occur due to IP-based access denial.
- Given the Salesforce enforcement date arrives for our instance, when Salesforce evaluates the account, then blocking mode is already enabled with a validated list and no Salesforce-applied configuration changes occur.

#### 7. Scope Boundaries

**In scope:** SFMC Engagement login IP allowlist at the EID level and all BUs with their own configuration; both UI login and API access paths; monitoring-mode validation window; enabling blocking mode; establishing ongoing maintenance ownership; static egress remediation for any dynamic-IP integrations.

**Out of scope:** Cross-cloud IPs (explicitly not impacted per Salesforce); IP restrictions or login policies in Salesforce core CRM or other clouds; broader SFMC security remediation items tracked under separate features; changes to integration business logic (only source IP/egress changes are in scope).

#### 8. Assumptions & Open Questions

**Assumptions:** (1) Our EID/BUs are not already in blocking mode — if they are, this feature reduces to a verification task, since Salesforce makes no change to accounts already in blocking mode. (2) The account’s total unique ranges will remain under 100, keeping Salesforce recommendations available. (3) Salesforce’s enforcement notification email will arrive with enough lead time to complete the two-week monitoring window; proactive preparation removes this risk.

**Open questions:**

- What is the current allowlist mode at our EID and each BU? — Owner: SFMC Admin
- Has an enforcement-date email been received for our instance, and who monitors for it? — Owner: Angela / SFMC Admin
- Which integrations call SFMC APIs, and are their source IPs static? — Owner: Integration owners / Lee Anderson
- Who provides the authoritative corporate/VPN egress IP inventory? — Owner: Network Engineering
- Who owns ongoing allowlist maintenance and Access Log review after enablement? — Owner: TBD (Information Security vs. SFMC Admin)
- Do any third-party vendors or agencies access SFMC directly, and from what IPs? — Owner: Marketing Ops

#### 9. Supporting Materials

- Source: Salesforce Knowledge Article “Mandatory IP Allowlisting in Marketing Cloud Engagement” (article 005387198; published June 16, 2026; last updated September 4, 2026): https://help.salesforce.com/s/articleView?id=005387198&type=1
- Related Salesforce documentation: View the Access Log; Enable the Login IP Allowlist; Add IP Addresses to the Allowlist
- Compliance/security review status: Pending — Information Security to validate accepted IP ranges

## Notable Comments

- 2026-09-24 — Angela Harvey posted the planned steps: pull the user list and third-party API list in Production and work with David Barksdale on third-party Marketing Cloud pages (for example lead pages, which may bypass this process); deploy in Production but do not enable until January; implement before January 27 and launch after the holiday period.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
