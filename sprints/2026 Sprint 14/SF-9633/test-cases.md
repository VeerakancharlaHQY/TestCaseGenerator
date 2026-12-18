# SF-9633: Client Console App Tabs update — Test Cases

Source: Requirements (SF-9633-1: Solution Summary and Navigation Rules table, Key Design Decisions, User Journey Flow, Future State Process Flow, Business Rules, Functional Requirements FR-1 to FR-9, Testing Strategy, Risks). The Description / Business Requirement, including the Business Acceptance Criteria, is background only.
Scope: Navigation Rules of the Client Solutions Console lightning console app for Contact, Opportunity and Order (open as a subtab of Account) and Account (unchanged). Covers each entry point (related list, global search, list view, record creation), Lead conversion, blank parent fallback, objects and apps outside scope, access for different users, tab behavior in Lightning Experience, and the business review and production walk-through steps. Out of scope: custom objects (for example Agreements), other console and Lightning apps (regression only), changes to page layouts, permissions, sharing, Lead Conversion logic, and any automation. There is no data change and no new field in this feature.
Generated: 2026-11-23

Assumptions:
- Business acceptance criterion 1 (Description) says the Account, Contact and Opportunity created by Lead conversion open as subtabs of the originating Lead tab. The Requirement states this cannot be met as written. A Navigation Rule can only open a record as a subtab of a record it looks up to, and Account, Contact and Opportunity have no lookup to Lead. The achievable result is that Account is the workspace tab and Contact and Opportunity open under it (FR-4). The Requirement says this difference needs agreement in a business review (referenced as Section 14, which is not in the pulled text), and that review had not happened. Cases follow the Requirement (FR-4). Case SF-9633.11 records the actual tab behavior after conversion and compares it with business acceptance criterion 1. Confirm the business decision before sign-off.
- FR-8 (business review before build) was not yet done when the feature was pulled. SF-9633.24 checks that the review is documented. The Section 13 change notice and Section 14 review referenced in the Requirement are not included in the pull.
- "Order Agreement" (FR-3 title, User Journey, Future State) is ambiguous. The Navigation Rules table lists the standard Order object. The Future State and Risks sections also mention "Agreement (when applicable)", while Good to Know and the Risks say custom objects such as Agreements are out of scope and open in their own tabs. Cases use the Order object for FR-3 and treat Agreements as out of scope (SF-9633.16). Case SF-9633.8 records what happens for an Agreement opened from an Account. Confirm with the PO and the solution architect.
- The Description scope lists Account, Contact and Opportunity only and does not list Order. The Description also says Account should open as a subtab, while the Requirement keeps Account as a workspace tab. The Requirement is followed.
- The Description says an Opportunity or Order opens as a subtab of "the record it was created from". The Requirement says the parent is the Account. Cases SF-9633.7 and SF-9633.9 create these records from other starting points (for example from a Contact or Opportunity) and record where they open.
- The parent lookup for Order and Opportunity is "Account" per the Navigation Rules table, and the Data Model section mentions AccountId and OpportunityId lookups. How Order uses the OpportunityId lookup is not stated. Steps record the result when an Order is created from an Opportunity.
- The exact Navigation Rule labels in App Manager ("Open as a Workspace Tab", "Open as a Subtab of") and the object list shown there are taken from the Requirement. Verify in the QA sandbox.
- The profile or role of "Client Solutions Console teammates" is not named. Steps say "a Sales Strat & Optimization test user" and "a user with a different profile that has access to the console". The names of other console and Lightning apps are not given. Steps say "another console app".
- The Requirement says the tab layout can have "nine or more" primary tabs today. Success is binary (no quantitative target). Steps record the tab count, but no pass or fail number is applied.
- The two screenshots, research note SF-N-1081 and the Technical Solution Acceptance Criteria (to be added by the solution architect) are not in the pulled text. The behavior statements from SF-N-1081 (rules are app-level, cannot vary by profile, users cannot change them) are tested in SF-9633.19.
- FR-9 requires the business to walk a full lead-to-order process in Production. This is a production verification step written in SF-9633.25 for the business team after deployment, with a note. Use test or de-identified records only; do not copy production member or client data into test evidence.
- Use test records only (for example "Test Account 0001", "Test Contact 0001", "Test Lead 0001", "Test Opportunity 0001"). Do not use production records or client names.

---

Test Case Title: SF-9633.1 — Salesforce-specific (Solution Summary, Navigation Rules table): Navigation Rules configuration in App Manager

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > App Manager
3  Find the Client Solutions Console app, click the row action and select Edit
4  Open the Navigation Rules section
5  Review the setting for Account, Contact, Opportunity and Order
6  Review the settings for other objects in the list (for example Lead, Case and any custom objects)
7  Compare with a copy of the settings recorded before deployment, if available

Expected
Account is set to open as a workspace tab (no change).
Contact, Opportunity and Order are each set to open as a subtab of Account.
Only these three objects were changed. All other objects, including custom objects, keep their earlier setting.
The change is on the Client Solutions Console app only.

---

Test Case Title: SF-9633.2 — Positive (FR-1): Contact opens as a subtab from the Account related list

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Open the Client Solutions Console app
3  Open "Test Account 0001" (it has at least one Contact, "Test Contact 0001"). The Account opens as a workspace tab
4  In the Related list of Contacts, click "Test Contact 0001"
5  Check where the Contact opens in the tab bar
6  Click the Account tab and the Contact subtab in turn

Expected
The Contact opens as a subtab under the "Test Account 0001" workspace tab, not as a new workspace tab.
No extra workspace tab is added.
The Contact record loads with all fields and related lists, and no error appears.

---

Test Case Title: SF-9633.3 — Positive (FR-1, Future State): Contact opened from global search loads its Account as the workspace tab

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Open the Client Solutions Console app and close all open tabs
3  Use global search to search for "Test Contact 0001" (which belongs to "Test Account 0001")
4  Click the Contact in the search results
5  Check the tab bar

Expected
The Account "Test Account 0001" opens as the workspace tab, and the Contact opens as a subtab under it, as the Requirement states for global search.
Only one workspace tab is added.
No error appears. The change in behavior (the Account also loads) is recorded as the risk the Requirement mentions.

---

Test Case Title: SF-9633.4 — Positive (FR-1, Future State): Contact opened from a list view or recent items

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Open the Client Solutions Console app and close all open tabs
3  Open the Contacts list view and click "Test Contact 0001"
4  Check the tab bar
5  Close all tabs, open the Contact from Recent Items (or the app navigation menu) and check the tab bar
6  Close all tabs, create a new Contact from the Contacts list view with Account = "Test Account 0001", save, and check the tab bar

Expected
In each case the Contact opens as a subtab under the Account workspace tab.
The Account workspace tab is opened if it was not already open.
The new Contact is saved without error and opens in the same position.

---

Test Case Title: SF-9633.5 — Positive (FR-2): New Opportunity created from an Account opens as a subtab

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Open "Test Account 0001" in the Client Solutions Console app
3  In the Opportunities related list, click New
4  Enter the required Opportunity details ("Test Opportunity 0001") and click Save
5  Check where the new Opportunity opens in the tab bar

Expected
The Opportunity is saved without error.
It opens as a subtab under the "Test Account 0001" workspace tab, not as a new workspace tab.
The Account stays open as the workspace tab.

---

Test Case Title: SF-9633.6 — Positive (FR-2): Existing Opportunity opened from different entry points

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Close all tabs in the Client Solutions Console app
3  Search "Test Opportunity 0001" in global search and open it. Check the tab bar
4  Close all tabs, open the Opportunities list view, click the record, and check the tab bar
5  Close all tabs, open "Test Contact 0001" and click the Opportunity from the Contact page (related list or Opportunity Contact Role), and check the tab bar

Expected
In every case the Opportunity opens as a subtab under the workspace tab of its Account ("Test Account 0001").
The Account workspace tab is opened if it was not already open.
No extra workspace tab appears for the Opportunity.

---

Test Case Title: SF-9633.7 — Boundary (FR-2): Opportunity created from a place other than the Account

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Open "Test Contact 0001" (belongs to "Test Account 0001") and create a new Opportunity from the Contact page (if the action is available)
3  Save the Opportunity and check the tab bar
4  Close all tabs, create a new Opportunity from the Opportunities list view with Account = "Test Account 0001", save, and check the tab bar
5  Compare with the Description wording ("subtab of the record it was created from")

Expected
The Opportunity opens as a subtab under the workspace tab of its Account, as the Requirement states.
The actual parent tab is recorded. If the Opportunity opens as a subtab of the Contact tab instead, record it and raise it with the PO.
No error appears on save.

---

Test Case Title: SF-9633.8 — Positive (FR-3): New Order created from an Account opens as a subtab

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Open "Test Account 0001" in the Client Solutions Console app
3  Create a new Order from the Account (from the Orders related list or the available New action) with the required details ("Test Order 0001")
4  Click Save and check where the Order opens
5  If the Account also has an Agreement related list, create an Agreement from the Account and record where it opens

Expected
The Order is saved without error and opens as a subtab under the "Test Account 0001" workspace tab.
No new workspace tab is added for the Order.
The Agreement (custom object) opens in its own workspace tab, as it does today. If it opens as a subtab, record it and raise it, because the Requirement is not clear about Agreements (see Assumptions).

---

Test Case Title: SF-9633.9 — Positive (FR-3): Existing Order opened from different entry points, and Order created from an Opportunity

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Close all tabs in the Client Solutions Console app
3  Search "Test Order 0001" in global search and open it. Check the tab bar
4  Close all tabs, open the Orders list view, click the Order, and check the tab bar
5  Open "Test Opportunity 0001" and create an Order from the Opportunity (if the action is available), save, and check the tab bar

Expected
In every case the Order opens as a subtab under the workspace tab of its Account.
For the Order created from the Opportunity, the actual parent tab is recorded (Account tab per the Requirement). Any other result is raised with the PO.
No extra workspace tab appears and no error is shown.

---

Test Case Title: SF-9633.10 — Positive (FR-4, User Journey Flow): Lead conversion opens Account as the workspace tab

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Open the Client Solutions Console app and close all open tabs
3  Open "Test Lead 0001" (with a test company name and email test.user@example.com). The Lead opens as a workspace tab
4  Click Convert and choose to create a new Account, Contact and Opportunity
5  Click Convert and select to go to the converted records, or open them from the conversion confirmation
6  Check the tab bar and note the workspace tabs and subtabs
7  Repeat conversion with a second test Lead, "Test Lead 0002", and choose an existing Account ("Test Account 0001") and existing Contact

Expected
The Account is the workspace tab. The Contact and the Opportunity are subtabs under that Account tab.
The Lead conversion completes without error.
For the second Lead, the converted records open under the "Test Account 0001" workspace tab.

---

Test Case Title: SF-9633.11 — Business AC1 (as written), FR-4: Record the actual tab behavior after Lead conversion

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Close all tabs in the Client Solutions Console app
3  Open "Test Lead 0003" and note the tab bar (one workspace tab for the Lead)
4  Convert the Lead (Account, Contact and Opportunity all created)
5  Open the converted Account, Contact and Opportunity from the conversion result
6  Record the full tab bar: number of workspace tabs, the name of each, the subtabs under each, and whether the original Lead tab remains open, closes, or turns into another record
7  Compare with business acceptance criterion 1: "the resulting Account, Contact and Opportunity open as subtabs under the originating primary tab rather than as new primary tabs"
8  Take a screenshot of the tab bar and attach it as evidence

Expected
The actual behavior is recorded. Per the Requirement, the Account becomes the workspace tab, and the Contact and Opportunity open under it, so business acceptance criterion 1 is not met as written. The Account does not open as a subtab of the Lead.
The case is marked as passing against FR-4, and the difference from business acceptance criterion 1 is flagged for the business review decision.
If the Lead tab stays open as an extra workspace tab, record it for the business.

---

Test Case Title: SF-9633.12 — Boundary (FR-4): Lead conversion without an Opportunity

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Open "Test Lead 0004" and click Convert
3  Choose to create an Account and a Contact, and select "Do not create an opportunity upon conversion" (or the equivalent option on the convert screen)
4  Complete the conversion and open the resulting records
5  Check the tab bar

Expected
The Account opens as the workspace tab and the Contact opens as a subtab under it.
No Opportunity is created or opened.
No error appears and no empty tab is opened.

---

Test Case Title: SF-9633.13 — Positive (FR-5): Account still opens as a workspace tab

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Close all tabs in the Client Solutions Console app
3  Open the Accounts list view and click "Test Account 0001". Check the tab bar
4  Close all tabs, open the Account from global search and check the tab bar
5  Close all tabs, open the Account from Recent Items and check the tab bar
6  With the Account tab open, open a second Account ("Test Account 0002") from the list view and check the tab bar

Expected
Each Account opens as its own workspace tab, as before the change.
The second Account opens as a separate workspace tab and does not open as a subtab of the first Account.
No error appears.

---

Test Case Title: SF-9633.14 — Negative (FR-6): Contact with no Account opens as a workspace tab

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Create a Contact "Test Contact 0002" with no Account (only if the QA sandbox allows Contacts without an Account; otherwise use a Contact record type or setting that does)
3  Close all tabs in the Client Solutions Console app
4  Open "Test Contact 0002" from the Contacts list view, and then from global search
5  Check the tab bar

Expected
The Contact opens as a workspace tab in both cases.
No error message appears and no blank Account tab is opened.
The record page loads normally.

---

Test Case Title: SF-9633.15 — Negative (FR-6): Opportunity or Order with no parent Account

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Create or find a test Opportunity with no Account, if the org allows it ("Test Opportunity 0002")
3  Open the Opportunity from the list view and check the tab bar
4  Find or create a test Order with no Account, if possible (Order normally requires an Account; if it cannot be created, record "not possible in sandbox")
5  Open the Order from the list view and check the tab bar

Expected
Each record with no parent Account opens as a workspace tab with no error.
If the record cannot be created without an Account, the case is recorded as not applicable for that object.
No error or blank tab appears.

---

Test Case Title: SF-9633.16 — Regression (FR-7): Custom object records open as before

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Close all tabs in the Client Solutions Console app
3  Open a custom object record that is used today in the console, such as an Agreement ("Test Agreement 0001"), from the list view
4  Check the tab bar
5  Open the same record from the Account related list and check the tab bar
6  Compare with behavior before the change (or with the previous Navigation Rule setting)

Expected
The custom object record opens in its own workspace tab, as before the change.
The Navigation Rule for the custom object is unchanged.
No error appears. The Requirement states that Agreements still open in their own tabs, so remaining clutter is expected.

---

Test Case Title: SF-9633.17 — Regression (FR-7, Business Rules): Other objects in the Client Solutions Console are unchanged

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Close all tabs in the Client Solutions Console app
3  Open a Case, a Task or Event, a Lead (not converted) and any other standard object available in the console, one at a time, from the list view and from global search
4  Check the tab bar after each one
5  Compare with the behavior before the change

Expected
Every object that is not Contact, Opportunity or Order opens exactly as before the change (workspace tab or the setting it already had).
Lead opens as a workspace tab.
No new errors appear.

---

Test Case Title: SF-9633.18 — Regression (FR-7, Business Rules): Other console and Lightning apps are unchanged

Test Steps
1  Login to the QA sandbox as a user with access to another console app that shows Contact, Opportunity and Order
2  Open the other console app
3  Open a Contact, an Opportunity and an Order (for "Test Account 0001") from the list views and from global search
4  Check the tab bar after each one
5  Repeat in a standard (non-console) Lightning app that shows these objects
6  Compare with the behavior before the change
7  In App Manager, open the Navigation Rules of the other console app (view only)

Expected
The records open exactly as before the change in the other console app and the Lightning app. No record opens as a subtab of Account in these apps unless it already did.
The Navigation Rules of the other console app are unchanged.
No errors appear.

---

Test Case Title: SF-9633.19 — Role-based access (Business Rules, Profiles): Same behavior for all console users, and users cannot change it

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user and open "Test Contact 0001" from global search. Note the tab bar
2  Login as a second test user with a different profile that has access to the Client Solutions Console app and repeat step 1
3  Login as a user with the System Administrator profile and repeat step 1
4  As the first test user, look for any personal setting that can change the navigation behavior (for example App Menu or Personalization). Do not change app-level settings
5  Check that the user cannot reach Navigation Rules in App Manager

Expected
All users see the same result: the Account workspace tab with the Contact as a subtab.
No profile or permission set keeps the old behavior.
A user without administrator rights cannot change the Navigation Rules, as stated in research note SF-N-1081.

---

Test Case Title: SF-9633.20 — Sharing (Business Rules, FR-1, FR-6): Child record visible but the parent Account is not accessible

Test Steps
1  Login to the QA sandbox as a System Administrator and prepare a test Contact "Test Contact 0003" linked to "Test Account 0003"
2  Make sure a test user can see the Contact but cannot see "Test Account 0003" (for example through the sharing setup that already exists for the org; do not change the sharing model for this feature)
3  Login as that test user and open the Contact from a list view or global search
4  Check the tab bar and any message shown

Expected
The result is recorded: the Contact opens as a workspace tab, or opens with a message about the Account, or the Account tab opens with an error. The Contact still loads and the user is not blocked from the record they can access.
No change to record access occurs. If an unclear error appears, raise it.
If a user with this access combination cannot be set up in the QA sandbox, mark the case not applicable and record why.

---

Test Case Title: SF-9633.21 — Boundary (Future State, FR-1, FR-2): Several child records under the same and different Accounts

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Close all tabs in the Client Solutions Console app
3  Open "Test Contact 0001" and "Test Opportunity 0001" and "Test Order 0001", all belonging to "Test Account 0001"
4  Check that all three open under the same Account workspace tab
5  Open a Contact and an Opportunity that belong to "Test Account 0002"
6  Check the tab bar
7  Close the "Test Account 0001" workspace tab and note what happens to its subtabs
8  Open ten or more subtab records under one Account and check the tab bar behavior (scrolling and overflow)

Expected
The records of the same Account open as subtabs under the one Account workspace tab, and no second Account tab is created for the same Account.
Records of "Test Account 0002" open under a separate Account workspace tab.
Closing the Account workspace tab closes its subtabs (or shows the standard unsaved-changes prompt), and no orphan subtab remains.
The tab bar handles many subtabs without an error.

---

Test Case Title: SF-9633.22 — Lightning UI (FR-1 to FR-6): Tab behavior with unsaved edits, browser refresh and pinned tabs

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Open "Test Contact 0001" from global search (Account workspace tab with Contact subtab)
3  Click Edit on the Contact, change a field, and do not save. Click on the Account tab and then back
4  Try to close the Contact subtab and check the prompt
5  Save the Contact and check that it stays in the subtab
6  Refresh the browser and check which tabs are restored
7  Pin the Account workspace tab, open another Contact of the same Account, and check the tab bar
8  Use the Back and Forward browser buttons and check the tab bar

Expected
Unsaved changes are kept when switching tabs, and the standard unsaved-changes prompt shows on closing.
Saving works from the subtab and the record stays in the same position.
After a refresh, the Account workspace tab and its subtabs are restored in the standard way, or the behavior is recorded.
Pinned Account tabs and Back/Forward behave as they do in other console apps. No error or duplicate tab appears.

---

Test Case Title: SF-9633.23 — Regression (Scope Boundaries, Data Considerations): Existing automation, records, layouts and reports are unaffected

Test Steps
1  Login to the QA sandbox as a Sales Strat & Optimization test user
2  Convert "Test Lead 0005" and compare the created Account, Contact and Opportunity (field values, owner, linkage, Contact Role) with a conversion done before the change or the expected values from the conversion mapping
3  Create an Opportunity and an Order and check that any existing automation behaves as before (for example default field values, owner or stage assignment, notifications)
4  Open the Contact, Opportunity and Order record pages and compare the page layouts and related lists with before the change
5  Run an existing Account, Contact, Opportunity and Order report, and open a dashboard that includes them
6  Compare record counts and access for the test records

Expected
Lead conversion creates the same records and field values as before. Nothing is added, changed or removed in the data.
Existing flows or automation on these objects run as before. No new faults appear.
Page layouts, related lists, sharing and permissions are unchanged.
Reports and dashboards run without error and show the same results.

---

Test Case Title: SF-9633.24 — Process (FR-8): Business review is documented before build

Test Steps
1  Ask the Product Owner or solution architect for the record of the business review (meeting notes, email or comment in the feature)
2  Check the record for the date, attendees (including the business SME), and the demo of the sandbox configuration
3  Check that the record shows the business agreed to the object-to-parent mappings in the Requirement (Contact, Opportunity and Order open under Account; Account stays a workspace tab)
4  Check that the record states the decision about business acceptance criterion 1 (Lead conversion cannot open the records as subtabs of the Lead)
5  Check that the record states that custom objects such as Agreements are out of scope, and that the change notice to teammates is planned

Expected
A review record exists and shows the business confirmed the mappings, the Account workspace tab design, and the custom object exclusion.
If the review has not taken place, the case is marked blocked and reported to the QA owner and Product Owner, because the Requirement says the review must come before configuration.

---

Test Case Title: SF-9633.25 — Production verification (FR-9): Business walks a full lead-to-order process after deployment

Test Steps
1  Production verification only. Run after the change is deployed. Use a test Lead and test records, with no real member or client data in screenshots or notes
2  The business team (Sales Strat & Optimization) logs in to the Client Solutions Console app
3  Create or open a test Lead, convert it, and open the Contact and Opportunity
4  Create an Opportunity from the Account and an Order from the Account
5  Count the workspace tabs and subtabs after each step
6  Confirm whether the result is acceptable to the business, and record it

Expected
Contact, Opportunity and Order open as subtabs under the Account workspace tab throughout the process.
The number of workspace tabs is lower than the previous nine or more, and the count is recorded for information only (success is binary, with no number target).
The business confirms the result, and any difference from business acceptance criterion 1 is the one already agreed in the review.
This case is not part of the QA sandbox run. Test data created in production is removed or marked as test.
