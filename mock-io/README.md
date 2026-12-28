# Mock-IO data

Synthetic example returns for the IO tasks, used by the `mock_io` test cases in
`test-cases.yaml` (see `.github/workflows/test.yml`, which points the
`WT_TASK_MOCK_IO__…` environment variables at these files).

They have the same columns and types as the real Curaçao EarthRanger events, and the
choice fields (species, location, disposition, …) use the same option values, but every ID,
name, note, tag, date, number and location is made up. Locations are random points
around each location, not real turtle positions.

| File | Mocks |
|---|---|
| `get-events.example-return.parquet` | `ecoscope.platform.tasks.io.get_events` |
| `process-events-details.example-return.parquet` | `ecoscope.platform.tasks.io.process_events_details` |

The multi-select `abnormalities` field is stored as comma-joined text: parquet would hand it
back as an array, which `extract_turtle_care_fields` doesn't join (EarthRanger itself returns a
list, which it does).
