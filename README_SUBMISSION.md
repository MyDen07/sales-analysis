# Sales Analysis — AAL (Q4 2020)

**Author:** Danish Zahir Ismail
**Course:** Simplilearn — AI/ML (Applied Data Science with Python)
**Date:** 2025-11-06

## What’s inside
- `Sales_Analysis_AAL_Q4_2020.ipynb` — full analysis (clean, reproducible)
- `reports/Sales_Analysis_AAL_Q4_2020_Report.html` — one-click executive report
- `data/clean/aal_sales_q4_2020_clean.csv` — cleaned dataset used in the notebook
- `figures/` — all exported visuals (boxplots, distributions, dashboard, etc.)
- `reports/W_executive_insights.md` & `reports/X_recommendations.md` — narrative
- `requirements.txt` — exact library versions

## Reproduce
```bash
pip install -r requirements.txt
jupyter lab
```
Open the notebook and run all cells.

## Notes
- Time features: daily, ISO week, monthly (Oct/Nov/Dec), Q4 rolls.
- Visuals include the required **box plot** and **Seaborn distribution**.
- Executive dashboard summarizes State×Group heatmap, monthly bars, daily trend with 7-DMA, and time-of-day peaks.
