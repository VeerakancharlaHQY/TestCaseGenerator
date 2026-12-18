# SF-10288 — Update Opportunity Team Roles and Contact Roles

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10288 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Grooming Complete |
| POD | POD Team 4 (Sales Cloud, CPQ and CLM) |
| QA owner | Pooja Krishna |
| Dev owner | Ashish Gupta |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-10288 |

## Requirements

### SF-10288-1 — Solution Design & Developer Requirements – Update Opportunity Team Roles and Contact Roles

**Draft for review.** Prepared from SF-10288, the source document (Opportunity Teams and Contact Roles.docx), Production/sandbox metadata, and aggregate record counts (no member or contact data queried).

##### Key Findings

1. **Two go-forward record types don't exist yet.** Small Market and Ent/Mid-Market are not in Production or the connected sandbox. Renewal exists. SAS exists with label "SPA" (API name `SAS`).
2. **Team Role picklist is shared with Account Teams.** Per Salesforce Help, adding, updating, or removing a team role applies to both account and opportunity teams. ~146,000 AccountTeamMember records use this picklist (mostly Service Delivery and Implementation roles). Account Team owner sign-off is required.
3. **Counts in the feature record don't match the source document.** Source lists 16 Contact Roles to remove (not 15), 8 to keep (not 9), and 19 Team Roles to keep (not 20).
4. **Remediation is small on open records.** Sales Development: 58 Opportunity Team records (all closed) and 3 Account Team records. Removed Contact Role values: 1,688 records, only 9 on open Opportunities.
5. **Older inactive values still on records** and not in the source doc: Partner Dev't Manager (1,284), Account Manager (364), Broker (15; 10 on open Opportunities), Proposal Cordinator (7), and others.
6. **PSGs alone may not grant team-edit rights.** By standard behavior, only the Opportunity owner or users above the owner in the role hierarchy can edit the Opportunity Team, independent of Opportunity sharing. "Modify All" on Opportunity bypasses this but is broad.
7. **"Enable on record type" is a layout task.** Neither related list is a record-type setting. OpportunityContactRole has no record types, so its Role values are org-wide across all Opportunity record types.

* * *

##### 1. Feature Overview

**Feature Name:** Update Opportunity Team Roles and Contact Roles

**Aha!:** SF-10288 (originating idea SF-I-285). Target: 2026 Sprint 14 (11/23–12/11/2026).

**Product Owner:** Bella Crawford

**Solution Architect:** John Kim

**Related Systems:**

- Salesforce Sales Cloud Production: Opportunity, OpportunityTeamMember, OpportunityContactRole, AccountTeamMember (shared picklist)
- CPQ/CLM (POD Team 4), pending the dependency scan
- Any downstream data warehouse extract that consumes these role values

**Business Stakeholder:**

- Cory Arthur (Business SME, Sales Strategy & Optimization)
- Zell (Broker → "Lead" decision)
- Proposed addition: Account Team / Service Delivery owner (shared Team Role picklist)

**Problem Statement:** Opportunity Team and Contact Roles aren't available on the go-forward Opportunity record types. Both role picklists reflect an older go-to-market structure: current roles are missing, and overlapping or obsolete values remain (e.g., Economic, Economic Buyer, and Economic Decision Maker all coexist). Deal participation is tagged inconsistently and MEDDICC coverage reporting is unreliable.

**Expected Outcomes:**

- Both related lists usable on Renewal and SAS now, and on Small Market and Ent/Mid-Market once those exist.
- Picklists offer only current values.
- Commercial teammates can maintain teams without permission errors.
- No existing record errors on save.

**Success Metrics (OKRs/KPIs):** None defined in SF-10288.

**Create Dashboard/Query to track performance in first month:** Not in scope. SF-10288 specifies no new reports or dashboards.

##### 2. Solution Summary

**Proposed Solution Approach:** Declarative configuration in five parts:

1. Add the Opportunity Team and Contact Roles related lists to the page layouts and Lightning record pages assigned to the target record types.
2. Update Team Roles in Setup → Team Roles.
3. Update the OpportunityContactRole `Role` picklist values.
4. Close the permission gap through permission set groups (option per Key Design Decision #4).
5. Remap only the 9 open-Opportunity Contact Role records. Leave closed records in place to preserve history.

**Key Design Decisions:**

1. **Treat Team Role changes as org-wide.** They affect Account Teams. Get Account Team owner sign-off. Confirm no Account Team automation, report, or default team references Sales Development before deactivating.
2. **Deactivate values rather than delete them.** Deactivation keeps the historical value on the record; deletion forces a replacement.
3. **Remediate open records only.** No open Opportunity Team records hold Sales Development, so Replace Team Role is not needed. For the 9 open Contact Role records, use a targeted manual or Data Loader update; a global Replace would also rewrite history.
4. **Team-edit permission model.**
   - Option A: rely on role hierarchy plus owner rights. No change if gaps are hierarchy-related only.
   - Option B: grant "Modify All" on Opportunity to a narrow PSG (e.g., Sales Ops or Deal Desk).
   - Option C: custom screen flow in system context to add/remove team members (Hybrid; Dev work).
   - Recommendation: Option A plus targeted Option B for Deal Desk. Escalate to C only if a specific team is still blocked.
5. **Change labels only, never API names,** for Inside Sales and Partner Manager, to protect reports and integrations.
6. **"Lead" as a Contact Role label** collides with the Lead object in reporting and conversation. Raise with Zell; consider "Broker Lead" if the rename is confirmed.

**Solution Classification:** Config (Hybrid only if Option C is chosen).

**Execution Path:** SA resolves decisions and runs the dependency scan. Developer (Ashish Gupta) builds in sandbox and deploys through the standard pipeline. Team Roles and picklist values deploy via StandardValueSet metadata; developer confirms exact value set names in the org.

##### 3. User Experience & Wireframes

**User Personas / Roles:** Account Executives (client, partner, broker), Partner Relationship Managers, Sales Managers, Business Development Specialists, Solutions Engineers, Proposal Writers, Deal Desk Analysts, Sales Support, Implementation Managers, Service Delivery, Executive Sponsors.

**Wireframes / Mockups Link:** Not required. Standard related lists; sandbox screenshots used for UAT serve as reference.

**User Journey Flow:**

1. Teammate opens an Opportunity on Renewal or SAS.
2. In Opportunity Team, selects Add Team Members, chooses a user, Team Role (current values only), and access level, then saves.
3. In Contact Roles, adds a Contact, chooses a Role (8 values), optionally marks Primary, then saves.

**Data Model/Schema Design (Data Cloud/Data Bricks):** No schema change. If a Data Cloud or Databricks extract maps Role values, update its value mapping to match the deactivations. SA to confirm whether any such extract exists.

##### 4. Process Design

**Current State:**

- Opportunity Team is on the HealthEquity Opportunity layout(s) only.
- Contact Roles likely on the same layouts only.
- ~5,700 Opportunity Team records and ~37,000 Contact Role records have no role.

**Future State Process Flow:** Same native add/edit/remove flow, available on all go-forward record types, with a clean value set.

**Automation Components:** No new automation. Review existing: ~256,000 Opportunity Team records carry "Opportunity Owner," suggesting automation auto-adds the owner. Confirm it fires on Renewal and SAS; extending it is a candidate follow-on feature if not.

**Trigger Conditions:** Not applicable.

**Business Rules:**

- Contact Role retention follows MEDDICC; Economic Buyer is the single "E" value.
- No value is remapped or renamed until its open question is resolved.
- Hold the Broker → Lead rename if not confirmed by build start.

##### 5. Data Model & Data Design

**Platform:** Salesforce Sales Cloud (Production; build in sandbox).

**Other Applications:** CPQ/CLM, pending the scan.

**Salesforce Objects:** Opportunity (layouts and Lightning pages only), OpportunityTeamMember.TeamMemberRole, OpportunityContactRole.Role, AccountTeamMember.TeamMemberRole (indirectly affected).

**Team Role changes:**

| Action | Values |
|---|---|
| Add (8) | Partner Account Executive, Broker Account Executive, Growth Account Executive, Benefits Strategy Consultant, Solutions Engineer, Proposal Writer, Deal Desk Analyst, Sales Support |
| Deactivate (1) | Sales Development (58 OTM / 3 ATM records, 0 open) |
| Keep (19) | Account Executive, Broker Manager, Partner Manager (API: Partner Relationship Manager), Sales Manager, Inside Sales, Opportunity Owner, COBRA/DB Implementation Manager, Implementation Manager, COBRA/DB Partner Service Analyst, Partner Service Analyst, Transition Account Executive, Transition Broker Manager, Transition Partner Manager, Transition Service Delivery Manager, Service Delivery - RAS, Service Delivery - COBRA, Service Delivery - All, Engagement Consultant, Executive Sponsor |

**Contact Role changes:**

| Action | Values |
|---|---|
| Keep (8) | Broker (rename pending), Economic Buyer, Evaluator, Executive Sponsor, Partner - Account Executive, Partner - Analyst, Partner - Practice Leader, Partner - Producer |
| Deactivate (16) | Business User, Coach, Decision Maker, Economic, Economic Decision Maker, Finance, General Agent, Human Resources, Influencer, Marketing Agent, Purchasing, Referral Source, Technical, Technical Buyer, User, Other |

**Salesforce Profiles:** No profile changes. Permission set groups only.

**Field-Level Security/Validations:**

- Confirm Read/Edit FLS on TeamMemberRole, OpportunityAccessLevel, Role, and IsPrimary for Commercial PSGs.
- Search validation rules on both objects for hard-coded role values.

**Data Governance Considerations:**

- Business contact PII only; no PHI or member data.
- The team-edit permission change alters who can grant Opportunity access; route through the standard access review.
- Preserve history: no mass replace on closed records.

**Page Layout Updates/Permission Sets:**

- Add both related lists to every layout and Lightning record page assigned to Renewal and SAS (later Small Market and Ent/Mid-Market) for Commercial profiles.
- Opportunity Team related list columns: User, Team Role, Opportunity Access.
- PSG changes per Decision #4.

##### 6. Integration Design (Low/No Code)

**Integration Overview:** No new integration.

**Integration Type:** Not applicable. Downstream consumers only.

**Integration Flow:** Not applicable.

**Data Mapping:** Proposed remap for the 9 open Contact Role records (SME to approve):

| Current | Proposed |
|---|---|
| Economic Decision Maker | Economic Buyer |
| Decision Maker | Economic Buyer or Evaluator (SME decides per record) |
| Technical | Evaluator |
| Human Resources | Evaluator |
| Business User | Evaluator |
| Other | Blank |

**Error Handling & Monitoring:** After deployment, the developer runs a one-time check confirming no new OpportunityTeamMember or OpportunityContactRole records carry deactivated values:

```sql
SELECT Role, COUNT(Id) FROM OpportunityContactRole WHERE CreatedDate >= [release date] GROUP BY Role
```

If deactivated values appear, an API or integration is writing them; the SA follows up with the owning team.

**Integration Ownership:** SA (John Kim) owns the dependency scan. Owning teams own any downstream extracts.

##### 7. AI-Assisted Solution Components

**AI Application Usage in Design:** Used for document analysis, count reconciliation, and impact queries. No AI in the delivered solution.

**Suggested Prompts:**

- "Search the org metadata for any Flow, Apex, validation rule, report filter, or list view that references these Team Role values: [list]."
- "Generate UAT test scripts for Opportunity Team and Contact Roles on the Renewal and SAS record types from these acceptance criteria."
- "Draft a one-page teammate knowledge article explaining the new Opportunity Team and Contact Role values and when to use each."

##### 8. Solution Design Code / Technical Artifacts

**Code Artifacts:**

- Metadata: StandardValueSet updates for team roles and contact roles.
- Opportunity Layout and FlexiPage updates.
- PermissionSet and PermissionSetGroup changes.
- Data Loader CSV for the 9 remapped records.
- Code only if Option C is chosen.

**Repository / Location:** Standard Salesforce source repo and branch for POD Team 4.

**Reusable Components:** The pre- and post-deploy count queries can be saved as a reusable validation script.

##### 11. User Story Readiness

**Dependent User Stories (proposed split):**

1. Add related lists to Renewal and SAS layouts and Lightning pages.
2. Update Team Role values.
3. Update Contact Role values.
4. Permission model.
5. Open-record remediation.
6. Small Market and Ent/Mid-Market layouts (blocked until those record types exist).

**Acceptance Criteria:** The seven criteria on SF-10288, plus:

- An Account Team member record holding Sales Development displays and saves without error.
- The Account Team role picklist shows the eight new values, approved by the Account Team owner.
- The 9 open Contact Role records show their approved mapped values.
- A user on a non-go-forward record type sees the same Contact Role list (expected; picklist is org-wide).

**Definition of Ready Checklist:**

- [ ] Open questions 1–5 and 7 answered by the SME
- [ ] Account Team owner sign-off on the shared picklist
- [ ] Permission option chosen by the SA and access review scheduled
- [ ] Record type availability confirmed for Small Market and Ent/Mid-Market
- [ ] Dependency scan complete
- [ ] Counts corrected in the SF-10288 description

##### 12. Testing Strategy

**Test Approach:** Sandbox functional test per record type and persona; Account Team regression; re-run reports that filter on these roles before and after the change.

**Test Scenarios:**

1. Add, edit, and remove a team member on Renewal and on SAS as the owner, a manager, and a peer outside the hierarchy.
2. Both picklists show exactly the expected values.
3. Edit and save a closed Opportunity whose Contact Role holds a deactivated value; saves without error.
4. Edit an Account Team member holding Sales Development; saves without error.
5. Owner auto-add automation behavior on the new record types.
6. Existing MEDDICC and coverage reports return consistent results.

##### 13. Change Management

**Knowledge Article Required:** Yes. Role definitions and when to use each, how to add a team member or contact role, and who can edit the team.

**Documentation Location:** Sales Strategy SharePoint (alongside the source document) and the internal Salesforce knowledge base.

**Documentation Summary:** What changed and why (MEDDICC alignment); value list with one-line definitions; where historical values still appear in reports and why.

##### 14. Risks, Dependencies, Assumptions

**Risks:**

1. Team Role changes alter Account Teams, which Service and Implementation rely on.
2. PSGs may not grant team-edit rights, given the hierarchy rule.
3. Small Market and Ent/Mid-Market may not exist by Sprint 14.
4. Unresolved naming questions may stall the build.
5. "Lead" label may be confused with the Lead object.
6. Integrations or automation may write deactivated values.

**Mitigation Plans:**

1. Account Team owner sign-off, plus sandbox verification during build.
2. SA selects the permission option before sprint start; developer verifies it in the sandbox.
3. Split the record-type work into its own story so the rest ships on time.
4. Decision deadline about one week before sprint start; hold unresolved items.
5. Propose an alternate label.
6. Dependency scan before build, plus the post-deploy check in Section 6.

**Dependencies:** Go-forward record types (delivering feature unknown; link in Aha! once identified); SME decisions; Zell's confirmation of the Broker rename; POD Team 4.

**Assumptions:** Deactivation preserves values on existing records. The source document is the approved list. Legacy inactive values already on records (Partner Dev't Manager, Account Manager, Broker, and others) stay out of scope unless the SME says otherwise.

**Additional questions for review:**

- Are "HealthEquity Opportunity" and "HealthEquity Opportunity -500+" meant to become Small Market and Ent/Mid-Market, or are those new record types?
- Should the 10 open Opportunity Team records on the inactive "Broker" role be remapped to Broker Account Executive?
- Should the inactive "Proposal Cordinator" value (7 records) be retired in favor of Proposal Writer?

##### 15. Solution Review & Approval

**Review Stakeholders:** Bella Crawford (PO), John Kim (SA), Cory Arthur (SME), Account Team / Service Delivery owner, Ashish Gupta (Dev), Pooja Krishna (QA), access reviewer for PSG changes.

**Approval Status:** Draft. Not submitted.

**SA Estimate:** 2 (decisions, dependency scan).

**Dev Estimate:** 3 (per Aha!). Holds for Config; revisit if Option C is selected.

**QA Estimate:** 2 (proposed).

##### 16. Developer Steps

**Before starting**

- Confirm with the SA that these are resolved: SME naming decisions, Account Team owner sign-off, chosen permission option, and open-record mapping.
- Skip anything still unresolved (Broker → "Lead", Inside Sales relabel, Account Executive and Broker Manager changes). Don't build placeholders.

**Sandbox: pre-build**

- Run role counts on OpportunityTeamMember, OpportunityContactRole, and AccountTeamMember; save as the baseline.
- Search Flows, Apex, validation rules, reports, list views, and default team settings for references to Sales Development and the 16 Contact Role values being removed. Send any hits to the SA before continuing.

**Sandbox: build**

- Setup → Team Roles: add the 8 new values.
- Setup → Team Roles: deactivate Sales Development. Do not delete it, and do not run Replace Team Role.
- Object Manager → Opportunity Contact Role → Role: deactivate the 16 values in Section 5. Do not delete them.
- Change labels only for approved relabels. Never change API names.
- Add the Opportunity Team related list to layouts and Lightning record pages assigned to Renewal and SAS (label "SPA") for Commercial profiles. Columns: User, Team Role, Opportunity Access.
- Add the Contact Roles related list to the same layouts and pages.
- Apply the chosen permission option to the Commercial permission set groups.
- Confirm FLS on TeamMemberRole, OpportunityAccessLevel, Role, and IsPrimary.

**Sandbox: verify**

- Confirm the 8 new roles appear in the Account Team role picklist and Sales Development no longer does.
- Edit and save an Account Team member and a closed Opportunity Contact Role that each hold a deactivated value. Both save without error.
- Test team add, edit, and remove as an Opportunity owner, a manager, and a peer outside the owner's role hierarchy.
- Confirm whether owner auto-add automation fires on Renewal and SAS; report the result to the SA.

**Deploy**

- Retrieve metadata into the POD Team 4 repo: StandardValueSets, layouts, FlexiPages, permission sets/PSGs.
- Deploy through the standard pipeline.
- Hand off to QA (Pooja Krishna) to test against the Section 11 acceptance criteria.

**Production: post-deploy**

- Update the 9 open-Opportunity Contact Role records using the SME-approved mapping (Data Loader or manual).
- Run the post-deploy check from Section 6.
- Re-run the baseline counts and confirm closed-record values are unchanged.
- Post the results as a comment on SF-10288.

**Later (separate story)**

- Add both related lists to the Small Market and Ent/Mid-Market layouts once those record types exist.

## Description / Business Requirement

need to add/remove/edit Opportunity Team Role options
refer to:
<SharePoint link omitted>

[note: if picklist(s) are global, changes can apply to global picklist]

* * *

#### Business Requirements

**Story / Epic Title:** Update Opportunity Team Roles and Contact Roles
**Story ID (Aha! Feature Number):** SF-10288
**Business Area:** Sales Strategy & Optimization
**Business SME(s):** Cory Arthur
**Product Owner:** Bella Crawford
**Date:** 10/09/2026 | **Target Release / Sprint:** 2026 Sprint 14 (11/23/2026 - 12/11/2026)
**Is AI-centric Solution approved?** No
**Platform(s):** Salesforce - Sales Cloud (Opportunity, Opportunity Team Member, Opportunity Contact Role)
**Dependencies on other projects / Features / Business Teams:**

- Originating idea SF-I-285 (Has research in)
- Requires the go-forward Opportunity record types (Small Market, Ent/Mid-Market, Renewal, SAS) to exist and be deployed - [unknown] which feature delivers them and whether they are already in Production
- Sales Strategy sign-off on three open naming decisions (see Section 8)
- POD Team 4 (Sales Cloud, CPQ and CLM)

##### 1. Business Context

**Problem statement:** Opportunity Team is only enabled on the legacy HealthEquity Opportunity record type, and Opportunity Contact Roles are not enabled across the go-forward record types. The role picklists on both also reflect an older go-to-market structure - they are missing roles for functions that exist today (Solutions Engineer, Deal Desk Analyst, Proposal Writer, and others) and carry a number of overlapping or obsolete values, particularly on Contact Roles where Economic, Economic Buyer, and Economic Decision Maker all coexist. The result is inconsistent tagging of who is on a deal and unreliable reporting on deal participation and MEDDICC coverage. Now, because the new record type model is being stood up and the roles need to be correct before volume accumulates on the new types.

**Business objective / success metric:** Opportunity Team and Contact Role are available and usable on all go-forward record types, and the active values on both match the current Commercial org. Measurable target: [unknown - no success metric has been defined on the record].

**Requesting stakeholder(s) / sponsor:** Sales Strategy & Optimization (SteerCo group: Sales Strat & Optimization). Business SME: Cory Arthur.

**Priority / urgency:** Internal efficiency. Business Impact Theme is Opex - Run the Business; Risk is Green (on track). No regulatory or contractual deadline. Target is Sprint 14.

##### 2. Users & Use Case

**Primary user(s):** Commercial teammates - Account Executives (client, partner, broker), Partner Relationship Managers, Sales Managers, Business Development Specialists, Solutions Engineers, Proposal Writers, Deal Desk Analysts, Sales Support, Implementation Managers, Service Delivery, and Executive Sponsors.

**User story:** As a Commercial teammate working an Opportunity, I want to add internal team members and external contacts using roles that reflect how we actually sell today, so that deal participation is captured consistently and reports on coverage and MEDDICC are trustworthy.

**Current-state workflow:** Opportunity Team is enabled on the HealthEquity Opportunity record type only. Opportunity Contact Roles appears to be enabled on that same record type only. Both picklists contain legacy values, and several roles in use today have no matching value. It is not confirmed that all Commercial teams currently hold the permissions needed to create, modify, or remove Opportunity Team members.

**Desired future-state workflow:**

1. Opportunity Team is enabled on the Renewal and SAS record types, in addition to HealthEquity Opportunity.
2. Opportunity Contact Roles is enabled on Small Market, Ent/Mid-Market, Renewal, and SAS.
3. Eight new Team Role values are added (listed in Section 3).
4. Sales Development is deactivated as a Team Role.
5. Contact Role values are reduced to the nine marked Keep; fifteen are deactivated.
6. Permissions are granted or confirmed via permission set groups so Commercial teammates can add/edit/remove Opportunity Team members and add Contact Roles.
7. A teammate opens an Opportunity on any go-forward record type, adds team members and contacts, and the role picklists offer only current, correct values.

**Frequency & volume:** Roles are selected on essentially every Opportunity, so this is continuous rather than episodic. [unknown - Opportunity volume per month, and the count of existing Opportunity Team Member and Opportunity Contact Role records currently holding a value marked for removal.]

##### 3. Functional Requirements

| # | Requirement | Priority | Notes |
|---|---|---|---|
| 1 | Enable Opportunity Team on the Renewal and SAS record types | Must | Already enabled on HealthEquity Opportunity |
| 2 | Enable Opportunity Contact Roles on Small Market, Ent/Mid-Market, Renewal, and SAS | Must | Appears already enabled on HealthEquity Opportunity - confirm |
| 3 | Add eight Team Role values: Partner Account Executive, Broker Account Executive, Growth Account Executive, Benefits Strategy Consultant, Solutions Engineer, Proposal Writer, Deal Desk Analyst, Sales Support | Must | API names [unknown] - PO to confirm exact spelling/capitalization |
| 4 | Deactivate the Sales Development Team Role (will also remove from account team) | Must | Only Team Role marked for removal |
| 5 | Retain the 20 Team Role values marked Keep in the source document | Must | No change to API names |
| 6 | Deactivate 15 Contact Role values: Business User, Coach, Decision Maker, Economic, Economic Decision Maker, Finance, General Agent, Human Resources, Influencer, Marketing Agent, Purchasing, Referral Source, Technical, Technical Buyer, User, Other | Must | Counted from source doc; note "Other" is included in the remove list |
| 7 | Retain nine Contact Role values: Broker, Economic Buyer, Evaluator, Executive Sponsor, Partner - Account Executive, Partner - Analyst, Partner - Practice Leader, Partner - Producer | Must | Eight confirmed Keep plus Broker pending rename - see #8 |
| 8 | Rename the Broker Contact Role to "Lead" if confirmed | Should | Pending confirmation from Zell - hold if unconfirmed at build time |
| 9 | Grant or confirm permissions via permission set groups so Commercial teams can create, modify, and remove Opportunity Team members and add Contact Roles | Must | Which PSGs and which teams: [unknown] - SA to identify |
| 10 | Confirm whether the affected picklists are global value sets; if so, apply changes at the global picklist level | Must | Noted on the original ticket; a global change may affect objects outside this scope |
| 11 | Define and apply handling for existing records that reference deactivated values | Must | Bulk remap vs. leave-in-place is an open decision - see Section 8 |

**Business rules / logic:** No calculations, thresholds, or approval hierarchies. The governing rules are naming and taxonomy decisions, several of which are unresolved (Section 8). Contact Role retention is informed by MEDDICC - Economic Buyer is kept specifically on that basis.

**Inputs required:** The role tables in Opportunity Teams and Contact Roles.docx (Sales Strategy SharePoint), as approved by the Business SME.

**Outputs / deliverables:** Updated Opportunity Team Role and Opportunity Contact Role value sets, record type enablement, and permission set group updates. No new reports, notifications, or file feeds.

##### 4. Data Considerations

**Data elements involved:** Salesforce configuration metadata (picklist/value set entries, record type settings, permission set groups) and the Opportunity Team Member and Opportunity Contact Role junction records that reference those values. Opportunity Contact Role rows point at Contact records containing business contact information (name, title, employer); no member-level data is involved.

**Data sensitivity:** No PHI. No member PII, account numbers, or payment data. Business contact PII only. No security or compliance review anticipated on data grounds - but see Requirement 9, as permission set group changes alter who can edit Opportunity Team membership and should be reviewed on that basis.

**Data sources / systems of record:** Salesforce Production (Sales Cloud).

**Retention / reporting needs:** No regulatory reporting tie-in. No 1099-SA, 5498-SA, or W-2 Box 12 impact.

##### 5. Integration & Dependencies

**Upstream/downstream systems affected:** Any report, dashboard, list view, or automation filtering on Opportunity Team Role or Opportunity Contact Role. Possible touchpoints with CPQ and CLM given the POD assignment, and with any downstream reporting or data warehouse extract that consumes these values - [unknown], SA to confirm the dependency scan.

**Known dependencies:** The four go-forward Opportunity record types must exist. Three naming decisions must be resolved before the picklist changes are final.

**Third-party / vendor involvement:** None identified.

##### 6. Business Acceptance Criteria

- Given a user on the Renewal or SAS record type, when they open an Opportunity, then the Opportunity Team related list is available and they can add, edit, and remove team members.
- Given a user on the Small Market, Ent/Mid-Market, Renewal, or SAS record type, when they open an Opportunity, then the Contact Roles related list is available and they can add a contact with a role.
- Given a user adding an Opportunity Team member, when they open the Team Role picklist, then all eight new roles appear and Sales Development does not.
- Given a user adding a Contact Role, when they open the role picklist, then only the nine retained values appear and all fifteen removed values are absent.
- Given an existing Opportunity Team Member or Contact Role record that referenced a deactivated value, when a user views it after release, then the record behaves per the agreed handling decision and no record is orphaned or errors on save.
- Given a member of each affected Commercial team, when they attempt to modify Opportunity Team membership, then they can do so without a permissions error.
- Given existing reports and list views that filter on these roles, when they are run after release, then they return results consistent with the agreed handling decision for deactivated values.

##### 7. Scope Boundaries

**In scope:** Opportunity Team Role and Opportunity Contact Role value changes; record type enablement for Opportunity Team (Renewal, SAS) and Contact Roles (Small Market, Ent/Mid-Market, Renewal, SAS); permission set group updates for Commercial teams; handling of existing records referencing deactivated values.

**Out of scope:**

- Creating or modifying the Opportunity record types themselves
- Changes to Opportunity page layouts beyond what is required to expose the related lists
- Default team setup, team-based sharing rules, or territory management
- Changes to the Contact or Account object
- Sales process, stage, or MEDDICC field changes
- Rebuilding reports or dashboards that reference removed values - these are identified here, not redesigned
- Opportunity Splits

##### 8. Assumptions & Open Questions

**Assumptions:**

- The record types named in the source document (Small Market, Ent/Mid-Market, Renewal, SAS) are the final go-forward set and will exist before this is deployed.
- The role lists in the source document are SME-approved and will not change materially before build.
- Deactivating a picklist value leaves the value on existing records rather than clearing it, so no data is lost at release; the remediation decision below is a separate choice.
- No automation, validation rule, or Flow currently depends on the values being removed - to be verified by the SA.

**Open questions:**

1. Does Account Executive remain a single role covering Client, Partner, and Broker AEs, or is it replaced by the dedicated AE roles being added? If dedicated, what happens to the existing Account Executive value?
2. Is Broker Manager kept as-is or replaced by Broker Account Executive? The source document marks it Keep while also asking whether it should be replaced.
3. Should Inside Sales be relabeled to reflect Business Development Specialist?
4. Is the Broker Contact Role renaming to "Lead" confirmed? Pending Zell.
5. Partner Manager has a label/API name mismatch in the source (label "Partner Manager", API name "Partner Relationship Manager") - intentional, or should the label be aligned?
6. Are these picklists global value sets, and if so what else consumes them?
7. For existing records on removed values: leave in place, bulk remap to a retained value, or blank out? If remapping, what is the mapping?
8. Which permission set groups cover which Commercial teams today, and which need updating?
9. Should new Team Roles be added to any Default Opportunity Team configuration?

**Financial impact:** [unknown]

##### 9. Supporting Materials

- [ ] Persona Journey Map attached - not applicable
- [ ] Process flow diagram attached - not applicable
- [x] Sample data / field mapping attached (de-identified) - Opportunity Teams and Contact Roles.docx, linked above
- [x] Related stories/epics linked - SF-I-285
- [ ] Compliance or legal review status noted - no PHI/PII exposure; permission set group changes should receive a standard access review

## Notable Comments

None.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
