# SF-10435: Fast Follow - Adobe Document Spacing — Test Cases

Source: Requirements (SF-10435-1: FR-1 to FR-8, "What must NOT change", QA Test Checklist rows 1 to 10, Regression checks rows 11 to 14, Confirm-before-testing items, Dependency and Sign-off sections). The Description / Business Requirement and the 11/06 comment are context only.
Scope: Fraud documents generated through Adobe Sign on both templates (Affidavit and Release Agreement): full account holder name and wrapping, full signature-block email address, date-only printing of Date of First Fraud and Date Fraud Confirmed, correct printed calendar date, no gaps after "$" or other merged values, document generation and send, and regression of the ACD date fields, validation rules, Apex and the SF-9677 send process. Staging sign-off steps are included. Out of scope: any other Adobe Sign template, changes to the Fraud case or ACD process, and creation of the Adobe fix itself. Production steps are verification only (see Assumptions).
Generated: 2026-11-23

Assumptions:
- Scope doubt on the date/time items. The Requirement includes FR-4, FR-5 (priority Should) and QA checklist rows 5, 6 and 7 (date only, no time, same calendar date). The Description says the date and time display and any Date/Time field change are out of scope and belong to a companion document. The Requirement is followed and the date cases (SF-10435.8 to SF-10435.11 and SF-10435.19) are included. The QA owner should ask the PO whether these items are in scope for Sprint 14.
- Scope doubt on spacing. The 11/06 comment says interim spacing changes are already in production and that the planned long-term spacing updates need code, so that work moves to a later sprint and ships after the February code freeze. It is not stated whether the name, email and date fixes are also moved. Spacing cases (SF-10435.12, SF-10435.13) are included because FR-6 and checklist rows 8 and 9 are in the Requirement. Record the build or template version that each result was taken on, because the Staging output may differ from production for spacing. The Requirement and the Description also give "Sprint 13" as the target while this feature is in 2026 Sprint 14.
- Adobe ticket E-002541018 and the 11/2/2026 meeting outcome (Confirm-before-testing item 5) are unknown. The Requirement says not to finalize the test approach before the meeting. The cases test the printed output only and do not assume whether Adobe or HealthEquity made the fix. Confirm the outcome with the PO before execution.
- The name field's character limit in the template is unknown (Confirm item 1). "Long" is not defined. Steps use synthetic names of about 45 and about 100 characters and a single word of about 40 characters with no spaces. Count the characters when the data is created and record the length that first wraps.
- The field that supplies the signature-block email, and whose address it is, is not stated (Confirm item 2). Steps say "the email address shown in the signature block" and use synthetic addresses of normal length and about 74 characters. The standard Salesforce email field may limit length (typically 80 characters); verify the limit for the source field in the Staging sandbox. Whether the email cut-off occurs on both templates or only one is unknown (Confirm item 3). Cases record the result per template.
- The merged values other than "$" that show gaps are not listed (Confirm item 4). Case SF-10435.13 requires reading the whole document and listing every merged value found.
- The names of the Adobe Sign agreement templates, merge fields, ACD fields and the send action are not given beyond "Affidavit", "Release Agreement", "ACD (Additional Case Detail, Fraud record type)", "Date of First Fraud", "Date Fraud Confirmed" and "SF-9677 send process". Steps use these names only, plus generic wording such as "the send action used by a Fraud teammate".
- The profile, permission set or role that lets a teammate send the document is not named. Case SF-10435.22 uses "a Fraud teammate" and "a user without Fraud access". The expected result for the second user (send blocked or action hidden) is not stated in the Requirement and must be confirmed.
- The Requirement mentions a date-only helper field using a formula as an option under consideration, but FR-7 says the source date fields stay unchanged. Case SF-10435.11 runs only if such a helper field or another new field is built. If the solution uses only template changes, mark it not applicable.
- The existing validation rules and Apex classes that reference the ACD date fields are not named. Steps say "the existing validation rules that reference the date fields" and "the Apex tests that cover the date fields". The pre-fix Apex test results are the baseline for "no new failures".
- The expected printed date format (for example MM/DD/YYYY) is not stated. Steps record the format and check that both templates use the same one.
- The SF-9677 send process is described only as "works end to end as accepted on 10/27/2026". Its steps and expected result were not pulled into this feature. Use the SF-9677 acceptance record as the expected result for case SF-10435.23.
- Test data must be synthetic only (for example "Test Contact 0001", Case "Test Fraud Case 0001", test.user@example.com, amounts such as 1234.56). The generated PDF contains name and email. Do not use real member data in Staging or paste PDF content into test notes. Store the generated test PDFs only in the approved test location.
- Environment: the Requirement names Staging, so cases use the Staging sandbox. The Requirement says Production sign-off is by the Fraud team. Production steps in SF-10435.24 are verification only, performed by the Fraud team on documents from approved production process, with no test data created in Production.

---

Test Case Title: SF-10435.1 — Pre-condition (Setup, Checklist 10): Test case, linked Contact and ACD record are ready

Test Steps
1  Login to the Staging sandbox as a Fraud teammate test user
2  Create a Contact "Test Contact 0001" with a normal-length name and the email test.user@example.com
3  Create a Case "Test Fraud Case 0001" and link it to the Contact
4  Create an ACD record (Additional Case Detail, Fraud record type) linked to the case with an amount of 1234.56
5  Populate Date of First Fraud and Date Fraud Confirmed with two different dates, noting the exact date and time entered for each
6  Save and confirm no validation rule blocks the save
7  Create further test cases for the later scenarios as needed (long name, long email, other amounts and dates), each with a linked Contact and an ACD with an amount greater than 0

Expected
The case, Contact and ACD records save without error and are linked to each other.
The ACD amount is greater than 0 and both date fields hold values.
Only synthetic data is used and the entered values are written down for comparison with the PDF.

---

Test Case Title: SF-10435.2 — Positive (FR-1, FR-8, Checklist 1): Normal-length account holder name prints in full on both templates

Test Steps
1  Login to the Staging sandbox as a Fraud teammate test user
2  Open "Test Fraud Case 0001" (Contact name of normal length) and send the document as the Affidavit using the Fraud teammate send action
3  Open the generated PDF and find every place where the account holder name is printed
4  Compare the printed name with the Contact name, character by character
5  Repeat steps 2 to 4 for the Release Agreement
6  Check that the spacing between first and last name is normal

Expected
The full account holder name prints on both templates, with nothing missing and no extra characters.
The name matches the Contact name exactly.
Both templates show the name in the same way.

---

Test Case Title: SF-10435.3 — Positive (FR-1, FR-2, Checklist 2): Long account holder name prints in full and wraps to a second line on both templates

Test Steps
1  Create a Contact "Testfirstname Testmiddlename Testlastnamelong" (about 45 characters, count the length and record it) and a case with an ACD with an amount greater than 0
2  Send the document as the Affidavit and open the generated PDF
3  Find every place where the name is printed and check whether it is complete
4  Check whether the name wraps to a second line and whether the second line overlaps other text
5  Repeat steps 2 to 4 for the Release Agreement
6  Create a second Contact with a name of about 100 characters (synthetic, count the length), send both templates, and repeat the checks
7  Record the shortest name length at which the name first wraps

Expected
The full name prints on both templates with no characters dropped or cut off, however long it is.
A name too long for one line wraps to the next line. It is never shortened.
The wrapped name does not overlap neighboring text, fields or the signature block, and no part moves off the page.
The wrap length is recorded and compared with the template limit once the template owner provides it.

---

Test Case Title: SF-10435.4 — Boundary (FR-1, FR-2, Checklist 2): Name with no spaces, hyphens, apostrophes and a very long last name

Test Steps
1  Create a Contact whose last name is one long word with no spaces (for example "Testlastnamewithoutanyspacesforwrapcheck", 40 characters)
2  Send the Affidavit and the Release Agreement and open both PDFs
3  Create a Contact with a hyphenated last name "Test-Hyphenated-Lastname-Example" and send both templates
4  Create a Contact with an apostrophe in the name ("Test O'Lastname") and send both templates
5  Create a Contact with a name of one character in the first name and one in the last name and send both templates
6  Check the printed name each time

Expected
The one-word name prints in full. If it cannot wrap at a space, it is still not cut off (it wraps or fits within the line), as the business rule says a name must never be shortened silently.
Hyphenated and apostrophe names print exactly as entered.
Very short names print in full with no extra spacing.
Any name that is cut off is recorded with its length and the template.

---

Test Case Title: SF-10435.5 — Positive (FR-3, FR-8, Checklist 3): Normal-length email address in the signature block is fully visible on both templates

Test Steps
1  Use "Test Fraud Case 0001" whose signature-block email is test.user@example.com (find out which field supplies the signature-block email and note it)
2  Send the Affidavit and open the generated PDF
3  Go to the signature block and read the email address
4  Check the right edge of the email text and the end of the address
5  Repeat steps 2 to 4 for the Release Agreement
6  Zoom the PDF to 100 percent and to 200 percent and recheck the right edge

Expected
The whole email address is visible in the signature block on both templates, with nothing cut off at the right edge.
The email matches the source value exactly.
The result is recorded per template (the requirement does not say whether the problem occurs on both).

---

Test Case Title: SF-10435.6 — Positive (FR-3, FR-8, Checklist 4): Long email address in the signature block is fully visible on both templates

Test Steps
1  Set the signature-block email source to a synthetic long address "test.long.synthetic.email.for.layout.check@example-test-domain.example.com" (74 characters, count the length) on a test case
2  Send the Affidavit and open the PDF
3  Read the email address in the signature block, character by character
4  Repeat steps 2 and 3 for the Release Agreement
5  Repeat steps 1 to 4 with an address at the maximum length the source field allows
6  Repeat with a long address that has no dots or hyphens in the local part (one unbroken string)

Expected
The entire address prints on both templates, on one line or wrapped without losing any characters.
The address is never shortened or cut off.
The address at the maximum field length also prints in full.
The signature block is still readable and signature and date fields are not covered.
If the source field does not accept the maximum length, the limit is recorded.

---

Test Case Title: SF-10435.7 — UI/Output (FR-3, FR-8): Generated document rendering is consistent across viewers and print

Test Steps
1  Generate the Affidavit and the Release Agreement using a long name and a long email address
2  Open each PDF in the browser PDF viewer and in a desktop PDF reader
3  Print each PDF to a PDF printer, or use Print Preview
4  Download the document from Adobe Sign (the signed copy view) and open it
5  Compare name and email rendering in each view

Expected
The name and email address are complete and wrapped the same way in every viewer, in print preview and in the downloaded copy.
No text is cut off on any page.
Page breaks do not split the name or signature block in a way that hides information.

---

Test Case Title: SF-10435.8 — Positive (FR-4, Checklist 5): Date of First Fraud prints as a date only on both templates

Test Steps
1  On the ACD of a test case, enter Date of First Fraud with a known date and time (for example 03/15/2026 2:45 PM) and a Date Fraud Confirmed
2  Send the Affidavit and open the PDF
3  Find where Date of First Fraud prints and read the value
4  Repeat steps 2 and 3 for the Release Agreement
5  Repeat with a time of 12:00 AM and a time of 11:59 PM

Expected
Date of First Fraud prints as a date only on both templates, with no time and no time zone text.
The date format is the same on both templates.
Different times of day do not change what is printed, other than a date shift covered in SF-10435.10.

---

Test Case Title: SF-10435.9 — Positive (FR-5, Checklist 6): Date Fraud Confirmed prints as a date only on both templates

Test Steps
1  On the ACD of a test case, enter Date Fraud Confirmed with a known date and time (for example 03/20/2026 9:10 AM)
2  Send the Affidavit and open the PDF
3  Find where Date Fraud Confirmed prints and read the value
4  Repeat steps 2 and 3 for the Release Agreement
5  Repeat with a time of 12:00 AM and a time of 11:59 PM
6  Check that the two dates are not printed with the wrong label (First Fraud and Confirmed are not swapped)

Expected
Date Fraud Confirmed prints as a date only on both templates, with no time and no time zone text.
The format matches Date of First Fraud.
Each date prints under its own label.

---

Test Case Title: SF-10435.10 — Boundary (Checklist 7, FR-4, FR-5): Printed date equals the entered calendar date, with no off-by-one-day shift

Test Steps
1  Login as a Fraud teammate test user in the Eastern time zone and enter Date of First Fraud and Date Fraud Confirmed with a time of 11:30 PM on a normal date (for example 04/10/2026)
2  Send both templates and compare the printed dates with the entered dates
3  Enter the same dates with a time of 12:30 AM and send both templates
4  Enter the dates with a time of 12:00 PM and send both templates
5  Login as a test user in a different time zone (for example Pacific, and one east of GMT if available) and repeat steps 1 to 4 with new dates
6  Test the first and last day of a month, 12/31 and 01/01, a leap day (02/29/2028 if the sandbox accepts it), and the days around a daylight-saving change
7  Open the ACD in the Salesforce UI and compare the stored date and time with the PDF date

Expected
The date printed on the PDF is the same calendar date entered on the ACD for every time and time zone tested, on both templates.
No date is one day earlier or later. This is the most likely new defect if a formula or GMT conversion is used.
Month-end, year-end, leap day and daylight-saving dates print correctly.
The ACD value in Salesforce is unchanged by sending the document.
Any off-by-one result is recorded with the entered value, time zone and template.

---

Test Case Title: SF-10435.11 — Salesforce-specific (FR-4, FR-5, FR-7, Checklist 7): Date-only helper field, if one is built

Test Steps
1  Ask the developer whether a date-only helper field (for example a formula) was added. If none was added, mark this case not applicable
2  As a System Administrator, open the new field in Setup > Object Manager and record the data type, formula, and the time zone behavior
3  Check field-level security and whether the field is on any page layout
4  Check that the formula returns the same calendar date as the ACD date for a time late in the evening and early in the morning
5  Check that existing validation rules and Apex tests are not affected by the new field
6  Open an ACD in Lightning Experience as the Fraud teammate and check whether the helper field shows or is editable
7  Check that existing reports are not changed by the field

Expected
The helper field is a Date (not Date/Time), is read-only, and returns the same calendar date as the source field in every case tested.
It is visible only where the PO agreed (the requirement does not say) and is not editable by users.
The new field does not change the existing date fields, validation rules or Apex.
If the solution uses template changes only, this case is not applicable.

---

Test Case Title: SF-10435.12 — Positive (FR-6, Checklist 8): No gap between "$" and the amount on both templates

Test Steps
1  Use an ACD with amount 1234.56 and send the Affidavit, then open the PDF
2  Find every place where the amount prints and check the space between "$" and the first digit
3  Repeat for the Release Agreement
4  Repeat with amounts 0.01, 5, 100.00, 99999.99 and 1234567.89
5  Check for gaps before and after the decimal point and around thousand separators

Expected
The "$" is directly followed by the number on both templates, with no gap, for every amount tested.
Amounts print with the correct number of decimals and separators and match the ACD amount.
Any gap is recorded with the value and the template.

---

Test Case Title: SF-10435.13 — Regression (FR-6, Checklist 9): No stray gaps after any merged value in the whole document

Test Steps
1  Obtain from the developer the list of merge fields in the Affidavit and the Release Agreement (the requirement does not list the affected values)
2  Generate the Affidavit with all merge fields filled with test data and read the whole document, page by page
3  For every merged value, check the text before and after it for extra spaces or gaps
4  Repeat for the Release Agreement
5  Compare the result with the list from step 1 and write down every merged value that shows a gap
6  Repeat once with a record where optional merge fields are blank, and check the blank values do not leave double gaps or empty lines

Expected
No gap appears after "$" or any other merged value on either template.
The list of all merged values checked is recorded, and any value with a gap is sent to the PO. This completes Confirm item 4, which is unknown.
Blank optional values do not leave stray gaps.

---

Test Case Title: SF-10435.14 — Positive (Checklist 10): Document generates and sends without errors on both templates

Test Steps
1  Login as a Fraud teammate test user and open "Test Fraud Case 0001" with a linked Contact and an ACD with an amount greater than 0
2  Send the document as the Affidavit using the Fraud teammate send action
3  Check the Salesforce message and the Adobe Sign agreement status
4  Check that the test recipient receives the agreement (test mailbox only)
5  Open the agreement, sign it as the test recipient, and check the final status
6  Repeat steps 2 to 5 for the Release Agreement
7  Check for Flow or Apex errors in Setup (Apex Jobs, debug log, Flow fault email) during the send

Expected
Both documents generate and send with no error message in Salesforce or Adobe Sign.
The recipient receives the agreement and can sign it.
The status updates as before.
No Flow fault or Apex exception is logged.

---

Test Case Title: SF-10435.15 — Positive (FR-8): Both templates are corrected to the same standard

Test Steps
1  Generate the Affidavit and the Release Agreement from the same test case with a long name, a long email, known dates and an amount
2  Complete a side-by-side checklist for each template: full name, name wrap, email, Date of First Fraud, Date Fraud Confirmed, amount, other merged values
3  Check the date format, font and alignment used on each template for the same values
4  Mark any item that passes on one template and fails on the other

Expected
Every item passes on both templates, with the same behavior and the same date format.
No item passes on one template and fails on the other.
The comparison table is attached to the test result.

---

Test Case Title: SF-10435.16 — Boundary (FR-1, FR-3, FR-4, FR-5, FR-6): Long name, long email, dates and amount in one document

Test Steps
1  Create a test case with the 100-character name, the 74-character email, both dates at 11:30 PM, and the largest amount
2  Send the Affidavit and open the PDF
3  Check the name, email, dates and amount, and check the number of pages and page breaks
4  Check that the signature block, signature fields and date fields are still visible and usable
5  Repeat steps 2 to 4 for the Release Agreement

Expected
All values print in full and correctly on both templates when the longest values are used together.
Wrapping does not push the signature block off the page or cover the signature fields.
No page contains cut off text.

---

Test Case Title: SF-10435.17 — Data integrity (FR-1, FR-3): Printed values come from the linked Contact and ACD, and follow later changes

Test Steps
1  Create a case with Contact A (name and email) and an ACD with amount 100.00 and note the values
2  Send the Affidavit and compare the printed name, email and amount with the source records
3  Change the Contact name, the email source value and the ACD amount, save, and send the Affidavit again
4  Compare the new PDF with the updated records
5  Link the case to a different Contact (Contact B, long name) and send the Release Agreement
6  Check that no value from Contact A appears in the Contact B document

Expected
Each PDF shows the current values of the linked Contact and ACD at the time of sending.
No old value or value from another Contact appears.
The records in Salesforce are not changed by sending the document.

---

Test Case Title: SF-10435.18 — Negative (Setup): Send is blocked or handled when the ACD amount is 0 or blank, or the Contact is missing

Test Steps
1  Create a test case with an ACD whose amount is 0 and try to send the Affidavit
2  Change the amount to blank and try to send again
3  Create a test case with no linked Contact and an ACD with an amount greater than 0 and try to send
4  Create a test case with a Contact that has no email address and try to send the Release Agreement
5  Create a test case with the date fields blank and try to send
6  Record the message shown for each attempt and check the Adobe Sign agreement list for any partial agreement

Expected
The requirement defines the set-up as a case with a linked Contact and an ACD with an amount greater than 0. The behavior when these are missing is recorded: either the send is blocked with a clear message that names the missing item, or a document is produced that does not contain cut-off text, stray "$" gaps or a time on blank dates.
No partial or corrupted agreement is created.
No Apex exception stack trace is shown to the user.
Any behavior that differs from the existing accepted SF-9677 behavior is sent to the PO.

---

Test Case Title: SF-10435.19 — Regression (FR-7, What must NOT change, Checklist 11): ACD date fields stay Date/Time and their stored values are unchanged

Test Steps
1  Before the fix, record the data type of Date of First Fraud and Date Fraud Confirmed in Setup and export the values for five test ACD records (including late evening and early morning times)
2  After the fix, as a System Administrator, open both fields in Setup > Object Manager and check the data type and API name
3  Export the same five ACD records and compare the values, including the time, with the earlier export
4  Send the Affidavit and the Release Agreement for two of the records and compare the stored values again
5  Check that no new field, formula or flow was added to the ACD for these two dates, other than any helper field covered in SF-10435.11
6  Open an existing report or list view that shows the two date fields and compare the values

Expected
Both fields are still Date/Time with unchanged API names.
Stored dates and times are identical before and after the fix and after sending the documents.
Reports and list views show the same values as before.
The source date fields, validation rules and Apex are unchanged, as FR-7 states.

---

Test Case Title: SF-10435.20 — Regression (FR-7, Checklist 12): Validation rules that reference the date fields fire as before

Test Steps
1  As a System Administrator, list the validation rules on ACD that reference Date of First Fraud or Date Fraud Confirmed (do not guess names; use the Setup validation rule list and the dependency view)
2  For each rule, create an ACD record that should fail the rule and try to save
3  For each rule, create an ACD record that should pass the rule and save
4  Compare the error messages and the field they appear on with the pre-fix behavior or the rule definition
5  Edit an existing ACD record whose date values are valid and save

Expected
Each validation rule fires on exactly the same conditions as before, with the same error message and location.
Valid records save with no new error.
No rule was changed, disabled or newly bypassed.

---

Test Case Title: SF-10435.21 — Regression (FR-7, Checklist 13): Apex that references the date fields passes all tests with no new failures

Test Steps
1  As a System Administrator or developer in the Staging sandbox, open Setup > Apex Test Execution
2  Select the Apex test classes that cover the ACD date fields (identify from the dependency view) or run all local tests
3  Run the tests and wait for completion
4  Compare the results with the baseline from before the fix
5  Check the total and the code coverage figures for the affected classes

Expected
All the selected Apex tests pass.
No new test failure appears compared with the baseline, and code coverage is not lower than before.
Any failure that already existed before the fix is listed separately.

---

Test Case Title: SF-10435.22 — Security (FR-8, role-based): Only a Fraud teammate can generate and send the Fraud documents

Test Steps
1  Login to the Staging sandbox as a Fraud teammate test user and confirm the send action is available on a case with an ACD
2  Send the document and confirm it works
3  Login as a test user without Fraud access (the appropriate profile or permission set) and open the same case, if the user can see it
4  Check whether the send action is available and try to use it
5  Check that the user cannot open the generated agreement or the ACD data without access
6  Check that the Contact name and email in the document are only visible to users who have access to the case

Expected
The Fraud teammate can send both documents.
A user without Fraud access cannot send them, or does not see the action. The exact expected behavior is not stated in the requirement and must be confirmed by the PO.
Access to the case, ACD and generated documents follows the existing sharing and permissions. This fix does not change access.

---

Test Case Title: SF-10435.23 — Regression (Checklist 14, SF-9677): The SF-9677 send process works end to end

Test Steps
1  Obtain the SF-9677 acceptance steps and expected result from the PO
2  Login as a Fraud teammate test user and run the full process from the case through the send action, the Adobe Sign agreement, the recipient signing and the return of the signed document to Salesforce
3  Run the process once for the Affidavit and once for the Release Agreement
4  Check statuses, notifications, document storage and any related records updated by the process
5  Compare the result with the acceptance record of 10/27/2026

Expected
The process works end to end for both templates, as accepted on 10/27/2026, with no new error, missing status update or missing document.
The corrected output is in the signed copy that is stored.
Any difference from the accepted behavior is recorded.

---

Test Case Title: SF-10435.24 — Sign-off (Sign-off section, FR-1 to FR-6, FR-8): Staging confirmation and Production verification by the Fraud team

Test Steps
1  In the Staging sandbox, prepare the generated test PDFs of both templates that passed SF-10435.2 to SF-10435.16 (synthetic data only) and the results table
2  Send the package to the Staging approver named in the requirement (Sr. Manager Fraud Operations) for review of name, email, dates, amount and spacing
3  Record the approver's confirmation or findings with the date
4  After deployment to Production, the Fraud team reviews documents produced by the approved Production process. This is a verification step only: no test data is created in Production
5  The Fraud team checks name, email, dates, amount and spacing against the same checklist and records the result
6  Confirm that both the Staging and Production confirmations are on record before the feature is marked fixed

Expected
The Staging approver confirms the corrected output for both templates.
The Fraud team confirms the corrected output in Production.
Both confirmations are required and recorded before the feature is considered fixed.
Any finding is logged and retested.
