# SF-10474: Survey Results – Close the Loop case not created for Client Relationship Surveys since April 2026 — Test Cases

Source: Description (Expected Behavior, Actual Behavior, Steps to reproduce, and the 2026-11-20 root cause comment). No Requirements are linked to this feature.
Scope: No Requirements are linked, so these cases are built from the bug report Description. They verify that a Close the Loop (CTL) case is created for Client Relationship Survey results when the likely-to-recommend score is at or below the configured threshold (8), whichever of the two score fields carries the score. They also cover negative and boundary scores, the existing paths that must not change (other survey types, the CTL_Followup__c path), duplicate prevention, data checks and reports. The fix is not decided (see Assumptions), so no case assumes a specific fix. Out of scope: the Qualtrics side of the integration, and creating CTL cases for the historical missed records beyond verifying the agreed approach.
Generated: 2026-11-23

Assumptions:
- The fix is undecided. The 2026-11-20 comment gives two options: (1) update CreateSurveyCase to read ClientNPS_likely_to_recommend_10_scale__c (recommended), or (2) map the score to NPS_Overall_Question__c in the Qualtrics mapping, with no Salesforce change. Cases SF-10474.1 to SF-10474.10 check the stated expected behavior and are written so they pass under either option. Where the test input differs by option, the step says so. Confirm the chosen option with the developer before execution.
- If option 2 is chosen, there is no Salesforce change, and a Qualtrics-sourced insert cannot be simulated in the QA sandbox by Salesforce alone. In that case the cases that insert records directly must set NPS_Overall_Question__c, and a Qualtrics test send is needed to cover the mapping. Confirm whether a Qualtrics test send is available.
- ClientNPS_likely_to_recommend_10_scale__c is a text field. Behavior for non-numeric, blank, decimal or out-of-range text values is not stated. Cases SF-10474.6 and SF-10474.7 record the actual behavior and expect no unhandled error. Confirm the expected handling with the developer.
- The threshold is stated as 8 in the Survey_Results_Case__c custom setting ("NPS Overall Question"). The "at or below" rule is stated in the Description, so a score of 8 creates a case and a score of 9 does not. Confirm the current sandbox value before execution.
- How the 578 missed records since 1 April 2026 will be handled (case creation, backfill, or no action) is "to be agreed with Kendall Mathewson". Case SF-10474.11 only checks the data once the approach is agreed. It is a placeholder until then.
- The CTL case record type, owner or queue, subject, status and origin are not stated. Steps say "the CTL case" and ask the tester to record these values. Do not treat them as verified.
- The Survey Results object API name, the Client Relationship Survey identifier (record type or survey type field), the other survey types, and the field that links the CTL case to the survey result are not stated in the feature. Steps use generic wording. Verify names in the sandbox.
- The description says the CTL_Followup__c path "explicitly excludes" Client Relationship Surveys. Case SF-10474.9 checks that this exclusion still holds. Confirm that this exclusion is intended to remain.
- Profiles, permission sets and the integration user that Qualtrics uses to insert records are not named. Steps use "the integration user" and "the appropriate profile".
- The "No of Users Impacted" and "Ticket #" fields are blank in the report.
- All test data is synthetic (for example "Test Survey Result 0001"). Do not use production survey results, member or client data. The example record and reporter named in the report are not used.

---

Test Case Title: SF-10474.1 — Positive (Expected Behavior): CTL case created when score is below the threshold and held in ClientNPS_likely_to_recommend_10_scale__c

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Open Setup > Custom Settings > Survey_Results_Case__c > Manage and confirm the "NPS Overall Question" threshold is 8
3  Login as the integration user (or the appropriate profile that can insert Survey Results)
4  Insert a Client Relationship Survey result "Test Survey Result 0001" the way Qualtrics now sends it: ClientNPS_likely_to_recommend_10_scale__c = 5 and NPS_Overall_Question__c blank
5  Open the record and note the field values
6  Open the related cases (or search for cases linked to the survey result) and look for a CTL case
7  Open the CTL case and record its subject, status, owner or queue and the survey result it refers to

Expected
A CTL case exists for the survey result without any manual action.
The case is linked to "Test Survey Result 0001".
No error or fault is raised on insert.
If option 2 of the fix is chosen (Qualtrics mapping), repeat the insert with NPS_Overall_Question__c = 5 and the same result is expected.

---

Test Case Title: SF-10474.2 — Positive (Expected Behavior): CTL case created for scores across the allowed range up to the threshold

Test Steps
1  Login to the QA sandbox as the integration user
2  Insert Client Relationship Survey results "Test Survey Result 0002" to "Test Survey Result 0004" with scores 1, 0 (if the survey scale allows it) and 7 in ClientNPS_likely_to_recommend_10_scale__c
3  For each record, check for a related CTL case
4  Record the case count for each survey result

Expected
Exactly one CTL case is created for each survey result with a score at or below 8.
No survey result has two cases.

---

Test Case Title: SF-10474.3 — Boundary (Expected Behavior): Score equal to the threshold (8) creates a CTL case

Test Steps
1  Login to the QA sandbox as the integration user
2  Confirm the "NPS Overall Question" threshold is 8 in the Survey_Results_Case__c custom setting
3  Insert Client Relationship Survey result "Test Survey Result 0005" with a score of 8 in ClientNPS_likely_to_recommend_10_scale__c and NPS_Overall_Question__c blank
4  Check for a related CTL case

Expected
A CTL case is created, because the rule is "at or below" the threshold.

---

Test Case Title: SF-10474.4 — Boundary / Negative (Expected Behavior): Score above the threshold does not create a CTL case

Test Steps
1  Login to the QA sandbox as the integration user
2  Insert Client Relationship Survey results "Test Survey Result 0006", "Test Survey Result 0007" with scores 9 and 10 in ClientNPS_likely_to_recommend_10_scale__c
3  Check for a related CTL case on each record

Expected
No CTL case is created for scores of 9 or 10.
The records insert without error.

---

Test Case Title: SF-10474.5 — Salesforce-specific (Expected Behavior): Threshold in the custom setting drives the result

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Note the current "NPS Overall Question" value in the Survey_Results_Case__c custom setting (8)
3  Change the value to 6 and save
4  Insert Client Relationship Survey results with a score of 6 and a score of 7 in ClientNPS_likely_to_recommend_10_scale__c
5  Check for a CTL case on each record
6  Change the value back to 8 and save
7  Insert a Client Relationship Survey result with a score of 7 and check for a CTL case

Expected
With the threshold at 6, the score of 6 creates a case and the score of 7 does not.
With the threshold restored to 8, the score of 7 creates a case.
The threshold is read from the custom setting and is not hard coded.
The setting is restored to 8 at the end of the test.

---

Test Case Title: SF-10474.6 — Negative: Blank score does not create a CTL case or raise an error

Test Steps
1  Login to the QA sandbox as the integration user
2  Insert a Client Relationship Survey result "Test Survey Result 0008" with both ClientNPS_likely_to_recommend_10_scale__c and NPS_Overall_Question__c blank
3  Check for a related CTL case
4  Check Setup > Debug Logs or Apex Exceptions for an error related to SurveyResultsTrigger or CreateSurveyCase

Expected
The survey result saves successfully.
No CTL case is created, because there is no score to evaluate.
No unhandled exception is recorded.

---

Test Case Title: SF-10474.7 — Negative / Data check: Non-numeric and unusual text values in the text score field

Test Steps
1  Login to the QA sandbox as the integration user
2  Insert Client Relationship Survey results with ClientNPS_likely_to_recommend_10_scale__c set to each of: "abc", "5.5", " 5" (leading space), "11", "-1"
3  For each record, check whether the insert succeeds, whether a CTL case is created, and whether any error appears
4  Check the debug log for unhandled exceptions

Expected
No insert fails with an unhandled Apex error, because the field is text and the integration must not lose records.
The behavior for each value is recorded and matches the handling confirmed by the developer (see Assumptions).
No CTL case is created for a value that cannot be read as a score unless the developer confirms otherwise.

---

Test Case Title: SF-10474.8 — Regression: Existing path that reads NPS_Overall_Question__c still creates CTL cases

Test Steps
1  Login to the QA sandbox as the integration user
2  Insert Client Relationship Survey results with NPS_Overall_Question__c = 5 (and ClientNPS_likely_to_recommend_10_scale__c blank), and with NPS_Overall_Question__c = 9
3  Check for a related CTL case on each record

Expected
The record with 5 creates a CTL case, as before April 2026.
The record with 9 does not.
Records populated through the old field continue to behave as designed.

---

Test Case Title: SF-10474.9 — Regression: CTL_Followup__c path still excludes Client Relationship Surveys and still works for other survey types

Test Steps
1  Login to the QA sandbox as the integration user
2  Insert a Client Relationship Survey result with CTL_Followup__c set to its triggering value and a score above the threshold
3  Check for a related CTL case
4  Insert a survey result of another survey type (not Client Relationship) that qualifies under the CTL_Followup__c path
5  Check for a related CTL case
6  Insert a survey result of another survey type that does not qualify and check that no case is created

Expected
The Client Relationship Survey with a high score does not create a case through the CTL_Followup__c path, as the report states the path excludes this survey type.
The other survey type creates a CTL case exactly as it did before the fix.
The non-qualifying record creates no case.

---

Test Case Title: SF-10474.10 — Flow/automation: Trigger runs on insert only and does not create duplicate cases

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Insert a qualifying Client Relationship Survey result "Test Survey Result 0009" (score 5) and confirm one CTL case exists
3  Edit and save the survey result several times without changing the score
4  Change the score to 3 and save
5  Count the CTL cases linked to the survey result
6  Insert 200 qualifying survey results in one bulk load (Data Loader or the Developer Console) and count the CTL cases created
7  Check for governor limit or trigger errors in the debug log

Expected
Only one CTL case exists for the survey result after the updates, because the trigger runs on insert.
The bulk load of 200 records creates 200 CTL cases with no errors, no missing cases and no limit exceptions.
No duplicate cases are created.

---

Test Case Title: SF-10474.11 — Data integrity: Handling of the 578 historical records follows the agreed approach

Test Steps
1  Confirm the approach agreed with the business for the Client Relationship Survey results since 1 April 2026 that have a score of 8 or lower and no CTL case (case creation, backfill or no action)
2  In the QA sandbox, use a small test set of historical-style records (score at or below 8, no CTL case) created as test data
3  Apply the agreed approach (for example the backfill process) to the test set
4  Check the cases created and the survey result values
5  Run the backfill a second time on the same set
6  Compare the count of qualifying records in the report with the count of cases created

Expected
Each qualifying record in the test set has exactly one CTL case after the agreed approach is run.
Running it a second time creates no duplicates.
No survey result data is changed by the process.
If the business decides on no action, record this and mark the case as not applicable.

---

Test Case Title: SF-10474.12 — Salesforce-specific: CTL case access, sharing and survey result field access

Test Steps
1  Login to the QA sandbox as the appropriate Client Services test user
2  Open the CTL case created in SF-10474.1 and the related survey result
3  Check that ClientNPS_likely_to_recommend_10_scale__c and NPS_Overall_Question__c are visible or hidden according to the field-level security for the profile
4  Login as a user without access to Cases and open the survey result
5  Login as the integration user and confirm it can insert Survey Results and that the trigger still creates the case

Expected
The Client Services user can see the CTL case on its queue or owner list and open it.
Field-level security matches the existing design and does not change because of the fix.
The user without Case access cannot open the case.
The integration user's insert creates the case, as the trigger runs without depending on user field access.

---

Test Case Title: SF-10474.13 — Reports/Dashboards: CTL case reporting after the fix

Test Steps
1  Login to the QA sandbox as a user who can run Survey Results and Case reports
2  Run the existing report or dashboard that counts CTL cases for Client Relationship Surveys
3  Insert qualifying test survey results (scores 3, 8) and a non-qualifying one (score 9)
4  Re-run the report
5  Check that the report's survey score column reads the field that holds the score

Expected
The report count increases by 2 for the two qualifying records and not for the score of 9.
The new records appear under the correct survey type.
Any report that reads only NPS_Overall_Question__c is recorded, because it would miss records since April 2026. Raise this with the developer.

---

Test Case Title: SF-10474.14 — Regression: Other survey result processing is unaffected

Test Steps
1  Login to the QA sandbox as the integration user
2  Insert survey results of each other survey type with typical values
3  Check that each record saves, that existing automation on Survey Results (other flows or triggers) runs as before, and that no extra CTL cases are created
4  Update an existing Client Relationship Survey result created before the fix and confirm the save works

Expected
All other survey types behave exactly as before the fix.
No new errors appear in the debug log.
Editing existing records does not create new CTL cases.
