# Lab: Evaluation Score Distribution Dashboard
**Tool used:** Tableau Desktop

## Dashboard Overview
This dashboard visualizes evaluation results for `gpt-4o-mini` acting as a customer service assistant for a fashion brand (StyleHub). The model was evaluated by `claude-haiku-4-5-20251001` as judge across 5 real-world customer service scenarios.

The dashboard contains 3 visualizations:

- **Score by Category** — Average score across the 3 evaluation criteria (empathy_acknowledgement, solution_completeness, tone_brand_voice). Shows that solution_completeness is the model's weakest area (avg 3.0/5).
- **Score by Test Case** — Stacked bar chart showing how each test case scored across all 3 criteria. Allows comparison of which scenarios the model handled better or worse.
- **Overall Score Ranking** — Overall judge score per test case, color-coded by critical failure flag. TC02 (Size Recommendation) is immediately visible as the only critical failure (score: 2.3/5).

An interactive filter by test case title allows stakeholders to drill down into individual scenarios.

## Data Source
See `data_source.md` for details. Data comes from `evaluation_results.json` produced during the LLM Judges Lab (Day 1), converted to `evaluation_data_clean.csv` for Tableau import.

## Files
| File | Description |
|------|-------------|
| `evaluation_score_dashboard.twbx` | Tableau packaged workbook |
| `dashboard_screenshot.png` | Screenshot of the final dashboard |
| `evaluation_data_clean.csv` | Cleaned CSV used as data source |
| `data_source.md` | Data source documentation |
| `reflection.md` | Reflection on communication layer principles |
