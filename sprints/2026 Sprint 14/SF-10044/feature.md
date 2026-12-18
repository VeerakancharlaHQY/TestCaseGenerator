# SF-10044 — Partner Account Page Fields & Picklist Updates

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10044 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Grooming Complete |
| POD | POD Team 3 (SFMC, Grow the Core Pillar 1 and 4) |
| QA owner | Lucia Pomoli |
| Dev owner | Gaurav Pargaonkar |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-10044 |

## Requirements

### SF-10044-1 — Partner Account Page Fields & Picklist Updates

###### Requirement Title

**Partner Account Page Fields & Picklist Updates**

###### Business Area

**Salesforce Partner Account Management**

###### Current State

Several Partner Account fields and picklist values require updates to improve reporting accuracy, user access management, and partner data maintenance. Current gaps include:

- Legacy field names that no longer reflect business usage.
- Obsolete picklist values in the Type field.
- Missing Business Type values.
- Limited access configuration for the User Can Generate field.

###### Requirements

###### Summary Statement (Persona + Need + Purpose)

As a Partner Account Management user, I need updated Partner Account field labels, picklist values, field access, and help text so that partner information is maintained accurately, reporting reflects current business classifications, and authorized users can efficiently manage partner records.

###### **Functional Requirements ( Validation need to be included on th e ID fields )**

1. Users **_Rebecca Decker, Pam Staskus, Virginia Hannon, and Tiffany Simpson should have access_** to view and edit the " **User Can Generate"** field on account
2. **Rename Partnership ID** field as **Classic Partner ID.**
3. Add the value " **Super Partner**" in the **Type** Picklist
4. Inactive " **Association," "Bank," and "Record Keeper"** values from the type picklist
5. Existing records with " **Association," "Bank," and "Record Keeper" in the Type field should** be updated to **Reselling Partner.**
6. Add the value " **PEO, FMO, and Choice Arrangements**" values to the **Business type** field
7. Add the value " **Respond Only**" to the **Partner Support Model** field
8. Rename the field **"Integrated Partner"** as **Partner Contracted.** Add the **HELP TEXT:** Allows mass client order record activation for HSA, HRA, FSA on Classic without client signature to the Partner Contracted field.
9. Rename **Non\_Int\_HRA\_FSA\_Prdct\_Details\_\_c** to **Non-Integrated Product Details.**

###### Non-Functional Requirements

1. All field label and picklist updates must be deployed without impacting existing Partner Account functionality.
2. Existing reports, page layouts, flows, validations, and integrations referencing the updated fields must continue to function as expected.
3. Updates to existing records from deprecated Type values must be completed without data loss.
4. Field-level security changes must only grant access to the specified users.
5. Changes must be visible immediately after deployment and support standard Salesforce performance expectations.

###### Acceptance Criteria

**AC1 - User Can Generate Field Access**

**Given** a user is Rebecca Decker, Pam Staskus, Virginia Hannon, or Tiffany Simpson  
**When** they open a Partner Account record  
**Then** they can view and edit the "User Can Generate" field.

**AC2 - Partnership ID Rename**

**Given** a user views a Partner Account record  
**When** the field is displayed  
**Then**"Partnership ID" is renamed to "Classic Partner ID".

**AC3 - Type Picklist Updates**

**Given** a user edits the Type field  
**When** the picklist is opened  
**Then**"Super Partner" is available as a selectable value.

**AC4 - Deactivate Type Values**

**Given** a user edits the Type field  
**When** the picklist is opened  
**Then**"Association", "Bank", and "Record Keeper" are no longer available for selection.

**AC5 - Existing Record Update**

**Given** Partner Account records contain Type values of "Association", "Bank", or "Record Keeper"  
**When** the data update is completed  
**Then** the Type value is updated to "Reselling Partner".

**AC6 - Business Type Updates**

**Given** a user edits the Business Type field  
**When** the picklist is opened  
**Then**"PEO", "FMO", and "Choice Arrangements" are available values.

**AC7 - Partner Support Model Update**

**Given** a user edits the Partner Support Model field  
**When** the picklist is opened  
**Then**"Respond Only" is available as a selectable value.

**AC8 - Integrated Partner Rename**

**Given** a user views the field  
**When** the page loads  
**Then**"Integrated Partner" is renamed to "Partner Contracted".

**AC9 - Help Text Update**

**Given** a user hovers over the field help text icon for Partner Contracted  
**When** the help text is displayed  
**Then** it shows:  
"Allows mass client order record activation for HSA, HRA, FSA on Classic without client signature."

**AC10 - Product Details Rename**

**Given** a user views the field  
**When** the page loads  
**Then**"Non\_Int\_HRA\_FSA\_Prdct\_Details\_\_c" is displayed as "Non-Integrated Product Details".

* * *

##### Testing Scenarios

- TS01\_Verify specified users can view User Can Generate field.
- TS02\_Verify specified users can edit User Can Generate field.
- TS03\_Verify unauthorized users cannot edit User Can Generate field.
- TS04\_Verify Partnership ID label displays as Classic Partner ID.
- TS05\_Verify Super Partner value exists in Type picklist.
- TS06\_Verify Association value is inactive and unavailable for new selection.
- TS07\_Verify Bank value is inactive and unavailable for new selection.
- TS08\_Verify Record Keeper value is inactive and unavailable for new selection.
- TS09\_Verify existing Association records are converted to Reselling Partner.
- TS10\_Verify existing Bank records are converted to Reselling Partner.
- TS11\_Verify existing Record Keeper records are converted to Reselling Partner.
- TS12\_Verify PEO value exists in Business Type picklist.
- TS13\_Verify FMO value exists in Business Type picklist.

## Description / Business Requirement

| Field | Details |
|---|---|
| **Story / Epic Title** | Partner Account Page Fields & Picklist Updates |
| **Aha! Feature #** | Not specified in source material. Confirm with Product Owner. |
| **Business Area** | Salesforce Partner Account Management |
| **Product Owner** | Angela Harvey, assumed based on request. Confirm ownership. |
| **Business SME(s)** | Rebecca Decker, Pam Staskus, Virginia Hannon, and Tiffany Simpson, assumed based on requested field access. Confirm SME roles. |
| **Date** | November 18, 2026 |
| **Sprints Estimated** | Not specified. Estimate after dependency and impact review. |
| **AI-Centric Solution Approved?** | No. AI is not required for this configuration-focused feature. |
| **Salesforce Cloud** | Salesforce Platform / Sales Cloud, confirm target cloud. |
| **Environment (Org / Sandbox)** | Not specified. Confirm development, testing, and production environments. |
| **Primary Objects / Records Affected** | Account object, specifically Partner Account records |
| **Automation Type** | Salesforce configuration, field-level security, picklist maintenance, and one-time data conversion |
| **Dependencies** | Account page layouts; permission sets or profiles; reports; flows; validation rules; integrations; existing picklist dependencies; deployment and data-conversion planning |
| **Financial Impact** | No direct revenue impact identified. Expected operational benefit through improved reporting accuracy, reduced manual data cleanup, and more efficient Partner Account maintenance. |
| **Software Spend Planned** | None anticipated. Uses existing Salesforce capabilities. |
| **Business Case** | Partner Account fields and classifications must reflect current business terminology and operating models. Updating labels, picklist values, help text, access, and existing records will improve reporting accuracy, reduce classification errors, and allow authorized users to maintain Partner Account information efficiently. |

### 2. Business Context & Use Case

#### Problem Statement

Several Partner Account fields and picklist values no longer reflect current business usage. Legacy labels, obsolete Type values, missing Business Type and Partner Support Model options, and limited access to the **User Can Generate** field make it difficult to maintain accurate partner data and produce reliable reporting.

#### Solution Description

Update the Partner Account configuration by:

- Renaming outdated field labels.
- Adding new Type, Business Type, and Partner Support Model values.
- Deactivating obsolete Type values.
- Converting records that use obsolete Type values to **Reselling Partner**.
- Granting specified users view and edit access to **User Can Generate**.
- Adding help text to clarify how **Partner Contracted** is used.
- Confirming that dependent reports, layouts, flows, validations, and integrations continue to function.

#### Objective / Success Metrics

- 100% of specified users can view and edit **User Can Generate**.
- Unauthorized users do not receive additional field access.
- 100% of records using **Association** , **Bank** , or **Record Keeper** are converted to **Reselling Partner**.
- No data loss occurs during record conversion.
- Updated labels and picklist values appear correctly after deployment.
- Existing reports, flows, validation rules, page layouts, and integrations continue functioning.
- No production defects attributable to these changes during the post-deployment validation period.

#### Priority / Urgency

Not specified. Confirm target sprint and required deployment date with the Product Owner and business stakeholders.

#### Business Value

- Improves Partner Account reporting accuracy.
- Aligns Salesforce terminology with current business processes.
- Reduces manual cleanup and classification errors.
- Makes Partner Account maintenance easier for authorized users.
- Removes obsolete selections that can create inconsistent data.
- Provides clearer guidance for fields tied to partner contracting and client order activation.

#### Change Management Considerations

- Notify Partner Account users about renamed fields and new picklist options.
- Notify reporting users that historical Type values will be converted.
- Confirm whether training materials, job aids, reports, or dashboards reference the previous field labels.
- Validate access with both authorized and unauthorized user test accounts.
- Include the data conversion and configuration updates in the same coordinated deployment plan.
- Provide a post-deployment summary of changed labels and values.

#### User Story
| As a | I want to | So that |
|---|---|---|
| Partner Account Management user | Have updated field labels, picklist values, field access, and help text | Partner information is maintained accurately, reporting reflects current classifications, and authorized users can efficiently manage Partner Account records |

#### Current-State Workflow

- Users maintain Partner Accounts using legacy field labels.
- Obsolete values remain available in the Type picklist.
- Required Business Type and Partner Support Model options are unavailable.
- Access to **User Can Generate** does not fully support the identified users.
- Existing records continue to use outdated Type classifications.
- Help text does not adequately explain the purpose of the Integrated Partner field.

#### Desired Future-State Workflow

- Authorized users open a Partner Account and see current, business-friendly field labels.
- Users select partner classifications from approved, current picklist values.
- Obsolete Type values are unavailable for new selections.
- Existing records with obsolete values are converted to **Reselling Partner**.
- Specified users can view and edit **User Can Generate**.
- Users can reference help text explaining the purpose of **Partner Contracted**.
- Reports and downstream processes continue operating without interruption.

### 3. Functional Requirements
| # | Requirement | Priority | Notes |
|---|---|---|---|
| 1 | Grant Rebecca Decker, Pam Staskus, Virginia Hannon, and Tiffany Simpson view and edit access to the **User Can Generate** field on Partner Account records. | Must | Use a permission set where feasible to limit access to the specified users. |
| 2 | Rename **Partnership ID** to **Classic Partner ID**. | Must | Field label change only unless an API name change is separately approved. |
| 3 | Add **Super Partner** to the Type picklist. | Must | Confirm value availability by applicable record type. |
| 4 | Deactivate **Association** , **Bank** , and **Record Keeper** in the Type picklist. | Must | Values must no longer be available for new selections. |
| 5 | Update existing records with Type values of **Association** , **Bank** , or **Record Keeper** to **Reselling Partner**. | Must | Complete through a controlled, auditable data update. |
| 6 | Add **PEO** , **FMO** , and **Choice Arrangements** to the Business Type picklist. | Must | Confirm exact capitalization and record-type assignments. |
| 7 | Add **Respond Only** to the Partner Support Model picklist. | Must | Confirm record-type assignments. |
| 8 | Rename **Integrated Partner** to **Partner Contracted**. | Must | Field label change only unless otherwise approved. |
| 9 | Add the following help text to **Partner Contracted** : “Allows mass client order record activation for HSA, HRA, FSA on Classic without client signature.” | Must | Confirm whether “on Classic” refers to Salesforce Classic or a business process named Classic. |
| 10 | Change the display label for `Non\_Int\_HRA\_FSA\_Prdct\_Details\_\_c` to **Non-Integrated Product Details**. | Must | Preserve the existing API name unless an API change is explicitly approved. |

#### Business Rules / Logic

- Only the four identified users should receive new view and edit access to **User Can Generate**.
- Existing access for other users should not be removed unless separately requested.
- **Association** , **Bank** , and **Record Keeper** must not be available for future selection.
- Every existing record using a deprecated Type must be converted to **Reselling Partner** before or as part of deactivation.
- New values must be assigned to all applicable Partner Account record types.
- Field label changes must not alter existing field data.
- Existing API names should remain unchanged to protect reports, flows, integrations, and other dependencies.
- Changes must not negatively affect current Partner Account functionality.

#### Inputs Required

- List of Partner Account record types.
- Current field-level security configuration.
- Profiles and permission sets assigned to the four specified users.
- Count of records using the deprecated Type values.
- Inventory of reports, flows, validations, layouts, integrations, and dashboards referencing affected fields or values.
- Confirmation of the target Salesforce org and deployment sequence.
- Final business approval of new value spelling and capitalization.

#### Outputs / Deliverables

- Updated field labels.
- Updated field help text.
- Updated picklist values and record-type assignments.
- Permission set or field-level security updates.
- Completed legacy Type data conversion.
- Pre- and post-conversion record counts.
- Regression test results.
- Deployment and rollback plan.
- Updated business documentation or job aids, where applicable.

### 4. Salesforce Technical Considerations
| Area | Consideration |
|---|---|
| **Automation Components** | One-time data update for deprecated Type values. No ongoing automation is currently required. |
| **Fields / Page Layouts / Record Types Impacted** | User Can Generate; Partnership ID; Type; Business Type; Partner Support Model; Integrated Partner; `Non\_Int\_HRA\_FSA\_Prdct\_Details\_\_c`; applicable Account page layouts and Partner Account record types |
| **Permission Sets / Profiles Impacted** | Permission set or field-level security configuration used to grant access to the four specified users |
| **Sharing Rules / Visibility Impacted** | No Account record-sharing changes requested. Field-level access must be validated separately from record access. |
| **Integration or External Systems** | Identify integrations that reference affected API names or depend on Type, Business Type, or Partner Support Model values. |
| **Managed Package Dependencies** | Not specified. Confirm whether affected fields or values are referenced by managed packages. |

#### Technical Guardrails

- Change field labels, not API names, unless an API change is separately approved.
- Run dependency analysis before deployment.
- Confirm whether reports or automation filter on the deprecated Type values.
- Validate new picklist values across every applicable record type.
- Back up affected records before performing the data conversion.
- Capture record IDs, old values, and new values in the conversion audit file.
- Define a rollback approach before production deployment.

### 5. Data Considerations

#### Data Handling Reminder

Do not include confidential partner details, credentials, financial account data, member data, or other sensitive information in the PRD or test evidence. Use de-identified or synthetic Partner Account records in lower environments.

| Field | Details |
|---|---|
| **Touches PHI / PII / Payment Data?** | No PHI or payment data is expected. The Account object may contain business contact information, so standard Salesforce data-handling controls still apply. Confirm with the data owner. |
| **Field-Level Security or Shield Encryption Needed?** | Field-level security is required for **User Can Generate**. No new Shield encryption requirement has been identified. |
| **Data Sources / Systems of Record** | Salesforce Account object for Partner Account records |
| **Retention / Regulatory Reporting Tie-ins** | No new retention requirement identified. Existing Salesforce retention and audit requirements remain applicable. |
| **Data Conversion** | Convert Type values of **Association** , **Bank** , and **Record Keeper** to **Reselling Partner**. |
| **Reconciliation** | Pre-update record count must equal post-update converted record count, with zero failed or unaccounted-for records. |

### 6. Acceptance Criteria
| # | Given | When | Then | Owner |
|---|---|---|---|---|
| 1 | The user is Rebecca Decker, Pam Staskus, Virginia Hannon, or Tiffany Simpson | The user opens a Partner Account | The user can view and edit **User Can Generate** | Salesforce Admin / QA |
| 2 | A user views a Partner Account | The applicable page loads | **Partnership ID** displays as **Classic Partner ID** | Salesforce Admin / QA |
| 3 | A user edits the Type field | The picklist opens | **Super Partner** is available for selection | Salesforce Admin / QA |
| 4 | A user edits the Type field | The picklist opens | **Association** , **Bank** , and **Record Keeper** are unavailable for selection | Salesforce Admin / QA |
| 5 | Partner Account records contain a Type of **Association** , **Bank** , or **Record Keeper** | The production data conversion is completed | Each affected record has a Type of **Reselling Partner** | Data Lead / QA |
| 6 | A user edits Business Type | The picklist opens | **PEO** , **FMO** , and **Choice Arrangements** are available | Salesforce Admin / QA |
| 7 | A user edits Partner Support Model | The picklist opens | **Respond Only** is available | Salesforce Admin / QA |
| 8 | A user views the applicable Partner Account field | The page loads | **Integrated Partner** displays as **Partner Contracted** | Salesforce Admin / QA |
| 9 | A user selects the help icon for Partner Contracted | The help text displays | It states: “Allows mass client order record activation for HSA, HRA, FSA on Classic without client signature.” | Salesforce Admin / QA |
| 10 | A user views the applicable Partner Account field | The page loads | The field displays as **Non-Integrated Product Details** | Salesforce Admin / QA |
| 11 | An unauthorized user opens a Partner Account | The user attempts to edit **User Can Generate** | The user cannot edit the field and does not receive unintended access | Security / QA |
| 12 | The updates are deployed | Regression testing is performed | Existing reports, layouts, flows, validations, and integrations continue functioning as expected | Technical Lead / QA |
| 13 | The deprecated Type records are converted | Record totals are reconciled | All targeted records are accounted for, with no data loss | Data Lead / Business SME |

### 7. Testing Scenarios

- **TS01:** Verify Rebecca Decker, Pam Staskus, Virginia Hannon, and Tiffany Simpson can view **User Can Generate**.
- **TS02:** Verify the four specified users can edit **User Can Generate**.
- **TS03:** Verify unauthorized users cannot edit **User Can Generate**.
- **TS04:** Verify **Partnership ID** displays as **Classic Partner ID**.
- **TS05:** Verify **Super Partner** exists in the Type picklist.
- **TS06:** Verify **Association** is inactive and unavailable for new selection.
- **TS07:** Verify **Bank** is inactive and unavailable for new selection.
- **TS08:** Verify **Record Keeper** is inactive and unavailable for new selection.
- **TS09:** Verify existing Association records are converted to **Reselling Partner**.
- **TS10:** Verify existing Bank records are converted to **Reselling Partner**.
- **TS11:** Verify existing Record Keeper records are converted to **Reselling Partner**.
- **TS12:** Verify **PEO** exists in the Business Type picklist.
- **TS13:** Verify **FMO** exists in the Business Type picklist.
- **TS14:** Verify **Choice Arrangements** exists in the Business Type picklist.
- **TS15:** Verify **Respond Only** exists in the Partner Support Model picklist.
- **TS16:** Verify **Integrated Partner** displays as **Partner Contracted**.
- **TS17:** Verify the Partner Contracted help text matches the approved wording.
- **TS18:** Verify `Non\_Int\_HRA\_FSA\_Prdct\_Details\_\_c` displays as **Non-Integrated Product Details**.
- **TS19:** Verify all new picklist values are available for the correct Partner Account record types.
- **TS20:** Verify deactivated values do not remain available through inline editing, mass updates, or other applicable interfaces.
- **TS21:** Verify existing reports continue to run successfully.
- **TS22:** Verify affected flows and validation rules continue to operate.
- **TS23:** Verify integrations referencing affected fields continue functioning.
- **TS24:** Verify pre- and post-conversion record counts reconcile with no data loss.

### 8. Scope Boundaries & Open Items

#### In Scope

- Partner Account field-label changes.
- Partner Account help-text update.
- Type picklist additions and deactivations.
- Business Type picklist additions.
- Partner Support Model picklist addition.
- Field-level access for the four specified users.
- Conversion of deprecated Type values to **Reselling Partner**.
- Regression testing of impacted Salesforce components.
- Deployment validation and data reconciliation.

#### Out of Scope

- Creation of new Partner Account record types.
- Changes to Account sharing rules.
- Changes to Account ownership.
- Changes to fields not identified in this requirement.
- API-name changes.
- New Salesforce integrations.
- Redesign of the full Partner Account page.
- Broader access changes for users not identified in the requirement.
- Cleanup of Partner Account data unrelated to the three deprecated Type values.

#### Assumptions and Open Questions
| Assumption / Open Question | Owner | Status |
|---|---|---|
| Confirm the Aha! feature number. | Product Owner | Open |
| Confirm the target sprint and deployment date. | Product Owner / Scrum Master | Open |
| Confirm the required Salesforce orgs and sandboxes. | Salesforce Lead | Open |
| Confirm whether a permission set should be used for the four users. | Salesforce Admin / Security | Open |
| Confirm current access should remain unchanged for all other users. | Business SME / Security | Open |
| Confirm the applicable Partner Account record types. | Business SME / Salesforce Admin | Open |
| Confirm exact capitalization for **PEO** , **FMO** , and **Choice Arrangements**. | Business SME | Open |
| Confirm whether “on Classic” in the help text refers to Salesforce Classic or another business process. | Business SME | Open |
| Confirm whether any reports or integrations explicitly use the deprecated Type values. | Technical Lead | Open |
| Confirm the number of records requiring conversion. | Data Lead | Open |
| Confirm that `Non\_Int\_HRA\_FSA\_Prdct\_Details\_\_c` is the API name and only the display label should change. | Salesforce Admin | Open |
| Confirm whether **Partner Contracted** should be added to any additional layouts, reports, or documentation. | Product Owner / Business SME | Open |
| Confirm business approval of the mapping from all three deprecated values to **Reselling Partner**. | Business Sponsor | Open |

### 9. Stakeholder Registry
| Group | Role | Name(s) |
|---|---|---|
| Product Management | Product Owner | Angela Harvey, assumed; confirm |
| Partner Account Management | Business users / potential SMEs | Rebecca Decker, Pam Staskus, Virginia Hannon, Tiffany Simpson |
| Salesforce Team | Configuration and deployment | Not specified; confirm |
| Quality Assurance | Functional and regression testing | Not specified; confirm |
| Data Team | Data conversion and reconciliation | Not specified; confirm |
| Information Security | Field-access review, if required | Not specified; confirm |
| Integration Owners | Downstream dependency validation | Not specified; confirm |
| Business Sponsor | Final business approval | Not specified; confirm |

### 10. Sign-Off
| Role | Name | Date | Approved |
|---|---|---|---|
| Product Owner | Angela Harvey, assumed; confirm | TBD | TBD |
| Business SME / Sponsor | Tiffany Simpson | TBD | TBD |
| Development Lead | Gaurave P | TBD | TBD |
| Solution Architect | Archana Seljarv | TBD | TBD |
| Salesforce Administrator | TBD | TBD | TBD |
| QA Lead | Lucia Pomoli | TBD | TBD |
| Data Conversion Owner | TBD | TBD | TBD |

#### Team Walkthrough

- ☐ Share the PRD at least 24 hours before the review.
- ☐ Walk through Sections 2, 3, and 6 during the meeting.
- ☐ Confirm the exact field labels, picklist values, and help text.
- ☐ Review field-access requirements with Security or the Salesforce administrator.
- ☐ Confirm data-conversion counts and rollback steps.
- ☐ Assign an owner and due date to every open item.
- ☐ Obtain business approval of the deprecated Type mapping before development begins.

## Notable Comments

None.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
