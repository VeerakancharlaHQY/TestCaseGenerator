# SF-10330: QualtricsIVRBatch - QueryException "List has no rows for assignment to SObject" in Production — Test Cases

Source: Description (Expected Behavior, Actual Behavior, Steps to reproduce, Cause analysis). No Requirements are linked to this feature.
Scope: No Requirements are linked, so these cases are built from the bug report Description. They verify that QualtricsIVRBatch no longer throws a QueryException for Cases where neither Survey_Contact__c nor the Case Contact has an email, that such Cases are bypassed with no survey sent, and that Cases with a valid email still receive a survey. They cover the contact selection order, boundary and negative inputs, batch behavior and failure counts, and regression. Out of scope: the Qualtrics survey content and delivery, and verifying the Production run counts (Production-only, see Assumptions). The code change itself is not described, so no case depends on how it is written.
Generated: 2026-11-23

Assumptions:
- The report describes the cause but not the fix. The Staging version is described as using String.isNotBlank(contactId), a List<Contact> with LIMIT 1, and an isEmpty() check. Cases verify the expected behavior (bypass without exception), not the code.
- The batch logic as described: the survey contact is Survey_Contact__c, and if it has no email the Case Contact (ContactId) is used. The exact priority order and which email field is read (for example Email) are not stated. Steps say "has an email" and "has no email". Confirm the order and field with the developer.
- What "bypassed" means (a flag such as bypassSurvey, a field on the Case, a log entry, or simply no outbound call) is not stated outside the code variable named bypassSurvey. Steps ask the tester to record how a bypass shows up (debug log, Case field, or Qualtrics outbound call count). Confirm the observable outcome.
- The batch selection criteria (Participant Case, Origin = Phone, Closed status, date window) are only partly stated. The repro uses a Participant Case with Origin = Phone. Case record type names, status values, the batch scheduling job name and the Qualtrics endpoint or callout mock in the QA sandbox are not given. Steps say "the appropriate record type" and "the batch job". Verify the names in the sandbox.
- The Qualtrics callout in the QA sandbox is assumed to be mocked or pointed at a Qualtrics test setup. Do not send surveys to real members. Use test email addresses at example.com only. Confirm how callouts are handled in the QA sandbox.
- Staging was reported to not have the defect. The QA sandbox may differ from Staging. The tester should record the code version deployed to the QA sandbox before execution.
- Production run counts (for example 39-45% failure) are Production-only information. SF-10330.12 is a post-deployment verification step with a note. Do not query or copy Production member data. This step is for the release owner with the appropriate access.
- The report lists failure counts per day but no pass criteria for a tolerance. Expected is zero QueryException failures from this cause. Other failures that appear should be recorded and raised separately.
- The Reported By name, Ticket # and the screenshot are not used. The report has the Users Impacted field as N/A (batch job).
- All test data is synthetic (for example "Test Case 0001", test.user@example.com). Do not use production Cases, Contacts or member emails.

---

Test Case Title: SF-10330.1 — Positive (Expected Behavior): Case with no Survey_Contact__c and a Case Contact with no email is bypassed without exception (repro scenario)

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Create a test Contact "Test Contact 0001" with no email
3  Create a Participant Case with Origin = Phone, Survey_Contact__c blank and Contact = "Test Contact 0001"
4  Close the Case
5  Run QualtricsIVRBatch with batch size 1 (from the Developer Console: Database.executeBatch(new QualtricsIVRBatch(), 1), or through the scheduled job)
6  Open Setup > Apex Jobs and review the job result, the number of batches processed and the number of failures
7  Open the debug log for the run and look for a QueryException
8  Record how the bypass shows on the Case or in the log

Expected
The batch item completes with no failure.
No System.QueryException "List has no rows for assignment to SObject" appears in the Apex Jobs status or the debug log.
The Case is bypassed and no survey is sent for it.

---

Test Case Title: SF-10330.2 — Positive: Case with a Case Contact who has an email still triggers a survey

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Create a test Contact "Test Contact 0002" with email test.user@example.com
3  Create a Participant Case with Origin = Phone, Survey_Contact__c blank and Contact = "Test Contact 0002"
4  Close the Case
5  Run QualtricsIVRBatch with batch size 1
6  Check the Apex Jobs result, the debug log and the Qualtrics callout (or its mock) for the Case

Expected
The batch item completes with no failure.
A survey request is made for the Case using the Case Contact's email address.
The Case is not bypassed.

---

Test Case Title: SF-10330.3 — Positive: Case with a Survey_Contact__c that has an email uses that contact

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Create a Contact "Test Contact 0003" with email survey.contact@example.com and a Contact "Test Contact 0004" with email case.contact@example.com
3  Create a Participant Case with Origin = Phone, Survey_Contact__c = "Test Contact 0003" and Contact = "Test Contact 0004"
4  Close the Case and run QualtricsIVRBatch with batch size 1
5  Check which email address the survey request uses

Expected
The batch item completes with no failure.
A survey request is made for the Case.
The survey contact's email is used according to the contact priority confirmed by the developer (see Assumptions).

---

Test Case Title: SF-10330.4 — Boundary: Survey_Contact__c has no email but the Case Contact has an email

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Create a Contact "Test Contact 0005" with no email and a Contact "Test Contact 0006" with email test.user@example.com
3  Create a Participant Case with Origin = Phone, Survey_Contact__c = "Test Contact 0005" and Contact = "Test Contact 0006"
4  Close the Case and run QualtricsIVRBatch with batch size 1
5  Review the Apex Jobs result and the survey request

Expected
The batch item completes with no failure.
The survey goes to the Case Contact's email, because the survey contact has none.
The Case is not bypassed.

---

Test Case Title: SF-10330.5 — Boundary: Survey_Contact__c has an email but the Case Contact has no email

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Create a Contact "Test Contact 0007" with email survey.contact@example.com and a Contact "Test Contact 0008" with no email
3  Create a Participant Case with Origin = Phone, Survey_Contact__c = "Test Contact 0007" and Contact = "Test Contact 0008"
4  Close the Case and run QualtricsIVRBatch with batch size 1

Expected
The batch item completes with no failure.
The survey goes to the survey contact's email.
The Case is not bypassed and no QueryException occurs.

---

Test Case Title: SF-10330.6 — Negative: Neither contact exists on the Case (Survey_Contact__c and Contact both blank)

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Create a Participant Case with Origin = Phone, Survey_Contact__c blank and Contact blank (if the Case record type allows it)
3  Close the Case and run QualtricsIVRBatch with batch size 1
4  Review the Apex Jobs result and the debug log

Expected
The batch item completes with no failure and no exception.
The Case is bypassed and no survey is sent.
If the record type does not allow a blank Contact, record this and mark the case as not applicable.

---

Test Case Title: SF-10330.7 — Negative / Boundary: Contact email is blank-like (empty string, spaces) or malformed

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Create a Contact "Test Contact 0009" and attempt to save an email made only of spaces, then clear the email (blank)
3  If the data can be loaded through an integration or Data Loader, load a Contact with an email value that is not a valid format (for example "not-an-email")
4  Create Participant Cases with Origin = Phone for each Contact and close them
5  Run QualtricsIVRBatch with batch size 1 for each Case
6  Review the Apex Jobs result and the debug log

Expected
No batch item fails with a QueryException.
A Contact with no usable email leads to a bypass.
The behavior for a malformed email is recorded, with no unhandled exception from the batch.
Salesforce email validation errors on save are expected where the platform blocks the value.

---

Test Case Title: SF-10330.8 — Boundary: Origin is not Phone, or the Case is not closed

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Create a Participant Case with Origin = Email (or another non-Phone value), a Case Contact with no email, and close it
3  Create a Participant Case with Origin = Phone, a Case Contact with no email, and leave it open
4  Run QualtricsIVRBatch for both

Expected
Neither Case is selected by the batch as a survey candidate under the selection criteria, or they are bypassed without error.
No QueryException occurs.
The result matches the behavior before the fix for these Cases.

---

Test Case Title: SF-10330.9 — Flow/automation: Mixed batch run with valid, bypass and no-contact Cases

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Create 20 test Participant Cases with Origin = Phone and close them: 10 with a Contact that has an email, 7 with a Contact that has no email, and 3 with no Contact
3  Run QualtricsIVRBatch with the default batch size
4  Open Setup > Apex Jobs and note total batches, batches processed and failures
5  Count the survey requests made and the Cases bypassed
6  Review the debug log for exceptions

Expected
The job completes with zero failed batch items from this cause.
10 Cases receive a survey request.
The 10 Cases with no usable email are bypassed with no survey.
No Case is processed twice, and no Case with a valid email is bypassed by mistake.

---

Test Case Title: SF-10330.10 — Flow/automation: One failing item does not affect the others, and repeated runs are safe

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Use the Cases from SF-10330.9 and place a no-email Case first in the processing order
3  Run QualtricsIVRBatch with batch size 1
4  Run the batch a second time on the same data
5  Compare the survey requests and bypass results of both runs

Expected
A no-email Case does not stop the processing of the Cases that come after it.
The second run does not send duplicate surveys to Cases already surveyed, according to the existing design.
No exception appears in either run.

---

Test Case Title: SF-10330.11 — Boundary: Large batch run for volume

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Load about 2,000 closed test Participant Cases with Origin = Phone through Data Loader, with a mix of Cases with and without contact email (roughly 40% without an email, as in the Production reports)
3  Run QualtricsIVRBatch with the standard batch size
4  Open Setup > Apex Jobs and review the failure count
5  Check the debug log or limits for any governor limit errors

Expected
The failed item count is 0.
Cases without an email are bypassed and Cases with an email get a survey request.
No governor limit exception (SOQL queries, callouts) appears because of the fix.

---

Test Case Title: SF-10330.12 — Production verification (post-deployment): Failure rate no longer shows the QueryException

Test Steps
1  After the fix is deployed to Production, a release owner with the appropriate access opens Setup > Apex Jobs
2  Review the QualtricsIVRBatch runs for the first three daily runs after deployment
3  Compare the number of failed items with the report, which showed 39-45% failures per run
4  Check the error log for "List has no rows for assignment to SObject" without opening or copying member data

Expected
Failed items from the QueryException drop to zero in the daily runs after deployment.
Cases with no contact email are bypassed.
Production only. No member data is used in the test cases or copied into this document.

---

Test Case Title: SF-10330.13 — Data integrity: No change to Case and Contact data from the bypass

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Before running the batch, note the field values (Status, Origin, Survey_Contact__c, Contact, last modified date) on a no-email Case and its Contact
3  Run QualtricsIVRBatch with batch size 1
4  Check the same fields on the Case and the Contact

Expected
The Case and the Contact keep their values.
No unwanted Contact or Case record is created or updated.
Only the expected survey tracking changes (if the design records them) appear, and they are recorded.

---

Test Case Title: SF-10330.14 — Regression: Staging behavior matches the QA sandbox, and the batch for other Case types is unchanged

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Run the cases SF-10330.1 and SF-10330.2 in the QA sandbox and note the results
3  Ask the release owner for the same results from Staging, or repeat the steps in Staging if access is available
4  Create closed Cases of other record types or origins that the batch may select and run the batch
5  Compare results with the behavior before the fix

Expected
The QA sandbox and Staging give the same outcome for the same input (bypass with no error, survey with a valid email).
Other Case types are processed exactly as before the fix.
No new error type appears in the Apex Jobs or debug logs.
