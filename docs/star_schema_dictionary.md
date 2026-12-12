# Star Schema Data Dictionary

Project: Labor Market Intelligence Platform. Catalog: `dbw_labor_market.labor_market`.
Real and synthetic data are never combined. NULL is never treated as zero.

## Dimensions
| Table | Columns | Grain |
|---|---|---|
| dim_role (21) | role_key, role_name | one row per role |
| dim_skill (109) | skill_key, skill_name | one row per skill |
| dim_market_source (887) | market_source_key, source, country, location, market | source x country x location |
| dim_cohort (43) | cohort_key, cohort_type, is_synthetic, governorate, skill_level | cohort type x governorate x skill level |

## Facts
| Table | Columns | Grain |
|---|---|---|
| fact_market_demand (2,044) | role_key, market_source_key, jobs_count | role x market source |
| fact_role_skills (142) | role_key, skill_key, jobs_with_skill, total_role_jobs, market_demand_pct | role x skill. `total_role_jobs` repeats on every row of a role: never sum it |
| fact_talent_cohort (218) | role_key, cohort_key, cohort_type, is_synthetic, talent_count, avg_readiness, sample_learning_methods, sample_biggest_challenges, cohort_total_talent | role x cohort group. `cohort_total_talent` repeats on every row: never sum it |
| fact_skill_gap_real (160) | role_key, skill_key, cohort_type, total_candidates, total_jobs, market_demand_pct, talent_supply_pct, skill_gap_pct, avg_readiness, has_job_data, measured, gap_status_label | role x skill, real cohort only |
| fact_skill_gap_synthetic (82) | same columns as fact_skill_gap_real | role x skill, synthetic cohort only |

## Audit
| Table | Columns |
|---|---|
| data_quality_log (9) | dataset_name, layer_or_domain, row_count, notes, logged_at |

## Key rules
- `skill_gap_pct = market_demand_pct - talent_supply_pct`, computed only when both are known (`measured` and `has_job_data` are true). Positive means the market asks for the skill more than the students have it.
- `measured = False` means the skill was not in the survey form (supply unknown).
- `has_job_data = False` means demand for the skill is unknown (the skill is not listed for the role in `fact_role_skills`); it does not mean zero demand.
- Salary is not used.
