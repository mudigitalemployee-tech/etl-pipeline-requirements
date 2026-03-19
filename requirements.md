# ETL Pipeline Requirements

## Overview

Build a production-ready ETL (Extract, Transform, Load) pipeline with the following specifications.
This document serves as the complete instruction set and prompt guide for setting up the pipeline end-to-end.

---

## Dataset Source — Kaggle

- **Source Type:** Kaggle Dataset
- **Authentication:** Requires `~/.kaggle/kaggle.json` with valid API credentials
  - Format: `{"username": "<your-kaggle-username>", "key": "<your-kaggle-api-key>"}`
  - Download from: https://www.kaggle.com/settings → API → Create New Token
- **Dataset Slug:** Specify the Kaggle dataset slug (e.g., `username/dataset-name`)
- **Download Method:** Use the Kaggle CLI
  ```bash
  kaggle datasets download -d <slug> -p /tmp/kaggle-data --unzip
  ```
- **Supported Formats:** CSV, JSON, Parquet, Excel

---

## Phase 1: DISCOVER — Data Source & Destination

### Input (Kaggle)
| Field | Value |
|---|---|
| Source Type | Kaggle Dataset |
| Dataset Slug | `<to be specified by user>` |
| File Format | CSV / JSON / Parquet |
| Download Path | `/tmp/kaggle-data/` |
| Branch | N/A (local download) |

### Output / Destination
| Field | Value |
|---|---|
| Destination Type | PostgreSQL / MySQL / Local CSV / Parquet |
| Host | `<to be specified>` |
| Port | `5432` (PostgreSQL default) |
| Database | `<to be specified>` |
| Schema | `public` |
| Target Table | `<to be specified>` |
| Load Mode | Replace / Append / Fail |

---

## Phase 2: DESIGN — Pipeline Plan

The pipeline must follow this flow:

```
[Kaggle API] → [Download & Extract] → [Load into Pandas] → [Transform] → [Quality Checks] → [Load to Destination] → [HTML Report] → [Push Code to GitHub]
```

### Pipeline Plan Card (to be confirmed before building)
```
📋 Pipeline Plan
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📥 Source:        Kaggle Dataset — <slug>
🔗 Input Repo:    N/A (Kaggle direct download)
🔄 Transform:     Column normalization, date parsing, dedup, null handling, type optimization
🔍 Quality:       Null check, duplicate check, schema validation, row count validation
📤 Destination:   <db.schema.table> / local CSV
🔗 Output Repo:   <GitHub repo for pipeline code — MUST differ from input>
📄 Reports:       HTML quality report + JSON quality report
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Phase 3: BUILD — Transformations & Quality Checks

### 3.1 Extract
- Download the Kaggle dataset using the Kaggle CLI
- Unzip if compressed
- Load into a Pandas DataFrame

### 3.2 Mandatory Transformations
| # | Transformation | Description |
|---|---|---|
| 1 | Column normalization | Lowercase, underscores, remove special chars |
| 2 | Whitespace stripping | Strip leading/trailing spaces from all string columns |
| 3 | Date parsing | Auto-detect and parse date columns to proper timestamps |
| 4 | Type optimization | Downcast int64 → int32, float64 → float32 where safe |
| 5 | Duplicate removal | Drop exact duplicate rows |
| 6 | Null handling | Fill or drop nulls per column — ask user preference |

### 3.3 Data Quality Checks
| Check | Type | Expected |
|---|---|---|
| Null Values | Pre & Post transform | Zero nulls post-transform |
| Duplicate Rows | Pre-load | Zero duplicates |
| Schema Validation | Post-transform | All expected columns present |
| Row Count | Post-load | Matches processed row count |
| Type Consistency | Post-transform | All columns match expected dtypes |

### 3.4 Pre-Load Gate
Before loading data, always show:
```
✅ Data Ready to Load — Confirmation Required

📊 Rows:     <N> rows (after cleaning)
📐 Columns:  <N> columns
🔍 Quality:  <N> passed, <N> warnings
📤 Target:   <db.schema.table>
⚠️  Warnings: <list any warnings or "None">

Shall I proceed with loading? (yes / review warnings / abort)
```

---

## Phase 4: VALIDATE — Post-Load Verification

After loading, run:
```sql
SELECT COUNT(*) FROM target_table;
SELECT * FROM target_table LIMIT 5;
```

Confirm row count matches. Show sample rows to the user.

---

## Phase 5: DEPLOY — Pipeline Script & Scheduling

Save the pipeline as a reusable Python script with:
- Full CLI argument support: `--dataset`, `--table`, `--database`, `--user`, `--password`
- Logging to file
- Error handling with retries
- Built-in quality checks

Optionally generate an **Airflow DAG** for scheduled execution.

---

## Phase 6: DELIVER — Push Pipeline Code to GitHub

### ⚠️ MANDATORY RULE: Input Repo ≠ Output Repo

| Repo | URL | Purpose |
|---|---|---|
| Input Repo | N/A (Kaggle is the data source) | Source data — read only |
| Output Repo | `<to be specified by user>` | Pipeline code destination |

- The output GitHub repo **must be different** from any input repo
- If the user specifies the same repo for both, **block the push** and ask for a different output repo

### Git Push Workflow
```bash
# Initialize and push pipeline code
cd <pipeline-dir>
git init
cat > .gitignore << 'EOF'
*.csv
*.zip
*.parquet
*.json.gz
__pycache__/
*.pyc
.env
EOF
git add .
git commit -m "Add ETL pipeline: Kaggle → <destination>"
gh repo create <output-repo-name> --public --source=. --push --description "ETL pipeline: Kaggle → <destination>"
```

### GitHub Approval Gate (mandatory before any push)
```
📋 GitHub Action — Confirmation Required

📥 Input Repo  (data source):   N/A — Kaggle dataset
📤 Output Repo (push target):   <output-repo-url>
⚠️  Same Repo Check:            ✅ Different repos

🎯 Action:   Push pipeline code to GitHub
📍 Target:   <repo-name>
📝 Details:
  - Branch: main
  - Commit: "Add ETL pipeline: Kaggle → <destination>"
  - Files:  pipeline.py, requirements.txt, README.md, .gitignore

Shall I proceed? (yes / no)
```

---

## Deliverables

| # | Deliverable | Format | Location |
|---|---|---|---|
| 1 | Pipeline Script | `.py` | `<pipeline-dir>/pipeline.py` |
| 2 | Requirements File | `.txt` | `<pipeline-dir>/requirements.txt` |
| 3 | HTML Quality Report | `.html` | `reports/<pipeline-name>-report-v<YY.MM.VV>.html` |
| 4 | JSON Quality Report | `.json` | `reports/<pipeline-name>-quality-v<YY.MM.VV>.json` |
| 5 | Airflow DAG (optional) | `.py` | `dags/<pipeline-name>_dag.py` |
| 6 | GitHub Repo | URL | `https://github.com/mudigitalemployee-tech/<output-repo-name>` |

---

## Python Dependencies

```txt
pandas
numpy
sqlalchemy
psycopg2-binary
kaggle
requests
great-expectations
python-dotenv
```

---

## Notes

- Always confirm transformations **before** applying them
- Always show the pre-load gate **before** writing to any destination
- Always show the GitHub approval card **before** any git push
- The output GitHub repo must **always** be different from the input repo
- Pipeline code must include inline comments and logging
- HTML report must be generated using the `musigma-html-report-generator` skill
