# SF-10180 — Assign the Knowledge approval to the article owner, either a person or a queue.

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10180 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Grooming Complete |
| POD | POD Team 2 (Knowledge & Salesforce AI) |
| QA owner | Gopala Krishna Tadi |
| Dev owner | Jagan Velraj |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-10180 |

## Requirements

<!-- One block per linked requirement. If there are none, write "None linked." -->

### SF-10180-1 — Allow Assignment of the Knowledge approval to the article owner/Individual user

The original requirement had Business Solutions requesting a queue based Approval process, instead of an individual.

In UAT we discovered the business still has individual owners (a username, not queue).

**Action:** Assign the Knowledge approval to the article owner, either a person or a queue. Create a decision tree type logic, where if the article is owned by an individual, the approval would still be assigned to that person.

The requirement is to make a decision path that allows the Knowledge approval to be assigned to an individual user, the article owner, or a queue (should the owner be a queue not user).

The expected result is the knowledge approver would be the Article 'Owner'. That user would receive the approval request and be able to approve it.

**Expected Behavior:**

- Either an individual or queue can be assigned an approval task.
- Assign the approval to the entity listed as the article owner, either a person or a queue.
- In this example, Lisa Anderson should be the Approver/Owner.
- <Salesforce sandbox record link>
- [image attachment omitted: "Knowledge Owner Approver.102.png"]

### SF-10180-2 — SF-10180 Assign the Knowledge Approval to the Article Owner or a Selected Approver

# **Feature Name:** Assign the Knowledge approval to the article owner, either a person or a queue - or to a manually selected approver

1. **Feature Overview**

**Aha!:** SF-10180 - https://healthequity.aha.io/features/SF-10180 (relates to SF-9488)

**Product Owner:** Amy Larion  
**Solution Architect:** Vishal Khanna  
**Developer:** Jagan Velraj | **QA:** Gopala Krishna Tadi  
**Business SME:** Ashley Parrott (Support Services)

**Related Systems:** Salesforce Knowledge (Knowledge\_\_kav), Salesforce Approval Process/Flow, Queues, User object, new Approver Type picklist field.

**Problem Statement:** The prior approval process routed all Knowledge approvals to one fixed queue regardless of actual article ownership.

It showed this both missed individual owners and left queue-assigned approvals invisible to queue members. Separately, the business wants submitters to have a choice at submission time - default to the article Owner, or manually pick a different approver - rather than relying solely on the Owner field.

**Expected Outcomes:**

- At Submit for Approval, the submitter chooses an **Approver Type**: _Owner_ (auto-routes to whoever owns the article - person or queue) or _Select Approver_ (submitter manually picks any user who has Knowledge-approver access). The approval reaches someone who can actually see and act on it either way.
- Approver Type is set to 'Owner' by default.

1. **Solution Summary**

**Proposed Solution Approach:** Add a new picklist field, **Approver Type**, with values **Owner** and **Select Approver**, shown to the submitter during Submit for Approval.

The decision logic branches as follows:

- **Approver Type = Owner** → resolve the article's Owner field; if it's an individual User, assign the approval task to that person; if it's a Queue, assign to that queue.
- **Approver Type = Select Approver** → present the submitter with a picker, scoped to users who hold Knowledge-approver access (i.e., anyone with the appropriate Knowledge approver permission/profile), and assign the approval task to whoever they pick.
- **What a Salesforce user needs to approve Knowledge article?**

1. 1. Knowledge User checkbox checked (on their User record
   2. Object permission: Read on Knowledge\_\_kav (and Edit if they also need to update content, not just approve)
   3. "Manage Articles" permission - lets them act on article records (publish/approve actions)
   4. Approval process access - no special checkbox; this comes automatically once they're named as an approver (individual or via queue) on the Approval Process/step
   5. If approving via queue: added as a Queue Member on the relevant queue (e.g., Knowledge Approval queue)
   6. "API Enabled" - typically required on the profile/permission set for Knowledge features to function properly
   7. Field-level security: Read access on the Owner field (so the system can resolve who the approver is) and any approval-related fields

**Key Design Decisions:**

- Approver Type is **submitter-chosen at submission**, not inferred - this directly satisfies the business ask from the Ashley/Amy discussion and supersedes v1's assumption that routing was always automatic. By default, the value of this field will be 'Owner'.
- "Select Approver" must be bounded to a defined group (anyone with Knowledge-approver access), not any arbitrary Salesforce user, to avoid misrouted or unauthorized approvals.

**Solution Classification (Config / Integration / Dev / Hybrid):** Hybrid

- new picklist field (Config),

- Flow/Approval Process logic for the two branches (Config/Dev),

- and a submission-time UI element for the approver picker, scoped by permission (Dev, likely via Flow screen component with a filtered lookup).

**Execution Path (SA vs Developer):** Vishal Khanna designs the field, picklist values, and branching logic (including the permission-scoped approver picker); Jagan Velraj builds it; Gopala Krishna Tadi validates both branches plus the queue-visibility scenario.

1. **User Experience & Wireframes**

**User Journey Flow:**

1. Knowledge team member finishes updating an article and clicks Submit for Approval.
2. UI presents **Approver Type**: Owner or Select Approver.
3. If **Owner** → system resolves Owner (person or queue) automatically, the approval request goes to the selected Owner who reviews and approves it..
4. If **Select Approver** → UI shows a picker limited to users with Knowledge-approver access; submitter chooses one.
5. Chosen approver (individual, queue, or manually selected person) receives the approval task and can Approve/Reject.
6. Knowledge team publishes once approved.

**Wireframes / Mockups Link:**

[image attachments omitted: two wireframe images, "image.png"]

1. **Process Design**

**Future State Process Flow:** Submit for Approval → choose Approver Type → (Owner: auto-resolve person/queue) or (Select Approver: pick from Knowledge-approver-eligible users) → assigned approver reviews and acts → publish.

**Business Rules:**

- Approver Type defaults to **Owner** unless the submitter changes it (recommend defaulting to the lower-friction/existing path; confirm with Ashley/Amy if a different default is preferred).
- "Select Approver" picker list = any user with Knowledge approver access (profile/permission set to be defined in Section 5 - needs confirmation of exactly which permission set qualifies).

1. **Data Model & Data Design**

**New Field:**

| **Field Name** | **Type / Logic** | **Values** | **Notes** |
|----------------|------------------|------------|-----------|
| Approver Type  | New picklist field on Knowledge\_\_kav (or on the approval submission screen/Flow variable, TBD) | Owner, Select Approver | Drives branching logic in the approval Flow; Mandatory |

**Salesforce Objects:** Knowledge\_\_kav, Approval Process/ProcessInstance, Group (Queue), User, new Approver Type field, permission set(s) identifying "Knowledge approver" access.

**Salesforce Profiles/Permission Sets:** Need to confirm exactly which profile/permission set defines "anyone with access to Salesforce Knowledge as a knowledge approver" - this is the scoping rule for the Select Approver picker and must be nailed down before build (see Open Questions).

**Field-Level Security:** Approver Type field needs Edit access for anyone who can Submit for Approval (Knowledge team); no edit access needed for approvers.

1. **Solution Design Code / Technical Artifacts**

**Code Artifacts:** New picklist field (config); Flow screen component for Approver Type selection; conditional branch - Owner resolution logic (reuse v1 decision tree) vs. a filtered user picker (likely a Flow lookup filtered by permission-set membership, which may need an Apex-backed filter if standard Flow filtering can't query permission-set assignment directly).

1. **User Story Readiness**

**Functional Requirements**

| **ID** | **Requirement** | **Priority** | **Notes** |
|--------|-----------------|--------------|-----------|
| FR-01 | Add a new **Approver Type** picklist with values **Owner** and **Select Approver**, visible/editable at Submit for Approval. | Must | New field - v2 addition. |
| FR-02 | When Approver Type = Owner, resolve the article's Owner field and assign the approval to that person or queue (per v1 decision tree). | Must | Carried from v1. |
| FR-03 | When Approver Type = Select Approver, present a picker of users who hold Knowledge-approver access, and assign the approval task to the selected user. | Must | New - satisfies the business ask raised by Ashley/Amy. |
| FR-04 | Resolve queue-approval visibility so queue members can see and act on approvals assigned via the Owner branch. | Must | Carried from v1 - still unresolved. |
| FR-05 [Open] | Define exactly which permission set/profile qualifies a user as a "Knowledge approver" for the Select Approver picker scope. | Must | Needs confirmation before build. |

**Business Acceptance Criteria**

| **ID** | **Given / When / Then** |
|--------|-------------------------|
| AC-01 | Given a submitter sets Approver Type to Owner, when they submit for approval, then the approval routes to the article's Owner (person or queue), exactly as in v1. |
| AC-02 | Given a submitter sets Approver Type to Select Approver, when they submit for approval, then they are presented a picker limited to users with Knowledge-approver access, and the approval routes to whoever they pick. |
| AC-03 | Given a user without Knowledge-approver access, when the Select Approver picker is shown, then that user does not appear as a selectable option. |
| AC-04 | Given an article whose Owner is a queue and Approver Type = Owner, when the approval is assigned, then a member of that queue can locate and act on the request (resolves prior UAT gap). |

**Definition of Ready Checklist:**

- Confirm the exact permission set/profile defining "Knowledge approver access" for the Select Approver scope
- Confirm default value for Approver Type (Owner vs. blank/forced choice)
- Confirm root cause/fix for queue-approver visibility gap
- Confirm whether Approver Type lives on the article record or only as a transient Flow screen input

1. **Risks, Dependencies, Assumptions**

**Risks:**

- R-01: If "Knowledge approver access" isn't cleanly tied to an existing permission set, scoping the Select Approver picker may need custom logic (Apex) rather than declarative filtering.
- R-02: Queue-visibility gap (carried from v1) remains unresolved and could block sign-off on the Owner branch regardless of the new Select Approver feature.

**Open Questions:**

- OQ-01: Which permission set/profile defines "anyone with access to Salesforce Knowledge as a knowledge approver"?
  - Refer section above in the doc, that outlines steps to grant permission
- OQ-02: What is the default Approver Type value, and should it be enforced as a required field?
  - Set default to 'Owner'
- OQ-03: Mechanism for queue-approver notification/visibility - still unresolved from UAT.
  - Queue members will be able to access a list view for pending approvals

1. **Solution Review & Approval**

**Review Stakeholders:** Amy Larion (Product Owner), Vishal Khanna (Solution Architect), Jagan Velraj (Developer), Gopala Krishna Tadi (QA), Ashley Parrott (Business SME)

**Approval Status:** Grooming Complete → requires regrooming given scope addition (new field + UI picker). Targeted Sprint: 2026 Sprint 14, pending confirmation this addition fits within existing estimates.

## Description / Business Requirement

<!-- Context only when Requirements exist. This is the test source only when "Requirements" above says "None linked." -->

**Originally from UAT Enhancement: SF-9488 in Staging**

**Environment: SF Staging - discovered in Biz Testing**

**Business Feedback:**

What Ashley had in mind for review and approval was the article Owner field. Most of the time this is a 'queue' or alias, but is occasionally a person. - refinement to existing requirement.

**Action:** Assign the Knowledge approval to the article owner, either a person or a queue. Create a decision tree type logic, where if the article is owned by an individual, the approval would still be assigned to that person.

**Additional Feedback**

So it looks like the approval is assigned to this Knowledge Approval queue, but the actual approver is "CIS ISS Support" queue. If I go to the "CIS ISS Support" queue, I don't see this approval request. And if I click into the approval request, I do not have the ability to approve or reject. I'm assuming someone in the CIS ISS Support queue would only have the buttons. But where do they see this request? In a real life scenario, how does the team for the queue get notified that they have an article to review and approve?

**Expected Behavior:**

- Either an individual or queue can be assigned an approval task.
- **Assign the approval to the person listed as the article owner**, either a person or a queue.
- In this example, Lisa Anderson should be the Approver/Owner.
- <Salesforce sandbox record link>
- [image attachment omitted: "Knowledge Owner Approver.102.png"]

**Actual Behavior:**

- All Knowledge asks are assigned to a Queue, _HQY Knowledge Approval Users Queue_

**_Process:_**

1. _User Submits a Feedback Case to the Knowledge team._
2. _Knowledge team researches and updates the article._
3. _Knowledge team sends the feedback case and article back to the content owner to review. Send a note with the feedback case. 'This is what was we changed...'. in comments._
4. _Escalate to the leader please update._
5. _Article Owner clicks_ **_Approve > New feature. This should go to the article owner. (button)_**
6. _Knowledge team publishes the article._
7. _Access: Knowledge team can publish and Submit for Approval_
8. _Access: Article Owners can approve._

_Existing process:_

1. _Submit for Approval goes to Ashley's team._

_Future process:_

1. _Submit for Approval goes to the article owner or selected approval. (Can the owner pop up and the user selects who to assign the approval to?)_

| HQY Knowledge Approval Users Queue |   |

**Steps to Reproduce:**

<Salesforce sandbox record link>

**Business Impact:**

if the owner is not a queue/alias and is an actual user/person we can have a decision.

**Test Data / Record Links: above**

## Notable Comments

<!-- Only comments that change scope, acceptance or testing. Mask names and data. -->

- 2026-09-30 — Amy Larion: the queue-based design for SF-9488 did not get business-testing sign-off because of maintainability concerns (frequent Flow or permission updates); agreed to pivot back to assignment to an individual, with the business to resubmit the request.
- 2026-11-03 — Amy Larion: regrooming with the business SME and Solution Architect for Sprint 14 (meeting 2026-11-05).

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
