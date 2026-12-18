# SF-10073 — Email templates in Salesforce for Termination Team

Snapshot of the Aha! feature, pulled 2026-12-15. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

Pull notes: Aha! tables are reformatted as lists and long sections are condensed to the parts used as test input (Functional Requirements, Business Acceptance Criteria, Testing Strategy) plus the field inventory and merge-field mapping they refer to. Links, attachment URLs, tokens, sandbox record IDs and personal email addresses are removed. Requirement text is otherwise kept as written.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10073 |
| Sprint (release) | 2026 Sprint 15 (12/14/2026 - 1/1/2027) (SF-R-381) |
| Aha! status | UAT Testing |
| POD | POD Team 1 (World Class Service, Servicing & Ops) |
| QA owner | Veera Kancharla |
| Dev owner | Vasavi Nimmalla |
| Tags | None |
| Aha! link | Not stored |

Other fields: Solution Architect = Michael Thompson; Product Owner = Joseph Goings; Business SMEs = two Termination Team SMEs; Deployment = Pull Request/Manual; Target Sprint history = Sprint 13, 14, 15; Risk = Green (on track).
Post Deployment Steps (Aha!): 1. Provide FLS for new fields on Project and Case. 2. Update Termination Page Layout.

## Requirements

Linked requirements: 3.

### SF-10073-1 — Solution Architect Delivery Template

**Context (not test input):** Termination Team (Operations) currently drafts correspondence by copying Word-document scripts and sending from a shared mailbox. The solution is a governed library of Lightning Email Templates, new fields on the Project object (SFL5_Project__c, Terminations record type), and merge-field mapping. No new UI, no integration, no Apex expected. Approval status in the template: "In Solution Design". Open questions OQ-06 to OQ-10 and Risks R-01, R-02 are listed in the source.

**Folder structure (Lightning Email Templates, all under a parent "Termination Team" folder)**

- Classic Termination Templates: Classic_Initial_Final_Termination_Confirmation_Script (HRA/DCRA/FSA/LPFSA/HSA variants)
- Client Termination Templates: All Client Terminations_Email Template (now in scope)
- COBRA Termination Templates: COBRA_Non-Payment_NOTICE (COBRA/Direct Bill non-payment variants)
- Commuter Termination Templates: Commuter_Initial_Final_Termination_Confirmation_Script (Commuter variants)
- Complink Termination Templates: Complink_Initial_Final_Termination_Confirmation_Script (COBRA/Direct Bill variants)
- FSA V5 Non-Payment Templates: FSA_v5_Non-Payment_NOTICE (FSA/HRA non-payment variants)
- v5 Termination Templates: V5_Initial_Final_Termination_Confirmation_Script (HRA/DCRA/FSA/LPFSA/LSA variants)

**Merge-field mapping by template family**

- Client Termination Templates: Authorized HIPAA Contact Name = {!Contact.Name}; Reply email removed; Title removed; Your Name = {!User.FirstName} (first name only); Term Questionnaire Due Date = new field (today + 7 days).
- Classic: Approved Term Date = Termination_Actual_Date__c; Client Name = Account__c; Products Terminating = Products_Terminating__c; Term Date Requested = Termination_Request_Date__c; Term Received Date = new field Termination Received Date.
- Complink: Approved Term Date / MM-DD-YYYY = Termination_Actual_Date__c; Client Name = Account__c; COBRA/Direct Bill = Products_Terminating__c; Term Date Requested = Termination_Request_Date__c; Term Received Date = new field.
- v5: Approved/Term Date = Termination_Actual_Date__c; Client Name = Account__c; HRA/DCRA/FSA/LPFSA/LSA = Products_Terminating__c; Term Date Requested = Termination_Request_Date__c; Term Received Date; 2 Weeks After Term Date; Next Day (1st Day After Term/Run Out); Run Out Date (manual); Grace Period Date = Grace/Spend Down Period Date (manual).
- Commuter: Commuter Termination Date (last day of benefit month) = Commuter_Termination_Date__c; Client Name = Account__c; MM/DD/YYYY = Termination_Actual_Date__c; Term Date Requested; Term Received Date; 1st Day After Last Run Out Date; Cutoff Date on ER Site = Commuter Cut-off Date; X Day of Previous Month; Month, Year of Term = Last Benefit Month/Year of Term; Spend-Down Period = Grace/Spend Down Period Date (manual).
- COBRA Non-Payment: Client Name = Account__c; COBRA/Direct Bill = Products_Terminating__c; MM/DD/YYYY / Term Date = Termination_Actual_Date__c.
- FSA V5 Non-Payment: Client Name = Account__c; FSA/HRA = Products_Terminating__c; MM/DD/YYYY / TERM DATE = Termination_Actual_Date__c; Next Day After Term Date = 1st Day After Term/Run Out Date; 2 Weeks After Term Date.

**New / updated fields on Project (SFL5_Project__c, Terminations record type)**

- 1st Day After Term/Run Out Date: formula, Termination Actual Date + 1 day; not on layout (merge field only).
- Term Questionnaire Due Date: formula, 1 week from TODAY; not on layout.
- Termination Received Date: formula, date only from CreatedDate of the associated Case; Termination Page Layout, Termination Details section, above Termination Request Date.
- Commuter Cut-off Date: Date, manual; Commuter Termination section, above Commuter Termination Date.
- X Day of Previous Month: Date, manual; Commuter Termination section, below Commuter Cut-off Date; final order deadline for the last benefit month.
- Last Benefit Month, Year of Term: month and year only of Termination_Actual_Date__c, e.g. "10/2026"; not on layout.
- Grace/Spend Down Period Date: Date, manual; Termination Details section, below Termination Actual Date (stacked with Run Out Date, no required order).
- Run Out Date: Date, manual; Termination Details section, below Termination Actual Date (stacked with Grace/Spend Down Period Date).
- 2 Weeks After Term Date: formula, Termination Actual Date + 14 days; not on layout.
- Products Terminating (picklist): deactivate existing values; add COBRA Services, Direct Bill Services, State Continuation, Health Care Flexible Spending Account (HFSA), Dependent Care Flexible Spending Account (DFSA), Limited-Purpose Flexible Spending Account (LFSA), Health Reimbursement Arrangement (HRA), Health Savings Account (HSA), Tuition, Health & Wellness, Commuter, Premium Only Plan (POP), Health Payment Account (HPA), Adoption, Infertility/Surrogacy. Forward-looking only; existing records keep their current (deactivated) value.
- FLS: View/Edit on all new fields to the HQY Admin profile and to any permission set/profile that grants visibility into the Termination Project.

**Functional Requirements**

- FR-01 (Must): Governed library of Lightning Email Templates covering all 7 termination template families (Classic, Client (All Client Terminations), COBRA, Commuter, Complink, FSA V5 Non-Payment, v5), organized in SF email template folders named exactly as shown in the source folder structure. Note: "All Client Terminations" is now confirmed in scope; about 20 total variants across the 7 families.
- FR-02 (Must): Auto-populate client-specific merge fields from Project (SFL5_Project__c)/Account/Contact/User data per the confirmed field mapping. Note: merge-field inventory confirmed (closes OQ-03).
- FR-03 (Must): Organize/label templates by product family and scenario (Initial Receipt, Final Processed, Non-Payment, Short Notice, Run-out vs. No Run-out, HSA-specific) for quick retrieval, matching the confirmed folder structure. Note: 29 distinct variants identified across the 7 in-scope families.
- FR-04 (Must): Send correspondence from the correct, pre-configured Org-Wide Email Address per product family. Note: all required Org-Wide Email Addresses already exist; no new OWAs needed.
- FR-05 (Must): Preserve required legal/contractual language, fee disclosures and formatting exactly as defined in the current scripts, pending Legal/Compliance confirmation. Note: the "2026AA" suffix on source documents is not a sign-off signal.
- FR-06 (Must): Restrict editing rights on master templates to authorized Salesforce Administrators/Business Owners; agents may use but not modify templates. Note: enforce via profile/permission-set-scoped sharing.
- FR-07 (Should): Template selection is manual (agent chooses from a Salesforce template list) for initial rollout. Flow-guided selection deferred.
- FR-08 (Should): Add a "Template Used" indicator on the Project (or equivalent) that can be reported on.
- FR-09 (Should): Reporting/dashboard visibility into template usage vs. non-use and error/escalation trends. Extends the existing Termination-case audit report, SOX_SREV-509_Complink Term Projects.
- FR-16 [New] (Must): Build the 10 new/updated fields on the Project object (SFL5_Project__c, Terminations record type) per the field inventory, including formula logic and page-layout placement exactly as specified.
- FR-17 [New] (Must): Grant View/Edit field-level security on all 10 new termination fields to the HQY Admin profile and to any permission set/profile that currently grants access to the Termination Project.
- FR-18 [New] (Must): Update the Products Terminating picklist (deactivate current values, add the new value set) without remediating or remapping existing Project records. Forward-looking only.

(In the source table the FR-17 row and the FR-18 row run together; the FR-17 Notes cell is empty.)

**Business Acceptance Criteria**

- AC-01: Given a Termination Team agent is working a termination Project, when they filter templates by product family and scenario, then exactly one matching approved Lightning Email Template is returned from the correct folder (e.g. "COBRA Termination Templates").
- AC-02: Given an agent selects an approved template, when the template is inserted, then all merge fields listed for that template family populate automatically without manual entry (for fields sourced from existing or new Project/Account/Contact/User fields).
- AC-03: Given an agent sends a Commuter termination notice, when the email is sent, then the From address is the Org-Wide Email Address configured for the Commuter product family.
- AC-04 / AC-05: Given an agent selects the Short Notice or Run-out/No-Run-out variant of a template, when the template opens, then it displays the correct conditional language with no bracketed placeholder text left unedited.
- AC-06: Given a user without the Termination Team permission set, when they attempt to edit a master template, then the system prevents the edit.
- AC-07 / AC-08: Given a completed termination Project, when the Termination audit report is run, then the report shows whether an approved template was used and, if so, which one.
- AC-09: Given the "Client Termination Templates" (All Client Terminations) template is sent, then the Authorized HIPAA Contact Name, Term Questionnaire Due Date and First Name merge fields populate correctly and no Reply Email or Title field is shown.
- AC-10: Given a template designated to include the Termination Questionnaire, when the email is composed, then the questionnaire is attached automatically.
- AC-11 [New]: Given the 10 new termination fields are deployed to production, when the HQY Admin profile and any permission set granting Termination Project access are reviewed, then every new field shows Visible + Edit access.
- AC-12 [New]: Given a legacy Project record carries a now-deactivated Products Terminating value, when the picklist update is deployed, then the legacy record's stored value is left unchanged and the record is not flagged for remediation.

**Testing Strategy**

Approach: functional testing of each template variant in each folder against representative test Projects, validated against AC-01 to AC-12, followed by UAT with Termination Team analysts and QA sign-off. Test scenarios:

- TS-1: Each of the folders returns the correct single template when filtered by product/scenario (AC-01).
- TS-2: Merge fields populate automatically per the mapping, including the new formula fields (AC-02).
- TS-3: Commuter notice sends from the Commuter Org-Wide Email Address (AC-03).
- TS-4: Short Notice / Run-out variants show correct conditional language with no unedited placeholders (AC-04/AC-05).
- TS-5: Non-Termination-Team users cannot edit master templates (AC-06).
- TS-6: Audit report flags template usage correctly (AC-07/AC-08).
- TS-7: Client Termination Templates send with correct HIPAA contact, due date and first-name merge fields, with Reply Email and Title absent (AC-09).
- TS-8: Termination Questionnaire auto-attaches where applicable (AC-10).
- TS-9: HQY Admin profile shows View/Edit on all 10 new fields post-deployment (AC-11).
- TS-10: A legacy Project record with a deactivated Products Terminating value is unaffected by the picklist update (AC-12).

(TS-n labels are added in this snapshot for reference; the source lists the scenarios as bullets.)

### SF-10073-2 — Additional Functional Requirements — From UAT

Nine-plus functional requirements raised during UAT. Each row lists the requirement and its acceptance criteria.

- FR-19 Automated "Products Terminating" mapping from Case product selection. When a Termination Team member selects product(s) in the "Termination Project Create from Case" component on the Case, set the matching value(s) in Products Terminating on the new Project per Table 1. ESP adds 5 values; COBRA adds 3 values; all others map 1:1.
  - Given a TM selects Commuter on a v5 Case, when the Project is created, then Products Terminating = Commuter.
  - Given a TM selects ESP, then Products Terminating includes all 5 of: Tuition, Health & Wellness, Health Payment Account (HPA), Adoption, Infertility/Surrogacy.
  - Given a TM selects COBRA, then Products Terminating includes all 3 of: COBRA Services, State Continuation, Premium Only Plan (POP).
  - Given a TM selects Direct Bill, then Products Terminating = Direct Bill Services.
  - Given a TM selects a Classic product (HSA, HRA, Healthcare FSA, or Limited Purpose FSA), then Products Terminating is set to the single matching value per Table 1.
- FR-20 Regression protection for Case-to-Project creation. Confirm the new mapping does not break existing "Termination Project Create from Case" behavior.
  - Given a Project is created from a Case post-deployment, when checklist generation runs, then Project Checklists are still created exactly as before.
  - Given a Project is created from a Case, when saved, then the Case still auto-updates with the Project name and the Project still auto-updates with the Case number.
  - Given a Project is created from a Case, when saved, then Account Name and Project Name still auto-populate on the Project.
- FR-21 Send termination templates from the Project record instead of the Case. All merge fields updated to the correct Project merge field in place of the prior Case-based merge syntax.
  - Given any termination email template, when opened from a Project record, then every merge field resolves to the corresponding Project field value.
  - Given a template previously merging a Case field (for example Case.Project_Commuter_Cutoff_Date__c), when migrated, then it references the equivalent Project field.
- FR-22 Remove Client ID from non-Classic templates. Client ID is removed from the Commuter, COBRA, Complink and v5 templates and remains only on Classic Termination templates.
  - Given any Commuter, COBRA, Complink or v5 template, when opened, then no Client ID merge field or label is present.
  - Given a Classic Termination template, when opened, then Client ID is still present and populates correctly.
- FR-23 Correct email address on specific Commuter/v5 templates. Replace the AST client termination mailbox address with the ClientTermination mailbox address (HealthEquity domain) on 10 templates: Commuter Termination Acknowledgement Script; Commuter Final Termination Processed Script; Commuter Termination Acknowledgement Script – Short Notice; Final Termination Processed – LSA; Termination Acknowledgement – LSA NO Run-Out (Short Notice); Termination Acknowledgement – LSA with Run-Out (Short Notice); Final Termination Processed – FSA_HRA; Termination Acknowledgement - FSA_HRA with Run-Out and/or GP (Short Notice); Termination Acknowledgement - FSA_HRA with Run-Out and/or Grace Period; Termination Acknowledgement - FSA_HRA with NO Run-Out (Short Notice).
  - Given any of the 10 listed templates, the AST client termination address does not display.
- FR-24 New "Day Orders Processed" formula field (ordinal day display). New Project formula field showing only the ordinal day-of-month (1st to 10th) derived from the Commuter Cut-off Date, replacing the legacy Case.Project_Commuter_Cutoff_Date__c reference in two templates: Commuter Termination Acknowledgement Script and Commuter Termination Acknowledgement Script – Short Notice. Only 1st to 10th need support. Not on any page layout; merge-field use only.
  - Given a Commuter Cut-off Date of 10/10/2026, when the field calculates, then it returns "10th."
  - Given either template is sent, then the sentence reads "The date your company's orders are processed is the [Day Orders Processed] of each month" with the correct ordinal day.
  - Given the field is deployed, then it does not appear on any page layout.
- FR-25 Consolidate Complink and COBRA template folders. Rename "Complink Termination Templates" to "Complink/COBRA Termination Templates"; move the two templates from "COBRA Termination Templates" into it; delete the empty "COBRA Termination Templates" folder.
  - A single "Complink/COBRA Termination Templates" folder contains all Complink and COBRA templates; the "COBRA Termination Templates" folder no longer exists.
- FR-26 Consolidate Commuter templates into the v5 folder. Move all templates from "Commuter Termination Templates" into "v5 Termination Templates", then delete the Commuter folder.
  - "v5 Termination Templates" contains all original v5 templates plus all Commuter templates.
  - The "Commuter Termination Templates" folder no longer exists (pending confirmation, per the source note).
- FR-27 Commuter templates use the Commuter-specific termination date. All three Commuter templates pull Commuter_Termination_Date__c, not Project_Termination_Actual_Date__c, for the termination-date merge field.
  - Given any of the three Commuter templates, the termination-date merge field shows Commuter_Termination_Date__c.
  - Given a Project where Commuter_Termination_Date__c and Project_Termination_Actual_Date__c differ, the date shown matches Commuter_Termination_Date__c.
- FR-28 (Superseded by FR-35): "2 Weeks After Term Date" logic = Run Out Date + 14 days; relabel to "2 Weeks After Runout Date"; update description and help text. Example templates: Termination Acknowledgement - FSA/HRA with Run-Out and/or Grace (Short Notice) and with Run-Out and/or Grace Period.
- FR-28 (second row with the same ID): Replace Case.Project_Termination_Actual_Date__c with Runout Date in the CLASSIC Termination Acknowledgement Script ("This runout will be complete on [date]. Any funds remaining in the account(s) will be returned to you within 30-45 days after this runout date is complete.") and in the Classic (RA) Final Termination Processed Script ("This runout will be complete on [date].").
  - Given the change is completed, the CLASSIC Termination Acknowledgement Script and the Classic (RA) Final Termination Processed Script display the Runout Date instead of the Project Termination Date.
- FR-29 Need an RCA: Recipient.Name pulls the Contact name on the Case instead of the email recipient (Client Terminations Email Template). Requirement: change the salutation to "Greetings," and remove "Dear {{{Recipient.Name}}}".
  - Given the changes are made, the template salutation is "Greetings," and the merge field is removed.
- FR-30 Add a validation rule to the Run Out Date field that only allows dates that are the 1st through 10th of the month. Any later date gives the error: "Cutoff Dates can only be the 1st through 10th. Please pick a valid date."
  - Given the validation rule is added, users can only enter a date in the Cut Off Date field that falls between the 1st and 10th of the month.
- FR-31 Re-label to "Acknowledgment" instead of "final termination": Complink Final Termination Processed Script – With Active Participants; Complink Final Termination Processed Script – No Active Participants.
  - Given changes are made, templates are renamed accordingly.
- FR-32 Replace "(FSA/HRA)" with {!SFL5_Project__c.Products_Terminating__c} in the template Final Termination Processed – FSA/HRA ("We have processed your (FSA/HRA) termination...").
  - Given changes are made, the template renders Products_Terminating__c instead of hard-coded (FSA/HRA).
- FR-33 Attach the questionnaire (Client_Termination_Questionnaire_2025.pdf) to the Client Terminations Email Template.
  - Given the document is attached to the template, it is sent automatically each time the email is sent.
- FR-34 Update v5 "Runout" templates to use Two Weeks After Termination Date in the Account Activity Report sentence. For all v5 templates with "Runout" in the title, use {{{SFL5_Project__c.Two_Weeks_After_Termination_Date__c}}} in: "If your new vendor needs final balances for carryover, after [date] you can download the Account Activity Report. Refer to Column AK, "Available Balance"."
  - Given any v5 template with "Runout" in its title, the sentence displays Two_Weeks_After_Termination_Date__c.
  - Given the template renders, the sentence reads exactly as above.
- FR-35 (Supersedes FR-28) Update Two_Weeks_After_Termination_Date__c formula: BLANKVALUE(Run_Out_Date__c, Termination_Actual_Date__c) + 14.
  - Given a Project has a populated Run_Out_Date__c, the field returns Run_Out_Date__c + 14 days.
  - Given a Project has no Run_Out_Date__c, the field returns Termination_Actual_Date__c + 14 days.
- FR-36 Classic (RA) Final Termination Processed Script uses Run Out Date: "This runout will be complete on {{{SFL5_Project__c.Run_Out_Date__c}}}. Any funds remaining in the account(s) will be returned to you within 30-45 days after this runout date is complete."
  - Given the script is sent, the runout sentence displays Run_Out_Date__c rather than the prior termination-date field.
- FR-37 Classic Termination Acknowledgement Script (Short Notice) uses Run Out Date, same sentence as FR-36.
  - Given the script is sent, the runout sentence displays Run_Out_Date__c rather than the prior termination-date field.
- FR-38 Delete the FSA v5 Non-Payment Final Termination Processed Script (appears to be an exact duplicate of the FSA v5 Non-Payment Final Termination Acknowledgement Script; the business uses the standard Termination Processed (Completed) template in the v5 folder).
  - Given the template is deleted, it no longer appears in the v5 Termination Templates folder; the standard Termination Processed (Completed) template remains in use with no functional gap.

**Table 1 — Products Terminating mapping matrix**

- v5: Commuter = Commuter; Healthcare FSA = Health Care Flexible Spending Account (HFSA); Dependent Care FSA = Dependent Care Flexible Spending Account (DFSA); HRA = Health Reimbursement Arrangement (HRA); HSA = Health Savings Account (HSA); Limited Purpose FSA = Limited-Purpose Flexible Spending Account (LFSA); ESP = Tuition; Health & Wellness; Health Payment Account (HPA); Adoption; Infertility/Surrogacy.
- Complink: COBRA = COBRA Services; State Continuation; Premium Only Plan (POP). Direct Bill = Direct Bill Services.
- Classic: HSA = HSA; HRA = HRA; Healthcare FSA = HFSA; Limited Purpose FSA = LFSA.

### SF-10073-3 — Additional Functional Requirements — From UAT (Commuter Non-Payment)

Seven-plus functional requirements from "Termination Process Changes - Commuter Non-Payment".

- FR-39 Add Card End Date field on Project (SFL5_Project__c): last date the member can use the Commuter card.
  - Given a Commuter termination Project, when Card End Date is populated, it stores the last date the member can use the Commuter card.
  - Given the field is deployed, it is available as a merge field in Commuter email templates.
- FR-40 Add Claims End Date field on Project: last date the member can submit Commuter claims/pay-me-back requests.
  - Given a Commuter termination Project, when Claims End Date is populated, it stores that date.
  - Given the field is deployed, it is available as a merge field in Commuter email templates.
- FR-41 Rename "X Day of Previous Month" to "Last Order Deadline". No change to formula logic.
  - Given the field is renamed, the label shows "Last Order Deadline" on the Termination Page Layout and in Setup.
  - Given the rename is complete, no formula logic or existing merge-field references are broken.
- FR-42 Require all five Commuter dates before proceeding. When "Commuter Being Terminated" is checked, require all five applicable Commuter dates before a user can save any update to the record: Commuter Cut-off Date; Commuter Termination Date; Last Order Deadline (renamed from X Day of Previous Month); Card End Date; Claims End Date. Implementation note: enforced at the UI level (for example the Commuter termination screen/component), not as a backend validation rule on the Project object. The Project is initially created by the existing Case-side automation with "Commuter Being Terminated" checked and the five dates blank; that automated creation is allowed to save.
  - Given the Project is created by the existing Case-to-Project automation with "Commuter Being Terminated" checked and all five dates blank, the record saves successfully.
  - Given a user opens that Project afterward and attempts to save any change, when one or more of the five dates is missing, the UI blocks the save and identifies the missing date(s).
  - Given all five dates are populated, the save proceeds.
  - Given the check is UI-level, updates made directly via API, data load or Apex are not blocked; QA should confirm whether that gap needs separate coverage.
- FR-43 Regression: preserve multi-product termination support. Keep the existing approach that allows multiple terminating products (for example Commuter, FSA and HRA) in the same Project; confirm FR-39 to FR-42 do not break this.
  - Given a Project includes multiple terminating products, when the new Commuter date fields and validation are deployed, multi-product termination handling works exactly as before.
- FR-44 Update Commuter Acknowledgement templates to use Card End Date and Claims End Date, in both the Commuter Termination Acknowledgement Script and the Commuter Termination Acknowledgement Script-Short Notice: replace Grace_Spend_Down_Period_Date__c in "The run-out period for spending down Commuter Card balances will be [date]" with Card End Date, and in "The run-out period for claiming Pay Me Back balances will be [date]" with Claims End Date.
  - The Commuter Card balances sentence displays Card_End_Date__c instead of Grace_Spend_Down_Period_Date__c.
  - The Pay Me Back balances sentence displays Claims_End_Date__c instead of Grace_Spend_Down_Period_Date__c.
  - No other merge fields or sentences in the templates are altered.
- FR-45 Add new Lightning Email Template "Commuter Non-Pay Term Notice" in the FSA v5 Non-Payment Templates folder (source content supplied as an attached document).
  - The template appears in the FSA v5 Non-Payment Templates folder.
  - The template follows the same merge-field and branding conventions as the other in-scope templates.
- FR-49 Relabel "1st Day After Term/Run Out Date" to "1st Day After Termination Date" (API name Day_After_Termination_Date__c; formula Termination_Actual_Date__c + 1 unchanged).
  - The label displays "1st Day After Termination Date" on the Project page layout or in Setup.
  - The API name and formula are unchanged and existing merge-field references continue to work.
- FR-50 Create new formula field "1st Day After Run Out Date" on Project: Run_Out_Date__c + 1 day. Assumed API name Day_After_Run_Out_Date__c.
  - Given Run_Out_Date__c is populated, it returns Run_Out_Date__c + 1 day.
  - Given Run_Out_Date__c is blank, it returns blank rather than an erroneous date.
  - Given the field is deployed, it is available as a merge field for termination email templates.
- FR-51 Update Commuter templates to use "1st Day After Run Out Date" in the Applied Credit Report sentence, in both Commuter Termination Acknowledgement Script and its Short Notice variant: "If you are migrating balances to your new vendor, after [date] you can download the Applied Credit Report. You must generate the Applied Credits report for up to three months after the last benefit month." Replace Day_After_Termination_Date__c with the FR-50 field.
  - The Applied Credit Report sentence displays the new field instead of Day_After_Termination_Date__c.
  - No other merge fields or sentences are altered, including the "up to three months after the last benefit month" language.

(FR-46, FR-47 and FR-48 do not appear in the source.)

## Description / Business Requirement

Context only, because Requirements exist.

Overview: Create templates for the Termination team to use when corresponding with clients through Salesforce, to cut down on keying errors and help the team get through the workload faster.

Executive summary: The Termination Team (Operations) corresponds with clients and employers about service terminations across eight product/administration families (COBRA, Direct Bill ("Complink"), FSA, HRA/DCRA, LPFSA, LSA/ESP, Commuter, and HSA, the last two grouped under "Classic" and "V5" scripts). Today the correspondence is drafted by copying one of seven Word-document scripts, deleting bracketed placeholders and instructional red-font text, and hand-entering client-specific details before sending from a shared mailbox outside a governed Salesforce workflow.

Feature summary (BA): about 14 new email templates, possibly new email-to-case and multiple OWAs.

## Notable Comments

- 2026-10-20 — Release owner noted 29 templates remain to be completed, pending QA confirmation of the timeline.
- 2026-10-27 — Findings review identified added complexity in project/checklist automation, product mapping, template merge-field logic, Commuter template updates and multiple termination projects on one case. Feature moved to the next sprint for development and template changes.
- 2026-11-02 — Dev note on FR-29: the recipient name merges correctly only if the Contact is chosen in To before the template is inserted, and the template must be inserted again if To changes. Option 2 (general "Greetings") chosen and the requirement updated. FR-33 added (questionnaire attachment on the Client Terminations template).
- 2026-11-09 — Business decision: SF-10073 not released at that time. UAT confirmed templates function as designed, but the business raised concerns about supporting multiple products and termination end dates in the same platform/project. Changes preserved in QA and to be moved to Staging.
- 2026-11-16 — Business review aligned on: add Card End Date and Claims End Date; rename X Day of Previous Month to Last Order Deadline; require all applicable Commuter dates when Commuter Being Terminated is selected; update Commuter templates to the new fields; keep the ability to manage Commuter, FSA, HRA and other products in one project. These became SF-10073-3.
- 2026-12-03 — Dev reported the SF-10073-3 (requirement 3) changes completed in QA.
- 2026-12-08 — Product Owner noted UAT is required in Staging for this feature, given the upcoming Staging refresh.

Related QA bugs and UAT issues linked in Aha! (titles only): unable to create Termination Project on Client Case; unable to send "Final Termination Processed – FSA/HRA" template; email content not matching expected template; unable to create Termination project from Case; template changes (UAT issue); unhandled fault error while creating a termination project on Case; Platform showing COBRA instead of Complink for a termination project; Commuter_Termination_Date__c shown instead of Termination_Actual_Date__c in the greeting section; unable to send email (error after Send). These are regression areas.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
