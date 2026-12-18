# SF-10435 — Fast Follow - Adobe Document Spacing

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10435 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Grooming Complete |
| POD | POD Team 5 (Billing & Fraud Ops) |
| QA owner | Hemanth Kumar |
| Dev owner | Shivam Mishra |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-10435 |

## Requirements

### SF-10435-1 — Adobe Document Output Fixes - Functional Requirements & QA Checks

#### **Summary**

Fraud documents generated through Adobe Sign print incorrectly on both templates - the **Affidavit** and the **Release Agreement**. Four things are wrong: long member names are cut off, the signature-block email address is cut off, the two fraud dates print with a meaningless time, and gaps appear after "$" and other merged values.

This is a correction to the output of a net-new process, not a new capability. No member-facing documents have been generated yet, so there is no cleanup of past documents. The business accepted the current output for the 10/29 release; the fix targets Sprint 13.

* * *

#### **What is wrong today**

In priority order:

1. **Name cut off** - a long account holder name is truncated. Highest priority: a legal document carries an incomplete member name.
2. **Email cut off** - the signature-block email address is cut off horizontally and shows only about half the text.
3. **Time on dates** - Date of First Fraud and Date Fraud Confirmed print with a time. The time is inaccurate and Fraud has never used it.
4. **Spacing gaps** - a gap appears after "$" and after other merged values. Cosmetic only.

* * *

#### **Functional Requirements**

| # | Requirement | Priority |
|---|---|---|
| FR-1 | The generated document prints the member's **full account holder name** , however long it is. | Must |
| FR-2 | A name too long for one line **wraps to the next line**. It is never shortened or cut off. | Must |
| FR-3 | The signature block prints the **full email address** , with no part cut off. | Must |
| FR-4 | **Date of First Fraud** prints as a date only, with no time. | Should |
| FR-5 | **Date Fraud Confirmed** prints as a date only, with no time. | Should |
| FR-6 | No gap appears after "$" or after any other merged value. | Could |
| FR-7 | The source date fields, validation rules and Apex are **unchanged**. | Must |
| FR-8 | **Both templates** (Affidavit and Release Agreement) are corrected to the same standard. | Must |

* * *

#### **What must NOT change**

This is the part most likely to break something else, so it is called out separately:

- The ACD date fields keep their **Date/Time data type** and their **stored values**. A data type change was already attempted in a test environment and was blocked because validation rules and Apex reference these fields.
- Existing **validation rules** that reference the date fields keep firing exactly as they do today.
- Existing **Apex** that references the date fields keeps working; no new test failures.
- The [SF-9677](https://healthequity.aha.io/features/SF-9677) send process keeps working end to end, as accepted on 10/27/2026.

* * *

#### **How to set up a test**

1. A Case with a **linked Contact** - this supplies the account holder name.
2. An **ACD** record (Additional Case Detail, Fraud record type) linked to that case, with an **amount greater than 0**.
3. Values populated in **Date of First Fraud** and **Date Fraud Confirmed** on the ACD.
4. Send the document as a Fraud teammate would, once as the **Affidavit** and once as the **Release Agreement**.
5. Open the generated PDF and check it against the list below.

**Use de-identified or synthetic records only.** The generated document contains member PII (name and email address). Do not use real member data in Staging testing or paste it into test notes or this record.

* * *

#### **QA Test Checklist**

Run every row against **both** templates unless noted.

| # | What to check | Pass means |
|---|---|---|
| 1 | Normal-length account holder name | Full name prints, nothing missing |
| 2 | **Long** account holder name | Full name prints and **wraps to a second line** ; no characters dropped |
| 3 | Signature-block email, normal length | Entire address visible, nothing cut off at the right edge |
| 4 | Signature-block email, **long** address | Entire address still visible |
| 5 | Date of First Fraud | Date only, **no time shown** |
| 6 | Date Fraud Confirmed | Date only, **no time shown** |
| 7 | Printed date matches the entered date | The date on the PDF is the **same calendar date** entered on the ACD - check for an off-by-one-day shift |
| 8 | Amount | No gap between "$" and the number |
| 9 | All other merged values | No stray gaps anywhere in the document - read the whole document, the full list of affected values is not yet known |
| 10 | Document generation | Document generates and sends with no errors |

**Regression checks**

| # | What to check | Pass means |
|---|---|---|
| 11 | ACD date fields after the fix | Still Date/Time; stored values unchanged |
| 12 | Validation rules that reference the date fields | Fire exactly as they did before the fix |
| 13 | Apex that references the date fields | All tests pass; no new failures |
| 14 | [SF-9677](https://healthequity.aha.io/features/SF-9677) send process, end to end | Works as accepted on 10/27/2026 |

**Why row 7 matters:** one option under consideration is a date-only helper field using a formula. Date/Time formulas can evaluate in GMT, which can shift the printed date by a day. If that approach is used, an off-by-one date is the most likely new defect, so test it deliberately rather than assuming the date is right because the time is gone.

* * *

#### **Confirm before testing**

Five things are not yet known and limit how completely QA can test. Worth chasing before the test pass rather than during it:

| # | Question | Needed from | Blocks |
|---|---|---|---|
| 1 | What is the name field's character limit in the template? | Template owner | Row 2 - defines "long" |
| 2 | Which field supplies the signature-block email, and whose address is it? | Product Owner / Fraud | Rows 3 and 4 |
| 3 | Does the email cut-off happen on both templates, or only one? | Fraud / Staging review | Rows 3 and 4, FR-8 |
| 4 | Which merged values besides "$" show spacing gaps? | Fraud / QA | Row 9 |
| 5 | What did Adobe commit to for ticket E-002541018 at the 11/2/2026 meeting? | Product Owner | All rows - see below |

* * *

#### **Dependency**

Adobe support ticket **E-002541018** is open and covers all four issues. A meeting with Adobe is scheduled for **11/2/2026** , the first day of Sprint 13. That meeting decides how much of the fix comes from Adobe and how much from HealthEquity template or field changes - which also decides what QA is verifying. Do not finalise the test approach before then.

* * *

#### **Sign-off**

- **Staging:** Lisa Kolodziej (Sr. Manager Fraud Operations) confirms the corrected output.
- **Production:** the Fraud team confirms the corrected output.
- Both are required before this is considered fixed.

* * *

_Source: the business requirements on [SF-10386](https://healthequity.aha.io/features/SF-10386). The Solution Architect will add the technical solution acceptance criteria once the Adobe meeting outcome is known._

## Description / Business Requirement

Business Requirements: Fraud Document Output Accuracy in Adobe Sign (Name, Email, Spacing)  
Split from SF-10386 (follow-up to SF-9677). This document covers only the issues resolved in the Adobe Sign templates and Adobe's rendering: name truncation, email cut-off in the signature block, and spacing gaps. The date/time issue and the related field change are in the companion document, Fraud\_Docs\_A\_Date\_Field\_Requirements.md.  
BLUF: Fraud documents generated through Adobe Sign (confirmed on both the Release Agreement and the Affidavit) cut off long account holder names, cut off the email address in the signature block, and leave gaps after "$" and other merged values. Name truncation is the most serious issue because a member's name is incomplete on a legal document. The email address in the signature block is cut off horizontally and shows only about half of the text. None of the issues blocked the SF-9677 go-live, which the business accepted on 10/27/2026. No member-facing documents have been generated yet. Adobe support ticket E-002541018 is open and includes all of the issues identified. The team is waiting for a meeting with Adobe on 11/2/2026.  
Header  
Field Value  
Story / Epic Title Fraud documents: correct name, email, and spacing output in generated Adobe Sign documents  
Story ID (Aha! Feature Number) TBD (split from SF-10386; follow-up to SF-9677)  
Business Area Fraud Operations  
Business SME(s) Lisa Kolodziej, Sr. Manager Fraud Operations (reporter)  
Product Owner David Hunsaker  
Sponsor Lisa Kolodziej  
Date 10/28/2026 (split 11/06/2026)  
Target Release / Sprint 2026 Sprint 13 (11/2/2026 - 11/20/2026), fast follow to SF-9677  
Is AI-centric solution approved? No (no AI scope)  
Platform(s) Adobe Sign (primary), Salesforce (source data)  
Dependencies SF-9677. Adobe support ticket E-002541018 (open, includes all identified issues; Adobe meeting 11/2/2026).

1. Business Context  

    Problem statement  

    Documents generated from the Fraud Agreement Templates in Adobe Sign do not render the way Fraud expects. The name and spacing issues are confirmed on both the Release Agreement and the Affidavit.  

    • Names: Long account holder names are cut off. In the observed case, the last name was truncated after the first few characters.  

    • Email: The email address in the signature block is cut off horizontally and shows only about half of the text.  

    • Spacing: Gaps appear after "$" and other merged values.  

    The issues were first noticed on 10/27/2026 during SF-9677 testing, but they have never rendered correctly, so they likely date to the original build. They appear in Staging and QA and would carry into Production. The Fraud documents are a net-new process in Salesforce. The layouts were carried over from the existing process, and no documents have been generated for members yet.  

    Why now: The business accepted the current output for the 10/29 release, so there is no deadline pressure. Because no member-facing documents have been generated yet, the fix should land in Sprint 13, before documents are produced at volume. The truncated name and cut-off email still put incomplete information on a legal document, so they should not wait beyond that.  

    Business objective / success metric  

    • Every generated Fraud document shows the member's full name, the full email address in the signature block, and clean spacing.  

    • Target: 100% of documents generated after the fix pass the acceptance criteria below when sampled in Staging and Production.  

    • Target: zero reported name truncation, email cut-off, or spacing defects on Fraud documents in the first 30 days after release (proposed; the business should confirm the window).  

    Requesting stakeholder(s) / sponsor  

    Lisa Kolodziej (Sponsor, Sr. Manager Fraud Operations) raised the issues on the 10/27/2026 call. Daniel Forlenzo, Sr. Manager Fraud Investigations, is an additional stakeholder.  

    Priority / urgency
2. Name truncation: highest priority, because a legal document carries an incomplete name.
3. Email cut off in the signature block: second, because the contact information on a legal document is incomplete.
4. Spacing: cosmetic.  

    This is an internal quality and document-accuracy correction. No regulatory or contractual deadline has been identified.
5. Users & Use Case  

    Primary users  

    • Fraud team members (teammates) who send the documents.  

    • Members who receive, review, and sign the documents.  

    • Lisa Kolodziej and the Fraud team, who validate output in Staging and Production.  

    User stories  

    • As a Fraud teammate, I want the generated document to show the member's full name, so that the legal document is complete and accurate.  

    • As a Fraud teammate, I want the full email address to show in the signature block, so that the document carries complete contact information.  

    • As a Fraud teammate, I want values merged into the document to print without extra gaps, so that the document looks professional and is easy to read.  

    • As a member signing the document, I want my name and the email address to appear correctly, so that I can trust what I am signing.  

    Current-state workflow
6. A teammate works a case with a linked Contact and an ACD record with an amount greater than 0.
7. The teammate sends the document, generated from the Fraud Agreement Template (Affidavit or Release Agreement) through Adobe Sign.
8. The generated PDF shows truncated long names, a signature block email address that is cut off horizontally, and gaps after "$" and other merged values.
9. No workaround exists. The business accepted the current output for the 10/29 release.
10. Adobe support ticket E-002541018 is open. The team is waiting for a meeting with Adobe on 11/2/2026.  

     Desired future-state workflow
11. A teammate sends the document from a case that has a Contact and an ACD with an amount greater than 0.
12. The document is generated for both the Affidavit and the Release Agreement.
13. The full account holder name prints, wrapping to a second line when it is too long for one.
14. No gaps follow "$" or other merged values.
15. The full email address in the signature block prints without being cut off.
16. The Fraud team confirms the output in Staging, then in Production.  

     Frequency & volume  

     Not applicable yet. Net-new process; no documents generated.
17. Functional Requirements

# Requirement Priority Notes

AR-1 Generated Fraud documents must display the member's full account holder name, regardless of length. Must Highest priority. Legal document accuracy. (Was FR-1.)  
AR-2 A name too long for one line must wrap rather than be cut off. Must Depends on the template name field's character limit (unknown). In Adobe ticket E-002541018. (Was FR-2.)  
AR-3 The signature block must display the entire email address, with no part cut off. Must Second priority. In Adobe ticket. Email source and template field width not yet known (Open Questions 3 and 4). (Was FR-3.)  
AR-4 No gaps may appear after "$" or other merged values in generated documents. Could Cosmetic. In Adobe ticket. (Was FR-6.)  
AR-5 Both templates (Affidavit and Release Agreement) must be corrected to the same standard. Must Name and spacing confirmed on both. Whether the email cut-off appears on both is to be confirmed (Open Question 4). (Was FR-8.)  
AR-6 The Fraud team must confirm the corrected output in Staging (Lisa Kolodziej), then in Production (Fraud). Must Part of the definition of fixed. (Was FR-9.)  
Business rules / logic  
• A name must never be shortened silently. If it cannot fit, it wraps.  
• An email address must never be shortened or cut off. It must display in full.  
• Priority order for resolution is name, then email address, then spacing.  
Inputs required  
• A case with a linked Contact (source of the account holder name).  
• An ACD record with an amount greater than 0.  
• The email address shown in the signature block (source to be confirmed).  
• A teammate action to send the document.  
Outputs / deliverables  
• A generated Adobe Sign document (Affidavit or Release Agreement) with the full name, the full email address in the signature block, and clean spacing.  
• Staging sign-off from Lisa Kolodziej and Production sign-off from Fraud.  
4. Data Considerations  
Test data only. Do not paste real member data into this document, the Aha! record, or test notes.  
Data elements involved  
• Account holder name (member name from the Contact)  
• Email address shown in the signature block (source to be confirmed)  
• Amount (dollar value merged into the document)  
• Other merged values that show spacing gaps (not yet itemized)  
Data sensitivity  
Yes. The document contains member PII (names and email addresses), and the amounts relate to a fraud matter. Flag for security/compliance review. Testing should use de-identified or synthetic records only, especially when the team reviews generated PDFs in Staging. Test with deliberately long synthetic names and email addresses.  
Data sources / systems of record  
• Salesforce holds the Contact, Case, and ACD data.  
• Adobe Sign holds the agreement templates and the generated documents.  
Retention / reporting needs  
No regulatory reporting tie-ins identified. No previously generated documents exist, so nothing needs to be reissued or corrected.  
5. Integration & Dependencies  
Upstream/downstream systems affected  
• Adobe Sign: template layout, field widths, and merge mappings for both templates.  
• Salesforce: source data only; no field changes are expected for this scope.  
Known dependencies  
• SF-9677: the preceding release, accepted on 10/27/2026 for the 10/29 release.  
• Adobe support ticket E-002541018: open and includes all identified issues. The 11/2/2026 meeting with Adobe, which is also the first day of Sprint 13, determines how much of the fix comes from Adobe and how much from HealthEquity template changes.  
Third-party/vendor involvement  
Adobe (ticket E-002541018). Meeting scheduled for 11/2/2026.  
6. Business Acceptance Criteria

1. Given a document is sent for a member with a long name, when it is generated, then the full name displays with nothing cut off.
2. Given a name is too long for one line, when the document is generated, then the name wraps to a second line.
3. Given a document is sent, when it is generated, then no gap follows "$" before the amount.
4. Given a document is sent, when it is generated, then no gap follows any other merged value.
5. Given a Release Agreement is sent, when it is generated, then the full email address displays in the signature block with no part cut off.
6. Given an Affidavit is sent, when it is generated, then the full email address displays in the signature block with no part cut off.
7. Given a long email address, when the document is generated, then the entire address still displays in the signature block.
8. Given a case with a Contact and an ACD with an amount greater than 0, when the document is sent, then the document generates without errors and with the corrected output.
9. Given the fix is in Staging, when Lisa Kolodziej reviews generated documents, then she confirms the output meets criteria 1 to 8.
10. Given the fix is in Production, when the Fraud team reviews generated documents, then Fraud confirms the output meets criteria 1 to 8.  

     The Solution Architect will add the technical solution acceptance criteria.
11. Scope Boundaries  

     In scope  

     • Full-name display and wrapping on both templates.  

     • Full email address display in the signature block on both templates.  

     • Spacing after "$" and other merged values on both templates.  

     • Staging and Production validation by the Fraud team.  

     Out of scope  

     • Date and time display and any change to the Date/Time fields (see the companion document).  

     • Changes to Fraud case or ACD process, validation rules, or Apex logic.  

     • Any other Adobe Sign templates beyond the Fraud Agreement Templates.  

     • Changes to the SF-9677 release scope or its 10/29 go-live.
12. Assumptions & Open Questions  

     Assumptions  

     • The issues stem from template merge mappings and layout in the original build (suspected, not confirmed).  

     • The email cut-off is assumed to be a template layout issue similar to the name truncation (suspected, not confirmed).  

     • The business accepts the current output until this fix is delivered, with no interim workaround.  

     • The layouts are reused from the existing process, so no new legal or compliance review is needed for this fix.  

     • Adobe ticket E-002541018 includes all identified issues, and the resolution path will be clearer after the 11/2/2026 meeting.  

     Open questions

# Question Needed from Why it matters

1 What will Adobe commit to at the 11/2/2026 meeting (which issues Adobe fixes, which require HealthEquity template changes, and the timeline)? Product Owner / Adobe contact Determines the solution path and whether the Sprint 13 timeline holds.  
2 What is the name field's character limit in the template? Template owner Determines how long names can be before they wrap.  
3 Whose email address appears in the signature block, and which field supplies it? Product Owner / Fraud Needed to test with representative data and to size the fix for AR-3.  
4 Does the email cut-off occur on both templates, and does it affect all addresses or only longer ones? Fraud / Staging review Confirms scope for AR-3 and AR-5 and criteria 5 to 7.  
5 Which other merged values show spacing gaps? Fraud / QA Needed to test criterion 4 completely. Can be resolved during Staging review.  
SME Registry  
Name Role Involvement  
David Hunsaker Product Owner Owns the requirement  
Lisa Kolodziej Sr. Manager Fraud Operations Sponsor, business SME, Staging sign-off  
Kristi Gardner AVP Fraud Operations 10/27 call attendee  
Richard Kilboy Supervisor Fraud Operations 10/27 call attendee  
Daniel Forlenzo Sr. Manager Fraud Investigations Additional stakeholder  
Eric Boie Solution Architect Design owner  
Shivam Mishra Developer Build  
Hemanth Kumar QA Test  
9. Supporting Materials  
• ☒ Related stories/epics linked: SF-9677, SF-10386  
• ☒ Compliance or legal review status noted: layouts reused from the existing process, no new review required  
• ☒ Adobe support ticket reference added: E-002541018  
• ☐ Sample data / field mapping attached (de-identified)  
• ☐ Screenshots of the generated PDFs (de-identified) attached, including the signature block email cut-off  
Readiness Assessment: Mostly Ready  
Scope, priority, acceptance criteria, and ownership are complete, and Adobe ticket E-002541018 covers all identified issues. The remaining dependency is the 11/2/2026 meeting with Adobe (open question 1), which determines the solution path. The Solution Architect also needs open questions 2 to 4 (name field limit and email details). Question 5 can be resolved during Staging review.

## Notable Comments

- 2026-11-06 — David Hunsaker: spacing changes were made in production to hold the business over until code freeze is done; the planned long-term spacing updates need code, so the work moves to the next sprint and will be released after code freeze in February.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
