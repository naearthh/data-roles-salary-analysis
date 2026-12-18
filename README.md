# Data Roles Salary Analysis (2020–2022) — HR Compensation Benchmarking

An end-to-end HR compensation benchmarking project analyzing **607 global salary records across 50 data roles (2020–2022)** using DataCare, SQL, and Microsoft Power BI.

![Data Roles Salary Analysis Dashboard Preview](dashboard_preview.png)

---

## Project Description & Objectives

Compensation benchmarking in the data industry requires looking beyond simple headline averages. Executive-level outliers can heavily skew mean salaries, while the rapid shift toward remote work between 2020 and 2022 fundamentally reshaped pay structures across experience tiers and company sizes. This project delivers a structured, statistically sound benchmark to support data-driven HR and hiring decisions.

### Core Objectives
1. **Benchmark Compensation**: Compare global salary distributions across **4 experience levels** (Entry, Mid, Senior, Executive) and **3 company sizes** (Small, Medium, Large).
2. **Statistical Rigor**: Contrast **Mean vs. Median** salary figures to identify skew and prevent executive-level outliers from distorting compensation bands.
3. **Track Market Trends**: Measure year-over-year salary growth and remote work adoption shifts from **2020 to 2022**.

---

## End-to-End Workflow

```text
[1. DataCare Audit] ──▶ [2. SQL Benchmarking] ──▶ [3. Power BI Dashboard] ──▶ [4. Executive PDF]
```

1. **Stage 1 — Data Auditing & Cleaning (`DataCare`)**
   Audited raw salary records for consistency, missing values, and standardization using **DataCare**, producing the analysis-ready dataset [`data_analyst_salary_dashboard.csv`](data_analyst_salary_dashboard.csv).

2. **Stage 2 — SQL Exploration & Benchmarking (`Jupyter Notebook`)**
   Executed structured SQL queries in [`Data_Analyst_Salary_Analysis_SQL_Project.ipynb`](Data_Analyst_Salary_Analysis_SQL_Project.ipynb) to aggregate compensation benchmarks, compare Mean vs. Median metrics, and evaluate market shifts across work settings and company sizes.

3. **Stage 3 — Interactive Visualization (`Microsoft Power BI`)**
   Built an interactive executive dashboard in [`Data_Roles_Salary_Analysis_Dashboard.pbix`](Data_Roles_Salary_Analysis_Dashboard.pbix) featuring:
   - **4 KPI Cards** summarizing headline compensation and workforce metrics
   - **Interactive Slicers** for *Work Year*, *Work Setting*, and *Company Size*
   - **Bar Chart** comparing compensation across experience levels and roles
   - **Donut Chart** illustrating work setting distribution
   - **Area Chart** tracking year-over-year salary and remote adoption trends (2020–2022)
   - **Heatmap Matrix** cross-referencing experience level against company size

4. **Stage 4 — Executive Documentation (`PDF Report`)**
   Exported a clean, static executive summary report ([`Data_Roles_Salary_Analysis_Dashboard.pdf`](Data_Roles_Salary_Analysis_Dashboard.pdf)) ready for offline review and stakeholder distribution.

---

## Key Insights

- **Mid to Senior Jump**: The largest core career compensation leap occurs from Mid-level to Senior-level (**+$51K**). For Executive-level benchmarking, the **Median ($171K)** should be prioritized over the **Mean ($199K)** to eliminate upward distortion from extreme executive outliers.
- **Remote Dominance**: **Fully Remote** roles represent **62.8%** of all records (**381 records**) and command the highest average salary (**$122K**) across work settings.
- **Company Size Competitiveness**: At the Mid-level tier, **Medium-sized companies ($90K)** compete closely with **Large enterprises ($98K)**, whereas **Small companies ($51K)** trail significantly behind.
- **2022 Market Surge**: Average compensation rose to **$125K in 2022**, moving in tandem with a surge in remote work adoption (**71.7%**).

---

## Repository Structure

```text
data-roles-salary-analysis/
├── Data_Analyst_Salary_Analysis_SQL_Project.ipynb   # Stage 2: SQL exploration & benchmarking queries
├── data_analyst_salary_dashboard.csv                # Stage 1: Audited & cleaned dataset (607 records)
├── Data_Roles_Salary_Analysis_Dashboard.pbix        # Stage 3: Interactive Microsoft Power BI dashboard
├── Data_Roles_Salary_Analysis_Dashboard.pdf         # Stage 4: Static executive summary report
├── dashboard_preview.png                            # High-resolution dashboard preview image
└── README.md                                        # Project overview, workflow, insights & usage guide
```

---

## Documentation & How to Use

- **Quick Executive Review (PDF)**
  Open [`Data_Roles_Salary_Analysis_Dashboard.pdf`](Data_Roles_Salary_Analysis_Dashboard.pdf) directly in GitHub or any PDF viewer for a fast, static snapshot of the dashboard and key metrics.

- **Interactive Exploration (Power BI Desktop)**
  1. Download [`Data_Roles_Salary_Analysis_Dashboard.pbix`](Data_Roles_Salary_Analysis_Dashboard.pbix) (alongside [`data_analyst_salary_dashboard.csv`](data_analyst_salary_dashboard.csv) if refreshing the data source).
  2. Open the `.pbix` file in **Microsoft Power BI Desktop**.
  3. Use the *Work Year*, *Work Setting*, and *Company Size* slicers to dynamically filter all visuals and KPIs.

- **Review SQL Queries (Jupyter Notebook)**
  Open [`Data_Analyst_Salary_Analysis_SQL_Project.ipynb`](Data_Analyst_Salary_Analysis_SQL_Project.ipynb) directly on GitHub to read the SQL queries and outputs, or run it locally in **Jupyter Notebook / JupyterLab / VS Code** with Python installed.

---

## Tools & Data Source

- **Tools**: DataCare, SQL (Python / Jupyter Notebook), Microsoft Power BI Desktop
- **Data Source**: MySkill E-Learning — *SQL for Data Analysis* (Rizki Basuki) | 607 Global Salary Records | Audited with DataCare
- **Author**: Nur Nabila — [github.com/nabilaanur](https://github.com/nabilaanur)
