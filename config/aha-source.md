# Aha! Source and Pull Procedure

## Source report

- Report: "QA Feature list" (custom pivot bookmark)
- Link: https://healthequity.aha.io/bookmarks/custom_pivots/7028343767238969568/7633856730756968956
- Workspace key prefix: `SF` (features `SF-####`, releases `SF-R-###`)

The link needs a signed-in Aha! session. The agent uses the Aha! connector, not the link. If the connector cannot read the pivot, list the release's features instead (steps below) and record that in [../MEMORY.md](../MEMORY.md).

## Inputs the teammate gives

- **Sprint name**, for example `2026 Sprint 14`. The full Aha! release name has dates, for example `2026 Sprint 13 (11/2/2026 - 11/20/2026)`.

If the sprint name matches more than one release, list the matches and ask which one.

## Pull steps

1. **Find the release.** `search_records` with `record_type: release` and the sprint name. Confirm the full name and note the reference (for example `SF-R-379`). Stop and ask if there is no match.
2. **List the release's features.** `read_records` for the release with the features included, or `manage_report` / `get_report_columns_and_filters` if a filtered list is easier. Capture reference, name, Aha! status, POD, QA owner, tags.
3. **Apply the scope rules** in [../CLAUDE.md](../CLAUDE.md): QA field filled in, not tagged No QA. Keep a list of excluded features and the reason for each.
4. **Fetch each in-scope feature in detail.** `read_records` with `fields: detailed` and requirements included. Capture the description, each requirement (name and body, with its Aha! reference), and comments that change the scope. Use `text_field_format: markdown`.
5. **Mask data** per the Data handling rules before writing anything.
6. **Write files** under `sprints/<Sprint name>/`:
   - `SF-####/feature.md` from [../templates/feature.md](../templates/feature.md)
   - `QA-Features-Index.md` from [../templates/QA-Features-Index.md](../templates/QA-Features-Index.md)
   Look at existing files before overwriting (see Conventions in CLAUDE.md).
7. **Report** the counts: features in the report, in scope, excluded, with requirements, description-only. Name any feature with missing data (no QA owner name, no requirements and no description).
8. **Update** the run log in [../MEMORY.md](../MEMORY.md).

## Things to confirm on the first live run

- The API key of the **QA** custom field and the form of the QA owner value (single name, several names, user object).
- Whether **No QA** is a tag or a custom field value.
- Whether requirements come back with the feature or need a separate read.

Record the answers in MEMORY.md so later runs skip this.
