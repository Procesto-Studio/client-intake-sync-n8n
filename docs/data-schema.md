# Data tables

All columns are strings unless noted. Create the columns with these exact names.

## Briefs (workflow 01)

| Column | Type | Filled by |
| --- | --- | --- |
| submission_id | string | Tally |
| submitted_at | date | Tally |
| lang | string | Tally hidden field (`uk` / `en` / `pl`) |
| name, email, company, industry | string | Tally |
| main_task, tools | string | Tally |
| consent | boolean | Tally |
| status | string | Workflow: `new` → `ready_for_call` / `needs_review` → `call_booked` |
| ai_summary | string | Google Gemini |
| call_time | string | Cal.com |

Records are matched by `email`, so a second brief or a booking from the same client updates the same row.

## Error log (workflow 02)

| Column | Type |
| --- | --- |
| occurred_at | date |
| workflow_id, workflow_name | string |
| error_node, error_message | string |
| execution_url | string |
| alerted | boolean |
