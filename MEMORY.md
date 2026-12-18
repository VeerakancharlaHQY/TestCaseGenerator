# MEMORY.md — Sprint Test Case Agent

Read this at the start of every session. At the end of a run that changes something, add to the run log and update any item that is now wrong. Keep entries short and factual. No member data, secrets or production record links.

## Decisions

- 2026-11-13: The agent is sprint-agnostic and reusable for every sprint. The teammate names the sprint in each request.
- 2026-11-13: Sprint data lives under `sprints/<Sprint name>/`, with one `SF-####/` folder per feature (`feature.md` + `test-cases.md`) and a `QA-Features-Index.md` per sprint.
- 2026-11-13: Test case format comes from `.claude/skills/salesforce-test-cases/SKILL.md`, which the teammate supplies. The agent does not generate test cases until that file is filled in.
- 2026-11-13: 2026 Sprint 13 was already pulled on 11/2/2026 in `../2026 Sprint 13/` (35 features, 756 test cases). It is not repeated or copied here. This agent starts with no sprint data.

## Aha! facts (confirm on first run, then record here)

- Source report: "QA Feature list" (link in [config/aha-source.md](config/aha-source.md)).
- Release naming pattern: `YYYY Sprint N (M/D/YYYY - M/D/YYYY)`. Aha! may show the dates without leading zeros.
- Known release references: 2026 Sprint 13 = `SF-R-379`, 2026 Sprint 14 = `SF-R-380` (11/23/2026 - 12/11/2026). Other sprints: look up with `search_records` (`record_type: release`), record the reference here.
- Confirmed 2026-11-23: the **QA** custom field key is `features_custom_field_7172286814379468494`. In the report it is a single user name string (blank when empty). Workspace id for report tools is `SF`.
- Confirmed 2026-11-23: **No QA** is a **tag**, shown in the report's tag column (for example `No QA`, `No QA, No UAT`, `No Deployable Code,No QA`). Match it as a substring.
- Confirmed 2026-11-23: the connector reads the "QA Feature list" report directly. `get_report_data` with report id `7633856730756968956` returned all 47 features of Sprint 14 in one call (read-only). The report's stored filters are not applied by the connector, so the rows are every feature in the release. Column order: team board status, release name, reference, name, Aha! status, QA, QA estimate, tags, PO, BA, status start date, assignee (dev owner), points, estimate, type, target sprints, deploy method, POD.
- The report's first column and "Aha! status" column can disagree with a direct `read_records` read (SF-10330, SF-7762 in Sprint 14). Treat the `read_records` workflow status as the one to record, and flag the difference.
- Do not use `manage_report` to list features: it creates a saved report in Aha!, which is a write.

## Sprint run log

| Date | Sprint | Action | Features | Notes |
|---|---|---|---|---|
| 2026-11-13 | — | Agent scaffold created | 0 | No Aha! pull, no test cases generated |
| 2026-11-13 | 2026 Sprint 13 (SF-R-379) | Single-feature pull and test cases: SF-10058 | 1 | 26 cases from Requirements. Index covers this one feature only, not the full sprint. A separate earlier copy exists in `../2026 Sprint 13/SF-10058/` and was not touched. |
| 2026-11-23 | 2026 Sprint 14 (SF-R-380) | Full sprint pull (no test cases) | 28 in scope of 47 | 19 excluded (14 No QA + QA empty, 4 No QA with a QA owner, 1 QA empty). 23 features have Requirements, 5 are Description-only (SF-10330, SF-10382, SF-10454, SF-10474, SF-10476). QA owners: Veera Kancharla 12, Gopala Krishna Tadi 6, Pooja Krishna 4, Lucia Pomoli 3, Hemanth Kumar 3. Four features have placeholder or thin requirements (SF-7762, SF-8984, SF-8985, SF-10305), and SF-10301 and SF-10382 are thin. Flags are in the sprint index. Test cases not generated. |
| 2026-11-23 | 2026 Sprint 14 (SF-R-380) | Test case generation (all in sprint) | 23 of 28 | 593 cases (541 Requirements, 52 Description). 8 parallel subagents, no Salesforce or Aha! connector use, QA sandbox wording, synthetic data. Case counts per feature are in the sprint index. Held for a teammate decision on source: SF-7762, SF-8984, SF-8985 (placeholder requirements), SF-10305 (placeholder, conflicting group structure), SF-10382 (one-line Description). Sandbox name verification not yet run. |
| 2026-12-15 | 2026 Sprint 15 (SF-R-381) | Full sprint pull plus test cases, scoped to Functional Requirements, Acceptance Criteria and Testing Strategy only | 7 of 9 in scope have cases | 245 cases: SF-10073 87, SF-10096 29, SF-10105 31, SF-10176 15, SF-10265 34 (added at teammate request, not in report), SF-10503 36, SF-9989 13. SF-10484 not pulled (Aha! read rejected at permission prompt). SF-9501 has no testable sections (feature.md only). Excluded: SF-10573 (No QA). One agent per feature, 8 agents. Index and flags in the sprint index. |

## Lessons learned

- Aha! `read_records` on a feature ID with `include: requirement, comment, release` returns requirements, comments and release in one call. A feature can be read directly by ID without the report.
- In Aha! the **QA** field is a custom field (array of users) named `QA`. "No QA" is a tag (confirmed 2026-11-23).
- Detailed `read_records` on a feature can return 20K to 200K characters (SF-10073, SF-10096 requirements are about 190K to 206K). For a full-sprint pull, split the in-scope features across parallel subagents (4 each worked), give each the full feature table in the brief (a placeholder left in the first brief wasted a run), and read one feature per call. Large results save to disk. Python is not installed on this machine; use node or jq to extract.
- For test case generation, 8 subagents (1 feature for each of the two 190K+ character features, 2 to 7 for the rest) finished a 23-feature sprint in about 7 minutes. Brief each agent with the skill path, the SF-10058 sample as format reference, the source rule, the no-connector rule, and per-feature conflicts already known from the pull. Agents may read the file as pulled; whitespace-compress very large files first. Verify afterwards with `grep -c "^Test Case Title:"` and a continuous-numbering check.
- Subagent summaries of Aha! comments can be wrong (SF-10176 11/2 comment). Check any claim that goes into the index against the `feature.md` before recording it.
- Subagents that call Aha! MCP tools can stall on permission prompts that only the teammate can approve. Tell the teammate which agents are waiting.
- Masking checks that worked: grep the feature files for `force.com`, `my.salesforce`, 15/18-character record IDs starting `00`, `token=`, emails and SSN patterns. Shared business mailboxes and public Salesforce Help links are expected hits. Aha! attachment URLs carry download tokens and must not be stored.
- Sandbox object names can carry a managed-package prefix. Article Feedback is `afl__afl_Article_Feedback__c` with `afl__Feedback_Status__c` (New / Assigned / In Progress / Closed). Aha! requirements may omit the `afl__` prefix. Find objects with `soqlQuery` on `EntityDefinition` when `getObjectSchema` rejects a guessed name.
- Sandbox field descriptions can show what the developer built (SF-10058 field description names the flow). Compare against the requirement and flag differences.

## Open items

- [x] Teammate added `.claude/skills/salesforce-test-cases/SKILL.md` content. Note its intro still says it is scoped to a `2026 Sprint 10` folder; the agent uses `sprints/<Sprint name>/` instead.
- [x] How "No QA" is stored (tag) and whether the QA report can be read by the connector (yes). Confirmed 2026-11-23.
- [ ] Sprint 14: teammate decisions needed before test cases for SF-7762, SF-8984, SF-8985 (placeholder requirements), SF-10305 (placeholder, conflicting group structure) and SF-10382 (one-line Description). Also confirm Sprint 14 scope for SF-10435, and confirm the exclusion of SF-9648, SF-10356, SF-10387, SF-10420 (QA owner set, No QA tag) and SF-9664 (QA empty, no tag).
- [ ] Sprint 14: run a read-only sandbox check of field, object, flow, queue, profile and permission set names listed under Assumptions in each `test-cases.md`, then update the cases. Not done yet.
- [ ] Sprint 14: SF-10210 has three extra cases beyond the acceptance criteria (.9, .20, .21, marked in the file). Teammate to keep or delete.
- [ ] Sprint 14: SF-9046 and SF-9047 have identical requirements and near-identical cases. Ask the PO whether one is a duplicate.
- [ ] Sprint 14: SF-10176 flag. An 11/2 comment saying solution review is completed was reported during the pull but is not in `feature.md` (only a 2026-09-23 comment). Check Aha! directly.
- [ ] Sprint 14: teammate to say whether shared business mailboxes (SF-10073, SF-10096, SF-10183), the specialist line in SF-10210-1 and survey configuration identifiers (SF-10476) should be masked.
- [ ] Sprint 15: SF-10484 needs the teammate to approve the Aha! read or paste Requirements. SF-9501 needs a decision (source for cases, fallback from requirement descriptions, or no cases). SF-10176 case .9 to be updated after the 2026-12-16 decision on the "all" Product mapping. Sandbox name verification not run. Sprint 14 SF-10073, SF-10096, SF-10105, SF-10176 cases are superseded in Sprint 15 by narrower sets.
- [ ] Aha! "Dev owner" in each feature.md is the assignee. The separate Developer field differs on SF-9046, SF-9047, SF-10301, SF-10305, SF-10435. SF-10105 has no assignee.
