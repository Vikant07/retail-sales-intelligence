# Retail Sales Intelligence

**Portfolio project | Python · SQL · Power BI**

An exploratory retail analytics project using the Global Superstore business scenario. The intended analysis covers sales, profit, product contribution, customer segments, geography, discounts, shipping, and time trends.

> **Repository status (reviewed 23 Dec 2026):** The Python notebook, SQL script, business-problem brief, executive presentation, and four dashboard screenshots are present. The two CSV files and the PBIX file previously listed in this repository were only 2-byte placeholders and have been removed because they were not usable source artifacts. The editable Power BI model and source data are therefore not currently included.

## Business questions
- Which categories, sub-categories, and products contribute sales and profit?
- Which products or segments show negative aggregate profit?
- How do customers, regions, markets, and shipping modes compare?
- How do sales and profitability change over time?
- How should discounting be evaluated alongside profit rather than sales alone?

## Project assets
| Asset | Path |
|---|---|
| Python notebook | [python/retail-sales-analysis.ipynb](python/retail-sales-analysis.ipynb) |
| SQL analysis | [sql/Retail_Sales_Intelligence_SQL_Analysis.sql](sql/Retail_Sales_Intelligence_SQL_Analysis.sql) |
| Dashboard screenshots | [PowerBI folder](PowerBI/) |
| Business problem brief | [report/Retail_Sales_Intelligence_Business_Problem.pdf](report/Retail_Sales_Intelligence_Business_Problem.pdf) |
| Executive presentation (PDF) | [report/Retail_Sales_Intelligence_Executive_Presentation.pdf](report/Retail_Sales_Intelligence_Executive_Presentation.pdf) |
| Executive presentation (PPTX) | [report/Retail_Sales_Intelligence_Executive_Presentation.pptx](report/Retail_Sales_Intelligence_Executive_Presentation.pptx) |

## Tools and methods
- **Python / Pandas:** data preparation and exploratory analysis (as implemented in the notebook).
- **SQL:** retail KPI and segment queries.
- **Power BI:** dashboard visuals are represented by the screenshots; the editable PBIX file is currently unavailable.

## How to reproduce
1. Obtain the Global Superstore dataset from a source whose licence permits your intended use.
2. Record the original dataset URL, version, licence, row count, and schema in the data documentation.
3. Place the authorised CSV at data/raw_Global_Superstore.csv. The notebook checks this local path first and retains the previous Kaggle path as a fallback.
4. Import the same dataset into your SQL database and verify the table and column names before running the SQL script.
5. Rebuild or restore the Power BI report in Power BI Desktop, validate the model and DAX measures, and upload a working PBIX file.

## Important limitations
- Do not rely on headline KPI figures until they have been recalculated from the restored source dataset.
- Screenshots are visual evidence only; they do not prove that an editable dashboard model is available or that every measure has been tested.
- Do not claim that a discount caused a change in profit without an appropriate causal design.
- Dataset currency, exact source version, and reproduction steps must be recorded before publishing final financial conclusions.

## Recommended completion checklist
- [ ] Restore the actual Global Superstore CSV (not an empty placeholder).
- [ ] Validate row counts, date range, duplicate order/product keys, and missing values.
- [ ] Execute the SQL script and record the database/version used.
- [ ] Rebuild and validate the PBIX model, relationships, DAX measures, and slicers.
- [ ] Recalculate every KPI shown in the report and screenshots.
- [ ] Replace generated screenshot filenames with descriptive page names.

---
**Author:** Vikant Kumar
**Domain:** Retail analytics / business intelligence