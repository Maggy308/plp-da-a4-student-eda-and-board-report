# PLP Data Analytics — A4 Student EDA and Board Report

This repository demonstrates a structured exploratory data analysis workflow and a separate executive-style sales analysis using reproducible synthetic datasets.

## Project structure

- `generate_data.py` — creates the two deterministic datasets.
- `student_eda.ipynb` — student performance EDA: grain and data types, data quality, univariate statistics, Pearson/Spearman relationships, group comparisons, county pass-proxy crosstab, attendance/study segmentation, confounding discussion and hypotheses.
- `board_report.ipynb` — Duka Electronics sales analysis and board-facing findings.
- `dashboard.md` — Looker Studio build specification.
- `analysis_summary.txt` — reference summary of generated dataset results.
- `figures/` — charts generated when notebooks are run.
- `reports/` — location for exported reports.

## Setup

Use Python 3.10 or later.

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate
pip install -r requirements.txt
python generate_data.py
jupyter notebook
```

Open `student_eda.ipynb` and `board_report.ipynb` from the repository root. Restart the kernel and select **Run All**. The notebooks expect the generated CSV files to be in the project root.

## Data grain and scope

- Student dataset: one row per student; 1,200 synthetic records; no time field.
- Duka dataset: one row per order; 1,000 synthetic records; dates range from 1 January to 29 June 2026.
- The final June sales month is partial. The notebooks explicitly label this limitation.

## Key analytical safeguards

- Student IDs are identifiers and are excluded from numeric correlation.
- The maths score threshold of 60 is an exercise-specific proxy, not an official pass standard.
- Correlation and within-group comparisons do not establish causation.
- The data are simulated and must not be presented as actual evidence about Kenyan students or real business performance.
- Revenue is quantity multiplied by unit price. No cost, discount, return or inventory fields are supplied, so profit and stock availability cannot be inferred.

## Main outputs

Running the notebooks creates charts under `figures/` and exports `duka_dashboard_data.csv` for Looker Studio.

## Reproducibility

The random seeds are fixed in `generate_data.py`. Re-running the generator recreates the same synthetic datasets.
