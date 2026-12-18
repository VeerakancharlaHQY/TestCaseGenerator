# SF-10096 — CLIENT WEB PORTAL NEW CASE CATEGORY

Snapshot of the Aha! feature, pulled 2026-12-15. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10096 |
| Sprint (release) | 2026 Sprint 15 (12/14/2026 - 1/1/2027) |
| Aha! status | Business Testing |
| POD | POD Team 1 (World Class Service, Servicing & Ops) |
| QA owner | Veera Kancharla |
| Dev owner | Vasavi Nimmalla |
| Tags | None |

Also pulled for 2026 Sprint 14 (target sprint field lists Sprint 14 and Sprint 15). Related QA bug features in Aha!: SF-10530 (case created without file attachments), SF-10532 (unable to select multiple files), SF-10533 ("Client ACH Credit Authorization Form" value not available for "Direct Bill").

## Requirements

<!-- Masked: Aha! links, attachment URLs, individual names, sample production case numbers and email addresses removed. Sections not used as test input are summarized. The Functional Requirements and Business Acceptance Criteria matrix and the Testing Strategy scenarios are kept in full. -->

### SF-10096-1 — Solution Architect Delivery Template

Title: SF-10096 – Client Web Portal New Case Category (Client ACH Credit Authorization Form). Draft v0.2, prepared 11/03/2026 (Aha! requirement text still shows "In Solution Design" and target Sprint 14; approval status "Pending").

**1. Feature overview (summary).** Client Web Portal pick list value **Client ACH Credit Authorization Form**. Many clients cannot exchange secure email, so ACH credit authorization forms (COBRA/Direct Bill premium remittance by electronic deposit) are hard to collect. Today clients choose General Request, the case lands with other teams and the ACH team reassigns it manually. Expected outcome: the case is created with Primary Category **COBRA/DB Client Premiums** and Secondary Category **Client/Carrier ACH Form** and is assigned directly to the queue **COBRA FinOps - Client/Carrier Credit ACH**. General Request behavior is unchanged. Success metrics, baselines and the first-30-day dashboard are context only (the dashboard and reporting FR-10 are struck through and out of scope).

**2. Solution summary.**
1. Add the pick list value to the VF page (shown for both "COBRA" and "Direct Bill" selections in the first drop-down).
2. Map the new value in the portal's case-creation logic to Primary Category = COBRA/DB Client Premiums; Secondary Category = Client/Carrier ACH Form; Record Type = Client Case; Case Origin = Web - Client.
3. Rely on the existing Case Assignment Rule entry 85: Case Record Type equals "WageWorks, Client Case" AND Assign Using Account Owners equals False AND Primary Category equals COBRA/DB Client Premiums AND Secondary Category equals Client/Carrier ACH Form, assigns to queue COBRA FinOps - Client/Carrier Credit ACH. No rule change expected. A sandbox test (T3) confirms no earlier entry captures the case first.
4. (Struck through) Instruction text when the value is selected. Not needed.
5. Require at least one attachment on the VF page before submit for this category (no Salesforce-side flag).
6. Keep General Request and the three email-to-case addresses unchanged.
7. Remove "Reimbursement Account" from the "What can we help you with today?" drop-down. COBRA and Direct Bill remain.

Key design decisions: all changes are in Salesforce (VF page); reuse existing categories, queue and assignment rule; no change to General Request; attachment rule enforced on the VF page only; client receives a confirmation and there are no internal notification emails; reporting is a fast-follow.

**3. User experience (summary).** Persona: client portal user (COBRA or Direct Bill client administrator). Journey: client logs in, selects Cases, Create a New Case, selects COBRA or Direct Bill for "What can we help you with today?", selects Client ACH Credit Authorization Form for "How would you categorize your question?", enters a short note in Request Details, clicks Proceed, attaches the completed form (one or more files), clicks SUBMIT REQUEST (blocked if no file is attached). Salesforce creates the case, assigns it to the ACH queue and sends the client a confirmation with the case number. Current pick list values (from the mockup): Address Change, Name Change; Eligibility; File Transfer – Status, Technical Inquiry; General Request; Open Enrollment; Participant Qualifying Event Question; Plan/Rate; Profile Change Request; Reports, Client Setup; Statement, Carrier Remittance; Website Navigation. The new value is shown alphabetically after "Address Change, Name Change".

**4 to 6. Process, data and integration (summary).** Multiple documents per submission are allowed. Largest known form about 3.6 MB; business asked for up to 5 pages (guidance, not enforced). Visualforce upload maximum is 10 MB per file; Apex heap limit about 6 MB for synchronous processing, to be confirmed by the developer. No new fields, categories or queues; no page layout change; no permission set change expected. Named ACH team profiles in production: Supporting Departments (role Fin-Ops Member), Relationship Management User - COBRA; portal cases are created by the WWSites Site Guest User. Uploaded files are Salesforce Files linked to the case. Uploaded forms contain bank account details and a signature and are sensitive. Email-to-case addresses (three, unchanged): <email-to-case address 1>, <email-to-case address 2>, <email-to-case address 3>.

Data mapping:

| Portal input / Salesforce field | Value | Status |
|---|---|---|
| Portal pick list label | Client ACH Credit Authorization Form | Confirmed |
| Primary Category | COBRA/DB Client Premiums | Confirmed |
| Secondary Category | Client/Carrier ACH Form | Confirmed |
| Case Record Type | Client Case | Confirmed |
| Case Origin | Web - Client | Confirmed |
| Owner | Queue: COBRA FinOps - Client/Carrier Credit ACH | Confirmed; test order of evaluation (T3) |
| Attachments | One or more Salesforce Files linked to the case, required | Confirmed |
| Request Details | Free-text note from client | No change |

**13. Risks (summary).** R1 portal mapping logic not yet reviewed; R2 an earlier assignment rule entry could capture the case before entry 85; R3 naming differences (en dash versus hyphen in queue name; exact org values are the hyphenated queue name and "Client/Carrier ACH Form"); R5 sensitive banking data in attachments, visibility and retention not reviewed by Compliance/Security; R7 regression to General Request; R9 the portal serves 5 platforms through 4 URLs.

#### Functional Requirements & Business Acceptance Criteria (matrix, FR-1 to FR-11)

| ID | Functional Requirement | Business Acceptance Criteria |
|---|---|---|
| FR-1 | **Add pick list value on the Client Web Portal.** Add "Client ACH Credit Authorization Form" to the "How would you categorize your question?" drop-down on the existing VF page, placed alphabetically after "Address Change, Name Change". Owner: Dev (VF page) | Given a logged-in client on Create a New Case, when the category list opens, then the new value is shown in that position. Given any other category is selected, then its behavior is unchanged (T1, T7, T8). |
| FR-2 | **Set case fields on submit.** When the new value is selected, create the case with Primary Category = COBRA/DB Client Premiums, Secondary Category = Client/Carrier ACH Form, Record Type = Client Case, Origin = Web - Client. Owner: Dev (VF page / controller) | Given a client submits the new category, when the case is created, then those four values are set at creation, with no later manual change needed (T3). Given the same client selects General Request, then Secondary Category is still General Inquiry (T7). |
| FR-3 | **Route to the ACH queue.** Rely on existing Case Assignment Rule entry 85 to assign the case to COBRA FinOps - Client/Carrier Credit ACH. No rule change expected. Owner: SA (validate); Config only if the test fails | Given a case created per FR-2, then its first owner is the queue COBRA FinOps - Client/Carrier Credit ACH. Given the case is created, then it does not pass through Assignment Pending or a Complink client services team, and no earlier rule entry captures it (T3). |
| FR-4 | ~~Show instruction text.~~ Struck through in Aha!. Not needed. | ~~Approved text displayed (T14).~~ |
| FR-5 | **Require an attachment.** Block submission for this category until at least one file is attached. Allow multiple files. Follow Salesforce standard limits (Visualforce upload maximum 10 MB per file; Apex heap limit about 6 MB for synchronous processing, developer to confirm). No Salesforce-side flag. Owner: Dev (VF page) | Given the new category and no file, when the client clicks SUBMIT REQUEST, then submission is blocked with a clear message and no case is created (T5). Given one or more files within limits, then the case is created and all files are attached (T3, T4). Given a file over the limit, then the client sees a clear error and no incomplete case is created (T6). |
| FR-6 | **Store files on the case.** Files attach as Salesforce Files linked to the case, as they do for existing portal cases, and are viewable by the ACH team. Owner: Dev; SA to confirm access | Given a submitted case, then the four named ACH team members can open the case and view the files, using existing profiles and permission sets (T11). Given a profile or permission set change is found necessary in test, then it is raised before UAT. |
| FR-7 | **Client confirmation.** Client receives the existing confirmation with the case number after submission. No internal notification emails. Owner: Dev (confirm existing behavior) | Given a successful submission, then the client receives a confirmation containing the case number (T10). Given a case is created, then no internal notification email is sent. |
| FR-8 | **Regression protection.** General Request, all other portal categories, COBRA and Direct Bill paths, and the three email-to-case addresses keep current behavior. Owner: QA | Given each existing category is submitted, then case fields and routing match today's (T7, T8). Given an email to each existing email-to-case address, then the case is created and routed as today (T9). Given the portal is opened from the platform URLs in use, then the new option appears wherever the existing page is served (T15, spot check). |
| FR-9 | **Security.** Clients and members must not see other clients' ACH submissions, and client banking information cannot be submitted under a member account. Owner: QA; Compliance/Security review | Given a second client logs in, then the first client's cases and ACH forms are not visible (T12). Given a member user opens Create a New Case, then client ACH submissions are not visible or submittable (T16). Given the review, then Compliance/Security sign-off is recorded before release. |
| FR-10 | ~~Reporting for the first 30 days.~~ Struck through in Aha!. | ~~Report counts match test submissions (T13).~~ |
| FR-11 | **Remove Reimbursement Account option.** Remove "Reimbursement Account" from the "What can we help you with today?" drop-down on the existing VF page. COBRA and Direct Bill remain. The option no longer applies for Complink (business request). Owner: Dev (VF page) | Given a logged-in client on Create a New Case, when the "What can we help you with today?" list opens, then Reimbursement Account is not listed and COBRA and Direct Bill are still listed (T17). Given COBRA or Direct Bill is selected, then the category list and case creation work as today (T1, T2, T7, T8). |

#### 11. Testing Strategy

Approach: build and test in a sandbox first; use test accounts and de-identified sample ACH forms only (no production banking data). Developer unit tests, then QA functional and regression testing, then business UAT. Regression focus: General Request and other portal categories, COBRA and Direct Bill paths, email-to-case addresses. Security checks: guest/site user access, client cannot see other clients' cases or submitted ACH data.

| ID | Scenario | Expected result |
|---|---|---|
| T1 | Open Create a New Case, choose COBRA, open category list | New value appears; existing values unchanged |
| T2 | Same as T1 with Direct Bill | New value appears (or per business decision) |
| T3 | Submit new category with one PDF (also verifies assignment rule entry 85 and evaluation order) | Case created with Record Type Client Case, Origin Web - Client, Primary COBRA/DB Client Premiums, Secondary Client/Carrier ACH Form; first owner is the ACH queue (not Assignment Pending or a Complink team); file on case |
| T4 | Submit with multiple files (up to 5 pages total, and largest known form ~3.6 MB) | All files attached to case |
| T5 | Submit with no file | Submission blocked on the VF page with a clear message |
| T6 | Upload a file above 10 MB, and a file near the Apex heap limit (about 6 MB) | Clear error or successful upload per developer finding; no incomplete case created |
| T7 | Select General Request and submit | Behavior identical to today |
| T8 | Select each other category and submit | No change in routing |
| T9 | Send email to each of the three email-to-case addresses | Cases created and routed as today |
| T10 | Confirmation response after portal submission | Client receives case number response |
| T11 | ACH team profiles open the case and view files | Access works for named users; no extra access granted |
| T12 | Second client logs in | Cannot see first client's cases or ACH forms |
| T13 | ~~Dashboard/report after test cases~~ | ~~Struck through~~ |
| T14 | ~~Help text display~~ | ~~Struck through~~ |
| T15 | Open the portal from the platform URLs in use (5 platforms, 4 URLs) and check the category list | Option appears wherever the existing VF page is served; no URL-specific build (spot check only) |
| T16 | Log in as a member user (not a client user) and open Create a New Case | Member cannot see the new category's submissions or client ACH forms; client banking data cannot be submitted under a member account |
| T17 | Open Create a New Case and open the "What can we help you with today?" list (COBRA and Direct Bill paths) | Reimbursement Account is not listed; COBRA and Direct Bill are still listed |

**Open items (Appendix A, summary).** Sandbox test that entry 85 fires first; developer to confirm VF upload handling (10 MB maximum, heap limit, allowed file types) and that the confirmation response fires for portal cases; Compliance/Security review of banking forms stored as case files; knowledge article and documentation location.

## Description / Business Requirement

<!-- Context only. Requirements exist, so the Description is not test input. -->

Many clients cannot open secure emails, so a secure way is needed for clients to upload their banking forms through the web portal. Today the best category is General Inquiry, which feeds the main client services queue. A dedicated category that feeds the ACH queue is needed. Three existing email-to-case addresses feed the dedicated COBRA FinOps - Client/Carrier Credit ACH queue (addresses masked here). A Business Requirements Document is linked in Aha! (link not stored).

Deployment components (Aha! field): PublicClientWebForm_Controller class and test class, Complink_Case_xref Direct_Bill_ACH custom metadata record, PublicClientWebFormSubmit page. Post deployment steps: FLS.

## Notable Comments

<!-- Only comments that change scope, acceptance or testing. Names and data masked. -->

- 2026-09-11 — Product Owner: business justification; the missing category causes misrouted cases and queue contamination.
- 2026-10-14 — Product Owner: requirements review; ACH requests currently submitted under General Inquiry and manually reassigned. A dependency on a separate portal team was raised here and later removed (the portal is a VF page in Salesforce).
- 2026-12-07 — Developer: QA portal link provided (not stored here).
- 2026-12-07 — Product Owner: new value displayed only for COBRA and not for Direct Bill; it must display for both (bug SF-10533).
- 2026-12-07 — QA: a case can be created with no file, and multiple files cannot be selected (bugs SF-10530 and SF-10532). Product Owner confirmed no case should be created without a file.
- 2026-12-08 — Product Owner: UAT is required in Staging for this feature.
- 2026-12-08 — QA: validation message appears for files larger than 12 MB (the Requirements state a 10 MB maximum). QA asked for a Delete option next to the attachment so an oversize file can be removed. Not in the Requirements.
- 2026-12-11 — QA asked whether creating a case without an attachment for other categories (for example COBRA with General Request) is expected.
- 2026-12-14 — Product Owner: business confirmed that cases for other categories without an attachment is expected behavior.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
