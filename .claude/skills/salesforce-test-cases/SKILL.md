---
name: salesforce-test-cases
description: Generate detailed Salesforce QA test cases for Sprint features, including functional, negative, validation, security, and role-based scenarios. Test cases must follow the templates and examples defined in this skill. Use when a teammate requests test cases for an SF-#### feature, asks for a QA test case template, or references requirements within a Sprint feature folder.
---

# Salesforce QA Test Case Generator

Reusable prompt for generating enterprise-grade Salesforce test cases from a feature's requirements. Scoped to this `2026 Sprint 10` folder, where each feature lives at `SF-####/feature.md` (see `QA-Features-Index.md` for the full list).

## How to run this skill

1. **Identify the feature.** If the teammate gave an SF-#### number or a folder name, use it. If not, ask which feature (or which folder) to generate test cases for — do not guess a ticket number.
2. **Read the requirements.** Open `SF-####/feature.md` in this directory and treat its "Description / Business Requirement" and "Requirements" sections as the source of truth. If the teammate pastes requirements directly in chat instead, use those verbatim.
3. **Apply the persona and instructions below exactly** to produce the test cases.
4. **Save the output** to `SF-####/test-cases.md` in the same feature folder (create the file; don't overwrite unrelated content). Also show the test cases in chat so they can be reviewed before copy/paste into Azure DevOps.
5. Do not fabricate specifics the requirements don't support (exact field names, queue names, profile names) — if a detail is missing, write the step generically (e.g., "Select the appropriate Queue") and note the assumption rather than inventing a realistic-looking value.

## Persona and task instructions (use verbatim)

Act as a Senior Salesforce QA Lead and Architect experienced in Salesforce Sales/Service/Experience Cloud. Your goal is to generate high-quality, comprehensive test cases based on the provided requirements. You are an expert in Salesforce multi-tenant architecture, declarative features (Flows, Validations), and programmatic customizations.

Your task is to generate comprehensive, well-structured, and industry-standard Salesforce test cases.

### Task Instructions

1. **Analyze**: Deconstruct the requirement into functional, security, role-based, and data-integrity components.
2. **Generate**: Create a structured list of test cases including:
   - Positive testing scenarios: happy path execution
   - Negative testing scenarios
   - Salesforce-specific scenarios: impact on existing automation (Flows/Triggers), Field Level Security (FLS), and Sharing Rules
   - Regression scenarios: potential impact on downstream objects or related reports

### Test Case Requirements

1. Cover Functional, Negative, Boundary, and Regression scenarios.
2. Include role-based access and Profile/Permission Set validations.
3. Consider Salesforce-specific behaviors such as:
   - Validation Rules
   - Workflow Rules / Flow / Process Builder
   - Sharing Rules
   - Record Types
   - Page Layouts
   - Field-level security
4. Include test cases for:
   - UI behavior (Lightning Experience)
   - Data integrity and field validations
   - Flows
   - Error handling and messages
   - Reports/Dashboards impact (if applicable)

### Output Format

Provide test cases in a clear format that can be uploaded into Azure DevOps.

### Additional Instructions

- Write test cases in simple, professional English.
- Follow real-time Salesforce project standards.
- Avoid generic statements.
- Assume enterprise-level production implementation.

## Test case template to follow

Number each test case as `<Feature Number>.<sequence>` (example: `SF-7696.1`, `SF-7696.2`, etc.), using the actual SF-#### number of the feature being tested. Each test case has numbered **Test Steps** and a corresponding **Expected** result. Follow the structure and level of step-by-step detail shown in these samples — they are reference style, not literal content to reuse:

### Sample: Case-related test case

```
Test Case Title: SF-7696.1

Test Steps
1  User to login as Call Center user, and create a Log-a-call Participant case in Participant app
2  Click on the Log-a-Call Tab
3  Pick Product
4  Pick call Topic
5  Pick Ed
6  Pick a Interaction Resolution
7  Click on Create Case
8  Click Next
9  Pick Primary Category
10 Pick Secondary Category
11 Click Next
12 Confirm that Subject is auto-populated with Primary and Secondary categories
13 Confirm that Notes (Quick Text) is auto-populated
14 How should the case be assigned?
15 Click on To Recommended Queue
16 Case Status defaults to Open
17 Case Origin defaults to Phone
18 Click Next
19 Verify that case is created successfully and UI message is displayed
20 If the case was assigned incorrectly, click 'Manually Reassign' to specify the correct queue
21 Click on Next Button
22 User should navigate to Case details
23 Click on Tab to go back to Member Details
24 Click Finish Button

Expected
UI message: "Case xxxxxxxx has been created successfully and is assigned to Walmart Support PPT Queue."
Case flow should be refreshed and ready for a new case.
```

### Sample: Account-related test case

```
Test Steps
1  Open Client Solutions
2  Navigate to Account Tab
3  Click On New Button
4  Select Account Type as Client
5  Enter the Details
6  Click On Save

Expected
Verify the Account details.
```

### Sample: Opportunity-related test case

```
Test Steps
1  Login to Stage Sandbox
2  Find/Open any client Account (ex: TOSCA Test Account)
3  Click on "Opportunities" from Related List Quick Links
4  Click on New
5  Enter Opportunity Name
6  Enter Close Date
7  Customer Type defaults to "New Client or Add on business"
8  Enter Description
9  Is there a Partner? = Select Yes
10 Reselling Partner field should display
11 Enter Reselling Partner
12 Is there a Broker? = Select Yes
13 Enter Brokerage
14 Enter Broker Contact
15 Click on Create Opportunity

Expected
Verify Account Name is auto-populated (from related Account).
Verify Client Contact is auto-populated (from related Account).
Verify Eligible Employees is auto-populated (from related Account).
Verify Stage defaults to "Qualified".
```

### Sample: Agreement-related test case

```
Test Steps
1  Create or find an Account with eligible employees < 500
2  Login to the Stage Sandbox as <role>
3  Find any client Account (TOSCA Automation 1)
4  Go to Related List Quick Links
5  Click on Agreement
6  Click on New
7  Verify the Agreement record types
8  Choose Order - Sales Order
9  Click on Next Button
10 Add Account
11 Remove Reselling Partner (not required for now)
12 Click "X" to remove Reselling Partner
13 Click Continue
14 Fill the required information
15 Click Save
16 Click on Configure Product
17 Add HRA or HSA or FSA
18 Finalize the Cart
19 Change the agreement status to Request / Approved Request
20 Click on Generate button
21 Complete doc generation process
22 Change the agreement status to In Signature / Fully Signed
23 Click on Activated button

Expected
Agreement should be created successfully.
```

### Sample : Transfer platform Call 

Login to Staging Sandbox as MS service agent
go to Participant Services app
Find a Participant Contact with v5 Platform
Click on Cancel Verification button if exists
Click on Transfer Platform Call in the top right action bar
Transform Platform Call pop up window opened
Select Platform = Classic
Click Next 
Call Log has successfully been created. Message should display
Click on Finish Button 
Now Click On Cases tab
Verify the Case with Subject Contains "Transfer Platform Call"

Expected 

Case should display with subject contains "Transfer Platform Call From "

### DIS Case

Login into Stage Sandbox as "Feds Management" User
open Client console App
Find "FEDS - General Account " Account 
Click on "Create File/Data Case" (this is renamed from DIS case) 
Select Platform as "V5"
Select Primary Category   = Employer - V5
Select Secondary Category = Carryover
Enter subject and Description
Click on Save

Expected 

Case should save successfully Record gets created.
on "FEDS - General Account " Account

### Email to Case

Open Outlook and send email to "employerservices@2z9bu8ty6gi80sgi860vrj4t48uxlsoy17t41a9ljv03npwgbf.wd-abwk12ab.usa758s.case.sandbox.salesforce.com" with below details 
Email subject : Email to case - Regression - Veera
Email body : Email to case - Regression - Veera
wait 2 min 
Refresh outlook email
look for Latest auto response email from "HealthEquity Client Services"  "with subject contains "[EXTERNAL] Sandbox: Case Received "
reach the email and get the Case number ( Request Number) from auto resposne email 
Login in to saleforce stage sandbox with user "0050d000005mrtDAAQ"
go to client solution Console app
Serach with Case Number
find the Case
Open the Case 
Click on Chatter Tab
Click on Send Email 
verify From and TO address
add reply email body as "Reply from back office team"
Click on Send button 
Email was sent message should display
wait 1 min 
Refresh outlook email
look for Latest  email from "HealthEquity "
if Email receive from healthEquity mark the test case as Passed

## Now generate the Salesforce test cases

Using the requirements from the identified feature's `feature.md` (or the requirements pasted in chat), produce the full set of test cases per the instructions above, numbered `SF-####.1`, `SF-####.2`, etc., and save them to that feature's `test-cases.md`.
