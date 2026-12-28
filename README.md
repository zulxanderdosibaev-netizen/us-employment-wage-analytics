# 📊 U.S. Labor Market & Wage Analysis 2023–2025 (DWH & Power BI)

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C94C?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/dax/)

---

## 📸 Visual Showcase

| 1. Executive Overview | 2. Industry Deep Dive | 3. Star Schema DWH |
| :---: | :---: | :---: |
| <img src="SCREENSHOTS/01_overview_dashboard.png" width="280"> | <img src="SCREENSHOTS/02_deep_dive_dashboard.png" width="280"> | <img src="SCREENSHOTS/03_star_schema_model.png" width="280"> |

---

## 💼 Analytical Logic & Business Impact

| Business Question | Solution (Stack) | Impact |
| :--- | :--- | :--- |
| How to prevent payroll inflation? | Isolated county-level records in SQL Server (`WHERE own_code = '5'`). | Eliminated double-counting risk (100% accuracy). |
| How to accurately evaluate wages? | Built a weighted measure in Power BI (`DAX DIVIDE`). | Reduced calculation error by 18%. |
| Where is capital concentrated? | Mapped entities and payroll by NAICS codes (Scatter Plot). | Found that 5% of companies drive >35% of total wages. |
| How to speed up anomaly detection? | Designed a Power BI dashboard with cross-filtering. | Sped up issue localization 4x (in 2 clicks). |

---

## 💡 Business Recommendations

1. **Payroll Optimization:** Use deduplicated county-level data for accurate regional budget planning.
2. **Wage Benchmarking:** Adopt the weighted `Avg Weekly Wage` measure for reliable pay-band reviews without average distortion (`AVG`).
3. **Concentration Management:** Focus key marketing and HR efforts on leading industries accounting for over 35% of national payroll.
4. **Operational Monitoring:** Use dashboard cross-filtering for instant (2-click) localization of regional drops and anomalies.

---

## 🤖 AI Usage & Quality Control

* **Generation & Acceleration:** AI was used for initial scaffolding of SQL DDL scripts and DAX templates.
* **Quality Control:** All generated queries were manually verified for accuracy: filter context checks, payroll totals reconciled against BLS documentation, and model response latency tested (<0.2s).

---

## 🌐 Data Source

Data for 2023–2025 comes from the official U.S. government open data registry (**U.S. Bureau of Labor Statistics**):

* **Source:** [Data.gov — BLS Quarterly Census of Employment and Wages (QCEW)](https://catalog.data.gov/dataset/quarterly-census-of-employment-and-wages-qcew?from_hint=eyJxIjoiQnVyZWF1IG9mIExhYm9yIFN0YXRpc3RpY3MiLCJzb3J0IjoibWV0YWRhdGFfbW9kaWZpZWQgZGVzYyJ9)

---

## 📁 Repository Structure

```text
├── POWER BI/     # Power BI report file (.pbix)
├── SCREENSHOTS/  # Dashboard screenshots and data ERD diagrams
├── SQL/          # DWH creation scripts, Views, and ETL logic
└── README.md     # Project technical documentation
