# Labor Market Intelligence Platform

**DEPI Data Engineer graduation project (Team 225).**
What the job market asks for, and what students in Egypt actually have.

The platform collects job postings and a student skills survey, cleans and models them into a
star schema on Databricks (Raw / Silver / Gold, Delta Lake, Unity Catalog), and shows the market demand vs. student
skill supply gap in a Streamlit dashboard.

**Live dashboard:** https://labor-market-intelligence.streamlit.app

## Repository structure
| Folder | Content |
|---|---|
| `dashboard/` | Streamlit app (`app.py`), `requirements.txt` and the 10 star-schema CSV files in `dashboard/data/` |
| `notebooks/` | The 4 Databricks notebooks run by the pipeline (ingestion, processing, gold publish, star schema) |
| `pipeline/` | Databricks Job definition (`labor_market_pipeline`) and run screenshots |
| `docs/` | `pipeline.md` (ingestion and orchestration), `sources.md`, `data_dictionary.md`, `data_quality_report.md`, `star_schema_dictionary.md` |
| `diagrams/` | Star schema diagram (the architecture diagram is in `docs/pipeline.md`) |

## Pipeline (Databricks Workflow)
One Databricks Job, `labor_market_pipeline`, runs the four stages in order on serverless compute.
Each task starts only if the previous one succeeded.

```
ingest_raw  ->  processing  ->  publish_gold  ->  star_schema
```

| Task | What it does |
|---|---|
| `ingest_raw` | Validates the source files (type, size, required columns), blocks duplicates with an MD5 checksum, archives old versions and logs every file in `ingestion_log` |
| `processing` | PySpark cleaning and standardization: Raw -> Silver -> Gold |
| `publish_gold` | Loads the 6 Gold outputs into Delta tables (replaces the manual upload) |
| `star_schema` | Builds the 10 star-schema Delta tables and validates row counts |

Details, run instructions and verification queries: [`docs/pipeline.md`](docs/pipeline.md).

## Star schema (10 tables)
- **Dimensions:** `dim_role`, `dim_skill`, `dim_market_source`, `dim_cohort`
- **Facts:** `fact_market_demand`, `fact_role_skills`, `fact_talent_cohort`,
  `fact_skill_gap_real`, `fact_skill_gap_synthetic`
- **Audit:** `data_quality_log`

## Data sources
ArabJobs (CC BY 4.0), AI Jobs Market 2025-2026 (global), a Google Forms student survey,
and reference sources (O*NET, ELMPS questionnaire). Full details, licenses and access terms are in
`docs/sources.md`. Raw data files are **not** included in this repository.

## Analytical rules
- Missing is never treated as zero (NULL is shown as N/A).
- Real survey data and synthetic test data are never combined.
- Repeated totals (`total_role_jobs`, `cohort_total_talent`) are never summed.
- Skill gap = market demand % - student supply %.
- Salary is not used.

## Run the dashboard locally
```
cd dashboard
pip install -r requirements.txt
streamlit run app.py
```

## Known limitations
- Real survey n = 53 (64% from Dakahlia); synthetic data (n = 1000) is test data only.
- Skill data exists for 6 of 17 roles; roles without it are shown as unavailable, not zero.
- Backend, Frontend, Network and QA roles have students but no job postings in the source classification.
- Engineering (804 postings) mixes AI-engineering and civil/mechanical ads.
- The ADLS Gen2 account is not yet connected to Databricks; data is stored in Unity Catalog managed storage (see `docs/pipeline.md`).
- The dashboard CSVs are exported from the star schema manually.

## Team
Maryam Owf (Data Collection and Research) · Rana Ezzat (Data Ingestion and Orchestration) ·
Menna Amr (Big Data Processing) · Yasmeen Yasser (Database and Infrastructure) ·
Haneen Omar (Analytics and Application)
