# SF-7762 — Output of POC: Sensitive Data Protection - Delete/Purge Data - Case and Attachments

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-7762 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Completed |
| POD | POD Team 6 (Security, Org Health, Data Cloud, Qualtrics & Tech Debt)) |
| QA owner | Veera Kancharla |
| Dev owner | Sandhya Sambasivan |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-7762 |

## Requirements

### SF-7762-1 — Placeholder for Requirements - Delete/Purge Case Data and Attachments

**Placeholder.** The build requirements are not written yet. Target to complete: **19 November 2026** , ahead of Sprint 14 (11/23 - 12/11/2026). Tracked by the to-do on this feature. Structure follows [SF-8663-1](https://healthequity.aha.io/requirements/SF-8663-1?reference-class=Requirement&visible-fields=icon%2Cref%2Cname%2Cstatus).

**Aha! Feature ID:** [SF-7762](https://healthequity.aha.io/features/SF-7762?reference-class=Feature&visible-fields=icon%2Cref%2Cname%2Cstatus) (Build; epic Sensitive Data Protection)  
**Solution Architect:** Eric Boie  
**Product Owner:** Jaydip Bhattacharya  
**Business SMEs:** Melissa Householder and Katrissa Andrew (Security); Lisa Kolodziej and Dan Forlenzo (Fraud); Darak Easterly (Data Governance)  
**Developer:** Shivam Mishra  
**QA:** Hemanth Kumar

## The question (restated)

How should HealthEquity **execute** purge, deletion and obfuscation of already-identified PHI/PII on the **Case** object and its attachments - applying rule-based handling (redact vs purge vs retain), honouring approved exceptions such as the Fraud and DIS retention cases, and leaving audit evidence of what was removed and why?

Detection, classification, the definition of retention and exception rules, and real-time blocking are all explicitly **out of scope** for this feature. This feature executes decisions made elsewhere.

## What this placeholder is waiting on

**This requirement cannot be written until the POC answers one specific question.** [SF-8663-1](https://healthequity.aha.io/requirements/SF-8663-1?reference-class=Requirement&visible-fields=icon%2Cref%2Cname%2Cstatus) names it directly: the earlier Spike addressed **blocking only** , and it is unresolved whether a DLP vendor's delete and quarantine actions satisfy the purge requirement or whether a separate native or custom purge mechanism is needed. [SF-7762](https://healthequity.aha.io/features/SF-7762?reference-class=Feature) depends on that answer, because it decides whether this feature is vendor configuration or a HealthEquity build.

- **POC** [SF-8663](https://healthequity.aha.io/features/SF-8663?reference-class=Feature&visible-fields=icon%2Cref%2Cname%2Cstatus) - In Progress, due 20 November 2026. Its findings and recommendation sections are still unfilled.
- **Approved rule set** - which Case fields are redacted, which are purged, which are retained. Owned by Security and Data Governance, not by this feature.
- **Approved exception list** - the Fraud and DIS scenarios where a field or attachment must be kept, and for how long.

**Date conflict worth noting.** The POC is due **20 November** and these requirements are targeted for **19 November** - the input lands a day after the output is due. If the POC findings are not in by then, write the requirement against the **native and custom-build path** and state plainly that the vendor path is unconfirmed, rather than holding the whole document. Sprint 14 opens 23 November.

## What will replace this

- **Execution mechanism** - vendor action, native Salesforce capability, or Apex/Flow build, chosen on the POC finding, with the named classes, flows or configuration that follow from it.
- **Field-level handling matrix** - per Case field: redact, obfuscate, purge or retain, and the masking standard used for each.
- **Attachment handling** - which file types and parent relationships are in scope, and how removal is executed.
- **Exception handling** - how a Fraud or DIS retention exception is recognised at run time, what the system does instead (retain, delay, partial mask), and how the exception is recorded.
- **Audit evidence** - what is written where, so the action stays defensible to an auditor after the data is gone.
- **Functional requirements and QA checks** - including the negative tests that matter most here: an in-scope record is remediated, an exception record is **not** , and a remediated record stays usable.

## Existing inputs worth reusing

Three pieces of prior analysis already bear on this feature and should be pulled in rather than redone:

- **File-to-parent mapping.** The Securiti set of Production files older than seven years was resolved to parent object and record type - the same problem this feature faces when deciding whether a given file is a Case attachment at all. The key-prefix collision gotcha recorded with that work applies here too.
- **Own Backup archive configuration.** Files and attachments archive _with_ their parent record, which changes what "purged" actually means once a record has been archived. Confirm whether archived copies are in or out of scope.
- **Securiti structured scan analysis.** Member-record counts sitting outside existing archive policies - with the caveat that those counts are sample-based, not measured.

## Remaining unknowns

1. **Does purge mean delete or obfuscate in place?** The feature description lists both, and they have different consequences for record usability and for audit.
2. **Scope of records.** All Cases, or only those flagged by detection? Retroactive remediation of existing data was explicitly out of scope for the POC.
3. **Archived and backup copies.** Whether removal must reach Own Backup archives, Data Cloud and any downstream extract.
4. **Reversibility.** Whether a wrongly purged record can be recovered, and from where.
5. **Volume and run window.** How many records, how often, batch or trigger - this drives the governor-limit design.
6. **Who authorises a Production run** , and what approval is captured beforehand.
7. **Breakage survey.** The feature lists "may need to check with all departments for business processes that break when PHI/PII is redacted" as a dependency. That survey has not happened and is not scoped to anyone yet.

## Done means

The execution approach is decided and documented on this record; the field and attachment handling matrix is approved by Security and Data Governance; the Fraud and DIS exceptions are agreed and testable; functional requirements and QA checks are written; and the build proceeds with QA in the normal path.

_Placeholder prepared by the SA (Claude-assisted) on 2026-11-09, structured on [SF-8663-1](https://healthequity.aha.io/requirements/SF-8663-1?reference-class=Requirement). No member data is recorded here._

## Description / Business Requirement

**Overview & Objectives**

|                         | **Guidance**                                                                                                                 | **Details**                                                                                                                                                                                                                                                                                                                                                                                                                         |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| BLUF                    | _1-2 liner summary on what we are doing_                                                                                     | Execute **purge, deletion, and obfuscation of previously identified PHI/PII** on the Case object in accordance with defined rules and approved exceptions.                                                                                                                                                                                                                                                                          |
| Problem Statement       | _Describe what problem we are solving with this feature & the pain points_                                                   | Sensitive data (PHI/PII) currently persists in Case records and attachments without consistent enforcement of removal or masking rules. Even where data has been identified, there is no standardized execution of purge, deletion, or obfuscation, creating ongoing compliance, audit, and security risk. This feature enables **controlled execution of remediation actions** based on approved policies and business exceptions. |
| Success Criteria (KPIs) | _How will success of this feature be measured?_                                                                              | - Identified PHI/PII in Case records is **successfully redacted, purged, or obfuscated according to defined rules**                                                                                                                                                                                                                                                                                                                 |
|                         |                                                                                                                              |  - Attachments containing PHI/PII are **removed where required**                                                                                                                                                                                                                                                                                                                                                                    |
|                         |                                                                                                                              |  - Approved exception scenarios (e.g., Fraud use cases) are **honored and documented**                                                                                                                                                                                                                                                                                                                                              |
| Business Value          | _In what ways will this add value to the business? (If feature is part of an epic just copy over from epic)_                 | Ensures consistent enforcement of privacy policies by **operationalizing purge and obfuscation decisions** , reducing exposure to sensitive data and improving audit defensibility.                                                                                                                                                                                                                                                  |
| Financial Impact        | _What is the expected financial benefit of completing this effort? (If feature is part of an epic just copy over from epic)_ | Reduces financial risk associated with regulatory violations, breach exposure, and remediation efforts by ensuring sensitive data is properly removed or masked.                                                                                                                                                                                                                                                                    |
| In scope                | _Describe what deliverables/ changes are in scope for this feature in total_                                                 | - - Execute **redaction/obfuscation of PHI/PII in Case fields**                                                                                                                                                                                                                                                                                                                                                                     |
|                         |                                                                                                                              |    - Execute **purge/deletion of PHI/PII where required**                                                                                                                                                                                                                                                                                                                                                                           |
|                         |                                                                                                                              |    - Execute **removal of attachments containing PHI/PII**                                                                                                                                                                                                                                                                                                                                                                          |
|                         |                                                                                                                              |    - Apply **rule-based handling (redact vs purge vs retain)** based on approved definitions                                                                                                                                                                                                                                                                                                                                        |
| Out of scope            | _What’s explicitly not part of this feature?_                                                                                | - Detection/scanning of PHI/PII                                                                                                                                                                                                                                                                                                                                                                                                     |
|                         |                                                                                                                              |  - Classification of data                                                                                                                                                                                                                                                                                                                                                                                                           |
|                         |                                                                                                                              |  - Definition of retention rules or exception logic                                                                                                                                                                                                                                                                                                                                                                                 |
|                         |                                                                                                                              |  - Real-time prevention or blocking of data entry                                                                                                                                                                                                                                                                                                                                                                                   |
| Screen Shots            | _Relevant screen shots or supporting documentation links_                                                                    |                                                                                                                                                                                                                                                                                                                                                                                                                                     |

**Product Requirements** _(if part of epic, pull applicable from epic into feature)_

| **Title**                                        | **User Story**                                                                                                                                                                                  | **Acceptance Criteria**                                                                     |
|--------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| **Execute Redaction / Obfuscation of Case Data** | As a Privacy Admin, I need the system to **mask or obfuscate PHI/PII in Case records based on predefined rules** so that sensitive data is no longer visible while preserving record usability. | - Fields identified for obfuscation are **masked according to defined standards**           |
|                                                  |                                                                                                                                                                                                 |  - Obfuscated data is no longer readable by unauthorized users                              |
|                                                  |                                                                                                                                                                                                 |  - Record integrity and usability are maintained after obfuscation                          |
| **Execute Purge / Deletion of Case Data**        | As a Privacy Admin, I need the system to **delete PHI/PII from Case records when required** so that sensitive data is fully removed in accordance with policy.                                  | - Data identified for deletion is **removed from the Case object**                          |
|                                                  |                                                                                                                                                                                                 |  - Deleted data is no longer retrievable by standard users                                  |
|                                                  |                                                                                                                                                                                                 |  - Deletion actions align with approved retention and exception rules                       |
| **Execute Attachment Deletion / Purge**          | As a Privacy Admin, I need the ability to **remove attachments containing PHI/PII** so that sensitive files are not retained within Salesforce.                                                 | - Attachments flagged for removal are **deleted from the Case**                             |
|                                                  |                                                                                                                                                                                                 |  - Attachments are no longer accessible after removal                                       |
|                                                  |                                                                                                                                                                                                 |  - Exceptions are honored where documented business need exists                             |
| **Apply Exception Handling Rules**               | As a Privacy Admin, I need to ensure that **approved exceptions (e.g., Fraud use cases)** are respected during purge and obfuscation so that critical business processes are not disrupted.     | - Exception rules are applied during execution (retain, delay purge, or partial masking)    |
|                                                  |                                                                                                                                                                                                 |  - Exception cases are documented and traceable                                             |

**Current State/Background**

| **Question**                                  | **Answer**                                                                                                                                                  |
| How is this different from the current state? | Transitions from **inconsistent or manual handling of sensitive data** to **defined and repeatable execution of purge, deletion, and obfuscation actions**. |
| Which objects are being used for this today?  | Case                                                                                                                                                        |
| What is the current state?                    | PHI/PII may remain in Case fields and attachments, with limited or inconsistent execution of purge or masking actions.                                      |
| Link to any current state documentation/flows |                                                                                                                                                             |

**Dependencies**

| **Title**       | **Type (project or resource)** | **Details**                                                                                                           |
|-----------------|--------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| Security Team   | Resource                       | Might end up having questions for them on this feature.                                                               |
| Fraud           | Resource                       | Known ask on not redacting some information they need to do their cases.                                              |
| All Depts       | Resource                       | May need to check with all depts to see if they have any business processes that will be broken by redacting PHI/PII. |
| Data Governance | Resource                       | May need to meet with data governance on their expectations.                                                          |

**SME Registry (if applicable)**

| **Group**       | **Role**     | **Name(s)**         |
|-----------------|--------------|---------------------|
| Security        | Business SME | Melissa Householder |
|                 |              | \\                  |
|                 |              | Katrissa Andrew     |
| Fraud           | Business SME | Lisa Kolodziej      |
|                 |              | \\                  |
|                 |              | Dan Forlenzo        |
| Data Governence | Business SME | Darak Easterly      |

**PO Solution Notes (optional)**

_Enter here any solution ideas you already have as PO for consideration – including a visual/chart/mock ups_

## Notable Comments

- 2025-08-07 — Michael Thompson put the feature into Blocked status because the POC is still in progress and the requirements cannot be written yet.

## QA Tracking

- [x] Feature pulled from Aha!
- [ ] Test cases generated (source: Requirements / Description)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
