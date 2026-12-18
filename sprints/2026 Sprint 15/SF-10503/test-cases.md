# SF-10503: HOTFIX: Repeat Contact Rate by Originating TM (Enablement + Dashboard Update) - 12/17/26 — Test Cases

Source: Requirements (SF-10503-1 Solution Architect Delivery Template: Functional Requirements FR-1 to FR-15 with their Acceptance Criteria, and Testing Strategy scenarios 1 to 16). Only these three sections are used as test input. The Description is context only. In titles, "AC-n" is the Acceptance Criteria text on row FR-n, and "TS-n" is Testing Strategy scenario n.
Scope: Live flagging logic at case creation (scope filters, member and reason match, channel, 7 calendar day window, original-not-new flagging, immediately previous case only, origin agent, no dependency on case status), manager hierarchy, near real time behavior, backfill from 11/1/2026, teammate and team lead dashboard views, reconciliation with Databricks, and regression of Repeat_Caller__c and Call Insights. Out of scope as test input: Part A/Part B items in the Description that the Requirement replaces (Participant record type only, status exclusions, 30-day backfill, action text on CSAT, Repeat Contact and Campaign Contribution text boxes, 2.72% target) because the three sections do not cover them.
Generated: 2026-12-15

Assumptions:
- Conflict between the Description and the Requirement. The Description (decisions of 11/25/2026) says Participant record type and Phone origin only, excludes Duplicate, Merged and Cancelled cases, clears the flag when the follow-up later becomes one of those statuses, and uses a 30-day backfill. The Requirement (updated 12/02/2026) says Phone and Chat, Platform Classic, v5 or Complink, no dependency on status, and a backfill from 11/1/2026. These cases follow the Requirement as the source rule requires. Cases SF-10503.32 to SF-10503.35 would fail if the Description rules are what was built. Confirm the final rules with the Product Owner before execution.
- Names taken from the Requirements and used in steps: the Case field Repeat_Caller_Origin_Case__c (checkbox, label "Repeat Caller Origin Case"), the existing field Repeat_Caller__c, the Duplicate__c checkbox, ContactId, Primary Category, Secondary Category, Case Origin (Phone, Chat, Email, Web), Platform (Classic, v5, Complink), Status (Cancelled, Void, Duplicate, Merged), Created By, owner, the Call Insights call pop display, and Databricks. Verify each name and picklist value in the QA sandbox.
- The origin agent lookup (User) has no API name or label in the Requirements (the field name is a placeholder). Steps say "the origin agent lookup". The team lead and next level fields are also placeholders and may be formula fields or stamped values (OPEN). Confirm the names.
- The report, report type and dashboard names are not given. Steps say "the Repeat Contact report" and "the dynamic dashboard". The dashboard technique is still a spike (section 9D). Confirm what is delivered in this release. Part B (dashboard) is stated to depend on Part A being deployed to Production, so FR-12, FR-13 and FR-10 dashboard checks may not be testable in the QA sandbox yet.
- Open items that change the expected result are recorded as "record the observed result and compare with the confirmed rule": whether a same-day follow-up counts and whether day 7 is inclusive (Q-1), the time zone for the calendar date (Q-1), whether category edits or deletes re-evaluate flags (Q-4), the near real time latency target (FR-10), and the backfill boundary and end point (Q-12). Expected results for day 7, same day and the time zone are marked "per the confirmed rule" and must be filled in once the Product Owner confirms.
- The "Duplicate__c" checkbox treatment is OPEN (Q-13). No case here depends on it. Test data avoids setting it.
- Creating cases with a chosen creation date: Created Date cannot normally be set from the UI. Steps say "create the case so that its Created Date is N days before the follow-up" and assume the QA sandbox allows this by a method approved by the developer (for example a data load with audit field creation enabled, or an Apex test data script). The method is not stated in the Requirements. Alternatively, create the follow-up case on the actual day and use a test data set loaded with the earlier dates.
- Bulk case creation (SF-10503.17) assumes a data load tool or script approved for the QA sandbox. Confirm the method.
- Users: a teammate who creates cases (Phone/Chat agent), a second teammate, a team lead, a supervisor or manager, and a System Administrator are needed. Profile and permission set names are not given (OPEN in the Requirement). Steps use roles. The hierarchy for FR-9 and FR-13 relies on the Manager field on User in the QA sandbox, which must be set up for the test users.
- Chat cases must be created under the handling agent's own user (Q-8). If Chat cases are created by an integration user in the sandbox, SF-10503.3, .4 and .19 results differ for credit.
- Teammate data only: members are synthetic Contacts such as "Test Member 0001", cases are "Test Case 0001" and so on. No production member data is used.
- Reconciliation (SF-10503.31) needs a Databricks result for the same de-identified or test data and the list of status exclusions the Databricks logic applies. Access to Databricks is not described.
- Backfill cases (SF-10503.26 and .27) require the backfill job to have run in the QA sandbox and a data set with cases dated on both sides of 11/1/2026. The way the backfill job is started is not stated. Confirm with the developer.
- Linked QA bug SF-10579 (from Sprint 14): the flag was not set when a third matching case was created and the second case was closed. SF-10503.35 retests this scenario. The fix status is not stated.
- "Case 1", "Case 2" and "Case 3" refer to cases created in order for the same member and reason. All cases use the same Primary and Secondary Category unless a step says otherwise.

---

Test Case Title: SF-10503.1 — Positive (FR-1, FR-6, AC-1, AC-6, TS-1): Phone case followed by a matching Phone case 3 days later flags the original

Test Steps
1  Login to the QA sandbox as a teammate (Phone agent) who can create cases
2  Create Case 1 for "Test Member 0001": Platform = Classic, Case Origin = Phone, Primary Category and Secondary Category selected (note both values), and save
3  Make the Created Date of Case 1 three calendar days earlier than the follow-up (see Assumptions)
4  Create Case 2 for the same member with Platform = Classic, Case Origin = Phone and the same Primary and Secondary Category, and save
5  Open Case 1 and check Repeat_Caller_Origin_Case__c
6  Open Case 2 and check Repeat_Caller_Origin_Case__c
7  Open both cases and check Repeat_Caller__c

Expected
Repeat_Caller_Origin_Case__c is checked on Case 1.
Repeat_Caller_Origin_Case__c is not checked on Case 2.
The evaluation happened on save of Case 2, with no manual action.
Repeat_Caller__c is not changed by this logic on either case.

---

Test Case Title: SF-10503.2 — Positive (FR-1, AC-1): In-scope case is evaluated at creation for each platform (Classic, v5, Complink)

Test Steps
1  Login to the QA sandbox as a Phone teammate
2  For "Test Member 0001" create Case 1 with Platform = Classic, Origin = Phone, both categories populated, and save
3  Create Case 2 for the same member, same categories, Platform = Classic, 2 days after Case 1, and save
4  Check Repeat_Caller_Origin_Case__c on Case 1 immediately after the save, without waiting for a scheduled job
5  Repeat steps 2 to 4 with "Test Member 0002" and Platform = v5
6  Repeat steps 2 to 4 with "Test Member 0003" and Platform = Complink

Expected
For each platform, Repeat_Caller_Origin_Case__c is checked on Case 1 as soon as Case 2 is saved.
Case 2 is not flagged in any of the three runs.

---

Test Case Title: SF-10503.3 — Positive (FR-4, AC-4, TS-2): Phone case followed by a Chat case flags the Phone case

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0004": Origin = Phone, Platform = Classic, categories populated
3  Create Case 2 for the same member 2 days later: Origin = Chat, same Platform, same Primary and Secondary Category
4  Open Case 1 and check Repeat_Caller_Origin_Case__c
5  Open Case 2 and check Repeat_Caller_Origin_Case__c

Expected
Case 1 (Phone) has Repeat_Caller_Origin_Case__c checked.
Case 2 (Chat) is not flagged.

---

Test Case Title: SF-10503.4 — Positive (FR-4, AC-4): Chat case followed by a Phone case flags the Chat case

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0005": Origin = Chat, Platform = Classic, categories populated
3  Create Case 2 for the same member 2 days later: Origin = Phone, same Platform, same Primary and Secondary Category
4  Open Case 1 and check Repeat_Caller_Origin_Case__c
5  Open Case 2 and check Repeat_Caller_Origin_Case__c

Expected
Case 1 (Chat) has Repeat_Caller_Origin_Case__c checked.
Case 2 (Phone) is not flagged.

---

Test Case Title: SF-10503.5 — Negative (FR-3, AC-3, TS-3): Same member, different Secondary Category does not flag

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0006": Origin = Phone, Platform = Classic, Primary Category = value A, Secondary Category = value B
3  Create Case 2 for the same member 2 days later: Origin = Phone, same Platform, Primary Category = value A, Secondary Category = a different value C
4  Open Case 1 and check Repeat_Caller_Origin_Case__c
5  Open Case 2 and check Repeat_Caller_Origin_Case__c

Expected
Neither case has Repeat_Caller_Origin_Case__c checked.

---

Test Case Title: SF-10503.6 — Negative (FR-3, AC-3): Same member, different Primary Category does not flag

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0007": Origin = Phone, Platform = Classic, Primary Category = value A, Secondary Category = value B
3  Create Case 2 for the same member 2 days later: Origin = Phone, same Platform, Primary Category = a different value D, Secondary Category = value B (if the picklist dependency allows it; otherwise choose a Primary and Secondary pair that differs in both)
4  Check Repeat_Caller_Origin_Case__c on both cases

Expected
Neither case has Repeat_Caller_Origin_Case__c checked.

---

Test Case Title: SF-10503.7 — Negative (FR-3, AC-3): Different member with the same categories does not flag

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0008": Origin = Phone, Platform = Classic, categories A and B
3  Create Case 2 for "Test Member 0009" 2 days later with the same Origin, Platform and categories
4  Check Repeat_Caller_Origin_Case__c on both cases

Expected
Neither case has Repeat_Caller_Origin_Case__c checked, because the ContactId differs.

---

Test Case Title: SF-10503.8 — Boundary (FR-5, AC-5): Follow-up 6 calendar days after the original flags it

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0010": Origin = Phone, Platform = Classic, categories A and B
3  Make the Created Date of Case 1 6 calendar days before the follow-up
4  Create Case 2 for the same member with the same Origin, Platform and categories
5  Check Repeat_Caller_Origin_Case__c on Case 1 and Case 2

Expected
Case 1 is flagged. Case 2 is not flagged.

---

Test Case Title: SF-10503.9 — Boundary (FR-5, AC-5, TS-4): Follow-up exactly 7 calendar days after the original

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0011": Origin = Phone, Platform = Classic, categories A and B
3  Make the Created Date of Case 1 exactly 7 calendar days before the follow-up (for example Monday and the next Monday)
4  Create Case 2 for the same member with the same Origin, Platform and categories
5  Check Repeat_Caller_Origin_Case__c on Case 1 and Case 2
6  Record whether day 7 is treated as inside the window

Expected
Per the confirmed rule for day 7 (Q-1, to be confirmed by the Product Owner): Case 1 is flagged if day 7 is inclusive, and not flagged if it is exclusive.
Case 2 is not flagged.
The observed result is recorded and matches the confirmed rule.

---

Test Case Title: SF-10503.10 — Boundary (FR-5, AC-5, TS-4): Follow-up 8 calendar days after the original does not flag it

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0012": Origin = Phone, Platform = Classic, categories A and B
3  Make the Created Date of Case 1 8 calendar days before the follow-up
4  Create Case 2 for the same member with the same Origin, Platform and categories
5  Check Repeat_Caller_Origin_Case__c on Case 1 and Case 2

Expected
Neither case is flagged, because the earlier case was created more than 7 calendar days earlier.

---

Test Case Title: SF-10503.11 — Boundary (FR-5, AC-5): Same-day follow-up

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0013": Origin = Phone, Platform = Classic, categories A and B
3  On the same calendar date, create Case 2 for the same member with the same Origin, Platform and categories
4  Check Repeat_Caller_Origin_Case__c on Case 1 and Case 2
5  Record the result

Expected
Per the confirmed rule for same-day follow-ups (Q-1, to be confirmed by the Product Owner): Case 1 is flagged if same-day counts, and not flagged if it does not.
Case 2 is not flagged.

---

Test Case Title: SF-10503.12 — Boundary (FR-5, AC-5, TS-5): Friday original and following Monday follow-up count weekend days

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0014": Origin = Phone, Platform = Classic, categories A and B, with a Created Date on a Friday
3  Create Case 2 for the same member with the same Origin, Platform and categories, with a Created Date on the following Monday (3 calendar days later)
4  Check Repeat_Caller_Origin_Case__c on Case 1 and Case 2
5  Repeat with a follow-up that crosses a company holiday if one falls inside the test period

Expected
Case 1 is flagged, because weekends and holidays count as calendar days.
Case 2 is not flagged.

---

Test Case Title: SF-10503.13 — Boundary (FR-5, AC-5, TS-6): Cases created near midnight use the calendar date in the confirmed time zone

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0015" with a Created Date at 11:55 PM on day 1 in the confirmed time zone, Origin = Phone, Platform = Classic, categories A and B
3  Create Case 2 for the same member with the same Origin, Platform and categories at 12:05 AM, 7 calendar days after day 1 in the confirmed time zone (elapsed time is just over 6 days 23 hours)
4  Create Case 3 for "Test Member 0016" in the same way, but at 12:05 AM on calendar day 8 after the original (elapsed time just over 7 days)
5  Check Repeat_Caller_Origin_Case__c on the original case in each pair
6  Repeat with the User time zone and the org time zone set differently, if both can be set for the test user

Expected
Results follow the calendar date of creation in the confirmed time zone (Q-1), not elapsed hours.
The observed result is recorded and matches the confirmed rule. The calendar-date comparison gives the same result whichever user created the follow-up.

---

Test Case Title: SF-10503.14 — Negative (FR-6, AC-6): Repeat_Caller_Origin_Case__c is used, and Repeat_Caller__c is neither read nor written

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0017": Origin = Phone, Platform = Classic, categories A and B. Note Repeat_Caller__c on Case 1
3  Create Case 2 for the same member 2 days later with the same Origin, Platform and categories. Note Repeat_Caller__c on Case 2 immediately after creation
4  Compare Repeat_Caller__c on both cases with the values that the existing 72-hour IVR rule produces for the same data (use a control case created before deployment, or the existing rule's expected values)
5  Create Case 3 for "Test Member 0018" with Repeat_Caller__c set manually to checked (if the field is editable) and no matching earlier case. Check Repeat_Caller_Origin_Case__c on Case 3
6  Set Repeat_Caller__c to unchecked on a flagged original case (if editable) and check Repeat_Caller_Origin_Case__c

Expected
Repeat_Caller_Origin_Case__c is the only field set by the new logic.
Repeat_Caller__c values are the same as the existing rule produces, and the new logic does not depend on it.
Manual changes to Repeat_Caller__c do not set or clear Repeat_Caller_Origin_Case__c.

---

Test Case Title: SF-10503.15 — Positive (FR-7, AC-7, TS-7): Chain of three cases flags Case 1 and Case 2, not Case 3

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0019": Origin = Phone, Platform = Classic, categories A and B
3  Create Case 2 for the same member 2 days later with the same Origin, Platform and categories
4  Create Case 3 for the same member 2 days after Case 2 (4 days after Case 1) with the same Origin, Platform and categories
5  Check Repeat_Caller_Origin_Case__c on Case 1, Case 2 and Case 3
6  Check the origin agent lookup on Case 1 and Case 2

Expected
Case 1 is flagged (by Case 2). Case 2 is flagged (by Case 3). Case 3 is not flagged.
Case 3 does not act on Case 1: Case 1 remains flagged once and nothing on Case 1 changes when Case 3 is saved.

---

Test Case Title: SF-10503.16 — Boundary (FR-5, FR-7, AC-5, AC-7): A case more than 7 days after the previous one becomes the new baseline

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0020": Origin = Phone, Platform = Classic, categories A and B
3  Create Case 2 for the same member 9 calendar days after Case 1 with the same Origin, Platform and categories
4  Create Case 3 for the same member 2 calendar days after Case 2 (11 days after Case 1) with the same Origin, Platform and categories
5  Check Repeat_Caller_Origin_Case__c on Case 1, Case 2 and Case 3

Expected
Case 1 is not flagged (Case 2 was created more than 7 calendar days later).
Case 2 is flagged (by Case 3).
Case 3 is not flagged.
Case 3 compares only with Case 2, the immediately previous case.

---

Test Case Title: SF-10503.17 — Functional (FR-1, FR-7, AC-1, AC-7, TS-8): Several cases created in one bulk transaction each find the correct immediate predecessor

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Create Case 1 for "Test Member 0021" (Origin = Phone, Platform = Classic, categories A and B) dated 5 days before the test
3  In one bulk load, insert Cases 2, 3 and 4 for the same member and categories, dated in order 4, 3 and 2 days before the test, plus Cases 5 and 6 for "Test Member 0022" with matching categories dated 3 days apart, and Case 7 for "Test Member 0023" with different categories
4  Check Repeat_Caller_Origin_Case__c on every loaded case and on Case 1
5  Check for errors or governor limit messages in the load result

Expected
Case 1, Case 2 and Case 3 are flagged. Case 4 is not flagged.
For Member 0022, the first case is flagged and the second is not.
Case 7 is not flagged and does not affect the other members.
Each case flags only its immediately previous matching case. The load finishes without errors.

---

Test Case Title: SF-10503.18 — Positive (FR-8, AC-8, TS-9): Credit stays with the Created By user after the owner changes or the case is transferred

Test Steps
1  Login to the QA sandbox as Teammate A and create Case 1 for "Test Member 0024": Origin = Phone, Platform = Classic, categories A and B
2  Change the owner of Case 1 to Teammate B, or transfer the case to a queue
3  Login as Teammate C and create Case 2 for the same member 2 days later with the same Origin, Platform and categories
4  Open Case 1 and check Repeat_Caller_Origin_Case__c and the origin agent lookup
5  Change the owner of Case 1 again and check the origin agent lookup

Expected
Repeat_Caller_Origin_Case__c is checked on Case 1.
The origin agent lookup on Case 1 equals Teammate A (Created By), not the current owner and not Teammate C.
The origin agent does not change when the owner changes again.

---

Test Case Title: SF-10503.19 — Positive (FR-8, AC-8): Chat original is credited to the handling agent

Test Steps
1  Login as Teammate A and create Case 1 for "Test Member 0025" with Origin = Chat, Platform = Classic, categories A and B (or confirm the Chat case in the QA sandbox is created under the agent's own user)
2  Login as Teammate B and create Case 2 for the same member 3 days later with Origin = Phone, same Platform and categories
3  Check Created By and the origin agent lookup on Case 1

Expected
The origin agent lookup on Case 1 equals Created By of Case 1.
The credit is not given to Teammate B, who created the follow-up case.

---

Test Case Title: SF-10503.20 — Negative (FR-2, AC-2, TS-10): Case with no ContactId is neither flagged nor used to flag

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0026" with Origin = Phone, Platform = Classic, categories A and B
3  Create Case 2 with no Contact (ContactId blank), Origin = Phone, Platform = Classic, categories A and B, 2 days later. If the system requires a Contact, record the error message and use a data load if allowed
4  Check Repeat_Caller_Origin_Case__c on Case 1 and Case 2
5  Create Case 3 with no Contact and Case 4 with no Contact, same categories, 1 day apart, and check both

Expected
Case 1 is not flagged by Case 2.
Case 2, Case 3 and Case 4 are not flagged, and none of them flags another case.
The cases without a Contact are saved or rejected according to existing behavior, without a new error caused by this logic.

---

Test Case Title: SF-10503.21 — Negative (FR-2, AC-2, TS-10): Case with a blank Primary or Secondary Category is neither flagged nor used to flag

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Create Case 1 for "Test Member 0027" with Origin = Phone, Platform = Classic, categories A and B
3  Try to create Case 2 for the same member 2 days later with a blank Secondary Category. Record any validation message. If the system blocks it, use a data load or script to insert it if the developer allows
4  Repeat with a blank Primary Category (Case 3, same member)
5  Check Repeat_Caller_Origin_Case__c on Case 1, Case 2 and Case 3

Expected
Case 1 is not flagged by Case 2 or Case 3.
Case 2 and Case 3 are not flagged and do not flag another case.
If the system prevents blank categories, the existing validation message is shown and no flag is set.

---

Test Case Title: SF-10503.22 — Negative (FR-2, AC-2, TS-10): Email and Web origin cases are neither flagged nor used to flag

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0028" with Origin = Email, Platform = Classic, categories A and B
3  Create Case 2 for the same member 2 days later with Origin = Phone, Platform = Classic and the same categories
4  Check Repeat_Caller_Origin_Case__c on Case 1 and Case 2
5  Create Case 3 for "Test Member 0029" with Origin = Phone, then Case 4 for the same member 2 days later with Origin = Web, same categories
6  Check both cases

Expected
Case 1 (Email) is not flagged by Case 2.
Case 3 (Phone) is not flagged by Case 4 (Web).
Cases with Origin Email or Web are never flagged and never flag an earlier case.

---

Test Case Title: SF-10503.23 — Negative (FR-2, AC-2, TS-10): Case on a platform other than Classic, v5 or Complink is neither flagged nor used to flag

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0030" with Origin = Phone, Platform = a value other than Classic, v5 and Complink (if available in the QA sandbox), categories A and B
3  Create Case 2 for the same member 2 days later with Origin = Phone, Platform = Classic and the same categories
4  Check Repeat_Caller_Origin_Case__c on both cases
5  Reverse the order for "Test Member 0031": first case Platform = Classic, follow-up Platform = other value

Expected
In both pairs, neither case is flagged.
Out-of-scope platform cases do not flag an in-scope case and are not flagged.

---

Test Case Title: SF-10503.24 — Positive (FR-9, AC-9, TS-14): Team lead and next level are derived from the origin agent's Manager and the Manager's Manager

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Check the Manager of Teammate A (Manager = Team Lead T) and the Manager of Team Lead T (Manager = Manager M) on the User records
3  As Teammate A, create Case 1 and a matching Case 2 so Case 1 is flagged
4  Open the Repeat Contact report (or the Case record) and view the team lead and next level fields for Case 1
5  Change the Manager of Teammate A to a different user and check Case 1 again
6  Record whether past repeats follow the current manager or stay with the manager at the time (Q-6)

Expected
The team lead on Case 1 equals Teammate A's Manager, and the next level equals the Manager's Manager. Both are available for reporting and grouping.
After the Manager change, the result matches the confirmed rule (Q-6).

---

Test Case Title: SF-10503.25 — Functional (FR-10, AC-10): The earlier case shows as flagged without a scheduled job delay

Test Steps
1  Login to the QA sandbox as Teammate A and create Case 1 for "Test Member 0032" with Origin = Phone, Platform = Classic, categories A and B
2  Create Case 2 for the same member 2 days later and note the time of save
3  Immediately open Case 1 and the Repeat Contact report or dashboard and refresh
4  Record the time the flag appears on Case 1 and in the report
5  Confirm that no scheduled or batch job was run between step 2 and step 3

Expected
Repeat_Caller_Origin_Case__c is checked on Case 1 immediately after Case 2 is saved.
The report or dashboard shows Case 1 as flagged on refresh, with no scheduled job.
The observed latency is recorded and compared with the latency target when it is defined (OPEN).

---

Test Case Title: SF-10503.26 — Functional (FR-11, AC-11, TS-15): Backfill sets the flag and origin agent for cases created from 11/1/2026 and matches the live logic

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Load a test data set with in-scope cases for several members dated from 11/1/2026 through the test date, including pairs within 7 days, pairs beyond 7 days, a three-case chain, a Phone and Chat pair, and out-of-scope cases (Email, no Contact, other platform)
3  Make sure Repeat_Caller_Origin_Case__c and the origin agent are empty on the loaded cases
4  Run the backfill
5  Check Repeat_Caller_Origin_Case__c and the origin agent lookup on all loaded cases
6  Load the same scenarios as new cases using the live logic (a separate member set) and compare the results with the backfill results

Expected
Backfilled cases have Repeat_Caller_Origin_Case__c and the origin agent set according to the same rules as FR-3 to FR-8.
Out-of-scope cases are not flagged.
Backfill results equal the live logic results for the same scenarios.
Cases created after the go-live date are handled only by the live logic.

---

Test Case Title: SF-10503.27 — Boundary (FR-11, AC-11): Cases before 11/1/2026 and the backfill end point

Test Steps
1  Login to the QA sandbox as a System Administrator
2  Load Case 1 for "Test Member 0033" dated 10/30/2026 and a matching Case 2 dated 11/2/2026 (same Origin, Platform and categories)
3  Load Case 3 and Case 4 for "Test Member 0034" both dated 10/25/2026 and 10/27/2026
4  Load Case 5 for "Test Member 0035" dated on the go-live date and a matching Case 6 dated the day after the backfill is run
5  Run the backfill
6  Check Repeat_Caller_Origin_Case__c on all loaded cases

Expected
Case 3 and Case 4 (both before 11/1/2026) are not set by the backfill.
Case 1 follows the confirmed rule for a case before 11/1/2026 followed by a case on or after it (Q-12). The observed result is recorded.
Case 5 and Case 6 show no gap between the backfill and the live logic: Case 5 is flagged once Case 6 is created, by either the backfill or the live logic.

---

Test Case Title: SF-10503.28 — Positive (FR-12, AC-12, TS-13): A teammate sees only cases where they are the origin agent

Test Steps
1  Login to the QA sandbox as a System Administrator and prepare flagged original cases credited to Teammate A (3 cases) and Teammate B (2 cases)
2  Login as Teammate A and open the dynamic dashboard
3  Note the count and the list of cases shown
4  Login as Teammate B and open the same dashboard
5  Note the count and the list

Expected
Teammate A sees only their 3 cases, and the count shows 3.
Teammate B sees only their 2 cases, and the count shows 2.
No teammate sees another teammate's originals.

---

Test Case Title: SF-10503.29 — Data integrity (FR-12, AC-12): Dashboard count shows originals that led to a repeat, counted once each

Test Steps
1  Login to the QA sandbox as a System Administrator
2  As Teammate A, create Case 1 for "Test Member 0036" and Cases 2, 3 and 4 for the same member and categories, each 1 day apart
3  Open the dashboard as Teammate A and note the count and the list
4  Compare with the Repeat Contact report filtered on Teammate A as origin agent

Expected
Cases 1, 2 and 3 are listed once each (3 originals that led to a repeat). Case 4 is not listed.
The dashboard count equals the number of flagged cases in the list and in the report.
(If the Product Owner decides the count should include every repeat case, Q-2, update this expected result.)

---

Test Case Title: SF-10503.30 — Positive (FR-9, FR-13, AC-9, AC-13, TS-14): Team lead, supervisor and manager views are grouped by team lead and limited to their own level

Test Steps
1  Login to the QA sandbox as a System Administrator and prepare flagged originals for Teammates A and B (Team Lead T1) and Teammates C and D (Team Lead T2), with T1 and T2 reporting to Manager M
2  Login as Team Lead T1 and open the dashboard
3  Login as Manager M and open the dashboard
4  Login as a supervisor or manager from a different hierarchy and open the dashboard
5  Compare the grouping and counts with the User manager chain

Expected
T1 sees only their own level: results for their teammates.
M sees results grouped by team lead (T1 and T2) at the manager level.
The user from a different hierarchy sees none of these results.
Groupings match the User Manager and Manager's Manager chain.

---

Test Case Title: SF-10503.31 — Regression (FR-14, AC-14): Salesforce flagged counts agree with the Databricks logic for a sample period

Test Steps
1  Prepare a sample period of de-identified or test data loaded in the QA sandbox and in Databricks (or the Databricks logic run on the same data)
2  Run the backfill or live logic so the flags are set in the QA sandbox
3  Run the Repeat Contact report for the sample period and note the flagged count per origin agent
4  Run the Databricks logic for the same data and rules and note the count per agent
5  List every difference and its cause, including the status exclusions that the Databricks logic applies and the Transfer exclusions (Q-5), and the Duplicate__c same-day rule (Q-13)

Expected
The flagged counts agree, or every difference is explained and documented.
Differences caused by status are expected, because Salesforce has no dependency on status (FR-15).

---

Test Case Title: SF-10503.32 — Functional (FR-15, AC-15, TS-11): A follow-up case created with status Cancelled or Void still flags the earlier case

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0037": Origin = Phone, Platform = Classic, categories A and B
3  Create Case 2 for the same member 2 days later with the same Origin, Platform and categories and Status = Cancelled
4  Check Repeat_Caller_Origin_Case__c on Case 1
5  Repeat with "Test Member 0038" and Case 2 Status = Void
6  Repeat with "Test Member 0039" and Case 2 Status = Duplicate, then "Test Member 0040" with Status = Merged (if the status can be set at creation)

Expected
In each run, Case 1 is flagged, because status is not a filter.
Case 2 is not flagged.

---

Test Case Title: SF-10503.33 — Functional (FR-15, AC-15): A case in Cancelled, Void, Duplicate or Merged status can be flagged as an original

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0041" with Status = Cancelled (or close and cancel it), Origin = Phone, Platform = Classic, categories A and B
3  Create Case 2 for the same member 2 days later with the same Origin, Platform and categories and a standard open status
4  Check Repeat_Caller_Origin_Case__c on Case 1 and the origin agent lookup
5  Repeat with an original in status Void, Duplicate and Merged for separate members

Expected
Case 1 is flagged and the origin agent is set in each run.
A case in any status is evaluated like any other case.

---

Test Case Title: SF-10503.34 — Functional (FR-15, AC-15, TS-12): A later status change does not set or clear the flag

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 and a matching Case 2 for "Test Member 0042" so Case 1 is flagged
3  Change the status of Case 1 to Cancelled and check Repeat_Caller_Origin_Case__c
4  Change the status of Case 2 to Cancelled, then Void, Duplicate and Merged in turn, and check Case 1 each time
5  Create Case 3 and Case 4 for "Test Member 0043" with matching data but Case 3 in a standard status and Case 4 not matching. Change the status of Case 3 to Cancelled, Void, Duplicate and Merged in turn, and check the flag on Case 3 and on any earlier case
6  Change the Primary or Secondary Category on a flagged case and check the flag (Q-4)

Expected
Case 1 keeps its flag after any status change on Case 1 or Case 2.
A status change never sets a flag on an unflagged case and never clears a flag on a flagged one.
The result of the category change is recorded and compared with the confirmed rule (Q-4).

---

Test Case Title: SF-10503.35 — Regression (FR-7, FR-15, AC-7, AC-15, TS-7, TS-12): Third matching case is created after the second case is closed (SF-10579)

Test Steps
1  Login to the QA sandbox as a teammate
2  Create Case 1 for "Test Member 0044": Origin = Phone, Platform = Classic, categories A and B
3  Create Case 2 for the same member 2 days later with the same Origin, Platform and categories
4  Close Case 2 (use a closed status)
5  Create Case 3 for the same member 2 days after Case 2 with the same Origin, Platform and categories
6  Check Repeat_Caller_Origin_Case__c on Case 1, Case 2 and Case 3
7  Repeat with Case 2 set to Cancelled instead of a closed status

Expected
Case 1 is flagged. Case 2 is flagged when Case 3 is created, even though Case 2 is closed. Case 3 is not flagged.
This confirms the behavior reported in SF-10579 no longer occurs.

---

Test Case Title: SF-10503.36 — Regression (TS-16, FR-6, AC-6): Repeat_Caller__c values and the Call Insights display are unchanged after deployment

Test Steps
1  Obtain the baseline: Repeat_Caller__c values and the Call Insights call pop display for a set of test cases from before the deployment (or a control sandbox without the change)
2  Login to the QA sandbox as a teammate with Call Insights access
3  Create cases that meet the 72-hour IVR repeat rule, and cases that do not, for test members (for example "Test Member 0045" and "Test Member 0046")
4  Check Repeat_Caller__c on each case
5  Open the call pop or Call Insights view for these cases and compare it with the baseline
6  Create matching follow-up cases so that Repeat_Caller_Origin_Case__c is set on some of them, and recheck Repeat_Caller__c and Call Insights

Expected
Repeat_Caller__c values are the same as in the baseline.
The Call Insights display is unchanged and shows no value from Repeat_Caller_Origin_Case__c.
Setting Repeat_Caller_Origin_Case__c does not change Repeat_Caller__c.
