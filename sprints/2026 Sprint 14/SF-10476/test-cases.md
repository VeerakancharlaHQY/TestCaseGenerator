# SF-10476: Case – GEHA Postal accounts not receiving GEHA post-call survey — Test Cases

Source: Description (Expected Behavior, Actual Behavior, Steps to reproduce, and the 2026-11-20 root cause comment). No Requirements are linked to this feature.
Scope: No Requirements are linked, so these cases are built from the bug report Description. They verify that Phone-origin, Participant record type, v5 platform Cases on the two Postal accounts (Postal Health Rewards and Postal Wellness Pays) receive the "Member Services - GEHA" survey, that the three accounts already in Qualtrics_Survey_Members_Geha__mdt still receive it, that non-GEHA accounts and cases that fail a GEHA branch condition still get the regular survey, and that the Qualtrics_Survey__c on/off setting still works. Out of scope: Qualtrics survey content and delivery, and a code change (the comment says no code change is required). The fix is pending business confirmation.
Generated: 2026-11-23

Assumptions:
- The solution is pending business confirmation ("Final solution to be agreed with Kendall Mathewson"). The proposed fix in the 2026-11-20 comment is to add two custom metadata records (Member_Services_GEHA_4 and Member_Services_GEHA_5) to Qualtrics_Survey_Members_Geha__mdt for the two Postal accounts, with no code change. Cases verify the stated expected behavior and are written so that they pass for that fix. If another approach is chosen, update the setup steps in SF-10476.1 and SF-10476.2.
- Which metadata record belongs to which Postal account (_4 or _5) is not stated. Steps do not assume an order.
- The metadata record fields (for example how the Account ID is stored) are not described in the feature. Steps say "the Account ID value". Verify the field names in the sandbox.
- The Account names are masked in the report as "<client name> Postal Health Rewards" and "<client name> Postal Wellness Pays". The Account IDs are not given. Steps use "the Postal Health Rewards test account" and "the Postal Wellness Pays test account". The tester should identify the matching Accounts in the QA sandbox and confirm that the Account IDs in the sandbox are the IDs that the metadata will contain. Account IDs differ between sandbox and Production, so the metadata records must be deployed with the correct IDs for each environment. Confirm how the IDs are set per environment (for example a deployment step or environment-specific update).
- GEHA branch conditions as stated: Phone origin, Participant record type, v5 platform, and not an unauthorized contact. How the platform and unauthorized contact are determined on the Case (field names) is not stated. Steps say "set the Case to the v5 platform" and "mark the contact as unauthorized". Verify the field names in the sandbox.
- Which survey name appears where is as stated: "Member Services - GEHA" in Salesforce and the Qualtrics survey name, and "Member Services - Phone" which is "MS Post Call Unified" in Qualtrics. How the tester can see the survey picked (a Case field, a log, a Qualtrics outbound call mock, or the Qualtrics project) is not stated. Steps ask the tester to record how the survey name is observed. Confirm with the developer.
- The Qualtrics_Survey__c custom setting turns a survey on or off after the name is picked. The setting names and values are not stated. Steps say "the Qualtrics_Survey__c setting for the GEHA survey".
- The Qualtrics callout in the QA sandbox is assumed to be mocked or pointed at a Qualtrics test project. Do not send surveys to real members. Use test emails at example.com.
- QualtricsIntegrationHandler and QualtricsIntegrationUtils were last deployed on 2026-11-11 by Gearset Integration. The comparison with the previous version was not possible. Case SF-10476.9 checks regression behavior to cover this.
- Historical cases and survey counts in the report (about 1,072 and 84 regular results since January 2025) are not backfilled by this fix as far as stated. Handling of past cases is not stated. Confirm that no backfill is expected.
- Production verification (SF-10476.11) is a post-deployment step for a release owner. Do not copy Production member data.
- The Date Reported, Reported By, and Number of Users Impacted fields are blank in the report. The reporter's name, example case number and Account IDs are not used.
- All test data is synthetic (for example "Test Case 0001", Test Contact 0001). Do not use production Cases or member data.

---

Test Case Title: SF-10476.1 — Salesforce-specific (Expected Behavior): Custom metadata contains the two Postal accounts in addition to the three existing accounts

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Go to Setup > Custom Metadata Types > Qualtrics_Survey_Members_Geha__mdt > Manage Records
3  Review the list of records and the Account ID value on each
4  Confirm that Member_Services_GEHA_1, Member_Services_GEHA_2 and Member_Services_GEHA_3 are present and unchanged
5  Confirm that Member_Services_GEHA_4 and Member_Services_GEHA_5 are present
6  Open an Account record in the QA sandbox for Postal Health Rewards and for Postal Wellness Pays and note the Account IDs
7  Compare the Account IDs with the values on the two new metadata records
8  Check that no Account ID appears twice in the list

Expected
Five records exist: the three original records and the two new ones.
The two new records hold the Account IDs of the Postal Health Rewards and Postal Wellness Pays accounts in this environment.
The original three records are unchanged.
No duplicate or blank Account ID is present.

---

Test Case Title: SF-10476.2 — Positive (Expected Behavior): Postal Health Rewards Phone Case receives the "Member Services - GEHA" survey (repro scenario)

Test Steps
1  Login to the QA sandbox as the appropriate Member Services test user
2  Create a Case on the Postal Health Rewards test account with Origin = Phone, Participant record type, v5 platform, and a Contact that is not an unauthorized contact (for example "Test Contact 0001")
3  Complete the Case so the Qualtrics survey fires (set it to the status that triggers the survey)
4  Check which survey is requested (debug log, Case survey field, or the Qualtrics test project)
5  Record the survey name

Expected
The "Member Services - GEHA" survey is selected and sent for the Case.
The "MS Post Call Unified" survey is not selected.
No error is shown on the Case save.

---

Test Case Title: SF-10476.3 — Positive (Expected Behavior): Postal Wellness Pays Phone Case receives the "Member Services - GEHA" survey

Test Steps
1  Login to the QA sandbox as the appropriate Member Services test user
2  Create a Case on the Postal Wellness Pays test account with Origin = Phone, Participant record type, v5 platform, and a Contact that is not an unauthorized contact
3  Complete the Case so the Qualtrics survey fires
4  Check which survey is requested and record the survey name

Expected
The "Member Services - GEHA" survey is selected and sent for the Case.
The "MS Post Call Unified" survey is not selected.

---

Test Case Title: SF-10476.4 — Regression: The three accounts already in the metadata still receive the GEHA survey

Test Steps
1  Login to the QA sandbox as the appropriate Member Services test user
2  For each of the three accounts referenced by Member_Services_GEHA_1, Member_Services_GEHA_2 and Member_Services_GEHA_3, create a Case with Origin = Phone, Participant record type, v5 platform and a Contact that is not an unauthorized contact
3  Complete each Case so the survey fires
4  Record the survey picked for each Case

Expected
All three Cases receive the "Member Services - GEHA" survey, as before.
The addition of the two records does not change the result for the existing accounts.

---

Test Case Title: SF-10476.5 — Negative: Account not in the metadata list still receives the regular Phone survey

Test Steps
1  Login to the QA sandbox as the appropriate Member Services test user
2  Create a Case on "Test Account 0001" (an account that is not in Qualtrics_Survey_Members_Geha__mdt) with Origin = Phone, Participant record type, v5 platform and a valid Contact
3  Complete the Case so the survey fires
4  Record the survey picked

Expected
The regular "Member Services - Phone" survey ("MS Post Call Unified" in Qualtrics) is selected.
The "Member Services - GEHA" survey is not selected for an account outside the list.

---

Test Case Title: SF-10476.6 — Negative: Postal account Case that fails a GEHA branch condition does not get the GEHA survey

Test Steps
1  Login to the QA sandbox as the appropriate Member Services test user
2  Create four Cases on the Postal Health Rewards test account, each changing one condition: (a) Origin = Email instead of Phone, (b) a record type other than Participant, (c) a platform other than v5, (d) a Contact marked as an unauthorized contact
3  Complete each Case so the survey fires, where the Case type allows it
4  Record the survey picked, or that no survey was sent, for each Case
5  Repeat step 2 to 4 for the Postal Wellness Pays test account with one of the conditions (for example Origin)

Expected
Each Case that fails a GEHA branch condition is handled by the code path it used before the fix.
None of these Cases receives the "Member Services - GEHA" survey because of the new metadata records.
The behavior matches that of the three existing GEHA accounts under the same conditions.

---

Test Case Title: SF-10476.7 — Boundary: Other cases on the Postal accounts and child or related accounts

Test Steps
1  Login to the QA sandbox as the appropriate Member Services test user
2  Check whether the Postal accounts have related or parent accounts in the QA sandbox and note them
3  Create a qualifying Phone Case on a related or child account of a Postal account that is not in the metadata
4  Complete the Case and record the survey picked
5  Create a qualifying Phone Case on a Postal account with the Account field changed after creation to "Test Account 0001", then complete it
6  Record the survey picked

Expected
The survey is chosen from the Account ID on the Case at the time the survey is picked.
A related or child account that is not in the list does not get the GEHA survey unless the business requests it.
A Case on "Test Account 0001" gets the regular survey even if it was first created on a Postal account.

---

Test Case Title: SF-10476.8 — Flow/automation: Survey on/off custom setting still controls whether the survey is sent

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open the Qualtrics_Survey__c custom setting and note the value for the GEHA survey
3  Turn the GEHA survey off and save
4  Complete a qualifying Phone Case on the Postal Health Rewards test account
5  Check whether a survey is sent
6  Turn the GEHA survey on again and complete another qualifying Phone Case on the Postal Wellness Pays test account
7  Check that the GEHA survey is sent

Expected
With the setting off, no GEHA survey is sent and the Case does not fall back to the "MS Post Call Unified" survey unless that is the existing behavior for the three current accounts. Record the actual behavior and compare it to a current GEHA account.
With the setting on, the GEHA survey is sent.
The setting is restored to its original value at the end of the test.

---

Test Case Title: SF-10476.9 — Regression: Other survey selection branches and Qualtrics integration are unaffected

Test Steps
1  Login to the QA sandbox as the appropriate Member Services test user
2  Complete one Case for each of the other survey branches that exist for Phone and other origins (for example the regular Member Services Phone case on "Test Account 0001") and note the survey picked
3  Check that the Qualtrics integration (handler and utility classes) raises no errors in the debug log
4  Compare the results with the expected survey for each branch, using the Staging behavior or the team's survey mapping as the reference

Expected
All other branches select the same survey as before.
No errors appear in the debug log.
The change affects only the two Postal accounts.

---

Test Case Title: SF-10476.10 — Data integrity: Metadata deployment carries the correct values to each environment

Test Steps
1  Review the change set or deployment package (Gearset) used for the fix
2  Confirm that it contains only the two new Qualtrics_Survey_Members_Geha__mdt records and no Apex, flow or custom setting change
3  After deployment to the QA sandbox, confirm that the three existing records have the same values as before
4  Confirm that each new record holds an Account ID that exists in the target environment and belongs to the correct Postal account

Expected
Only the two new metadata records are deployed.
The existing records are unchanged.
The Account IDs match the Postal accounts in the target environment (not an ID from another environment).

---

Test Case Title: SF-10476.11 — Production verification (post-deployment): Postal accounts receive the GEHA survey

Test Steps
1  After the fix is deployed to Production, a release owner with the appropriate access opens Setup > Custom Metadata Types > Qualtrics_Survey_Members_Geha__mdt and confirms the two new records exist with the correct Account IDs
2  After qualifying Phone calls on the Postal accounts are completed, the release owner checks the survey results in Qualtrics or the survey field in Salesforce for a small sample of new Cases, without copying member data
3  Compare the share of "Member Services - GEHA" results on these accounts to the earlier figures in the report

Expected
New qualifying Cases on the two Postal accounts are surveyed with "Member Services - GEHA".
Production only. No member data is copied into test records or documents.
Past results are not changed unless a backfill is agreed (see Assumptions).

---

Test Case Title: SF-10476.12 — Reports/Dashboards: Survey reporting after the fix

Test Steps
1  Login to the QA sandbox as a user who can run the survey reports
2  Run any existing report or dashboard that counts GEHA and "MS Post Call Unified" survey results by account
3  Complete one qualifying Phone Case on each of the two Postal test accounts
4  Re-run the report after the survey data has updated

Expected
The new Cases appear under the "Member Services - GEHA" survey count for the Postal accounts.
Counts for the three existing accounts and for other accounts are unchanged by the test.
Any report that lists GEHA accounts by a fixed list rather than the metadata is recorded and raised with the developer.
