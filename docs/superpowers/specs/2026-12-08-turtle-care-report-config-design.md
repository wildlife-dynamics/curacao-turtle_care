# Turtles Under Care: per-facility report and config cleanup

Status: agreed with the user on 2026-12-08. Nothing is built yet; it will be built together with Nests Due Hatching and Turtle Monitoring on ext-curacao 0.0.13.
The current rjsf is in `.claude/tc-rjsf.json`; this branch is unchanged (b48dbd7, version 4.2.0, ext-curacao 0.0.9).

## Decisions

### Word report
- **Turtles Under Care table on its own page:** a page break before the "Turtles Under Care" heading in `resources/templates/turtle_care_template.docx`.
- **The grouper applies to the report, as in Nests Due Hatching:**
  - One report per group, file `{safe(group)}_turtle_care_report.docx`, e.g. `Sea_Aquarium_turtle_care_report.docx`, with the group name under the title.
  - With no grouper, a single `turtle_care_report.docx` with no subtitle.
  - Each report uses its own group's Key Statistics (Total Turtles Under Care, Turtles with FP) and table.
  - The report task needs to change in ext-curacao 0.0.13: render per group, unique file names.
- Days in care is worked out from the run date, not from Time Range "Until". Until is only used for the fetch range. This is an ext-curacao 0.0.13 change in `extract_turtle_care_fields`.

### Config form
- **One state filter, not two.** Drop the separate `state_filter` task: a `filter_row_values` step on `state` with no section title, default "active".
  - Show `get_events`' Event State as a visible field in Fetch Turtle Care Events, defaulting to active. It filters during the fetch.
  - Choices: active, resolved, the same as the dropped filter.
- **Groupers:**
  - **Keep the default grouper, Disposition Location** (as `disposition_location` once the typo is fixed). The user overruled my suggestion to remove it. Unlike Nests Due Hatching, Turtle Care opens split by facility.
  - **Keep Turtle Number** as a grouper choice. The user overruled my suggestion to remove it.
- **Fix the `dispositon_location` typo:**
  - ER's own field is spelled `dispositon_location` (sic). Keep reading that key, but name the dataframe column `disposition_location` in `extract_turtle_care_fields` (ext-curacao 0.0.13).
  - Update every reference in `spec.yaml`: the grouper's const, the under-care filter column, the table column lists and the rename maps. Update `param.yaml` too.
  - Known cost, accepted by the user: desktop configs saved with the old grouper value `dispositon_location` won't match any more.

### Version
- Move from ext-curacao 0.0.9 to 0.0.13, with the other two workflows.

## To build
- **ext-curacao 0.0.13:**
  - the per-group report task
  - Days in care from the run date
  - the `disposition_location` column name
- **`spec.yaml`:**
  - drop `state_filter`; process the events from `all_events` directly
  - Event State visible with default active
  - default grouper Disposition Location (`disposition_location`)
  - Disposition Location / Turtle Number choices
  - rename the typo references
  - wire the report per group: `groupbykey` and `mapvalues`
  - pin ext-curacao 0.0.13
- **Template:** the page break, and the group-name subtitle (`{%p if group_name %}`).
- **Compile:** recompile with `bash dev/recompile.sh --update` (never `--clobber` alone).
- **Check:** run with and without a grouper.
- **Commit:**
  - Branch: rename this worktree's branch from `claude/nesting-report-updates-c199d1` to `zak/...` before pushing.
  - No Claude attribution, explicit `git add` paths, never `.claude/`.

## Build notes (2026-12-08)
- Built on ext-curacao 0.0.14, which only adds the map zoom fix; Turtle Care has no map.
- The FP count runs on an empty group and gives 0. Skipping it (Sea Aquarium had no FP turtles) left that group short of report inputs, and its report failed.
