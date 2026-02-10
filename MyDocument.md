# NYC Jobs Analytics – Learnings, Challenges & Deployment

## Project Overview
PySpark-based analytics pipeline for NYC government job postings (nyc-jobs.csv). Covers data exploration, KPI analysis, feature engineering, and processed data export.

---

## Learnings

### 1. **Data Structure**
- 28 source columns, ~2946 rows
- **Numerical:** Job ID, # Of Positions, Salary Range From/To
- **Categorical:** Agency, Posting Type, Job Category, Level, Full-Time/Part-Time, Salary Frequency
- **Text:** Job Description, Minimum Qual Requirements, Preferred Skills (long-form)
- **Dates:** Posting Date, Post Until, Posting Updated, Process Date (ISO timestamps)

### 2. **Salary Handling**
- Salaries use three frequencies: Annual, Hourly, Daily
- All salaries normalized to annual USD: Hourly × 40 × 52, Daily × 260

### 3. **Degree Extraction**
- Regex-based parsing of "Minimum Qual Requirements"
- Levels: PhD (4) > Master (3) > Bachelor (2) > High School (1) > No Degree Specified (0)

### 4. **Skills Parsing**
- Preferred Skills parsed from comma-separated text
- Filtered skills with ≥2 postings for more stable averages

---

## Challenges & Considerations

| Challenge | Approach |
|-----------|----------|
| **Encoding issues** (e.g. â€™) | Text normalization in degree extraction |
| **Null Preferred Skills** | Return empty array instead of failing |
| **"Last 2 years" for KPI 5** | Max year in data minus 2 (data ends ~2019) |
| **"US market" for KPI 6** | NYC dataset used as proxy for US market |
| **Salary nulls** | Coalesce and filtering in aggregations |
| **Job Category blanks** | Grouped under null/empty; counted in exploration |

---

## Assumptions

1. **Data scope:** NYC government jobs only; no private-sector data.
2. **Salary:** Midpoint of Salary Range From–To used as representative salary.
3. **Degree:** Parsed from Minimum Qual Requirements; possible misclassification.
4. **Skills:** Comma-separated; parsing may miss some patterns (e.g. bullet lists).
5. **Time window:** "Last 2 years" = max year in data − 2.
6. **Duplicate postings:** Internal/External variants kept; deduplication not applied.

---

## Feature Engineering (3 Techniques)

1. **Degree level (degree_required, degree_num)** – Ordinal from Minimum Qual Requirements.
2. **Skills tokenization (skills)** – Array of skills from Preferred Skills.
3. **Average annual salary (avg_annual_salary)** – Midpoint of salary range, normalized to annual.

---

## Feature Removal Rationale

| Removed | Reason |
|---------|--------|
| Job Description | Long text, low analytical value for KPIs |
| Preferred Skills | Replaced by `skills` array |
| Salary Range From/To | Replaced by annual_salary_from/to and avg_annual_salary |
| Process Date | ETL metadata, not used in analysis |

---

## Deployment Proposals

### Option 1: Local / Notebook
- Run notebook in Jupyter/VS Code
- Export processed CSV to `nyc_jobs_processed.csv`

### Option 2: Spark Submit (Batch)
```bash
# Convert notebook to .py if needed, then:
spark-submit --master local[*] nyc_jobs_pipeline.py
```

### Option 3: Airflow DAG
- Daily/weekly DAG
- Tasks: load CSV → clean → feature engineering → save to DB/object storage
- Use `SparkSubmitOperator` or `KubernetesPodOperator` with Spark image

### Option 4: Databricks
- Notebook → Databricks job
- Schedule with cron or trigger
- Write outputs to Delta Lake or ADLS/S3

### Option 5: AWS Glue / Azure Synapse
- ETL job with PySpark
- Input: S3/ADLS CSV
- Output: Parquet/Delta + catalog

---

## How to Trigger the Code

### One-time / Manual
```bash
# From assignment directory
cd "Assignment D4Insight"
jupyter nbconvert --to notebook --execute Assignment.ipynb --output Assignment-executed.ipynb
```

### Run Tests
```bash
pip install pytest pyspark
python -m pytest test_nyc_jobs.py -v
```

### Scheduled (Cron)
```bash
# Daily at 2 AM
0 2 * * * cd /path/to/Assignment\ D4Insight && /path/to/python -c "
from run_pipeline import run_full_pipeline
run_full_pipeline()
"
```

### CI/CD (e.g. GitHub Actions)
```yaml
- name: Run tests
  run: python -m pytest test_nyc_jobs.py -v
- name: Run pipeline (optional)
  run: jupyter nbconvert --to notebook --execute Final-Copy1.ipynb
```

---

## Output Artifacts

- **nyc_jobs_processed.csv** – Processed dataset with engineered features
- **KPI DataFrames** – In-memory results for visualization and reporting
