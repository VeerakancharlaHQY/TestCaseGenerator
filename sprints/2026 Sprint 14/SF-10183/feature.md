# SF-10183 — Cobra Email AI Agent v2 - Expansion of Pilot, Eligibility Email

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10183 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Grooming Complete |
| POD | POD Team 2 (Knowledge & Salesforce AI) |
| QA owner | Gopala Krishna Tadi |
| Dev owner | Jagan Velraj |
| Tags | None |
| Aha! link | https://healthequity.aha.io/features/SF-10183 |

## Requirements

<!-- One block per linked requirement. If there are none, write "None linked." -->

### SF-10183-1 — COBRA Operations Autonomous Email AI Agent – Phase 2 (Custom COBRA Email Handling and Branded Responses)

(Solution Architect Delivery Template)

**Feature Name:** COBRA Operations Autonomous Email AI Agent – Phase 2 (Custom COBRA Email Handling and Branded Responses)  
**Aha!:** SF-10183 (builds on SF-9599, Phase 1 pilot)  
**Product Owner:** Amy Larion  
**Solution Architect:** Vishal Khanna  
**Related Systems:** Salesforce (Case, Email-to-Case, Knowledge, Agentforce)  
**Business Stakeholders:** Lisa Lopez, Gail Wynn, Ginger Bell (COBRA Ops); DX: Crystal Allen

1. # **Feature Overview**

**Background:**

- In early 2026, we built an AI agent to draft replies to COBRA's two email inboxes, reusing Client Services' shared framework
- Matched senders to Salesforce records before letting the AI respond; unmatched senders went to a human
- Required human approval before sending any draft (~90% approval rate)
- System-generated emails to COBRA inboxes are not replied to — the cases are simply auto-closed.
- UAT found issues: reviewer mix-ups, unbranded plain-text emails, and simple questions wrongly routed to humans

**Problem:** Phase 1 proved the concept but it:

- borrowed Client Services' shared bot framework,
- sent plain-text emails,
- and produced inconsistent, free-form answers

This caused reviewer mix-ups, bugs, and low topic coverage.

**Expected Outcome:**

- COBRA gets its own independent email-bot system, no longer shared with Client Services
- Branded HTML emails replace plain text
- A standard pattern library ensures the same question always gets the same approved answer
- Covers both existing mailboxes and the new eligibility mailboxes

**Success Metrics:**

- Approval rate of AI drafts
- % of email volume handled by AI (target: progress toward 50%)
- 100% of emails sent in branded HTML
- 100% of rejections include a reason
- 0% non-compliant disclosures - the AI Agent should not disclose information beyond what is allowed
- 0 changes required to the Client Services bot going forward

1. # **Solution Summary**

**Approach:**

- Give COBRA its own full copy of the bot stack, no longer shared with Client Services
- Layer on three new capabilities:
  - A response pattern library (the system should use a library to make responses consistent)
  - Audience detection (is the email from a member, employer, carrier?)
  - Branded HTML rendering

**Classification:** Hybrid — mostly configuration (cloning/renaming the bot stack, metadata-driven patterns) plus some development (pattern selection logic, HTML templates, new fields).

**Execution:** SA – Vishal Khanna; Dev – Jagan Velraj; QA – Gopala Krishna Tadi; POD Team 2; Target Sprint 14.

1. # **Process Design**

[image attachment omitted: process diagram]

1. # Solution Components — Revised

| Component | Type | Status | What changes |
|---|---|---|---|
| Agentforce bot — `HQY_Cobra_Service_Agent` | Service Agent | Enhanced | Fully decoupled from Client Services' setup |
| Flow — `Aura_Service_Agent_COBRA` | Flow | Enhanced | Add audience-detection step (reads matched Contact's `RecordType`) |
| Flow — `HQY_Service_Agent_COBRA` | Flow | Enhanced | Add confidence-check logic; write an `Agent_Log__c` entry with audience + rejection reason |
| Prompt Template — `Draft_Response_Send_Email_COBRA` | GenAI Prompt | Enhanced (major rework) | **Now owns the full structure directly** — fixed format + approved language blocks per audience/inquiry type, embedded in the prompt instructions. Replaces the separate pattern object. |
| ~~`HQY_Response_Pattern__c`~~ | ~~Custom Object~~ | **Removed** | Per TA direction — structure lives in the Prompt Template instead |
| **`Agent_Log__c`** | Custom Object | **Enhanced** (already exists — built for Client Services under SF-9857/SF-10207; COBRA's permission set already has partial field access) | Add fields: **Audience**, **Rejection Reason**, optionally **Mailbox/Brand**. Becomes the central reporting object for COBRA too. |
| `HQY_Draft_Email_Setting__mdt` → `COBRA_HealthEquity` | Custom Metadata | Enhanced | Add audience rules, exclusion list |
| `HQY_Draft_Email_Setting__mdt` → `COBRA_WageWorks` | Custom Metadata | New | Mirrors HealthEquity record for WageWorks brand/mailbox |
| Permission Set — `HQY_Draft_Email_Reviewer_Cobra` | Permission Set | Enhanced | Field access to new `Agent_Log__c` fields (Audience, Rejection Reason) |
| Reviewer queue — `Cobra_Ops_WC_Agent_Draft` | Tab/Page | Enhanced | Branded HTML preview + required rejection-reason input |
| Custom Permission — `Release_HQY_Draft_Emails_COBRA` | Permission | No change | Carried forward |
| ~~Audience field on Case~~ | ~~Case field~~ | **Removed** | Derivable from Contact.RecordType; AI's own classification now logged on `Agent_Log__c` |
| ~~Pattern Used field on Case~~ | ~~Case field~~ | **Removed** | No longer applicable — no separate pattern object |
| ~~Rejection Reason on Case/EmailMessage~~ | — | **Relocated** | Now on `Agent_Log__c` |
| Branded HTML email templates (HealthEquity + WageWorks) | Email Template | New | Unchanged |
| Eligibility mailbox setup | Email-to-Case config | New | Unchanged |
| Auto-close flow | Flow (existing) | No change | Unchanged |
| Reporting | Report/Dashboard | Enhanced | Built on `Agent_Log__c`, reusing the same object Client Services' confidence reporting already uses |

1. # **Data Model & Data Design**

**Platform:** Salesforce (Case, EmailMessage, Agentforce, Knowledge)  
**New fields on Case:** Audience, Pattern Used, Rejection Reason (exact field types/API names — TBD with Dev)  
**Data Governance:** Only approved fields per pattern/audience may populate (AC8) — no unapproved account, payment, or personal data.

1. # **Integration Design**

No new external integrations. Everything stays inside Salesforce (Email-to-Case, Agentforce, Knowledge). The only "integration" is COBRA's bot stack no longer calling into the shared Client Services flows.

1. # **AI-Assisted Solution Components**

Yes — AI-centric solution (approved). The AI's job narrows in Phase 2: instead of freely writing a reply, it **classifies** (audience + inquiry type) and **selects** a pre-approved pattern. This is what makes output deterministic (AC6).

1. # **Testing Strategy (high level)**

- Each inquiry type/audience combo always produces the same pattern and structure (AC6)
- Branded emails render correctly across common email clients, meet accessibility standards (AC12)
- Reviewer sees an accurate preview before approving (AC13)
- Rejections always require a reason (AC13)
- Exclusion list and unmatched senders still bypass the bot (AC9)
- Eligibility inbox cases flow through the same checks as the two existing mailboxes

1. # **Risks, Dependencies, Open Items (pulled from PRD Section 8 — still unresolved)**

- Brand treatment for WageWorks emails — not yet decided
- What data each pattern is allowed to show (senders aren't authenticated) — needs Security/Compliance sign-off
- Final exclusion list and who maintains it going forward
- Final AI disclosure wording and legal sign-off
- Whether reviewers can lightly edit a draft before sending (raised again in the 11/2 notes)
- Whether COBRA and Member Services Phase 2 share one pattern/branding foundation or stay separate

1. # **Solution Review & Approval**

**Status:**

- 11/10/26 - In Solution Design (per Aha). **Target Sprint:** 14. Not yet approved — awaiting the open items above.
- 11/12/26 - Grooming Complete.

## Description / Business Requirement

<!-- Context only when Requirements exist. This is the test source only when "Requirements" above says "None linked." -->

[PRD: COBRA Operations Autonomous Email AI Agent – Phase 2 (Custom COBRA Email Handling and Branded Responses)](<SharePoint link omitted>)

Implement queue and handling for the eligibility email we descoped from the pilot. Add DX approved branding and consistency in the email agent responses.

PRD: COBRA Operations Autonomous Email AI Agent – Phase 2 (Custom COBRA Email Handling and Branded Responses)

**Aha! Feature:** [SF-10183](https://healthequity.aha.io/features/SF-10183)

**Builds on Phase 1:** [SF-9599 – [Shark Tank] Autonomous Email Bot for COBRA Operations (Pilot)](https://healthequity.aha.io/features/SF-9599)

**Related:** [SF-10183 – Eligibility Email (placeholder)](https://healthequity.aha.io/features/SF-10183); Member Services Phase 2 PRD (companion document)

**Epic / Initiative:** [SF-E-837 – CRM Shark Tank](https://healthequity.aha.io/epics/SF-E-837) / [SF-S-83 – WCX - Teammate Assist](https://healthequity.aha.io/initiatives/SF-S-83)

| **Field** | **Value** |
|---|---|
| Product Owner | Amy Larion |
| Solution Architect | Vishal Khanna |
| Developer / QA | Jagan Velraj / Gopala Krishna Tadi |
| Business SME / Sign-off Owner | Lisa Lopez (Business SME, UAT tester, sign-off owner) |
| Stakeholders / Sponsors | Ginger Bell, Lisa Lopez, Gail Wynn (COBRA Operations); DX: Crystal Allen [confirm] |
| Business Area | COBRA Operations – Written Correspondence queue (Phase 1 live); Eligibility queue [see Scope] |
| Pilot mailboxes | customerdelivery@healthequity.com; (done) |
| | customerdelivery@wageworks.com (done) |
| | **eligibilityinbox@healthequity.com (this ticket)** |
| | **eligibilityinbox@wageworks.com (this ticket)** |
| Platform | Salesforce (Case management, Knowledge, Agentforce) |
| Is AI-centric solution approved? | Yes |
| Dependencies | Phase 1 results (SF-9599); Brand/DX approval of email design and AI disclosure; COBRA exclusion list; prompt library / response content from COBRA Operations. See Section 8. |
| Business Impact Theme | Opex – Cost Reduction |
| POD Team | POD Team 2 (Knowledge & Salesforce AI) |
| Target Sprint | 14 |
| Document version | 1 |
| Last updated | Nov 2, 2026 |

# 1. Summary

Phase 1 (SF-9599) piloted an AI agent that drafts responses to COBRA Operations emails sent to customerdelivery@healthequity.com and customerdelivery@wageworks.com, for senders matched to a known Salesforce Contact and Employer Account. A human reviewer approves or rejects every draft before it is sent. Phase 1 reused the shared email bot framework built for Client Services, sent plain-text emails, and generated free-form responses based on outdated Word-based templates, COBRA Knowledge articles, and the COBRA Member Portal User Guide.

Phase 2 replaces that dependency with email handling built for COBRA Operations. It delivers branded HTML emails with a consistent look and feel, and standardized, deterministic responses that follow approved patterns for each COBRA inquiry type and audience (member or employer contact). Phase 2 keeps the Phase 1 protections in place, including sender matching, the exclusion list, human-in-the-loop review, auto-close of system-generated confirmations, and escalation to existing routing.

# 2. Problem Statement

Phase 1 showed that an AI agent can draft COBRA correspondence within the existing Salesforce case process. Several limitations now stand in the way of expanding it toward the goal of handling about half of COBRA email volume.

**The shared framework constrains COBRA.** COBRA has its own requirements: two mailboxes and brands, member versus employer contact audiences, an exclusion list, auto-close rules, and case-edit-based reporting. Fitting these around a framework built for Client Services adds risk and slows changes. Phase 1 UAT surfaced issues tied to the shared setup, including COBRA reviewers seeing Client Services drafts and participant cases created with an employer contact failing at approval.

**Plain-text emails do not reflect the brand.** Phase 1 explicitly deferred marketing branding as a non-blocking effort. Responses go out as plain text, which looks less official and makes key information such as payment instructions, portal links, and the AI disclosure harder to find. Because one mailbox is a WageWorks address, the brand a member sees also needs to be deliberate.

**Free-form responses are inconsistent, and coverage is too narrow.** The same type of question can get differently structured answers, which slows review and makes quality hard to measure. Phase 1 UAT also found that simple how-to inquiries, such as username resets, account access, enrollment, and payment questions, were routed to humans instead of drafted. Standard, approved patterns for these common inquiries would increase coverage while keeping output predictable.

**Who is affected:** COBRA members and employer contacts who receive responses; COBRA Operations reviewers; COBRA Operations leadership; and the Salesforce team who maintain the solution.

# 3. Personas

**COBRA Member (matched sender).** Emails about cancellation, payment, coverage status, or portal access. Their email matches a Salesforce Contact, but they are not authenticated by email. Wants a clear, accurate, official-looking answer and the next step to take.

**Employer Contact (matched sender).** An employer client contact emailing about COBRA matters for their group. Needs responses written for an employer audience, not a member audience.

**Carrier Contact.** Sends routine acknowledgments and correspondence. Needs a standard, consistent acknowledgment.

**COBRA Operations Reviewer (onshore pilot cohort).** Reviews AI drafts and approves or rejects them. Wants predictable drafts, a preview of exactly what will be sent, and a way to record why a draft was rejected.

**COBRA Operations Leadership (Lisa Lopez, Gail Wynn, Ginger Bell).** Owns the exclusion list, response content, and pilot sign-off. Wants reliable metrics, aligned to case-edit-based reporting, to decide on expansion and reduced human review.

**Potential Fraudster.** Uses a matched or spoofed address to try to obtain account information. The agent must not disclose information beyond what each pattern allows.

# 4. Current State and Future State

## Current state (Phase 1, implemented)

1. An email arrives at customerdelivery@healthequity.com or customerdelivery@wageworks.com and creates a case in the COBRA Written Correspondence queue.
2. If the sender matches a Salesforce Contact and Employer Account, the case is assigned to the COBRA AI agent; unmatched senders go to existing human routing.
3. System-generated confirmations and thank-you emails are auto-closed using carried-over Client Services logic.
4. The agent drafts a free-form, plain-text response using the Client Services-based framework, the COBRA prompt template, COBRA Knowledge articles, and the COBRA Member Portal User Guide. Excluded topics are not drafted.
5. An onshore reviewer approves or rejects the draft in the draft email queue app. Rejected cases go to existing routing and appear in a COBRA rejected-drafts list view.
6. Approve/reject outcomes are logged for pilot measurement. Eligibility queue automation is deferred to SF-10183.

## Future state (Phase 2)

1. Email arrives and the case is created. Sender matching, exclusion list, and auto-close work as in Phase 1, now within COBRA-specific email handling.
2. The agent determines the audience (member, employer contact, or carrier) reliably from the case and Contact data, and identifies the inquiry type.
3. The agent selects the matching approved response pattern from the COBRA response library and builds the response from its fixed structure, approved language blocks, and allowed variable fields.
4. If no pattern fits with sufficient confidence, the topic is excluded, or the sender is unmatched, no draft is created and the case follows existing routing.
5. The draft is rendered in the approved branded HTML template for the mailbox it came from, with logo, layout, calls to action, signature, and the approved AI disclosure.
6. The reviewer sees a preview of the email as the recipient will receive it, then approves or rejects, selecting a rejection reason when rejecting.
7. The email is sent; reviewer, decision, reason, pattern, and disposition are logged and reportable alongside case-edit-based COBRA metrics.
8. If the recipient replies asking for a human [per approved disclosure language], the case routes to a human agent.

# 5. Business Value and Success Metrics

Phase 2 aims to increase the share of COBRA email the agent can handle, speed up review, give recipients a consistent and official experience, and remove the Client Services dependency. The long-term goal discussed in Phase 1 is for the agent to handle about 50% of COBRA email volume. Phase 1 results will set the Phase 2 baseline.

| **Metric** | **Phase 1 target / baseline** | **Phase 2 target** |
|---|---|---|
| Approval rate of AI drafts | Pilot ≥50%; expansion threshold 80–90%. [Insert Phase 1 actual – about 90% reported in Round 1] | [TBD] |
| Share of eligible COBRA email volume drafted by the agent | [Insert Phase 1 actual] | [TBD – progress toward about 50%] |
| Human review time per email vs. manual composition | ≥50% reduction | [TBD] |
| Escalation accuracy (agent declines when it should) | ≥95% | ≥95% |
| Simple how-to inquiries wrongly sent to humans | Observed in UAT | [TBD – reduce substantially] |
| Non-compliant responses (information disclosed beyond what is allowed) | 0% | 0% |
| Response consistency (same inquiry type and audience → same pattern) | Not measured | [TBD – 100% of sent emails use an approved pattern] |
| Emails sent in branded HTML format | 0% (plain text) | 100% of AI-drafted emails |
| Rejections with a recorded reason | Not captured | 100% |
| Changes required to the Client Services bot to support COBRA | Shared framework | 0 (fully decoupled) |

# 6. Acceptance Criteria

## 6a. Business Stakeholder Acceptance Criteria (completed by PO)

| **AC#** | **Scenario** | **Given / When / Then** |
|---|---|---|
| AC1 | COBRA-specific handling | **Given** an email arrives at a COBRA pilot mailbox and creates a case in the Written Correspondence queue, **then** it is processed by COBRA email handling with no dependency on, or change to, the Client Services or Member Services email agents. |
| AC2 | Separation of reviewers | **Given** a COBRA reviewer opens the review app, **then** they see only COBRA drafts, and Client Services or Member Services reviewers do not see COBRA drafts. |
| AC3 | Sender eligibility preserved | **Given** the sender does not match a Salesforce Contact and Employer Account, **then** the case bypasses the agent and follows existing human routing, as in Phase 1. |
| AC4 | Audience identified | **Given** a matched sender, **when** the agent evaluates the case, **then** it identifies the audience as member, employer contact, or carrier, including participant cases created with an employer contact, without causing approval or auto-close failures. |
| AC5 | Pattern selected | **Given** an eligible email, **when** the agent drafts a response, **then** it selects one approved pattern for that inquiry type and audience and records the pattern on the case. |
| AC6 | Deterministic output | **Given** two emails of the same inquiry type and audience, **then** both drafts use the same pattern, structure, and approved language blocks; only the pattern's allowed variable fields differ. |
| AC7 | Priority and how-to coverage | **Given** an email about cancellation, payment, coverage status, carrier acknowledgment, or an approved how-to topic (for example, username reset, account access, enrollment), **when** a pattern exists and confidence is sufficient, **then** the agent drafts a response rather than routing to a human. |
| AC8 | Allowed data only | **Given** a pattern includes variable fields, **then** only fields approved for that pattern and audience are populated, from approved Salesforce data or Knowledge. No other account, payment, or personal information is included. |
| AC9 | Exclusions and escalation | **Given** the topic is on the COBRA exclusion list, the correspondence is <client name>-associated or otherwise excluded, or no pattern fits with sufficient confidence, **then** no draft is created and the case follows existing routing. |
| AC10 | Auto-close preserved | **Given** a system-generated confirmation or thank-you email, **then** it is auto-closed without drafting or review, as in Phase 1. |
| AC11 | Branded email by mailbox | **Given** a draft is created, **then** it is rendered in the approved branded HTML template for the receiving mailbox [brand treatment for the WageWorks address TBD], with logo, consistent layout, calls to action (portal, phone, payment options), signature, approved AI disclosure, and a plain-text fallback. |
| AC12 | Renders reliably | **Given** a branded email is sent, **when** it is opened in common desktop and mobile email clients, **then** it displays correctly and meets accessibility standards. |
| AC13 | Reviewer preview and decision | **Given** a reviewer opens a draft, **then** they see the email as the recipient will receive it, with the inquiry, audience, pattern, and sources. Approve sends it; reject requires a rejection reason and sends the case to existing routing. |
| AC14 | Human-in-the-loop retained | **Given** Phase 2 is live, **then** no AI-drafted email is sent without reviewer approval, unless a reduced-review approach is approved (see Open Questions). |
| AC15 | Recipient asks for a human | **Given** a recipient replies requesting a human [keyword per approved disclosure], **then** the case reopens and is assigned through existing human routing. |
| AC16 | Content owners can update patterns | **Given** an approved change to a pattern or language block, **then** COBRA content owners can update it through configuration without a code release [confirm with SA], and the change is versioned. |
| AC17 | Reporting | **Given** Phase 2 is live, **then** approval rate, rejection rate by reason, reviewer, review time, escalation rate and accuracy, pattern usage, auto-close counts, and disposition are reportable, and align with COBRA's case-edit-based reporting. |

## 6b. Technical Solution Acceptance Criteria (completed by Solution Architect)

_To be completed by the Solution Architect. Expected to cover: COBRA-specific email handling architecture and separation from the shared framework; which Phase 1 components are retained, refactored, or retired (HQY\_Cobra\_Service\_Agent; Aura\_Service\_Agent\_COBRA and HQY\_Service\_Agent\_COBRA flows; Draft\_Response\_Send\_Email\_COBRA prompt template; HQY\_Draft\_Email\_Setting\_\_mdt COBRA\_HealthEquity record; Release\_HQY\_Draft\_Emails\_COBRA permission; HQY\_Draft\_Email\_Reviewer\_Cobra permission set; Cobra\_Ops\_WC\_Agent\_Draft page and tab); audience detection; pattern library design and storage; confidence thresholds; branded HTML templates per mailbox; reviewer preview and rejection reasons; whether a common pattern and branding foundation is shared with Member Services Phase 2; cutover from Phase 1 with no service gap; logging and audit._

| **AC#** | **Description** | **Acceptance Criteria** |
|---|---|---|
| TAC1 | | |
| TAC2 | | |
| TAC3 | | |

# 7. Scope

## In scope

- COBRA-specific email handling for the Written Correspondence queue (customerdelivery@healthequity.com and customerdelivery@wageworks.com), decoupled from the shared Client Services framework.
- A COBRA response pattern library by inquiry type and audience, covering the four Phase 1 priority use cases plus approved how-to topics.
- Reliable audience detection (member, employer contact, carrier).
- Branded HTML email templates for each pilot mailbox, with the approved AI disclosure and a plain-text fallback, replacing the outdated Word-based templates for AI-drafted emails.
- Reviewer preview and required rejection reasons, with visibility of who approved or rejected.
- Carrying forward Phase 1 rules: sender matching, exclusion list (including <client name>), auto-close of system-generated emails, human-in-the-loop approval, and escalation to existing routing.
- Handling recipient replies that request a human.
- Reporting on Phase 2 success metrics aligned with case-edit-based COBRA reporting.
- Cutover from the Phase 1 solution without interrupting the queue.

## Out of scope

_Explicitly call out what this story does NOT cover, to prevent scope creep during design._

- Eligibility queue automation, which is tracked separately in SF-10183 and may need its own agent. [Confirm whether Phase 2 patterns and branding should be built to support it later.]
- Any change to the Client Services or Member Services email agents, or to existing case routing rules after AI action.
- New mailboxes or other teams beyond the two COBRA pilot mailboxes.
- Non-email COBRA channels such as phone, portal messages, and forms.
- Exclusions based on client email domain (senders may use personal email).
- Fully removing human review. This requires a separate leadership decision based on results.
- Broader redesign of COBRA print or Word-based correspondence outside the AI agent.
- The separate "Draft with AI" agent-assist capability being tested with onshore and offshore users.
- The new email type deferred during Phase 1 UAT to a Sprint 13 enhancement, unless pulled in by decision.

# 8. Assumptions & Open Questions

## Assumptions

_What are we assuming to be true that, if wrong, changes the solution?_

- Phase 1 results justify Phase 2 investment; targets will be finalized once Phase 1 metrics are available.
- Most eligible COBRA email falls into a manageable number of inquiry types that can each be served by a standard pattern per audience.
- COBRA Operations (Lisa Lopez, Gail Wynn, Ginger Bell) will own and approve the pattern library and the exclusion list, building on the Phase 1 prompt library and WC verbiage.
- Brand/DX will provide an approved branded design and a final AI disclosure, which is currently being rewritten to be more user friendly.
- Human-in-the-loop review continues in Phase 2.
- Sender matching to a Contact and Employer Account remains the gate for agent eligibility; recipients are not authenticated by email.
- Branded HTML email can be sent from both pilot mailboxes without deliverability issues.
- Where practical, Phase 2 for COBRA and Member Services share a common foundation for patterns and branded templates.

## Open Questions

| **#** | **Question** | **Owner** | **Status** |
|---|---|---|---|
| 1 | What were Phase 1 results (approval rate, volume drafted, review time, escalation accuracy, rejection reasons)? Which rejections do patterns and branding address? | PO / COBRA Ops | Open |
| 2 | Which brand should emails from customerdelivery@wageworks.com carry: HealthEquity, WageWorks, or a co-branded treatment? | Brand / DX / COBRA Ops | Open |
| 3 | Since senders are matched but not authenticated, what information, if any, may each pattern include (for example, name, payment due date, coverage status)? | Information Security / Compliance / COBRA Ops | Open |
| 4 | Is the COBRA exclusion list final, including <client name> and other managed clients? Who maintains it going forward? | Lisa Lopez / Gail Wynn / Ginger Bell | Open |
| 5 | Which how-to topics observed in UAT (username reset, account access, enrollment, payment) should get patterns in Phase 2? | COBRA Ops | Open |
| 6 | Is the rewritten AI disclosure final, and does it include the reply-with-"Human" option? Who signs off (DX, Legal, leadership)? | DX / Legal | Open |
| 7 | Should Phase 2 include the planned Round 2 approach of a QA AI agent reviewing drafts so that only about 20% need human review? If so, what controls and approvals are needed? | PO / COBRA Ops Leadership / SA | Open |
| 8 | Should Phase 2 be designed so Eligibility (SF-10183) can reuse the same patterns and branding, even though Eligibility may need a separate agent? | PO / SA | Open |
| 9 | Should COBRA and Member Services Phase 2 share one pattern and branding foundation, or be built separately? | PO / SA | Open |
| 10 | How should pilot metrics be calculated given COBRA reporting is based on case edits rather than open/close dates? | Lisa Lopez / PO | Open |
| 11 | Should reviewers be able to make minor edits before sending? | PO / COBRA Ops | Open |
| 12 | Does Phase 2 need a security/compliance review before GA, as flagged in Phase 1, and has the Phase 1 review been completed? | Information Security | Open |
| 13 | Phase 1 PRD lists SMEs as "Lisa Gomex and Gail" and sponsors as "Lisa Lopez, Gail Wynn." Confirm the correct names and roles. | PO | Open |
| 14 | What is the target sprint, and does Phase 2 need to be live before peak? | PO | Open |

## Notable Comments

<!-- Only comments that change scope, acceptance or testing. Mask names and data. -->

- 2026-09-23 — Amy Larion: feature moved to Sprint 14; scope of adding another email (eligibility) and logic to be discussed with the developer. Senders may be a carrier, client or member with coverage issues.
- 2026-11-02 — Amy Larion (notes with COBRA Operations): topics include COBRA coverage, denied claims, services and payments; use existing and new Knowledge articles; add branding/logo to all email bot responses, with a possible logo exclusion for one carrier case (otherwise DX to review a non-logo design); change footer wording from "Human" to "representative" for both COBRA and Member Services email bots; add an Edit option (Edit > Approve > case closed); remove the second applet for WageWorks from their view; update reports and dashboards.
- 2026-11-12 — Vishal Khanna: removed proposed Audience field on Case (audience derived from matched Contact record type; AI-detected audience logged on Agent_Log__c); removed HQY_Response_Pattern__c object (structure handled in the prompt template); removed Pattern Used field on Case; relocated Rejection Reason to Agent_Log__c; Agent_Log__c reused and enhanced for COBRA reporting.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Requirements)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
