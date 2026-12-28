<div align="center">

# 🌐 Global Developer Survey — Technology & Compensation Analytics

### An End-to-End Enterprise BI & Data Engineering Case Study

![Excel](https://img.shields.io/badge/Microsoft_Excel-Power_Query_ETL-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Star_Schema_%26_CTEs-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-Pandas_Automation-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-DAX_%26_Data_Modeling-F2C811?style=for-the-badge&logo=power-bi&logoColor=black)

*Transforming raw, multi-valued global survey responses (19K+ developers across 161 countries) into an executive-ready compensation & technology adoption intelligence platform.*

</div>

---

## 📑 Table of Contents

1. [Executive Summary & Business Impact](#1-executive-summary--business-impact)
2. [Dashboard Showcase (Sequenced Walkthrough)](#2-dashboard-showcase-sequenced-walkthrough)
3. [Project Essentials & Technical Stack](#3-project-essentials--technical-stack)
4. [End-to-End Architecture](#4-end-to-end-architecture)
5. [Phase 1: Excel ETL & Initial Profiling](#5-phase-1-excel-etl--initial-profiling)
6. [Phase 2: SQL ETL & Star Schema Modeling](#6-phase-2-sql-etl--star-schema-modeling)
7. [Phase 3: Python Automation & Data Enrichment](#7-phase-3-python-automation--data-enrichment)
8. [Phase 4: Power BI Semantic Model & DAX Measures](#8-phase-4-power-bi-semantic-model--dax-measures)
9. [Business Questions, Resolutions & Resolution Logic](#9-business-questions-resolutions--resolution-logic)
10. [Strategic Findings & Senior Analyst Takeaways](#10-strategic-findings--senior-analyst-takeaways)
11. [How to Reproduce This Pipeline](#11-how-to-reproduce-this-pipeline)

---

## 1. Executive Summary & Business Impact

Modern engineering leaders, HR compensation teams, and developer-focused product companies struggle to separate hype from actual enterprise adoption across the global software workforce. Raw survey datasets are notoriously messy—containing semi-colon-delimited multi-select strings, extreme salary outliers, missing education/experience brackets, and inconsistent country naming.

This project delivers a **production-grade, 4-page interactive analytics suite** analyzing **19,000+ developer respondents across 161 countries**. It establishes a single source of truth for:
* **Global Workforce Demographics:** Employment structures, education pipelines, geographic hubs, and coding tenure.
* **Current vs. Future Tech Stacks:** Side-by-side adoption versus aspiration rates across **Languages, Databases, Cloud Platforms, and Web Frameworks**.
* **Compensation Benchmarking:** Median annual salaries across geographies, experience cohorts, and niche high-paying languages (e.g., **Erlang** vs. high-volume ecosystems like **JavaScript**).

---

## 2. Dashboard Showcase (Sequenced Walkthrough)

Below is the complete **4-page Power BI executive suite**, presented in the exact analytical sequence designed for stakeholder storytelling: **Overview → Current Tech → Future Tech → Salary & Demo**.

### Page 1: Executive Overview (`Overview`)
![Global Developer Survey — Overview](image_ff2277.png)

* **Headline KPIs:** `19K` Total Respondents | `$68.00K` Median Annual Salary | `10.66 Yrs` Avg Coding Experience | `161` Countries Represented.
* **Analytical Focus:** Establishes the demographic baseline with interactive **Employment Status**, **Education Level**, and **Countries** slicers plus a one-click **Reset Filters** bookmark button.
* **Key Visual Insights:**
  * **United States (~3.4K)**, **Germany**, **India**, and the **United Kingdom** lead global representation.
  * **Full-Time** developers dominate at **77.72%**, followed by **Freelancers (15.04%)** and **Students (5.61%)**.
  * The workforce skews heavily mid-career (**25–34 yrs: 7.8K**, **35–44 yrs: 5.1K**) and holds formal degrees (**Bachelor's: 5.1K**, **Master's: 3.1K**).

---

### Page 2: Current Technology Adoption (`Current Tech`)
![Global Developer Survey — Current Tech](image_ff21da.png)

* **Headline KPIs:** `19K` Total Respondents | Top Language: **JavaScript** | Top Database: **PostgreSQL** | Median Annual Salary: `$68.00K`.
* **Analytical Focus:** Measures *actual production usage* across four core infrastructure layers by unpivoting multi-select survey responses into normalized bridge tables.
* **Key Visual Insights:**
  * **Languages Worked With:** **JavaScript (79.29%)**, **SQL (66.87%)**, **HTML/CSS (65.85%)**, **TypeScript (56.83%)**, and **Python (50.89%)** anchor modern engineering stacks.
  * **Databases Worked With:** **PostgreSQL (61.1%)** leads decisively ahead of **MySQL (45.4%)**, **SQLite (37.3%)**, and **MongoDB (31.5%)**.
  * **Cloud Platforms:** **AWS (57.69%)** maintains a commanding lead over **Microsoft Azure (35.45%)** and **Google Cloud (29.38%)**.
  * **Web Frameworks:** **Node.js (49.0%)** and **React (47.8%)** dominate application delivery.

---

### Page 3: Future Technology Demand (`Future Tech`)
![Global Developer Survey — Future Tech](image_ff1ef4.png)

* **Headline KPIs:** Top Desired Language: **JavaScript** | Top Desired Database: **PostgreSQL** | Top Desired Cloud: **AWS** | Top Desired Framework: **React**.
* **Analytical Focus:** Quantifies *developer intent* ("Want to Work With") to highlight emerging momentum and retention risk across legacy vs. modern tools.
* **Key Visual Insights:**
  * **Languages:** **JavaScript (61.24%)**, **SQL (58.07%)**, and **TypeScript (55.38%)** remain top targets, while **Go (30.04%)** and **Rust (29.70%)** emerge as high-momentum systems languages.
  * **Databases:** **PostgreSQL (64.7%)** actually *grows* in aspiration compared to current usage (61.1%), proving strong developer retention and advocacy, followed by **Redis (33.9%)** and **SQLite (33.4%)**.
  * **Cloud & Frameworks:** **AWS (55.80%)** continues to lead cloud aspiration, while **React (43.6%)**, **Node.js (43.0%)**, and **Next.js (23.7%)** lead frontend/full-stack demand.

---

### Page 4: Compensation & Experience Economics (`Salary & Demo`)
![Global Developer Survey — Salary & Demo](image_ff1eb3.png)

* **Headline KPIs:** Overall Median Salary: `$68.00K` | Highest Paying Country: **United States** | Highest Paying Language: **Erlang** | Senior Cohort Median: `$95.00K`.
* **Analytical Focus:** Separates **volume** from **compensation efficiency** using **MEDIAN** instead of **MEAN** to eliminate skew from extreme executive/outlier salaries.
* **Key Visual Insights:**
  * **Experience Curve:** Median pay scales steadily from **$26K (0–2 Yrs)** → **$44K (3–5 Yrs)** → **$68K (6–9 Yrs)** → **$81K (10–14 Yrs)** → **$97K (15–19 Yrs)** → **$109K (20+ Yrs)**.
  * **Geographic Outliers vs. Hubs:** Niche jurisdictions like **Andorra ($193K)** show small-sample spikes, whereas major markets like the **United States ($148K)** and **Switzerland ($117K)** reflect deep, mature compensation markets.

---

## 3. Project Essentials & Technical Stack

| Layer | Tool / Technology | Role in This Architecture |
| :--- | :--- | :--- |
| **Profiling & Quick QA** | Microsoft Excel (Power Query) | Initial column profiling, encoding verification, boundary checks, and raw export audit |
| **Data Warehouse & ETL** | SQL (PostgreSQL / SQL Server / MySQL) | Staging ingestion, type casting, deduplication, CTE transformations, and Star Schema modeling |
| **Automation & Unpivoting** | Python 3.10+ (`pandas`, `numpy`, `sqlalchemy`) | Splitting semicolon-delimited multi-select tech columns into normalized bridge tables & DB loading |
| **Semantic Layer & BI** | Power BI Desktop + DAX | Star Schema relationships, dynamic `MEDIAN` & `%` adoption measures, bookmark navigation UX |

---

## 4. End-to-End Architecture

```text
[ Raw Global Developer Survey Dataset (19K+ Rows, Multi-Select Strings) ]
                                  │
                                  ▼
              [ Phase 1: Excel / Power Query Profiling ]
    (Audit headers, inspect NULL rates, check salary outliers & encoding)
                                  │
                                  ▼
               [ Phase 2: Python Automation & Normalization ]
 (Clean text, bucket Experience & Age, explode `;`-delimited tech columns)
                                  │
                                  ▼
            [ Phase 3: SQL Staging & Star Schema Warehouse ]
     (dim_country, dim_education, dim_employment, fact_respondents,
         bridge_current_tech, bridge_future_tech)
                                  │
                                  ▼
        [ Phase 4: Power BI Semantic Model & Executive Dashboard ]
   (DAX KPIs, Top-N Ranking, Bookmark Reset, 4-Page Narrative Layout)
```

---

## 5. Phase 1: Excel ETL & Initial Profiling

Before writing production SQL or Python, **Excel (Power Query)** was used as a rapid diagnostic workbench:
* **Schema & Encoding Audit:** Inspected raw headers (`UTF-8`) to prevent character corruption in country and technology names.
* **Outlier & Skew Detection:** Compared `AVERAGE()` vs. `MEDIAN()` on annual salary (`ConvertedCompYearly`)—immediately revealing massive right-skew caused by extreme outliers, proving **Median** is the only statistically honest headline KPI.
* **Null & Blank Profiling:** Identified unrecorded coding experience brackets (mapped transparently as `(Blank)` on visual axes rather than silently dropped) and standardized `Employment` categories into **Full-Time**, **Freelancer**, **Student**, and **Part-Time**.
* **Validation Baseline:** Calculated control totals (`COUNTROWS`, distinct country counts) to reconcile row counts after SQL and Python transformations.

---

## 6. Phase 2: SQL ETL & Star Schema Modeling

SQL acts as the **relational backbone**, transforming flat survey records into a high-performance **Star Schema** optimized for Power BI compression (VertiPaq).

### 6.1 Core Staging & Cleaning Pipeline
```sql
WITH cleaned_survey AS (
    SELECT
        TRIM(response_id)                                   AS respondent_id,
        COALESCE(NULLIF(TRIM(country), ''), 'Unknown')      AS country,
        COALESCE(NULLIF(TRIM(ed_level), ''), 'Other / Not Specified') AS education_level,
        COALESCE(NULLIF(TRIM(age_group), ''), 'Prefer not to say')    AS age_group,
        CASE
            WHEN employment LIKE '%Full-time%' THEN 'Full-Time'
            WHEN employment LIKE '%Freelancer%' OR employment LIKE '%Independent%' THEN 'Freelancer'
            WHEN employment LIKE '%Student%' THEN 'Student'
            WHEN employment LIKE '%Part-time%' THEN 'Part-Time'
            ELSE 'Other'
        END                                                 AS employment_group,
        CAST(NULLIF(TRIM(years_code_pro), '') AS DECIMAL(5,2)) AS coding_experience_yrs,
        CAST(NULLIF(TRIM(annual_salary), '') AS DECIMAL(14,2)) AS annual_salary_usd,
        ROW_NUMBER() OVER (PARTITION BY TRIM(response_id) ORDER BY response_id) AS rn
    FROM stg_developer_survey
    WHERE response_id IS NOT NULL
)
SELECT
    respondent_id,
    country,
    education_level,
    age_group,
    employment_group,
    coding_experience_yrs,
    CASE
        WHEN coding_experience_yrs IS NULL THEN '(Blank)'
        WHEN coding_experience_yrs <= 2  THEN '0–2 Yrs'
        WHEN coding_experience_yrs <= 5  THEN '3–5 Yrs'
        WHEN coding_experience_yrs <= 9  THEN '6–9 Yrs'
        WHEN coding_experience_yrs <= 14 THEN '10–14 Yrs'
        WHEN coding_experience_yrs <= 19 THEN '15–19 Yrs'
        ELSE '20+ Yrs'
    END AS experience_cohort,
    annual_salary_usd
INTO fact_respondents
FROM cleaned_survey
WHERE rn = 1;
```

### 6.2 Star Schema Design
* **`fact_respondents`**: Central fact table at `1 row = 1 developer` grain (contains `coding_experience_yrs`, `annual_salary_usd`, and foreign keys).
* **`bridge_languages_current` / `bridge_languages_future`**: Normalized `1:N` bridge tables exploded from multi-select columns (same pattern applied to **Databases**, **Cloud Platforms**, and **Web Frameworks**).
* **`dim_experience_cohort`**: Ordered sort-index table ensuring cohorts render chronologically (`20+ Yrs` → `0–2 Yrs`) rather than alphabetically.

---

## 7. Phase 3: Python Automation & Data Enrichment

Python handles the **heavy string parsing and unpivoting** that would otherwise be slow or fragile inside Excel or SQL:

```python
import pandas as pd
import numpy as np
from sqlalchemy import create_engine
import logging

logging.basicConfig(level=logging.INFO, format="%(asctime)s | %(levelname)s | %(message)s")

def explode_multi_select(df: pd.DataFrame, id_col: str, target_col: str, new_col_name: str) -> pd.DataFrame:
    """Normalizes semicolon-delimited survey columns into clean bridge tables."""
    bridge = (
        df[[id_col, target_col]]
        .dropna(subset=[target_col])
        .assign(**{new_col_name: lambda x: x[target_col].astype(str).str.split(";")})
        .explode(new_col_name)
    )
    bridge[new_col_name] = bridge[new_col_name].str.strip()
    return bridge[[id_col, new_col_name]].drop_duplicates()

def run_survey_etl(input_file: str, db_uri: str):
    logging.info("Loading raw developer survey dataset...")
    df = pd.read_csv(input_file) if input_file.endswith(".csv") else pd.read_excel(input_file)

    # Deduplicate respondents
    df = df.drop_duplicates(subset=["ResponseId"]).copy()

    # Numeric coercion
    df["YearsCodePro"] = pd.to_numeric(df["YearsCodePro"], errors="coerce")
    df["ConvertedCompYearly"] = pd.to_numeric(df["ConvertedCompYearly"], errors="coerce")

    # Build normalized bridge tables for Current & Future tech stacks
    lang_current = explode_multi_select(df, "ResponseId", "LanguageHaveWorkedWith", "Language")
    lang_future  = explode_multi_select(df, "ResponseId", "LanguageWantToWorkWith", "Language")
    db_current   = explode_multi_select(df, "ResponseId", "DatabaseHaveWorkedWith", "Database")
    db_future    = explode_multi_select(df, "ResponseId", "DatabaseWantToWorkWith", "Database")

    # Load tables into SQL warehouse
    engine = create_engine(db_uri)
    df.to_sql("fact_respondents", con=engine, if_exists="replace", index=False)
    lang_current.to_sql("bridge_languages_current", con=engine, if_exists="replace", index=False)
    lang_future.to_sql("bridge_languages_future", con=engine, if_exists="replace", index=False)
    db_current.to_sql("bridge_databases_current", con=engine, if_exists="replace", index=False)
    db_future.to_sql("bridge_databases_future", con=engine, if_exists="replace", index=False)
    logging.info("Survey ETL & bridge table normalization complete.")

if __name__ == "__main__":
    run_survey_etl("developer_survey_raw.csv", "postgresql://user:password@localhost:5432/dev_analytics")
```

---

## 8. Phase 4: Power BI Semantic Model & DAX Measures

All metrics live inside a dedicated **`_Measures`** table organized into clean display folders. Relationships strictly follow **single-direction Star Schema filtering** to prevent ambiguous filter paths and double-counting.

```dax
// ------------------------------------------------------------------
// 1. Core Headline KPIs
// ------------------------------------------------------------------
Total Respondents =
DISTINCTCOUNT(fact_respondents[respondent_id])

Median Annual Salary =
MEDIAN(fact_respondents[annual_salary_usd])

Avg Coding Experience =
AVERAGE(fact_respondents[coding_experience_yrs])

Countries Represented =
DISTINCTCOUNT(fact_respondents[country])

// ------------------------------------------------------------------
// 2. Technology Adoption % (Handles Multi-Select Denominator Properly)
// ------------------------------------------------------------------
Language Adoption % =
DIVIDE(
    DISTINCTCOUNT(bridge_languages_current[respondent_id]),
    [Total Respondents],
    0
)

// ------------------------------------------------------------------
// 3. Senior Cohort Benchmark (Experience >= 10 Years)
// ------------------------------------------------------------------
Senior Cohort Median Salary =
CALCULATE(
    [Median Annual Salary],
    fact_respondents[coding_experience_yrs] >= 10
)

// ------------------------------------------------------------------
// 4. Dynamic Top-1 Card KPIs (Slicer-Responsive)
// ------------------------------------------------------------------
Top Language Used =
MAXX(
    TOPN(1, VALUES(bridge_languages_current[Language]), [Total Respondents], DESC),
    bridge_languages_current[Language]
)
```

---

## 9. Business Questions, Resolutions & Resolution Logic

| # | Business Question | Key Resolution / Finding | Resolution Logic (SQL / Python / DAX) |
| :--- | :--- | :--- | :--- |
| **Q1** | **Who makes up the global developer workforce?** | `19K` developers across `161` countries; **77.72%** Full-Time, averaging `10.66 yrs` experience, concentrated in ages **25–34 (7.8K)**. | SQL `CASE` grouping on `employment`, `DISTINCTCOUNT(respondent_id)` & `AVERAGE(coding_experience_yrs)` in DAX. |
| **Q2** | **Which tech stack dominates production today?** | **JavaScript (79.29%)**, **PostgreSQL (61.1%)**, **AWS (57.69%)**, and **Node.js (49.0%)** lead current adoption. | Python `.explode()` normalized multi-select strings into bridge tables; DAX `Language Adoption %` divided distinct bridge users by `[Total Respondents]`. |
| **Q3** | **Where is developer demand heading next?** | **PostgreSQL (64.7%)** exceeds its current usage (61.1%), signaling rising momentum; **Go (30.04%)** and **Rust (29.70%)** lead emerging languages. | Mirrored bridge tables for `WantToWorkWith` vs. `HaveWorkedWith` columns, sliced cleanly across identical demographic filters. |
| **Q4** | **How do coding experience and geography impact pay?** | Median pay scales **4.2×** from **$26K (0–2 Yrs)** to **$109K (20+ Yrs)**; Senior Cohort median is **$95.00K**. | Used `MEDIAN()` instead of `AVERAGE()` in DAX to remove extreme salary skew; ordered cohorts via a numeric sort key. |
| **Q5** | **Which language yields the highest compensation?** | **Erlang** ranks #1 for highest paying language globally, demonstrating niche scarcity premium over high-volume tools like **JavaScript**. | Evaluated `[Median Annual Salary]` across `bridge_languages_current[Language]` while applying `TOPN` ranking. |

---

## 10. Strategic Findings & Senior Analyst Takeaways

1. **Median > Mean for Compensation Analytics:** Using arithmetic averages on global salary surveys produces misleading numbers driven by extreme executive outliers. Standardizing every KPI on **`MEDIAN`** guarantees defensible executive benchmarks (`$68.00K` overall; `$95.00K` senior).
2. **PostgreSQL's Net-Positive Retention Signal:** Unlike most languages whose aspiration percentage drops below current usage (e.g., JavaScript `79.29% → 61.24%`), **PostgreSQL actually rises (`61.1% → 64.7%`)**—making it the strongest developer-advocated database in the survey.
3. **Scarcity vs. Ecosystem Volume:** High-volume skills (**JavaScript, SQL, HTML/CSS**) drive hiring liquidity, while niche production skills (**Erlang**) command outlier compensation premiums.
4. **UX Built for Executive Adoption:** The custom **top-nav tab switcher**, consistent color palette, and one-click **Reset Filters** bookmark button eliminate slicer fatigue and allow stakeholders to move smoothly from macro demographics down to granular salary economics.

---

## 11. How to Reproduce This Pipeline

1. **Configure Environment:** Install Python 3.10+ dependencies:
   ```bash
   pip install pandas numpy sqlalchemy openpyxl pyodbc
   ```
2. **Run Data Profiling:** Open the raw survey extract in Excel / Power Query to verify encoding (`UTF-8`) and baseline row counts.
3. **Execute Python ETL:** Update your SQL database connection URI in the Python script and execute it to generate normalized `fact_respondents` and `bridge_*` tables.
4. **Validate in SQL:** Run row-count and null-check queries against the newly loaded Star Schema tables.
5. **Refresh Power BI:** Open the `.pbix` report, point *Transform Data → Data Source Settings* to your database instance, and click **Refresh**.