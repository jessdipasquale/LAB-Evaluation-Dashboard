# Reflection — Evaluation Score Distribution Dashboard

## How I applied the communication layer principles
The key decision was choosing what to **exclude**. The original data contained the judge's full reasoning, token counts, and API costs — none of which belong in a stakeholder dashboard. I surfaced only three things: scores per criterion, the overall score per scenario, and the critical failure flag. These directly answer what a manager needs to know: is the model good enough, where is it weak, and is anything critically broken?

## What I would do differently
With more data I would add a time axis to show improvement across model versions, and a KPI card with the overall average (3.54/5) at the top. I would also rename `solution_completeness` to something like "Response Completeness" — the only remaining element that would need explanation to a non-technical audience.
