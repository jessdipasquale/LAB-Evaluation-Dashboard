# Data Source

**Source:** `evaluation_results.json` from the LLM Judges Lab (Day 1)

**Content:** 5 test cases evaluating `gpt-4o-mini` as a StyleHub customer service assistant, judged by `claude-haiku-4-5-20251001`.

**Transformation:** The JSON was converted to a long-format CSV (`evaluation_data_clean.csv`) with one row per criterion per test case (20 rows total), suitable for Tableau import.

## CSV Columns

| Column | Type | Description |
|--------|------|-------------|
| `evaluation_id` | Text | Test case ID (TC01–TC05) |
| `title` | Text | Test case name |
| `category` | Text | Evaluation criterion (`empathy_acknowledgement`, `solution_completeness`, `tone_brand_voice`, `overall`) |
| `score` | Number | Score for this criterion (1–5 scale) |
| `overall_score` | Number | Overall judge score for the test case |
| `critical_failure` | Boolean | Whether the test case was flagged as a critical failure |
| `date` | Date | Evaluation run date (2026-03-16) |
| `candidate_model` | Text | Model being evaluated (gpt-4o-mini) |
| `judge_model` | Text | Judge model (claude-haiku-4-5-20251001) |

## Categories (criteria)
- **empathy_acknowledgement** — Does the response show genuine empathy?
- **solution_completeness** — Is the solution complete and actionable?
- **tone_brand_voice** — Does the tone match the brand's premium positioning?
- **overall** — Weighted overall score from the judge
