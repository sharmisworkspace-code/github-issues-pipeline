# GitHub Issues Incremental Data Pipeline

An end-to-end incremental data pipeline: GitHub REST API → Databricks (raw → clean) → Snowflake (curated), orchestrated by a Databricks Job. An AI layer (Snowflake Cortex + an AI agent) is planned next.

![Architecture](https://github.com/sharmisworkspace-code/github-issues-pipeline/blob/main/architecture.png?raw=true)

## Tech stack
- Source: GitHub Issues REST API
- Processing and orchestration: Databricks (PySpark, Delta Lake, Jobs)
- Warehouse: Snowflake
- Security: Databricks secret scopes (no credentials in code)

## Pipeline steps
| Step | Notebook | What it does |
|---|---|---|
| 1. Ingest | `02_ingest_raw` | Pulls issues from the API in pages, using a watermark table so each run fetches only new or updated issues. Saves raw JSON files to a Databricks Volume. |
| 2. Clean | `03_clean` | Flattens the JSON, keeps the latest version of each issue, and upserts into a Delta table with MERGE. |
| 3. Quality checks | `03b_quality_checks` | Checks row count, duplicate IDs, null IDs and titles, and date validity. Fails the job if any check fails. |
| 4. Load | `04_load_snowflake` | Stages the clean data and merges it into `GITHUB_PIPELINE.CURATED.ISSUES` in Snowflake. |

## Key design points
- Incremental loading with a watermark (no full reloads)
- Idempotent upserts with MERGE (reruns create no duplicates)
- Quality gate before load (bad data never reaches Snowflake)
- Snowflake credentials stored in a Databricks secret scope

## How to run
1. Create a Databricks workspace and a Snowflake account.
2. Create the schema and volume in Databricks and the database, schema and table in Snowflake.
3. Store the Snowflake user and password in a secret scope named `snowflake`.
4. Create a Databricks Job with the 4 notebooks in order: `02_ingest_raw` → `03_clean` → `03b_quality_checks` → `04_load_snowflake`.
5. Run the job.

## Roadmap
- Snowflake Cortex enrichment (summary, category, sentiment per issue)
- Natural-language querying over the curated table
- AI agent that queries Snowflake, checks job status, and runs quality checks
