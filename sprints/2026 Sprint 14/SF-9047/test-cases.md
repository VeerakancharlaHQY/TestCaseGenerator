# SF-9047: Training Sandbox Deployment Update - 2026 Sprint 13 — Test Cases

Source: Requirements (SF-9047-1, including the Requirements, Functional Requirements, Acceptance Criteria and Testing Scenarios). The Description is background only.
Scope: Verification that the code and configuration deployed to Production for the release (Quick Wins between releases and the Production deployment for the current release) are present and working in the Training sandbox, and that the Training sandbox is usable for training (users can log in and create records, profiles are not frozen, no storage block). The release in the title is "2026 Sprint 13". Out of scope: building the deployment itself, the refresh schedule agreement with Training (a process item, checked only as evidence), and testing the features of the release in depth (only post-Production smoke tests of applicable release features, as the Testing Scenarios state).
Generated: 2026-11-23

Assumptions:
- Duplicate feature. SF-9046 has the identical requirement text (same title, scope and acceptance criterion). The only difference noted is the release in the title: SF-9047 is titled "2026 Sprint 13", and SF-9046 is titled "From PROD 2026 Sprint 12". SF-9047 is Blocked in Aha! with no stated reason. A separate test-cases.md is written for each feature, so the same checks are listed in both files. Ask the PO whether one of the two features can be closed as a duplicate to avoid running the same checks twice.
- Blocked status. SF-9047 is Blocked in Aha! and no reason or comment is recorded in the feature (Notable Comments: None). The sibling feature SF-9046 is blocked by a Training Sandbox storage issue (comments dated 2026-11-05 to 2026-11-19: validation failing, storage full, QA unable to create cases, space to be added by 11/19 and unblocked by 11/20). It is likely, but not confirmed, that the same issue blocks SF-9047. Confirm the reason with the owner. Cases that create records (SF-9047.5 and later) cannot be run if storage is still full. Check storage first (SF-9047.2).
- Environment is the Training sandbox, as named in the feature (tags: Training Sandbox, No UAT). The Training sandbox name and URL are not given (masked). Steps say "the Training sandbox".
- The list of "all code and configuration changes" in the release and the Quick Wins is not given. Steps ask the tester to obtain the Sprint 13 release notes, the Production deployment record and the Quick Win list. Names of the components, features and the applicable release features for smoke testing are not given and are not invented.
- The release the Training sandbox should match is stated in the title as 2026 Sprint 13. The requirement text mentions the February staggered deployment and Sprint 1 FY2027 and beyond, which are future cycles. This feature is checked against the Sprint 13 Production deployment. Confirm which release and date the Training sandbox must match.
- "In sync" is not measured. The method for comparing Production and the Training sandbox (a deployment comparison, a Gearset comparison, metadata retrieve or manual checks) is not stated. Steps use the comparison tool available to the team. Differences allowed (for example data, users, integrations and environment-specific settings) are not stated. Record differences and confirm with the developer which are expected.
- Production comparison steps are read-only verification. The tester must not copy Production member data. The comparison is of metadata and configuration only.
- "Profiles unfrozen" is in the Description, not in the Requirements. It is checked in SF-9047.4 as an environment readiness check and noted as context from the Description. If the PO considers it out of scope, mark the case not applicable.
- The refresh schedule, the "off season" training windows and the trainer contacts are not stated. SF-9047.12 checks that evidence exists but does not define the schedule.
- Training users, trainer profiles, and the test accounts used for training are not named. Steps use "the appropriate Trainer user" and "Test Account 0001".
- No data refresh is stated. The feature updates code and configuration. Whether the sandbox data is refreshed from Production is not stated. If it is, mask or remove member data per HealthEquity data handling rules. Confirm with the owner.
- All test data is synthetic (for example "Test Account 0001", "Test Case 0001"). Do not use production records or member data.

---

Test Case Title: SF-9047.1 — Functional (Req 1, AC1): Release record and deployment evidence for the Training sandbox

Test Steps
1  Obtain the Sprint 13 release notes, the list of Quick Wins deployed between releases, and the Production deployment record (deployment ID, date and components)
2  Obtain the deployment record for the Training sandbox for the same items
3  Compare the two lists and confirm that every Quick Win and every Production release component appears in the Training sandbox deployment
4  Check the deployment status, the date and the deployer in Setup > Deployment Status (Training sandbox) and note any failed or pending components
5  Record any component in Production that is missing from the Training sandbox deployment

Expected
Every Quick Win and every component of the Production release for the current release has a successful deployment in the Training sandbox.
No pending or failed deployment remains (the validation failure from 2026-11-05 is resolved).
Any missing component is listed with the reason.

---

Test Case Title: SF-9047.2 — Functional (Blocked item): Training sandbox storage is available

Test Steps
1  Login to the Training sandbox as a System Administrator
2  Go to Setup > Storage Usage and note the data storage and file storage used, the limit and the percentage
3  Check the largest object entries in the storage list
4  Confirm with the Salesforce Platform Operations owner that the extra storage was added (the SF-9046 comments said space would be added by 11/19)
5  Create a test record "Test Case 0001" to confirm that records can be created (see SF-9047.5)

Expected
The Training sandbox has free storage with enough margin for training use, and the used percentage is below the limit.
The storage block that stopped QA from creating Cases is resolved.
If storage is still full, record the percentage, mark SF-9047 as blocked and stop the cases that need record creation.

---

Test Case Title: SF-9047.3 — Salesforce-specific (Req 1, AC1): Configuration matches Production for the release components

Test Steps
1  Login to the Training sandbox as a System Administrator
2  Use the team's comparison method (for example a Gearset or metadata comparison, or manual review) to compare the Production and Training sandbox metadata for the release items: Flows, Apex classes and triggers, custom objects and fields, validation rules, page layouts, record types, profiles, permission sets, custom settings and custom metadata, and Lightning pages
3  For each Quick Win and release feature named in the release notes, open the component in both orgs and compare the version, status (Active or Inactive) and settings
4  Record every difference that is not an expected environment difference

Expected
All release components in the Training sandbox match Production in version, status and settings.
Active Flows are Active, and validation rules and triggers match.
Differences are limited to expected environment-specific values (see Assumptions) and are documented.

---

Test Case Title: SF-9047.4 — Positive (Description context): Training users can log in and profiles are not frozen

Test Steps
1  Login to the Training sandbox as a System Administrator
2  Go to Setup > Users > User Management Settings > Freeze/Unfreeze and check the frozen status of the Trainer and new hire training profiles' users (use Setup > Users and the Is Frozen column on the Login Information page)
3  Login to the Training sandbox as a Trainer user and as a new hire training user (test users)
4  Check that the home page loads and that the app navigation items are present
5  Check Setup > Login History for failed logins for the test users

Expected
Training users are not frozen and can log in.
The home page and the apps load with no error.
No login delay or frozen account message appears.
If the PO considers this outside the Requirements, record the result as informational.

---

Test Case Title: SF-9047.5 — Positive (Req 1, AC1): Smoke test creating and saving core records in the Training sandbox

Test Steps
1  Login to the Training sandbox as the appropriate Trainer user
2  Create "Test Account 0001" and a Contact "Test Contact 0001" with test email test.user@example.com
3  Create a Case "Test Case 0001" for the Contact using the main case flow used by trainees
4  Update the Case status and add a comment, and save
5  Close the Case
6  Check that each save succeeds and no storage or limit error appears

Expected
The records are created and saved without error.
Case creation works, which confirms the storage issue no longer blocks QA.
The screens and the fields match Production for the applicable release features.

---

Test Case Title: SF-9047.6 — Functional (AC1, Testing Scenarios): Post-Production smoke test of each applicable release feature

Test Steps
1  Take the list of applicable features from the Sprint 13 release notes and the Quick Wins (see SF-9047.1)
2  For each feature, run the same smoke test as in the Production post-deployment test (open the screen, perform the main action and check the main result), using test data
3  Record the pass or fail status of each feature and the screen, field or message that differs from Production
4  Compare the behavior with the Production release notes

Expected
Each applicable release feature works in the Training sandbox with the same behavior as in Production.
Any failure is logged as a defect with the feature, steps and the difference from Production.
No Production data is used.

---

Test Case Title: SF-9047.7 — Flow/automation (AC1): Flows, triggers and scheduled jobs from the release run in the Training sandbox

Test Steps
1  Login to the Training sandbox as a System Administrator
2  List the Flows and triggers changed in the release and confirm that they are Active
3  Run one record action that fires each changed Flow (for example creating or updating the related record) as a Trainer user, with debug logs on
4  Check Setup > Paused and Failed Flow Interviews and Apex Exception emails for faults
5  Check Setup > Scheduled Jobs for the jobs that exist in Production and confirm they exist and are not paused (or are intentionally off in the Training sandbox)

Expected
Each changed Flow and trigger runs without a fault.
Scheduled jobs match Production, except those that should be off in a training environment, and those exceptions are recorded.
No outbound email or integration callout from Training reaches real members. Confirm that email deliverability is set for a sandbox.

---

Test Case Title: SF-9047.8 — Role-based access (AC1): Profiles, permission sets and field-level security match Production

Test Steps
1  Login to the Training sandbox as a System Administrator
2  Compare the profiles, permission sets and permission set groups used by trainees and trainers with Production (object, field and app access)
3  Login as a Trainer user and a new hire training user and open the objects and apps changed in the release
4  Check field-level security on the fields added or changed in the release for each profile
5  Try to access an object or field that the profile should not see

Expected
Access in the Training sandbox matches Production for the release changes.
Users see the new fields, pages and apps they should see and nothing more.
Restricted objects and fields are blocked.

---

Test Case Title: SF-9047.9 — Salesforce-specific (AC1): Record types, page layouts and Lightning pages match Production

Test Steps
1  Login to the Training sandbox as the appropriate Trainer user
2  Open one record of each object changed in the release (use test records)
3  Check the record type choices, the page layout (sections and fields) and the Lightning record page (components and tabs)
4  Open the same object in Production in read-only view (or a Production screenshot from the release notes) and compare the layout without opening member records

Expected
Record types, layouts and Lightning pages for the changed objects match Production.
New fields and components from the release are visible in the same place.
No old layout is shown.

---

Test Case Title: SF-9047.10 — Boundary: Quick Wins deployed between releases are not overwritten by the release deployment

Test Steps
1  Take the list of Quick Wins deployed to Production between releases and the date of each
2  Check each Quick Win component in the Training sandbox (version and settings)
3  Compare the Training sandbox component with the Production component after the full release deployment
4  Check that a component changed by a Quick Win and again by the release shows the latest Production version

Expected
Each Quick Win is present in the Training sandbox.
A component changed by both a Quick Win and the release has the latest Production version, so no older version overwrites a newer one.
No component is in an older state than Production.

---

Test Case Title: SF-9047.11 — Negative: Components that are not in Production are not present in the Training sandbox

Test Steps
1  Compare the list of Training sandbox components with Production for the release scope (see SF-9047.3)
2  Look for components that exist in the Training sandbox but not in Production for the release (for example features from a later sprint or test items)
3  Record each extra component and who deployed it

Expected
The Training sandbox contains no feature from a later or unreleased sprint, so training exercises match the Production system.
Any extra component is listed and the owner confirms whether it should stay.

---

Test Case Title: SF-9047.12 — Process (Scope of feature): Refresh schedule and communication with Training

Test Steps
1  Ask the Salesforce Platform Operations owner for the documented refresh schedule for the Training sandbox
2  Check that the schedule covers Quick Wins between releases and the Production deployment for each release
3  Check that the schedule was agreed with the Training team and avoids the dates when new hires start (their "off season" times)
4  Check that a notification is sent to the Trainers before and after a refresh or deployment

Expected
A documented schedule exists and is agreed with Training.
The schedule covers both Quick Wins and the release deployment.
Trainers are notified. If the schedule is not yet defined, record it as an open item for the PO.

---

Test Case Title: SF-9047.13 — Data integrity: Existing training data and users remain after the deployment

Test Steps
1  Before the deployment (or from the last backup list), note the count of training users, test accounts and training cases (if known)
2  After the deployment, login to the Training sandbox as a System Administrator and check the user count, active status and the count of the training records
3  Open a training record created before the deployment and check its fields
4  Run the standard training scenarios of one existing training exercise

Expected
Training users, test accounts and training data are not lost or changed by the deployment.
Existing training exercises still work with the new release.
Any data loss is logged as a defect.

---

Test Case Title: SF-9047.14 — Regression: Training sandbox performance and existing functionality after deployment

Test Steps
1  Login to the Training sandbox as a Trainer user
2  Open the main apps used in training and open list views, reports and a dashboard
3  Create, edit and delete a test record on the main training objects
4  Check page load times and any error banners
5  Check Setup > Apex Jobs and Debug Logs for errors after the deployment

Expected
The existing functionality used in training works as before the deployment.
Reports and dashboards load with the new fields where applicable.
No new errors appear in the Apex Jobs or logs.
