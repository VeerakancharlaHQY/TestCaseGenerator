# SF-9633 — Client Console App Tabs update

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-9633 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Grooming Complete |
| POD | POD Team 4 (Sales Cloud, CPQ and CLM) |
| QA owner | Pooja Krishna |
| Dev owner | Manju Thomas |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-9633 |

## Requirements

### SF-9633-1 — Solution Architect requirements template

##### 1. Feature Overview

**Feature Name:** Client Console App Tabs update

**Aha!:** SF-9633

**Product Owner:** Bella Crawford

**Solution Architect:** LeighAnn Mountcastle

**Related Systems:** Salesforce Sales Cloud, Client Solutions Console (Lightning console app). POD Team 4 (Sales Cloud, CPQ and CLM).

**Business Stakeholder:** Sales Strat & Optimization (SteerCo group). Business SME: Ashley Graham. Feature created by John Kim.

**Problem Statement:** The Client Solutions Console’s Navigation Rules are not set to open Opportunity, Account, or Contact as subtabs. Converting a Lead, creating an Opportunity, or creating an Order opens each new record as its own workspace (primary) tab. The attached production screenshot shows nine primary tabs open during a single lead-to-order process. This tab clutter is a recurring source of frustration for console teammates.

**Research (SF-N-1081) confirmed:**

- Navigation Rules are app-level settings. They apply to every user of the console app.
- They cannot be varied by profile, and users can’t change them.
- They are set per object, and each one controls whether a record opens as a workspace tab or as a subtab of a related record.

This matches the business requirement that the change apply to all console users.

**Expected Outcomes:** Related records open as subtabs under a single workspace tab, so a teammate can work a lead through to an order without accumulating primary tabs.

**Success Metrics (OKRs/KPIs):** Binary. The change is complete when the updated Navigation Rules are live and the in-scope records open as subtabs. The business is not tracking a quantitative target.

##### 2. Solution Summary

**Proposed Solution Approach:** In App Manager, edit the Client Solutions Console app’s Navigation Rules for the in-scope standard objects. Change each from “Open as a Workspace Tab” to “Open as a Subtab of” its parent record, using the object’s existing lookup field:

**What’s the problem?**
In the Client Solutions Console, every record opens in its own new top-level tab. During one lead-to-order process, a teammate can end up with nine or more tabs open.

**What change is being requested?**
Related records should open as subtabs underneath the Account, so everything for one customer stays grouped under a single tab.

**What setting needs to be adjusted?**
Go to App Manager → Client Solutions Console → Edit → **Navigation Rules**, and change these:

| Object | Change to |
|---|---|
| Account | No change (stays its own tab) |
| Contact | Open as a subtab of Account |
| Opportunity | Open as a subtab of Account |
| Order | Open as a subtab of Account |

**Good to know**

- This is a setting change only, with no code. It applies to everyone who uses this app and can’t be set differently by profile (per research note SF-N-1081).
- Records can’t open under the Lead after conversion, because the setting only nests a record under a record it’s linked to. Account becomes the top tab instead.
- Custom objects, such as Agreements, are out of scope and will still open in their own tabs.

**Key Design Decisions:**

- **Account stays a workspace tab.** A Navigation Rule can only open a record as a subtab of a record that it looks up to. Account, Contact, and Opportunity have no lookup to Lead, so they can’t open as subtabs of the Lead after conversion. The achievable target is that Account is the workspace tab and Contact and Opportunity open under it. This differs from business acceptance criterion 1 and needs agreement in the business review (see Section 14).
- **Configuration only.** There are no Flows, code, or automation changes, which is consistent with the business scope.

##### 3. User Experience & Wireframes

**User Personas / Roles:** All Client Solutions Console teammates. Primarily these are Sales Strat & Optimization roles working leads, opportunities, and orders.

**Wireframes / Mockups Link:** N/A. The two screenshots on SF-9633 show the current state.

**User Journey Flow:**

1. The teammate opens or converts a Lead.
2. The Account opens as the workspace tab.
3. The Contact, Opportunity, and Order Agreement open as subtabs under that Account.
4. The teammate stays in one workspace from start to finish.

##### 4. Process Design

**Current State:** Every in-scope record opens as its own workspace tab. Teammates end up with many primary tabs during a single lead-to-order process and have to close them manually.

**Future State Process Flow:**

- Contact, Opportunity and Agreement (when applicable) open as subtabs of their Account.
- This applies when a record is opened from any entry point (related list, global search, list view, or record creation). If a teammate opens a Contact from global search, the console opens the Contact’s Account as the workspace tab and shows the Contact as a subtab.

**Business Rules:**

- Navigation Rules apply to all users of the app and can’t be varied by profile (SF-N-1081).
- If a record’s parent lookup is blank, the record opens as a workspace tab. An example is a Contact with no Account.
- Other console and Lightning apps are unchanged.

##### 4A. Functional Requirements & Acceptance Criteria

| **ID** | **Functional Requirement** | **Acceptance Criteria** |
|---|---|---|
| FR-1 | Contact opens as a subtab of Account | Given a teammate in the Client Solutions Console, when they open a Contact that has an Account, then it opens as a subtab under that Account’s workspace tab. |
| FR-2 | Opportunity opens as a subtab of Account | Given a teammate creates or opens an Opportunity with an Account, then it opens as a subtab under that Account’s workspace tab. |
| FR-3 | Order Agreement opens as a subtab of Account | Given a teammate creates or opens an Order, then it opens as a subtab under that Account’s workspace tab. |
| FR-4 | Lead conversion | Given a teammate converts a Lead, when they open the resulting records, then the Account is the workspace tab and the Contact and Opportunity are subtabs under it. |
| FR-5 | Account behavior unchanged | Given a teammate opens an Account, then it opens as a workspace tab, as it does today. |
| FR-6 | Blank parent fallback | Given a Contact, Opportunity, or Order with no parent populated, when it is opened, then it opens as a workspace tab without error. |
| FR-7 | No impact outside scope | Given the change is deployed, when a teammate opens any object not listed above, or uses another console app, then tab behavior is unchanged. |
| FR-8 | Business review before build | Given the design in Section 2, when it is reviewed with business users (i.e. Ashley Graham and others), then the business confirms the object-to-parent mappings before configuration starts. |
| FR-9 | Deployment and validation | Given QA completes FR-1 to FR-7 in sandbox, then the change is deployed to production and the business walks a full lead-to-order process to confirm the result. |

##### 5. Data Model & Data Design

**Platform:** Salesforce (Sales Cloud).

**Other Applications:** Aha! (tracking).

**Salesforce Objects:** Account, Contact, Opportunity, and Order (Navigation Rule settings only). Lead is referenced for conversion testing only.

**Salesforce Profiles:** None. The rules are app-level and apply to every user with access to the Client Solutions Console.

**Field-Level Security/Validations:** None. The rules use the existing AccountId and OpportunityId lookups.

**Data Governance Considerations:** None. No data is created, changed, or moved, and record-level access is unchanged.

**Page Layout Updates/Permission Sets:** None.

##### 6. Integration Design (Low/No Code)

**Integration Overview:** None. This is an internal Salesforce app configuration.

**Integration Type:** N/A

**Integration Flow:** N/A

**Data Mapping:** N/A

**Error Handling & Monitoring:** N/A

**Integration Ownership:** Salesforce team, POD Team 4.

##### 7. AI-Assisted Solution Components

**AI Application Usage in Design:** The solution has no AI component (AI-centric solution approved: No).

- Research note SF-N-1081 used AgentForce Coworker and Claude to confirm that Navigation Rules are app-level settings.
- Claude drafted this template from the SF-9633 feature description, comments, screenshots, and SF-N-1081.

##### 8. Testing Strategy

**Test Scenarios:**

1. Open a Contact from an Account’s related list, and also from global search. In both cases it opens as a subtab under the Account (FR-1).
2. Create an Opportunity from an Account. It opens as a subtab under the Account (FR-2).
3. Create an Order Agreement from an Account. It opens as a subtab under Account (FR-3).
4. Convert a Lead and open the resulting records. The Account is the workspace tab, and the Contact and Opportunity are subtabs (FR-4).
5. Open an Account from a list view. It opens as a workspace tab (FR-5).
6. Open a Contact with no Account. It opens as a workspace tab without error (FR-6).
7. Regression: open a custom object record, such as an Agreement, and confirm the behavior is unchanged. Open Contact, Opportunity, and Order in another console app and confirm the behavior is unchanged there too (FR-7).
8. Production: the business walks a full lead-to-order process (FR-9).

##### 9. Risks, Dependencies, Assumptions

**Risks:**

- **Expectations:** The business may expect records to open under the Lead after conversion, and Navigation Rules can’t do that.
- **Remaining clutter:** Custom objects such as Agreements will still open as primary tabs, so the business may see only partial relief.
- **Behavior change:** Teammates who open Contacts directly from search will see the Account workspace load as well.

**Mitigation Plans:**

- Demo the sandbox configuration in the business review before build (FR-8).
- State the custom-object exclusion clearly and offer a follow-up feature.
- Send the change notice described in Section 13.

**Dependencies:**

- N/A. The business requirements suggest checking whether other console apps share navigation behavior. SF-N-1081 confirms the rules are per app, so other apps are not affected.

**Assumptions:**

- The change can be made through configuration alone, with no code.
- It applies to all Client Solutions Console users.
- No profile needs the current behavior kept.

##### 10. Solution Review & Approval

**Review Stakeholders:**

- Bella Crawford (Product Owner)
- Ashley Graham (Business SME)
- LeighAnn Mountcastle (SA)
- Manju Thomas (Developer)
- Pooja Krishna (QA)

## Description / Business Requirement

Business has been unhappy about how the tabs work, we need to review with the business to see how we should update the settings for sub-tabs vs main tabs. This should hopefully reduce the frustration towards the excessive tabs.

* * *

Adding Kermeshea's findings below:

The Navigation Rules for Client Solutions Console are not set to open Opportunity, Account or Contact as subtabs. This is the source of frustration that Ashley Graham has mentioned.

[Screenshot attached in Aha!: current Navigation Rule settings]

Instead in the Lead Conversion, Opportunity and Order creation, the records are opening as new tabs, not subtabs. See screenshot below. We can update the standard object Navigation Rules through configuration. For custom objects, there is a bit more effort but we can accomplish the same thing.

[Screenshot attached in Aha!: resulting tab behavior]

* * *

#### Business Requirements

**Story / Epic Title:** Client Console App Tabs update
**Story ID (Aha! Feature Number):** SF-9633
**Business Area:** Sales Strat & Optimization
**Business SME's:** Ashley Graham
**Product Owner:** Bella Crawford
**Date:** Created 2026-06-10
**Target Release / Sprint:** 2026 Sprint 14 (11/23/2026 – 12/11/2026)
**Is AI-centric Solution approved?** No
**Platform(s):** Salesforce — Client Solutions Console (Sales Cloud; POD Team 4 — Sales Cloud, CPQ and CLM)
**Are there dependencies on other project(s), Features or Business Teams:** [unknown] — none currently listed on this record

##### 1. Business Context

**Problem statement:** Navigation Rules in the Client Solutions Console are not configured to open Opportunity, Account, or Contact records as subtabs. When converting a Lead, creating an Opportunity, or creating an Order, each record opens as a new primary tab instead. This produces an excessive number of open tabs and is a recurring source of frustration for console users.

**Business objective / success metric:** Reduce tab clutter in the Client Solutions Console by opening related records as subtabs under their parent workspace. Success is binary — the feature is complete when the Navigation Rule changes are live and records open as subtabs. The business is not tracking a quantitative target (e.g. tab counts or time saved).

**Requesting stakeholder(s) / sponsor:** Sales Strat & Optimization (SteerCo group). Raised by Ashley Graham; feature created by John Kim.

**Priority / urgency:** Internal efficiency / user experience. Business Impact Theme on the record is "Improve Customer Experience." No regulatory or contractual driver. Currently in Backlog, targeted at Sprint 14.

##### 2. Users & Use Case

**Primary user(s) of this feature:** All Client Solutions Console users — Sales Strat & Optimization roles working leads, opportunities, and orders. The change applies to every user of the console; no profile or role needs the current primary-tab behavior preserved.

**User story:** As a Client Solutions Console user, I want related records to open as subtabs under the record I'm working in, so that I can work a lead through to an order without accumulating dozens of primary tabs.

**Current-state workflow:** Navigation Rules for the Client Solutions Console are not set to open Opportunity, Account, or Contact as subtabs. When a user converts a Lead, creates an Opportunity, or creates an Order, each resulting record opens as its own primary tab. See the two screenshots above for current Navigation Rule settings and the resulting tab behavior.

**Desired future-state workflow:** Per the findings above, the target behavior is:

- Lead Conversion — the resulting Account, Contact, and Opportunity open as subtabs of the originating primary tab, not as new primary tabs.
- Opportunity creation — the new Opportunity opens as a subtab of the record it was created from.
- Order creation — the new Order opens as a subtab of the record it was created from.

In each case the user stays within a single primary workspace from start to finish.

##### 3. Functional Requirements

| # | Requirement | Priority | Notes |
|---|---|---|---|
| 1 | Update Navigation Rules in the Client Solutions Console so Account, Contact, and Opportunity open as subtabs rather than primary tabs | Must | Standard objects — achievable through configuration |
| 2 | Apply the same subtab behavior when converting a Lead, creating an Opportunity, and creating an Order | Must | These are the specific cases called out as problematic |
| 3 | Review the tab/subtab settings with the business before implementing | Must | Review session has not yet happened |

**Business rules / logic:** None beyond the tab/subtab parent-child relationships described in Section 2.

**Inputs required:** User navigation actions within the console (opening a record, converting a Lead, creating an Opportunity or Order).

**Outputs / deliverables:** Updated Navigation Rule configuration in the Client Solutions Console app; records render in the agreed tab position.

##### 4. Data Considerations — [Data Considerations - Not Applicable]

This is a navigation/UI configuration change. No data elements are created, modified, or moved, and there is no change to who can see what. Existing record-level access is unchanged.

##### 5. Integration & Dependencies

**Upstream/downstream systems affected:** None outside Salesforce. Scope is Client Solutions Console app configuration — Navigation Rules on Account, Contact, and Opportunity only.

**Known dependencies:** [unknown] — none recorded. Worth checking whether other console apps share navigation behavior for these objects.

**Third-party/vendor involvement:** None.

##### 6. Business Acceptance Criteria

- Given a user is working a record in the Client Solutions Console, when they convert a Lead, then the resulting Account, Contact, and Opportunity records open as subtabs under the originating primary tab rather than as new primary tabs.
- Given a user is in the Client Solutions Console, when they create an Opportunity from an Account, then the Opportunity opens as a subtab of that Account.
- Given a user is in the Client Solutions Console, when they create an Order, then the Order opens as a subtab of the record it was created from.
- Given the Navigation Rule changes are deployed, when a user navigates to any object not in scope for this change, then existing tab behavior is unchanged.
- Given the change is live in Production, when the requesting team walks a full lead-to-order process, then they confirm records open as subtabs throughout.

_Technical Solution Acceptance Criteria to be added by the Solution Architect (John Kim)._

##### 7. Scope Boundaries

**In scope:** Navigation Rule configuration in the Client Solutions Console app for Account, Contact, and Opportunity.

**Out of scope:**

- Custom objects — no custom objects are in scope for this change.
- Any automation. This is a Navigation Rule configuration change only; no Flows, approval processes, or other automation are created or modified.
- Preserving the existing primary-tab behavior for any profile or role — nobody needs it kept.
- Other console or Lightning apps outside the Client Solutions Console.
- Page layout or record page redesign.
- Changes to object permissions, profiles, or sharing.
- Any change to the underlying Lead Conversion, Opportunity, or Order creation logic itself.

##### 8. Assumptions & Open Questions

**Assumptions:**

- Navigation behavior for Account, Contact, and Opportunity can be changed through configuration alone, with no code.
- The change applies to all Client Solutions Console users rather than a subset of profiles.

##### 9. Supporting Materials

- [ ] Persona Journey Map attached — No
- [ ] Process flow diagram attached — No
- [ ] Sample data / field mapping attached (de-identified) — Not applicable
- [x] Screenshots attached — two images above showing current Navigation Rule settings and resulting tab behavior
- [ ] Related stories/epics linked — None
- [ ] Compliance or legal review status noted — Not applicable

## Notable Comments

None.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
