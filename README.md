# Uneven Intelligence: Income Groups, ICT Talent & Global AI Publications (2014–2022)

> **Analytical Data Warehouse** integrating World Bank, OECD, and UNESCO datasets into a star-schema mart to examine cross-country patterns in AI research output and ICT graduate share across income groups — including COVID-19 period analysis.

---

## Business Problem

Does a country's income level or ICT talent pipeline determine its AI research output? This project builds a reproducible SQL data mart to answer three policy-relevant questions:

- **RQ1:** How does AI research output differ across World Bank income groups (2014–2022)?
- **RQ2:** Is ICT graduate share associated with AI publication output?
- **RQ3:** Did COVID-19 (2020–2022) change AI output and ICT graduate shares?

---

## Dataset

| Source | Dataset | Coverage |
|---|---|---|
| World Bank | Country income classifications (Low / Lower-Middle / Upper-Middle / High) | 1987–2024 |
| Our World in Data (OWID) | Annual AI scholarly publications by country | 2014–2022 |
| UNESCO UIS | Tertiary graduates in ICT as % of all graduates | 2010–2022 |

**Final analytical set:** 65 countries × 9 years = 585 country-year observations

---

## Star Schema Design

A classic star schema with one fact table and three dimension tables:

```
DIM_Time          DIM_Country         DIM_IncomeStatus
----------        -----------         ----------------
date_id (PK)      country_id (PK)     income_id (PK)
year              country_code        country_id (FK)
is_covid          country_name        date_id (FK)
                                      income_group
                        |
                  FACT_AI_ICT
                  -----------
                  country_id (FK)
                  date_id (FK)
                  articles
                  ict_pct
                  income_id (FK)
                  ai_intensity  -- derived: articles / ict_pct
```

**Grain:** One record per country per year

**Key measures:**
- `articles` — AI scholarly publications (OWID)
- `ict_pct` — ICT graduates as % of all tertiary graduates (UNESCO)
- `ai_intensity` — publications per percentage point of ICT graduates (derived)

---

## ELT Pipeline

### Extract
- World Bank income data reshaped from wide to long format using Excel Power Query
- AI publications and UNESCO graduate data imported directly as CSV into SQLite staging tables

### Load
- Regional aggregates removed
- Country codes standardised to ISO3 format
- Missing/invalid rows excluded or retained as NULL
- Indexes created on `(CountryCode, Year)` for join performance

### Transform
- Dimension tables built from cleaned staging data
- `is_covid` flag derived: 1 = 2020–2022, 0 = 2014–2019
- Fact table populated with surrogate keys and derived `ai_intensity`
- Validation view `vw_full_countries` restricts to countries with complete 9-year records

---

## SQL Analytics & Key Results

### RQ1 — AI Output by Income Group

```sql
SELECT
  COALESCE(di.income_group, 'Unknown') AS income_group,
  COUNT(*)                              AS n_obs,
  ROUND(AVG(f.articles), 2)            AS avg_articles,
  SUM(f.articles)                       AS total_articles,
  ROUND(AVG(f.ict_pct), 2)             AS avg_ict_pct
FROM FACT_AI_ICT f
JOIN vw_full_countries v ON v.country_id = f.country_id
LEFT JOIN DIM_IncomeStatus di ON di.income_id = f.income_id
GROUP BY COALESCE(di.income_group, 'Unknown')
ORDER BY avg_articles DESC;
```

| Income Group | n_obs | Avg Articles | Total Articles | Avg ICT % |
|---|---|---|---|---|
| Lower-Middle | 162 | 19,140 | 3,101,340 | 5.40 |
| High | 195 | 935 | 182,325 | 4.50 |
| Upper-Middle | 156 | 581 | 90,636 | 3.35 |
| Low | 39 | 8.70 | 339 | 0.13 |

> Lower-middle income mean is inflated by outliers (India, Vietnam). Median output ≈ 500 gives a more typical picture.

---

### RQ2 — ICT Graduate Share vs AI Output (Pearson's r)

```sql
WITH base AS (
  SELECT CAST(f.ict_pct AS REAL) AS x, CAST(f.articles AS REAL) AS y
  FROM FACT_AI_ICT f
  JOIN vw_full_countries v ON v.country_id = f.country_id
  WHERE f.ict_pct IS NOT NULL AND f.articles IS NOT NULL
),
stats AS (
  SELECT COUNT(*) AS n, SUM(x) AS sumx, SUM(y) AS sumy,
         SUM(x*y) AS sumxy, SUM(x*x) AS sumx2, SUM(y*y) AS sumy2
  FROM base
)
SELECT
  (n*sumxy - sumx*sumy) /
  NULLIF(SQRT((n*sumx2 - sumx*sumx) * (n*sumy2 - sumy*sumy)), 0) AS pearson_r
FROM stats;
```

**Result: Pearson's r = 0.093** — very weak positive correlation

> Increasing ICT graduate share alone does not reliably predict AI output. Research funding, policy frameworks, and institutional capacity matter more.

---

### RQ3 — COVID-19 Impact

```sql
WITH s AS (
  SELECT t.is_covid,
         AVG(f.articles) AS avg_articles,
         AVG(f.ict_pct)  AS avg_ict_pct
  FROM FACT_AI_ICT f
  JOIN vw_full_countries v ON v.country_id = f.country_id
  JOIN DIM_Time t ON t.date_id = f.date_id
  GROUP BY t.is_covid
)
SELECT
  (SELECT avg_articles FROM s WHERE is_covid=1) -
  (SELECT avg_articles FROM s WHERE is_covid=0) AS Dif_articles,
  (SELECT avg_ict_pct  FROM s WHERE is_covid=1) -
  (SELECT avg_ict_pct  FROM s WHERE is_covid=0) AS Dif_ict_pct;
```

| Metric | Change (COVID vs Pre-COVID) |
|---|---|
| Avg AI Articles | **+1,704 per country-year** |
| Avg ICT Graduate % | **+0.76 percentage points** |

> AI research and ICT education both grew during COVID-19 — showing sector resilience rather than disruption.

---

## Key Findings

1. **Income alone doesn't explain AI output** — lower-middle income countries lead in mean output due to large outliers like India, not systemic advantage
2. **ICT talent share has minimal impact** (r = 0.093) — policy, funding, and collaboration networks are stronger drivers
3. **COVID-19 didn't disrupt AI research** — output and ICT graduate shares both increased during 2020–2022
4. **High-income countries show consistent output** — suggesting stable research infrastructure regardless of year

---

## Tools Used

![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)

- **Database:** SQLite
- **ELT:** SQL + Excel Power Query (wide-to-long reshaping)
- **Schema:** Star schema with surrogate keys and referential integrity
- **Analytics:** Aggregation, Pearson correlation in SQL, COVID period flagging

---

## Repository Structure

```
.
├── Group_Projcet_db.sql       # Full ELT pipeline + analytics queries
├── SQL_Project_Report_702.pdf # Full project report
└── README.md
```

---

## How To Run

1. Open **DB Browser for SQLite** (free download at sqlitebrowser.org)
2. Create a new database
3. Open `Group_Projcet_db.sql` → Run all
4. Import CSV files when prompted (World Bank, OWID, UNESCO datasets)
5. Run the three analytics queries for RQ1, RQ2, RQ3

---

## Academic Context

- **Course:** BUSINFO 702 — Information Management, University of Auckland
- **Semester:** Q3 2025
- **Role:** Star schema design, ELT pipeline development, SQL analytics, and report writing

---

*Project by Sai Krishna Sudarsan | Master of Business Analytics, University of Auckland*
