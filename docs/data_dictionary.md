# Data Dictionary

Project: Labor Market Intelligence Platform
Prepared by: Maryam Owf (Data Collection & Research Engineer)

> Column meanings marked **(to verify)** are inferred from names and sample values, not from official documentation. Confirm against the source page if you can.

---

## 1. arabjobs.csv

- **Rows × columns:** 8,546 × 11
- **Coverage:** Egypt (3,598), UAE (1,947), Saudi Arabia (1,854), Jordan (1,147)
- **Language:** Arabic (job titles, locations, descriptions)
- **Role in project:** Job Postings (main Egyptian source; filter `country == "Egypt"`)

| Column | Type | Meaning | Example |
|---|---|---|---|
| job_title | string | Title of the job ad, often includes date and location | فرص عمل موظفة اعمال ادارية - 15 مايو - القاهرة |
| location | string | Free-text location, areas separated by " - " | 15 مايو - الازبكية - البساتين - التبين - القاهرة |
| salary | string | Salary range as written in the ad (61.8% missing) | 3000 - 4000 جنيه مصري |
| profession | string | Specific profession, LLM-inferred (768 distinct values) | خدمة عملاء |
| description | string | Job description text (no empty values) | (long Arabic text) |
| gender | string | Gender targeted by the ad: male / female / neutral | male |
| country | string | Country of the job | Egypt |
| salary_local | float | Salary in local currency, LLM-inferred (estimate) | — |
| salary_usd | float | Salary in USD, LLM-inferred (estimate) | — |
| job_category | string | Broad job category, LLM-inferred | خدمة عملاء |
| sub_category | string | Narrower category inside job_category, LLM-inferred | خدمة عملاء |

---

## 2. ai_jobs_market_2025_2026.csv

- **Rows × columns:** 1,500 × 25
- **Coverage:** Global (USA 515, UK 90, China 87, ...). **No Egypt rows.**
- **Role in project:** Global benchmark for AI-related skills

| Column | Type | Meaning | Example |
|---|---|---|---|
| job_id | string | Unique job ID | AIJOB0001 |
| job_title | string | Job title | AI Agent Developer |
| job_category | string | Job family | AI Engineering |
| experience_level | string | Seniority band | Senior (6-9 yrs) |
| years_of_experience | int | Years of experience required | 7 |
| education_required | string | Minimum education | Master's |
| annual_salary_usd | float | Annual salary in USD | 239000 |
| salary_min_usd | int | Lower bound of salary range | 155000 |
| salary_max_usd | int | Upper bound of salary range | 290000 |
| city | string | City | Boston |
| country | string | Country | USA |
| remote_work | string | On-site / Hybrid / Remote | On-site |
| company_size | string | Company size band | Startup (1-50) |
| industry | string | Industry of the company | Finance |
| required_skills | string | Skills separated by `\|` (avg ~6.4, max 10 per job) | APIs\|Planning Systems\|Python\|Cloud\|SQL\|Leadership |
| ai_salary_premium_pct | float | Salary premium for AI skills, % (to verify) | 13.1 |
| demand_score | int | Demand score (to verify scale) | 96 |
| demand_growth_yoy_pct | float | Year-over-year demand growth, % | 16.9 |
| benefits_score_10 | float | Benefits score out of 10 | 6.8 |
| posting_year | int | Year of posting (2025 or 2026) | 2026 |
| posting_month | int | Month of posting | 3 |
| is_senior | int | 1 if senior role, else 0 | 1 |
| is_remote_friendly | int | 1 if remote-friendly, else 0 | 0 |
| is_llm_role | int | 1 if LLM-related role, else 0 | 1 |
| salary_tier | string | Salary band label | Senior ($200-300k) |

---

## 3. companies.csv

- **Rows × columns:** 24,473 × 10
- **Coverage:** Mostly US (21,635). 727 rows have `country = 0` (invalid value).
- **Role in project:** Optional company context (LinkedIn Job Postings dataset on Kaggle; **not Egyptian**)

| Column | Type | Meaning | Example |
|---|---|---|---|
| company_id | int | Unique company ID | 1009 |
| name | string | Company name | IBM |
| description | string | Company description (1.2% missing) | — |
| company_size | float | Company size code (to verify; 11.3% missing) | — |
| state | string | State / region | — |
| country | string | Country code | US |
| city | string | City | — |
| zip_code | string | Postal code | — |
| address | string | Street address | — |
| url | string | Company LinkedIn URL | — |

---

## 4. company_industries.csv

- **Rows × columns:** 24,375 × 2 (every `company_id` exists in companies.csv)

| Column | Type | Meaning | Example |
|---|---|---|---|
| company_id | int | Links to companies.company_id | 391906 |
| industry | string | Industry name | Book and Periodical Publishing |

---

## 5. job_skills.csv

- **Rows × columns:** 213,768 × 2 (126,807 distinct jobs, 35 distinct skill codes)
- **Note:** Codes are broad job functions (e.g. MRKT, IT, ENG), **not detailed skills**. Code names are in `skills.csv` (section 11).

| Column | Type | Meaning | Example |
|---|---|---|---|
| job_id | int | Job ID, links to postings.job_id (96.3% match) | 3884428798 |
| skill_abr | string | Skill / function abbreviation | MRKT |

---

## 6. salaries.csv

- **Rows × columns:** 40,785 × 8
- **Note:** 88.4% of `job_id` values match postings.csv; the rest have no posting row.

| Column | Type | Meaning | Example |
|---|---|---|---|
| salary_id | int | Unique salary record ID | 1 |
| job_id | int | Job ID | 3884428798 |
| max_salary | float | Maximum pay (16.8% missing) | 25.0 |
| med_salary | float | Median pay (83.2% missing) | 20.0 |
| min_salary | float | Minimum pay (16.8% missing) | 23.0 |
| pay_period | string | HOURLY / YEARLY / MONTHLY / WEEKLY / BIWEEKLY | HOURLY |
| currency | string | Currency (almost all USD) | USD |
| compensation_type | string | Type of compensation | BASE_SALARY |

---

## 7. postings.csv (main LinkedIn jobs file)

- **Rows × columns:** 123,849 × 31 (about 493 MB; no duplicate `job_id`)
- **Listing period:** 24 Mar 2024 to 20 Apr 2024 (about 4 weeks, from `listed_time`)
- **Coverage:** Mostly US. **0 rows have "Egypt" in `location`.**
- **Note:** `*_time` columns and `expiry` are Unix timestamps in milliseconds.

| Column | Type | Meaning | Example |
|---|---|---|---|
| job_id | int | Unique job ID (primary key) | 3884428798 |
| company_name | string | Company name (1.4% missing) | — |
| title | string | Job title | — |
| description | string | Full job description | — |
| max_salary / med_salary / min_salary | float | Pay range as posted (75.9% / 94.9% / 75.9% missing) | — |
| pay_period | string | HOURLY / YEARLY / MONTHLY ... (70.9% missing) | YEARLY |
| location | string | "City, State" text | — |
| company_id | float | Links to companies.company_id (1.4% missing) | — |
| views | float | Number of views | — |
| applies | float | Number of applications (81.2% missing) | — |
| formatted_work_type | string | Full-time, Contract, Part-time, Temporary, Internship, Volunteer, Other | Full-time |
| work_type | string | Work type code | FULL_TIME |
| formatted_experience_level | string | Mid-Senior level, Entry level, Associate, Director, Internship, Executive (23.7% missing) | Entry level |
| remote_allowed | float | 1 if remote allowed (87.7% missing) | 1.0 |
| skills_desc | string | Free-text skills description (98.0% missing) | — |
| original_listed_time / listed_time | float | First listed / last listed time (epoch ms) | — |
| expiry | float | Expiry time (epoch ms) | — |
| closed_time | float | Closing time (epoch ms, 99.1% missing) | — |
| job_posting_url / application_url | string | Links to the job and the application page | — |
| application_type | string | How to apply (to verify values) | — |
| posting_domain | string | External application domain (32.3% missing) | — |
| sponsored | int | 1 if sponsored posting | 0 |
| currency | string | Pay currency (70.9% missing) | USD |
| compensation_type | string | Compensation type (70.9% missing) | BASE_SALARY |
| normalized_salary | float | Salary converted to yearly value (70.9% missing, to verify) | — |
| zip_code / fips | float | US ZIP code (16.9% missing) / US county code (22.1% missing) | — |

---

## 8. benefits.csv

- **Rows × columns:** 67,943 × 3 (12 benefit types; 40,424 rows are inferred)

| Column | Type | Meaning | Example |
|---|---|---|---|
| job_id | int | Links to postings.job_id (96.2% match) | 3887473071 |
| inferred | int | 1 if the benefit was inferred from the text, 0 if listed | 0 |
| type | string | Benefit name | Medical insurance |

## 9. job_industries.csv

- **Rows × columns:** 164,808 × 2

| Column | Type | Meaning | Example |
|---|---|---|---|
| job_id | int | Links to postings.job_id (96.5% match) | 3884428798 |
| industry_id | int | Links to industries.industry_id | 82 |

## 10. company_specialities.csv and employee_counts.csv

**company_specialities.csv** (169,387 × 2)

| Column | Type | Meaning | Example |
|---|---|---|---|
| company_id | int | Links to companies.company_id | 22292832 |
| speciality | string | Company speciality tag | window replacement |

**employee_counts.csv** (35,787 × 4, every company_id exists in companies.csv)

| Column | Type | Meaning | Example |
|---|---|---|---|
| company_id | int | Links to companies.company_id | 391906 |
| employee_count | int | Number of employees | 186 |
| follower_count | int | LinkedIn followers | 32508 |
| time_recorded | int | Time of record (Unix timestamp) | 1712346173 |

## 11. Mapping files: industries.csv and skills.csv

**industries.csv** (422 × 2, `industry_name` missing in 8.1%)

| Column | Type | Meaning | Example |
|---|---|---|---|
| industry_id | int | Industry ID | 1 |
| industry_name | string | Industry name | Defense and Space Manufacturing |

**skills.csv** (35 × 2): the lookup table for `job_skills.skill_abr`

| Column | Type | Meaning | Example |
|---|---|---|---|
| skill_abr | string | Skill code | MRKT |
| skill_name | string | Full name (e.g. IT = Information Technology, SALE = Sales) | Marketing |

---

## 12. ELMPS 2023 files (Egypt Labor Market Panel Survey)

**elmps_2023_individual_questionnaire_english.xls**
- The survey **questionnaire**, not data. 34 sheets, one per section.
- Sheets include: Education, Training, Skills (03_3), Employment, Unemployment, Job Characteristics, Earnings (10_1), Information Technology, Savings and Borrowing, Attitudes.
- Columns in each sheet: question number, question text (English and Arabic), hints and constraints, response options (English and Arabic), source/skips.

**elmps_2023_v2_2_modified_variables.pdf**
- A short **change log** between ELMPS 2023 data versions v2.1 and v2.2. It lists revised variables (wealth, mother variables, formality, job characteristics). It is **not a full codebook**.
- The real data files (microdata) are still **not collected**.

---

## 13. O*NET 31.0 files (skills and occupations reference)

- **Source:** O*NET Resource Center, version 31.0 (US occupational database). **Not Egyptian**, used as a reference for skills and occupation names.
- **Key:** `O*NET-SOC Code` (e.g. 11-1011.00) links every file to `occupation_data.csv`. All codes in every file match occupation_data (100%).

### 13.1 occupation_data.csv (1,016 × 3)

| Column | Type | Meaning | Example |
|---|---|---|---|
| O*NET-SOC Code | string | Occupation code (primary key) | 11-1011.00 |
| Title | string | Occupation title | Chief Executives |
| Description | string | Occupation description | Determine and formulate policies... |

### 13.2 job_titles.csv (54,269 × 5)

| Column | Type | Meaning | Example |
|---|---|---|---|
| O*NET-SOC Code | string | Links to occupation_data | 11-1011.00 |
| Title | string | Official occupation title | Chief Executives |
| Job Title | string | Alternate / lay job title | Agency Owner |
| Short Title | string | Shortened title (91.8% missing) | — |
| Source(s) | string | Source code of the title | 10 |

### 13.3 essential_skills.csv, transferable_skills.csv, knowledge.csv, abilities.csv

Same structure (15 columns). One row per occupation, element and scale.

| File | Rows | Distinct elements | Examples of elements |
|---|---|---|---|
| essential_skills.csv | 18,200 | 10 | Reading Comprehension, Active Listening, Writing, Mathematics, Critical Thinking |
| transferable_skills.csv | 45,500 | 25 | Social Perceptiveness (and other cross-job skills) |
| knowledge.csv | 60,060 | 33 | Administration and Management |
| abilities.csv | 94,640 | 52 | Oral Comprehension |

| Column | Type | Meaning | Example |
|---|---|---|---|
| O*NET-SOC Code | string | Links to occupation_data | 11-1011.00 |
| Title | string | Occupation title | Chief Executives |
| Element ID | string | ID of the skill / knowledge / ability | 2.A.1.a |
| Element Name | string | Name of the skill / knowledge / ability | Reading Comprehension |
| Scale ID | string | IM = Importance, LV = Level | IM |
| Scale Name | string | Scale name | Importance |
| Data Value | float | Rating value | 4.12 |
| N | int / float | Number of respondents | 8 |
| Standard Error, Lower CI Bound, Upper CI Bound | float | Statistical precision of the rating | 0.125 |
| Recommend Suppress | string | Y/N flag: low precision, suggested to suppress | N |
| Not Relevant | string | Flag for the Level scale (empty on Importance rows, so about 50% missing) | N |
| Date | string | Data collection date (MM/YYYY) | 08/2023 |
| Domain Source | string | Who rated it (Analyst, Incumbent, ...) | Analyst |

### 13.4 software_skills.csv (31,821 × 7)

| Column | Type | Meaning | Example |
|---|---|---|---|
| O*NET-SOC Code | string | Links to occupation_data | 11-1011.00 |
| Title | string | Occupation title | Chief Executives |
| Workplace Example | string | Specific tool or software (8,753 distinct) | Adobe Acrobat |
| Element ID | string | Technology category ID | 2.E.5.b |
| Element Name | string | Technology category (134 distinct) | Document management software |
| Hot Technology | string | Y if marked hot technology | Y |
| In Demand | string | Y if marked in-demand | N |

This is the most useful file for comparing with job postings, since it names real tools (Python and Microsoft Excel are present; Tableau and Apache Spark appear in a smaller number of occupations).
