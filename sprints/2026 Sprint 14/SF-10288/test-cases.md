# SF-10288: Update Opportunity Team Roles and Contact Roles — Test Cases

Source: Requirements (SF-10288-1: Key Findings KF1 to KF7, Sections 2, 5, 6, 11 (the four additional acceptance criteria, AC-A to AC-D), 12 (Test Scenarios TS1 to TS6) and 16 (Developer Steps)). The Description / Business Requirement is background only.
Scope: Team Role value changes (add 8, deactivate 1, keep 19), Contact Role value changes (keep 8, deactivate 16), Opportunity Team and Contact Roles related lists on the Renewal and SAS record types, team-edit permissions through permission set groups, FLS on the role fields, handling of existing records that hold deactivated values, impact on Account Teams (shared Team Role picklist), owner auto-add automation, and reports that filter on these roles. Out of scope: creating the Opportunity record types, default team setup, team sharing rules, Opportunity Splits, rebuilding reports, and the Small Market and Ent/Mid-Market layouts (blocked until those record types exist; one case checks their availability). The Production-only remediation of the 9 open Contact Role records and the post-deploy count check are written as verification steps.
Generated: 2026-11-23

Assumptions:
- SF-10288-1 is marked "Draft. Not submitted" (Approval Status). Cases follow it as written. Re-check them if the approved version changes.
- Counts differ between the Requirement and the Description. The Requirement (source document) says 16 Contact Roles to deactivate, 8 to keep and 19 Team Roles to keep. The Description says 15, 9 and 20. These cases use 16, 8 and 19. The Requirement's lists contain 16 deactivated values, 8 kept values and 19 kept Team Roles, which agrees with its counts. Counts in the Aha! description still need correction (Definition of Ready item).
- Record types Small Market and Ent/Mid-Market do not exist in Production or the sandbox. Renewal exists. SAS exists with label "SPA" (API name `SAS`). Related list cases cover Renewal and SAS only. Case SF-10288.12 records whether the two missing record types exist at test time. Whether "HealthEquity Opportunity" and "HealthEquity Opportunity -500+" become those record types is an open question.
- The seven business acceptance criteria are named in the Requirement ("The seven criteria on SF-10288") but are listed only in the Description. They are not used as a source. Their behavior is covered through the Requirement's Test Scenarios, Section 5 and Section 16.
- Open questions (all unresolved in the feature): (1) whether Account Executive stays a single role or is replaced by the dedicated AE roles; (2) whether Broker Manager is kept or replaced by Broker Account Executive; (3) whether Inside Sales is relabeled to reflect Business Development Specialist; (4) whether the Broker Contact Role is renamed "Lead" (pending approver confirmation; "Broker Lead" proposed to avoid confusion with the Lead object); (5) Partner Manager label versus API name Partner Relationship Manager; (6) whether the picklists are global value sets and what else uses them; (7) handling of existing records on removed values; (8) which permission set groups cover which Commercial teams; (9) whether new Team Roles go into any Default Opportunity Team. Steps for items 1 to 4 check that no unconfirmed change was built. The expected values below assume none of these changes was built (Broker, Inside Sales, Account Executive and Broker Manager keep their current labels).
- Names that appear in the feature and should be verified in the QA sandbox: Team Role values, Contact Role values, `TeamMemberRole`, `OpportunityAccessLevel`, `Role`, `IsPrimary`, `Partner Relationship Manager` (API name), record type `SAS` (label "SPA"). Names of the Commercial permission set groups, the Deal Desk permission set group, the Opportunity page layouts, Lightning record pages, reports and list views are not given. Steps say "the Commercial permission set group" and "the Opportunity page layout assigned to the record type".
- The permission option chosen (A: role hierarchy and owner rights; B: Modify All on Opportunity for a narrow group such as Deal Desk; C: custom screen flow) is not confirmed. The recommendation is A plus targeted B. Cases SF-10288.14 to SF-10288.17 record the actual behavior and the SA must confirm the expected result for the peer outside the hierarchy.
- Whether Team Role and Contact Role are restricted picklists is not stated. The case on writing deactivated values through an API (SF-10288.24) records whether the value is accepted or rejected. Expected result depends on this setting.
- "Replace Team Role" must not be run. No test step uses it.
- The 9 open Contact Role records and the proposed mapping (Economic Decision Maker to Economic Buyer, Decision Maker to Economic Buyer or Evaluator per record, Technical, Human Resources and Business User to Evaluator, Other to Blank) are SME-proposed and not approved. These records are in Production. Case SF-10288.23 verifies the mapping on test copies in the QA sandbox and, in Production, with read-only checks by a teammate with access.
- Any downstream data warehouse or Data Cloud extract that maps these values is not confirmed. It is not testable from this feature and is left to the SA's dependency scan.
- Role-based personas named in the feature: Account Executives, Partner Relationship Managers, Sales Managers, Business Development Specialists, Solutions Engineers, Proposal Writers, Deal Desk Analysts, Sales Support, Implementation Managers, Service Delivery and Executive Sponsors. Steps use "a Commercial test user" and name the persona where it matters. Test user names are placeholders.
- Test data: Test Account 0001, Test Opportunity 0001 (Renewal), Test Opportunity 0002 (SAS), Test Contact 0001 (test.contact@example.com). Do not use production Opportunities, Contacts or Users.

---

Test Case Title: SF-10288.1 — Salesforce-specific (S5, S16): Eight new Team Roles are added and active

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup and search for Team Roles
3  Review the Team Role list and its active or inactive status
4  Confirm each of these values is present and active: Partner Account Executive, Broker Account Executive, Growth Account Executive, Benefits Strategy Consultant, Solutions Engineer, Proposal Writer, Deal Desk Analyst, Sales Support
5  Check the spelling and capitalization of each value against the source list
6  Note the API name or value name stored for each new role
7  Count the active Team Roles

Expected
All eight new values exist once each and are active.
Spelling and capitalization match the list in the requirement.
No duplicate or misspelled version of a new value exists.
The active count equals 19 kept values plus 8 new values (27), assuming no unconfirmed value was changed. Record the actual count if it differs.

---

Test Case Title: SF-10288.2 — Salesforce-specific (S5, KF2, S16): Sales Development is deactivated, not deleted

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Team Roles
3  Find Sales Development and check its status
4  Confirm Sales Development has not been deleted (it still appears in the inactive list or with an inactive status)
5  Check that the Replace Team Role action was not used (no other role shows a changed record count, see SF-10288.28 baseline counts)

Expected
Sales Development exists and is inactive. It is not deleted.
Existing records that hold Sales Development keep the value.
No other Team Role was deactivated or deleted.

---

Test Case Title: SF-10288.3 — Regression (S5): The 19 retained Team Roles stay active with unchanged API names

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Team Roles
3  Check that each of these values is active: Account Executive, Broker Manager, Partner Manager, Sales Manager, Inside Sales, Opportunity Owner, COBRA/DB Implementation Manager, Implementation Manager, COBRA/DB Partner Service Analyst, Partner Service Analyst, Transition Account Executive, Transition Broker Manager, Transition Partner Manager, Transition Service Delivery Manager, Service Delivery - RAS, Service Delivery - COBRA, Service Delivery - All, Engagement Consultant, Executive Sponsor
4  Open Partner Manager and confirm its API name is still Partner Relationship Manager
5  Open Inside Sales and confirm its API name is unchanged
6  Compare the API names with the pre-build baseline saved by the developer (or with Production)

Expected
All 19 values are active.
No API name changed. Partner Manager keeps the API name Partner Relationship Manager.
Labels for Inside Sales, Account Executive and Broker Manager are unchanged unless the SME has confirmed a change (open questions 1 to 3).

---

Test Case Title: SF-10288.4 — Positive (S11 AC-B, TS2, Dev verify): Team Role picklist on an Opportunity Team member shows the new values and not Sales Development (Renewal)

Test Steps
1  Login to the QA sandbox as a Commercial test user who owns "Test Opportunity 0001"
2  Open "Test Opportunity 0001" (record type Renewal) in Lightning Experience
3  In the Opportunity Team related list, click Add Team Members
4  Select a test user in the User field
5  Open the Team Role picklist and review the values
6  Look for each of the eight new roles and for Sales Development
7  Select Solutions Engineer, set the access level, and click Save
8  Reopen the Opportunity Team related list and check the saved row

Expected
The picklist shows the eight new roles: Partner Account Executive, Broker Account Executive, Growth Account Executive, Benefits Strategy Consultant, Solutions Engineer, Proposal Writer, Deal Desk Analyst, Sales Support.
Sales Development does not appear.
The picklist shows the 19 retained values and no other value.
The record saves with no error and shows User, Team Role and Opportunity Access.

---

Test Case Title: SF-10288.5 — Positive (S11 AC-B, TS2): Team Role picklist on the SAS record type

Test Steps
1  Login to the QA sandbox as a Commercial test user who owns "Test Opportunity 0002"
2  Open "Test Opportunity 0002" (record type SAS, shown with label "SPA") in Lightning Experience
3  In the Opportunity Team related list, click Add Team Members
4  Open the Team Role picklist and review the values
5  Add a team member with Team Role = Deal Desk Analyst and save

Expected
The picklist shows the same values as in SF-10288.4: eight new values, 19 retained values, no Sales Development.
The team member saves with no error.

---

Test Case Title: SF-10288.6 — Negative (S5): Deactivated Contact Role values are absent, retained values are present

Test Steps
1  Login to the QA sandbox as a Commercial test user
2  Open "Test Opportunity 0001" (Renewal)
3  In the Contact Roles related list, click Add Contact Roles
4  Select "Test Contact 0001"
5  Open the Role picklist and review the values
6  Check for each of these retained values: Broker, Economic Buyer, Evaluator, Executive Sponsor, Partner - Account Executive, Partner - Analyst, Partner - Practice Leader, Partner - Producer
7  Check that none of these deactivated values appear: Business User, Coach, Decision Maker, Economic, Economic Decision Maker, Finance, General Agent, Human Resources, Influencer, Marketing Agent, Purchasing, Referral Source, Technical, Technical Buyer, User, Other
8  Select Economic Buyer, tick Primary, and click Save

Expected
Exactly eight values appear: the retained list. Broker keeps its current label unless the rename has been confirmed.
All 16 deactivated values are absent.
The contact role saves with Economic Buyer and Primary ticked, with no error.

---

Test Case Title: SF-10288.7 — Salesforce-specific (S5, S16): The 16 Contact Role values are deactivated, not deleted

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Opportunity Contact Role > Fields & Relationships > Role
3  Review the value list, including inactive values
4  Confirm each of the 16 values is inactive and still listed: Business User, Coach, Decision Maker, Economic, Economic Decision Maker, Finance, General Agent, Human Resources, Influencer, Marketing Agent, Purchasing, Referral Source, Technical, Technical Buyer, User, Other
5  Confirm the eight retained values are active
6  Check the API names of the retained values against the baseline
7  If the Broker to Lead rename is not confirmed, confirm the label is still Broker

Expected
All 16 values are inactive and not deleted.
The eight retained values are active with unchanged API names.
No label or API name was changed for an unapproved value. If a label change was approved, only the label changed and the API name is unchanged.

---

Test Case Title: SF-10288.8 — Boundary (S11 AC-D): Contact Role list is the same on a non-go-forward record type

Test Steps
1  Login to the QA sandbox as a Commercial test user
2  Open a test Opportunity on the HealthEquity Opportunity record type
3  Open the Contact Roles related list and click Add Contact Roles
4  Open the Role picklist and compare the values with SF-10288.6
5  Repeat on a test Opportunity of the HealthEquity Opportunity -500+ record type, if one exists
6  Check whether Contact Role has record types in Object Manager

Expected
The Role picklist shows the same eight values on every Opportunity record type. This is expected because Opportunity Contact Role has no record types and the picklist is org-wide.
No record-type-specific list appears.

---

Test Case Title: SF-10288.9 — UI (S5, S16, Req layout): Opportunity Team related list on Renewal layout and Lightning page

Test Steps
1  Login to the QA sandbox as a Commercial test user
2  Open "Test Opportunity 0001" (Renewal) in Lightning Experience
3  Locate the Opportunity Team related list on the record page
4  Check the columns shown
5  Click Add Team Members and confirm the dialog opens
6  Login as a System Administrator and open the page layout and the Lightning record page assigned to the Renewal record type for the Commercial profile
7  Confirm the Opportunity Team related list is on both the layout and the Lightning page
8  Check that no other related list was removed or reordered

Expected
The Opportunity Team related list is visible on the Renewal Opportunity.
The columns are User, Team Role and Opportunity Access.
The related list is present on every layout and Lightning record page assigned to Renewal for Commercial profiles.
Existing related lists are unchanged.

---

Test Case Title: SF-10288.10 — UI (S5, S16, Req layout): Opportunity Team related list on SAS layout and Lightning page

Test Steps
1  Login to the QA sandbox as a Commercial test user
2  Open "Test Opportunity 0002" (SAS, label "SPA") in Lightning Experience
3  Locate the Opportunity Team related list
4  Check the columns shown and click Add Team Members
5  Login as a System Administrator and confirm the related list is on the layout and the Lightning record page assigned to SAS for Commercial profiles
6  Repeat step 5 for any second layout or page assigned to SAS

Expected
The Opportunity Team related list is visible on the SAS Opportunity with columns User, Team Role and Opportunity Access.
It is on every layout and Lightning page assigned to SAS for Commercial profiles.

---

Test Case Title: SF-10288.11 — UI (S5, S16, TS1): Contact Roles related list on Renewal and SAS

Test Steps
1  Login to the QA sandbox as a Commercial test user
2  Open "Test Opportunity 0001" (Renewal) and locate the Contact Roles related list
3  Add "Test Contact 0001" with Role = Evaluator and save
4  Edit the role to Partner - Analyst and save
5  Remove the contact role
6  Repeat steps 2 to 5 on "Test Opportunity 0002" (SAS)
7  Login as a System Administrator and confirm the Contact Roles related list is on the layouts and Lightning pages assigned to Renewal and SAS for Commercial profiles

Expected
The Contact Roles related list is available on both record types.
Add, edit and remove all work with no error.
The related list is on every layout and Lightning page assigned to the two record types for Commercial profiles.

---

Test Case Title: SF-10288.12 — Boundary (KF1, S11 dependency): Small Market and Ent/Mid-Market record types are not yet available

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Object Manager > Opportunity > Record Types
3  Look for Small Market and Ent/Mid-Market
4  If they exist, assign them to a Commercial test user, open a test Opportunity of each type, and repeat the Opportunity Team and Contact Roles checks in SF-10288.9 to SF-10288.11
5  If they do not exist, record this and mark the related list work for those types as blocked

Expected
Small Market and Ent/Mid-Market are recorded as present or absent. The requirement says they are absent from Production and the sandbox.
If absent, no case for those types is run, and the item stays on the later (separate) story.
If present, Opportunity Team and Contact Roles behave as on Renewal and SAS.

---

Test Case Title: SF-10288.13 — Positive (TS1): Opportunity owner adds, edits and removes a team member on Renewal and SAS

Test Steps
1  Login to the QA sandbox as a Commercial test user who owns "Test Opportunity 0001" (Renewal)
2  In the Opportunity Team related list, click Add Team Members
3  Select a test user, Team Role = Sales Support, and an access level, then click Save
4  Edit the row and change Team Role to Proposal Writer, then save
5  Change the access level and save
6  Remove the team member
7  Repeat steps 1 to 6 on "Test Opportunity 0002" (SAS)

Expected
The owner can add, edit and remove team members on both record types with no permissions error.
Each save shows the new Team Role and access level.
The removed member no longer appears in the related list.

---

Test Case Title: SF-10288.14 — Role-based access (KF6, TS1): Manager above the owner in the role hierarchy manages the team

Test Steps
1  Login to the QA sandbox as a Commercial test user whose role is above the owner of "Test Opportunity 0001" in the role hierarchy (for example a Sales Manager test user)
2  Open "Test Opportunity 0001" (Renewal)
3  Add a team member with Team Role = Growth Account Executive and save
4  Edit the member's access level and save
5  Remove the member
6  Repeat on "Test Opportunity 0002" (SAS)

Expected
The manager can add, edit and remove team members on both record types with no permissions error, using owner-level rights through the role hierarchy.

---

Test Case Title: SF-10288.15 — Negative (KF6, TS1): Peer outside the owner's role hierarchy

Test Steps
1  Login to the QA sandbox as a Commercial test user who is a peer of the owner and not above the owner in the role hierarchy, with no Modify All on Opportunity
2  Open "Test Opportunity 0001" (Renewal) that the user can see through sharing
3  Check whether the Opportunity Team related list shows Add Team Members, Edit and Remove
4  Try to add a team member with Team Role = Partner Account Executive
5  Note any error message text
6  Repeat on "Test Opportunity 0002" (SAS)

Expected
Record the result. By standard Salesforce behavior only the owner or users above the owner in the hierarchy can edit the team, so a peer is expected to be blocked unless the SA chose Option B or Option C for that persona.
If the peer is blocked, the message is clear and no partial record is saved.
If the SA expects the peer to succeed, a permissions defect is raised against Requirement 9 (permission set group updates).

---

Test Case Title: SF-10288.16 — Role-based access (Section 11, Design Decision 4): Deal Desk persona and each affected Commercial team can manage the team without a permissions error

Test Steps
1  Obtain from the SA the list of Commercial teams in scope and the permission set group assigned to each
2  For each team (including Deal Desk Analysts), login to the QA sandbox as a test user in that team who is not the Opportunity owner and is not above the owner in the hierarchy
3  Open "Test Opportunity 0001" (Renewal) and attempt to add a team member, edit the access level and remove the member
4  Repeat on "Test Opportunity 0002" (SAS)
5  Note the permission set group assigned to the user and the result for each persona

Expected
Each affected Commercial team can modify Opportunity Team membership without a permissions error, using the permission option the SA chose.
If Option B was chosen for Deal Desk, only the Deal Desk group has the extra access. Other groups are unchanged.
Any team that is still blocked is recorded for the SA (escalation to Option C).

---

Test Case Title: SF-10288.17 — Negative (Req 9, S5 governance): User without a Commercial permission set group cannot change the team

Test Steps
1  Login to the QA sandbox as a test user with Read access to Opportunity and no Commercial permission set group
2  Open "Test Opportunity 0001" (Renewal)
3  Check the Opportunity Team and Contact Roles related lists
4  Try to add a team member and a contact role
5  Login as a System Administrator and open the permission set groups changed for this feature
6  Review that Modify All on Opportunity (if granted) is limited to the narrow group the SA named and not to broad Commercial groups

Expected
The user cannot add, edit or remove team members or contact roles, and the system shows a permissions message.
Modify All on Opportunity is granted only where the chosen option allows it.
No profile was changed. Access changes were made through permission set groups only.

---

Test Case Title: SF-10288.18 — Field Level Security (S5, S16): FLS on TeamMemberRole, OpportunityAccessLevel, Role and IsPrimary

Test Steps
1  Login to the QA sandbox as a System Administrator
2  For the Commercial permission set groups, check Read and Edit on Team Member Role and Opportunity Access Level (Opportunity Team Member) and on Role and Primary (Opportunity Contact Role)
3  Login as a Commercial test user and add a team member and a contact role, setting all four fields
4  Login as a test user in a group with Read-only on these fields (if one exists) and open the same records
5  Try to edit the fields as the Read-only user

Expected
Commercial permission set groups have Read and Edit on all four fields.
The Commercial user sets all four fields with no error.
A Read-only user can see the fields and cannot change them.
No Commercial user gets a "field not writable" error when adding a role.

---

Test Case Title: SF-10288.19 — Regression (AC-A, TS4): Account Team member holding Sales Development displays and saves

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Find or create a test Account Team member record "Test Account 0001" that holds Team Role = Sales Development (create it before the role is deactivated, or use sandbox data that already holds it)
3  Open "Test Account 0001" and view the Account Team
4  Edit the member, change only the access level, and click Save
5  Edit the member again without changing the role, and save
6  Check that the Team Role still reads Sales Development

Expected
The Account Team member displays Sales Development.
The record saves with no error and the role value is not cleared or changed.
No orphaned or blank role appears.

---

Test Case Title: SF-10288.20 — Regression (AC-B, KF2): Account Team Team Role picklist shows the 8 new values and not Sales Development

Test Steps
1  Login to the QA sandbox as a user who can edit Account Teams
2  Open "Test Account 0001" and click Add in the Account Team section
3  Open the Team Role picklist and review the values
4  Select Partner Account Executive and save the new member
5  Add a second member with a retained role, for example Implementation Manager, and save
6  Check that Service Delivery and Implementation roles (Service Delivery - RAS, Service Delivery - COBRA, Service Delivery - All, Implementation Manager) are still present

Expected
The picklist shows the 8 new roles, shows the retained roles and does not show Sales Development, because the Team Role picklist is shared by Account Teams and Opportunity Teams.
New and retained roles save with no error.
Service Delivery and Implementation roles are unchanged.

---

Test Case Title: SF-10288.21 — Positive (TS3, Req 11): Edit and save a closed Opportunity whose Contact Role holds a deactivated value

Test Steps
1  Login to the QA sandbox as a Commercial test user
2  Find or create a closed test Opportunity ("Test Opportunity 0003") with a Contact Role set to a deactivated value (for example Decision Maker, created before deactivation or loaded by an administrator)
3  Open the Contact Roles related list and view the record
4  Edit the Opportunity (change an unrelated field) and save
5  Edit the Contact Role without changing the Role and save
6  Open the Role picklist while editing the Contact Role and note what is shown
7  Run a report or list view of Opportunity Contact Roles and find the record

Expected
The deactivated value is still shown on the existing record.
The Opportunity and the Contact Role save with no error and the value is kept.
The picklist for new records does not offer the deactivated value.
The record is not orphaned and appears in reports with its original value.

---

Test Case Title: SF-10288.22 — Boundary (Section 4 current state): Records with no role still save

Test Steps
1  Login to the QA sandbox as a Commercial test user
2  Open a test Opportunity that has an Opportunity Team member with a blank Team Role (loaded by an administrator)
3  Edit the member's access level and save
4  Open a test Contact Role with a blank Role and edit the Primary flag, then save
5  Add a new Opportunity Team member and a new Contact Role and leave the role blank, then save
6  Note any error message

Expected
Existing records with a blank role save without error.
New records follow current behavior for a blank role (accepted or rejected). Record the actual behavior and confirm it did not change from before the release.

---

Test Case Title: SF-10288.23 — Data integrity (AC-C, S6 Data Mapping): The 9 open Contact Role records show the approved mapped values

Test Steps
1  In the QA sandbox, load test Contact Role records for open test Opportunities that hold each value to be remapped: Economic Decision Maker, Decision Maker, Technical, Human Resources, Business User, Other
2  Apply the SME-approved mapping using the same method planned for Production (Data Loader or manual)
3  Open each record and check the Role
4  Confirm that closed test Opportunities with the same old values are not changed
5  In Production, a teammate with access runs a read-only count of open-Opportunity Contact Roles by Role before and after the update (post-deploy step, 9 records expected) and confirms the mapped values match the approved mapping

Expected
Each open record shows its approved mapped value: Economic Decision Maker as Economic Buyer, Technical, Human Resources and Business User as Evaluator, Other as blank, Decision Maker as the value the SME chose for that record.
Closed records are unchanged.
No record errors on update.
Production check: 9 open records changed, no deactivated value remains on open Opportunities (only if the SME approves the mapping).

---

Test Case Title: SF-10288.24 — Negative (S6 Error Handling): Deactivated values cannot be written to new records through an API or data load

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Using Data Loader or Workbench, insert a new Opportunity Contact Role for a test Opportunity with Role = Technical Buyer (a deactivated value)
3  Insert a new Opportunity Team Member with Team Role = Sales Development
4  Insert records with retained values (Evaluator and Sales Manager)
5  Review the results and any error messages
6  Run a count of Contact Roles and Team Members by Role for records created after the release date and look for deactivated values
7  If any deactivated value was written, check which integration or automation wrote it

Expected
Record whether the deactivated values are accepted or rejected. Rejected is expected only if the picklists are restricted; otherwise deactivated values may be accepted through the API and the post-deploy count check must catch them.
Retained values load successfully.
The post-deploy count query returns no new records with deactivated values. If any appear, the SA follows up with the owning team.

---

Test Case Title: SF-10288.25 — Flow/automation (S4, TS5): Owner auto-add automation on Renewal and SAS

Test Steps
1  Login to the QA sandbox as a Commercial test user
2  Create a new Opportunity "Test Opportunity 0004" with record type Renewal and save
3  Open the Opportunity Team related list and check for a member with Team Role = Opportunity Owner
4  Repeat with a new Opportunity of record type SAS ("Test Opportunity 0005")
5  Repeat with a new Opportunity of the HealthEquity Opportunity record type for comparison
6  Change the owner of each Opportunity to another test user and check the team
7  Login as a System Administrator and, if the owner is added by a Flow or Apex, note its name and the record types it applies to

Expected
Record whether Opportunity Owner is added automatically on Renewal and SAS. It is added on HealthEquity Opportunity (about 256,000 existing records hold it).
No error appears on create or owner change.
If the owner is not added on Renewal or SAS, report to the SA. Extending it is a candidate follow-on feature and is not a defect for this feature.

---

Test Case Title: SF-10288.26 — Flow/automation (KF, S16 pre-build): No Flow, Apex, validation rule, report or list view breaks on the changed values

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Review the developer's pre-build search results for references to Sales Development and the 16 deactivated Contact Role values in Flows, Apex, validation rules, reports, list views and default team settings
3  Open each reference found and confirm the SA's decision on it
4  Check validation rules on Opportunity Team Member and Opportunity Contact Role for hard-coded role values
5  Create and edit test records through the normal UI on Renewal and SAS so every active Flow and validation rule on these objects fires
6  Review Setup > Paused and Failed Flow Interviews for new faults

Expected
No automation, validation rule or Flow fails on creating, editing or deleting team members and contact roles with retained or new values.
Every reference found has a recorded decision from the SA.
No new Flow fault appears.

---

Test Case Title: SF-10288.27 — Reports (S12 TS6, Req 6 report impact): Existing MEDDICC and coverage reports return consistent results

Test Steps
1  Before the change, run the existing reports and list views that filter or group on Team Role or Contact Role (including MEDDICC and coverage reports) and save the row counts by role
2  After the change, run the same reports with the same filters and date ranges
3  Compare counts for each role value, especially the 16 deactivated Contact Role values and Sales Development
4  Add a test record with a new Team Role and a retained Contact Role and rerun the reports
5  Check that closed-record history still shows the old values

Expected
Counts for existing records are the same before and after the change, because deactivated values stay on records.
New values appear in reports once records use them.
No report errors from a missing picklist value. Reports that filter on a deactivated value still return its existing records.
Differences are recorded and tied to the agreed handling of deactivated values.

---

Test Case Title: SF-10288.28 — Data integrity (KF4, S16 verify): Baseline and post-change record counts by role

Test Steps
1  Before the build, run counts by Role on OpportunityTeamMember, OpportunityContactRole and AccountTeamMember in the QA sandbox and save them as the baseline
2  After the build, rerun the same counts
3  Compare the counts for every role, including Sales Development (58 Opportunity Team records, 3 Account Team records in Production) and the removed Contact Role values
4  Compare counts of records on closed Opportunities

Expected
Counts per role are unchanged. No record was cleared, replaced or deleted.
Closed-record values are unchanged.
Any difference is investigated and explained.

---

Test Case Title: SF-10288.29 — Regression (S5): Legacy HealthEquity Opportunity record type still works

Test Steps
1  Login to the QA sandbox as a Commercial test user
2  Open a test Opportunity on the HealthEquity Opportunity record type
3  Add, edit and remove an Opportunity Team member with a new role (for example Deal Desk Analyst)
4  Add, edit and remove a Contact Role with a retained value
5  Check the Opportunity Team related list columns and the related lists order on the page

Expected
Opportunity Team and Contact Roles still work on HealthEquity Opportunity with the new picklist values.
The layout and related lists are unchanged.
No error on save.

---

Test Case Title: SF-10288.30 — Negative (S16 Before starting, Business Rules): Unconfirmed naming changes were not built

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Check the Contact Role label for Broker and, if the rename to "Lead" has not been confirmed, confirm it still reads Broker
3  Check the Team Role labels Inside Sales, Account Executive and Broker Manager
4  Check that no placeholder or test values were added to either picklist
5  Compare the label and API name of Partner Manager with the baseline

Expected
No unresolved item (Broker rename, Inside Sales relabel, Account Executive or Broker Manager changes) was built, and no placeholder values exist.
If a rename was approved, only the label changed, the API name is unchanged, and "Lead" is not used as a label unless the approver accepted it (the alternate "Broker Lead" is noted).
Existing Contact Roles that held Broker still show the correct value.
