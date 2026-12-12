# Data Ingestion and Orchestration

Owner: Rana Ezzat (Data Ingestion and Orchestration)

This document describes how data enters the platform and how the processing stages run
automatically, in order, as one Databricks Job.

## 1. Architecture

```mermaid
flowchart TD
    S["Sources<br/>ArabJobs · AI Jobs 2025-26<br/>Google Form survey · Synthetic 1000"]
    L["Landing zone<br/>/Volumes/dbw_labor_market/labor_market/raw_files/landing/"]
    R["Raw zone<br/>/Volumes/dbw_labor_market/labor_market/raw_files/"]
    A["Archive<br/>raw_files/archive/"]
    LOG[("ingestion_log<br/>(Delta)")]
    SV[("Silver<br/>silver_jobs · silver_talent")]
    G["Gold<br/>6 CSVs in gold_exports/ALL_GOLD_CLEAN"]
    GT[("Gold tables<br/>default.gold_*")]
    W[("Star schema<br/>labor_market: 4 dims · 5 facts · data_quality_log")]
    D["Streamlit dashboard<br/>dashboard/data/*.csv"]

    S --> L
    L -->|"Task 1: ingest_raw"| R
    L -.->|"old versions / duplicates"| A
    L -.-> LOG
    R -->|"Task 2: processing"| SV
    SV --> G
    G -->|"Task 3: publish_gold"| GT
    GT -->|"Task 4: star_schema"| W
    W -->|"CSV export (manual)"| D
```

All tables are Delta tables in Unity Catalog (`dbw_labor_market`). Raw files are stored in the
Unity Catalog managed Volume `raw_files`.

## 2. Databricks Job: `labor_market_pipeline`

| # | Task | Notebook | Depends on | Owner of the logic | Output |
|---|---|---|---|---|---|
| 1 | `ingest_raw` | `notebooks/01_ingest_raw.ipynb` | — | Rana | Validated raw files + `labor_market.ingestion_log` |
| 2 | `processing` | `notebooks/02_processing.ipynb` | `ingest_raw` | Menna | `silver_*`, intermediate `gold_*` Delta tables, 6 final Gold CSVs |
| 3 | `publish_gold` | `notebooks/03_publish_gold.ipynb` | `processing` | Rana | 6 Delta tables in `dbw_labor_market.default` |
| 4 | `star_schema` | `notebooks/04_star_schema.ipynb` | `publish_gold` | Yasmeen | 10 Delta tables in `dbw_labor_market.labor_market` |

Job settings:

- **Compute:** Serverless.
- **Dependencies:** each task runs only if the previous one succeeded (`All succeeded`). A failure
  stops the pipeline, so incomplete data never reaches the next stage.
- **Max concurrent runs = 1:** two runs never overwrite the same tables at the same time; a second
  run waits in the queue.
- **Retries:** `ingest_raw` has no automatic retry because it moves files. The other tasks only
  overwrite tables, so a retry is safe.
- **Parameter:** `ingest_raw` receives `run_id = {{job.run_id}}`, so every log row links to a
  run in the Runs tab.
- **Recovery:** after fixing a failed task, *Repair run* re-runs only the failed task and the
  tasks after it.

The job definition is exported in `pipeline/` (see that folder).

## 3. Ingestion design (`01_ingest_raw`)

### Ingestion contract

Only the four files that the processing stage reads are part of the contract. For each file the
notebook checks the columns that processing actually uses.

| File | Required columns (checked) |
|---|---|
| `ArabJobs .csv` | job_title, location, country, job_category, description, salary_usd |
| `ai_jobs_market_2025_2026.csv` | job_title, city, country, job_category, required_skills, annual_salary_usd |
| `synthetic_survey_responses_1000.csv` | respondent_id … biggest_challenges (13 columns) |
| `skills_survey_responses (1).xlsx` | the 12 survey questions |

The other 17 files in the raw zone (LinkedIn and O\*NET) were collected and evaluated but are
not used by the analysis (see `docs/data_quality_report.md`), so they are not part of the contract.

### Steps for each file

1. **Validate:** the file exists, has an allowed type (`.csv` / `.xlsx`), is not empty, has a readable
   header, and contains the required columns.
2. **Deduplicate:** compute an MD5 checksum of the content and compare it with the checksums
   already registered in `ingestion_log`.
3. **Load:** a new version in `landing/` is copied into the raw zone (where processing reads). The
   previous version is first backed up in `archive/<timestamp>/`.
4. **Log:** one row per file per run is appended to `ingestion_log`.
5. **Fail fast:** if any file fails validation, the task raises an error and the downstream tasks do not run.

### Status values

| Status | Meaning |
|---|---|
| `BASELINE` | First registration of a file that was already in the raw zone (no copy) |
| `UNCHANGED` | No new file in `landing/`; the raw file is valid and already registered |
| `INGESTED` | A new version from `landing/` replaced the raw file; old version archived |
| `SKIPPED_DUPLICATE` | A file with the same content was uploaded again; moved to `archive/duplicates/` |
| `FAILED` | Missing, empty, wrong type or missing columns; the job stops |

### `ingestion_log` schema

`run_id, file_name, status, detail, md5, size_bytes, archive_path, ingested_at`

### Idempotency

- `ingestion_log` is the only table written with `append` (it is the run history).
- Every other table in the pipeline is written with `overwrite`, so re-running the job does not
  duplicate rows.

## 4. How to run

- **Manual:** Jobs & Pipelines → `labor_market_pipeline` → *Run now*.
- **New data:** upload the new version of a source file (same file name) to
  `raw_files/landing/`, then run the job.

## 5. How to verify a run

```sql
-- latest ingestion results
SELECT * FROM dbw_labor_market.labor_market.ingestion_log ORDER BY ingested_at DESC;

-- no duplicated checksums registered for the same file
SELECT file_name, md5, COUNT(*) AS n
FROM dbw_labor_market.labor_market.ingestion_log
WHERE status IN ('BASELINE', 'INGESTED')
GROUP BY file_name, md5 HAVING COUNT(*) > 1;   -- expected: 0 rows
```

Expected row counts of the final tables: `fact_market_demand` 2,044 · `fact_role_skills` 142 ·
`fact_talent_cohort` 218 · `fact_skill_gap_real` 160 · `fact_skill_gap_synthetic` 82.

## 6. Known limitations and future work

- **ADLS Gen2:** the storage account `labormarketdatalake01` (containers raw / bronze / silver / gold)
  was created, but it is not connected to Databricks. Serverless compute does not allow
  account-key access, and connecting it through a Unity Catalog storage credential and external
  location requires admin rights in the shared workspace. The pipeline therefore runs on Unity
  Catalog managed storage. Connecting ADLS is the first item of future work.
- **Gold as CSV:** the processing stage produces its final Gold outputs as CSV files, so
  `publish_gold` loads them into Delta tables. Writing final Gold directly as Delta tables would
  remove this step.
- **Dashboard refresh:** the dashboard reads CSV exports of the star schema; this export is manual.
