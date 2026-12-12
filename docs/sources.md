# Data Sources

Project: Labor Market Intelligence Platform
Prepared by: Maryam Owf (Data Collection & Research Engineer)

> Do not guess licenses. Items marked "to be confirmed" must be checked on the original source page.

## 1. ArabJobs

| Field | Value |
|---|---|
| File | arabjobs.csv |
| Source | GitHub (repository of the dataset author) |
| Link | https://github.com/drelhaj/ArabJobs |
| Paper | El-Haj, M. (2025). ArabJobs: A Multinational Corpus of Arabic Job Ads. ArabicNLP 2025. https://aclanthology.org/2025.arabicnlp-main.2/ |
| Author / owner | Mo El-Haj (Lancaster University) |
| License | CC BY 4.0 according to the dataset's Hugging Face page (https://huggingface.co/datasets/drelhaj/ArabJobs). to be confirmed in the GitHub repo's LICENSE file |
| Download date | 2026-11-24 |
| Size | 7.6 MB |
| Format | CSV (UTF-8, Arabic text) |
| Rows × columns | 8,546 × 11 |
| Coverage | Egypt, UAE, Saudi Arabia, Jordan |
| Time period | Not stated (no date column in file) |
| Project role | Job Postings (Egyptian subset is the main source) |
| Storage path | data/raw/arabjobs/ |

## 2. AI Jobs Market 2025-2026

| Field | Value |
|---|---|
| File | ai_jobs_market_2025_2026.csv |
| Source | Received through the team's shared Google Drive folder "datasets" (original source unknown: the uploader could not be contacted) |
| Link | Drive folder: https://drive.google.com/drive/folders/1WTd6yKWo0G9vZkBOthuOXxHfZeMwbMqF |
| License | Unknown (original source not identified). Use for educational purposes only and do not redistribute publicly |
| Download date | 2026-11-24 |
| Size | 375 KB |
| Format | CSV |
| Rows × columns | 1,500 × 25 |
| Coverage | Global (no Egypt) |
| Time period | 2025-2026 |
| Project role | Global benchmark for AI skills |
| Storage path | data/raw/global_ai_jobs/ |

## 3. LinkedIn-style jobs files

Files (14 CSV files in the Kaggle archive): postings.csv; jobs/ (benefits, job_industries, job_skills, salaries); companies/ (companies, company_industries, company_specialities, employee_counts); mappings/ (industries, skills)

| Field | Value |
|---|---|
| Source | Kaggle: "LinkedIn Job Postings (2023 - 2024)" |
| Link | https://www.kaggle.com/datasets/arshkon/linkedin-job-postings |
| Author / owner | Arsh Koneru and 1 collaborator |
| License | CC BY-SA 4.0 |
| Scraper code | https://github.com/ArshKA/LinkedIn-Job-Scraper |
| Description (from Kaggle) | 124,000+ LinkedIn job postings from 2023 and 2024, with separate files for benefits, skills and industries |
| Time period | Kaggle says 2023-2024; the actual listings in postings.csv run 24 Mar 2024 to 20 Apr 2024 |
| Download date | 2026-11-24 |
| Coverage | Mostly US (not Egyptian) |
| Size | postings.csv is about 493 MB (too big for GitHub, share via Google Drive) |
| Known gap | None for structure (postings.csv is now included). Data has no Egyptian jobs |
| Project role | Downloaded and documented, but not included in the final star schema (US data, no Egyptian postings) |
| Storage path | data/raw/linkedin_jobs/ |

## 4. ELMPS 2023 (Egypt Labor Market Panel Survey)

| Field | Value |
|---|---|
| Files | elmps_2023_individual_questionnaire_english.xls, elmps_2023_v2_2_modified_variables.pdf |
| Source | Economic Research Forum (ERF) Microdata Catalog, study ID EGY_ELMPS_2023_V2.3 |
| Link | https://erfdataportal.com/index.php/catalog/301 |
| License / access terms | Licensed data files. Access requires an application reviewed by a data release committee. Data may be used only by the persons listed in the application, must not be shared or published, and must be destroyed when the project ends. |
| Access status | Application for access submitted on 2026-11-25. ERF asked to confirm that the applicant is the sole user of the data. Microdata not received, so ELMPS is not used in the final analysis |
| Download date | 2026-11-24 |
| Size | 577 KB (questionnaire), 292 KB (variables PDF) |
| What we have | The questionnaire (34 sheets, English and Arabic) and a PDF change log between data versions v2.1 and v2.2 |
| What we still need | The actual microdata files |
| Project role | Egyptian Labor Data |
| Storage path | data/raw/elmps/ |

## 4b. O*NET 31.0 Database (skills and occupations)

| Field | Value |
|---|---|
| Files | occupation_data.csv, job_titles.csv, essential_skills.csv, transferable_skills.csv, knowledge.csv, abilities.csv, software_skills.csv |
| Source | O*NET Resource Center (National Center for O*NET Development, US Department of Labor) |
| Link | https://www.onetcenter.org/database.html |
| Version | 31.0 |
| License | Creative Commons (CC BY 4.0 according to the O*NET data dictionary). Details: https://www.onetcenter.org/license_db.html |
| Download date | 2026-11-25 |
| Format | CSV |
| Coverage | United States occupations (not Egyptian) |
| Project role | Skills / Education reference (skill and occupation names) |
| Storage path | data/raw/skills/onet/ |

## 4c. Team skills survey (primary data, still collecting)

| Field | Value |
|---|---|
| File | skills_survey_responses.csv |
| Source | Google Form created by the project team, responses stored in a Google Sheet |
| Purpose | Supply side of the skill gap analysis: skills people have and their target jobs |
| Status | Collection finished: 59 valid responses before exclusions, 6 excluded (unclear or empty target role), 53 real responses used in the platform (about 42 responses were received when first checked on 2026-11-24) |
| Personal data | No names or emails are collected |
| Known limitations | Mostly Mansoura University students, so the sample is not representative of Egypt. Some answers are free text (target job, other skills) and need cleaning |
| Storage path | data/raw/survey/ |

## 5. Still to collect

| Source type | Candidate | Status |
|---|---|---|
| Egyptian labor statistics | ELMPS microdata (ERF), CAPMAS | Request access |
| Skills / Education | O*NET 31.0 | Downloaded. ESCO was attempted but its download page did not load options |

## 6. Folder structure

```
data/
  raw/
    arabjobs/
    global_ai_jobs/
    linkedin_jobs/   (keep the Kaggle archive structure: postings.csv, jobs/, companies/, mappings/)
    elmps/
    skills/
      onet/
  docs/
    data_dictionary.md
    data_quality_report.md
    sources.md
```

Raw files are never edited. Cleaning is done in the Spark stage.

## 7. Final data used in the platform

| Dataset | Used as | Rows used |
|---|---|---|
| ArabJobs | Job postings (Egypt, UAE, Saudi Arabia, Jordan) | 8,520 (8,546 raw minus 26 duplicate rows) |
| AI Jobs Market 2025-2026 | Global benchmark for AI skills | 1,500 |
| Team skills survey | Student skill supply (real cohort) | 53 |
| Synthetic survey rows | Pipeline testing only, never mixed with real data | 1,000 |

Total job postings in the platform: **10,020** (Egypt 3,598; Arab region non-Egypt 4,922; Global AI Jobs 1,500).
Salary is excluded from the platform because ArabJobs salary values are LLM-estimated and most postings have none.
LinkedIn files, O*NET files and the ELMPS questionnaire are documented here but are not part of the final star schema.
