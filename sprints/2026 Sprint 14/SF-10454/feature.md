# SF-10454 — INC0710199 Mass Update Function on Leads List View Defaulting to Disqualified

Snapshot of the Aha! feature, pulled 2026-11-23. Do not hand-edit the Metadata, Description or Requirements sections; they are an Aha! pull. Record disagreements in the sprint index flags or in test case Assumptions.

## Metadata

| Field | Value |
|---|---|
| Reference | SF-10454 |
| Sprint (release) | 2026 Sprint 14 (11/23/2026 - 12/11/2026) |
| Aha! status | Grooming Complete |
| POD | POD Team 4 (Sales Cloud, CPQ and CLM) |
| QA owner | Pooja Krishna |
| Dev owner | Manju Thomas |
| Tags | Bug Triage |
| Aha! link | https://healthequity.aha.io/features/SF-10454 |

## Requirements

None linked.

## Description / Business Requirement

| Field | Value |
|---|---|
| Ticket # | SF-10454, INC0710199 |
| Date Reported | 11/09/2026 |
| Reported By (User Name) | <reporter name> / <email> |
| Department / Team | Sales |
| Object | Lead |
| Issue Title | Lead Mass Update Function Defaulting to Disqualified |

**Description of Issue**

Issue with Mass Update Lead Status Action Defaulting to "Disqualified" Instead of "Pursuing" — Ongoing Since ~11/1/2026. Below is my review with Agentforce Coworker, with Lead records impacted included for further review.

**Summary**

Since approximately November 1, 2026, the mass update status action on the Lead object has been incorrectly setting lead status to Disqualified when the user intends to select Pursuing. The issue is reproducible via the list view mass action workflow (selecting multiple leads → clicking the dropdown in the upper right → "Update Status").

**User Workflow**

<sales user> assigns <client name> leads, which land in <sales user>'s lead queue with a status of Open.

<sales user> selects multiple leads from the queue (typically 3–5 at a time), clicks the dropdown arrow in the upper right, and chooses Update Status → Pursuing to clear them from the queue.

Instead of updating to Pursuing, the leads are being set to Disqualified.

**Evidence from Lead History**

CRM audit trail confirms the bug is real and recurring. The clearest indicator is multiple leads flipping to Disqualified at the exact same timestamp — the hallmark of a mass update action — on the following dates:

| Date | # Leads Incorrectly Disqualified | Time (UTC) |
|---|---|---|
| Nov 2, 2026 | 4 leads | 16:39:53 |
| Nov 2, 2026 | 3 leads | 21:42:15 |
| Nov 3, 2026 | 1 lead | 18:47:14 |
| Nov 4, 2026 | 4 leads | 03:20–03:26 |
| Nov 4, 2026 | 4 leads | 16:00:15 |
| Nov 4, 2026 | 2 leads | 19:30:05 |
| Nov 5, 2026 | 3 leads | 20:32:06 |
| Nov 5, 2026 | 2 leads | 17:22:33 |
| Nov 6, 2026 | 2 leads | 16:06–16:19 |

All changes were made by the same user (<sales user>, <SF user ID>) and all show Open → Disqualified (or in some cases Pursuing → Disqualified). The user has been manually correcting affected leads as noticed, but the underlying issue persists.

Sample affected Lead IDs (confirmed via LeadHistory): <31 Salesforce Lead record IDs omitted>

**Hypothesis**

Something changed in the Status picklist configuration or the mass action setup around November 1, 2026 that caused the default or pre-selected value in the mass update action to shift from "Pursuing" to "Disqualified." This could be related to:

- A picklist value reorder (Disqualified moved to the top/default position)
- A change to the mass action's default field value
- A page layout or quick action update affecting the Status field behavior in bulk context

Field changes — <reporter name>, 2026-11-06 01:59:48 PM. **Approval** Not Yet Requested.

<sales user> is the primary person who does this and confirmed the Disqualified issue is still happening. Here are three new Lead record examples:

"Just did the update status for three <client name> leads and it moved them all to DQ inaccurate data, I've moved them back to pursuing. Here are the leads"

- <Salesforce Lead record link omitted>
- <Salesforce Lead record link omitted>
- <Salesforce Lead record link omitted>

| Field | Value |
|---|---|
| Expected Behavior | When multiple leads are selected on list view to change status it updates correctly |
| Actual Behavior | When multiple leads are selected on list view to change to Pursuing it defaults to Disqualified |
| Error Message (if any) | (blank) |
| Date Occurred | See Description |
| No of Users Impacted | Sales Managers/approx 15 |
| Was this a one-off Issue or is this still persisting? | Daily |

**Steps to reproduce:**

| Step# | Action | Expected Result | Actual Result | Additional Comment |
|---|---|---|---|---|
| 1 | Select Multiple Leads on List view checkboxes | Change Status Button | Use Change Status Button to attempt change to Pursuing | Changes to Disqualified |

## Notable Comments

- 2026-11-16 — Bella Crawford: targeted for Sprint 14 to get the RCA only; a tedious workaround exists, so priority set to 3. Manju Thomas will investigate next sprint; fix or build targeted for a later sprint depending on the lift.
- 2026-11-16 — Namrata Singhal: pulled into Sprint 14 for RCA; after RCA, alignment with QA is needed to confirm the final completion timeline.

## QA Tracking

- [x] Feature pulled from Aha!
- [x] Test cases generated (source: Description)
- [ ] Test cases reviewed
- [ ] Test cases pushed to test management tool
- [ ] Execution complete

QA Exec Status: Not Started
