# Brazilian E-Commerce End-to-End Data Pipeline (Olist)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Architecture](https://img.shields.io/badge/Architecture-Medallion-0078D4?style=for-the-badge)

End-to-end data engineering and analytics pipeline built on the public **Olist Brazilian E-Commerce** dataset. Structured under the **Medallion Architecture (Bronze, Silver, Gold)**, the project covers raw data ingestion, exploratory analysis and cleaning in Python, analytical modeling in PostgreSQL, and executive KPI visualization in Power BI.

---

## Key Features

- **Medallion Architecture:** Clear separation of concerns across `01_bronze` (raw ingestion), `02_silver` (cleansed & conformed datasets), and `03_gold` (SQL analytical queries & Power BI reporting).
- **Automated Data Cleaning & Enrichment:** Standardized timestamps, handled missing values, deduplicated records, and generated curated fact/KPI tables (`fato_itens.csv`, `kpi_categoria.csv`, `kpi_estado.csv`, `kpi_mensal.csv`).
- **SQL Analytical Layer:** Dedicated PostgreSQL queries for overall KPIs, monthly revenue trends, and geographic performance by state.
- **Executive BI Dashboard:** Interactive Power BI report (`dashboard.pbix`) for financial, operational, and logistics storytelling.

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Ingestion & Processing** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) | Data cleaning, transformation, and exploratory data analysis (EDA) |
| **Analytical Storage** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) | Relational/analytical modeling and SQL KPI aggregations |
| **Visualization** | ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) | Interactive executive dashboards and business storytelling |
| **Version Control** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) | Source code and pipeline versioning |

---

## Architecture

### Directory Structure

```text
ecommerce-analytics/
├── 01_bronze/
│   └── README.md
├── 02_silver/
│   ├── notebooks/
│   │   └── 01_eda_limpeza.ipynb
│   ├── olist_processed/
│   │   ├── fato_itens.csv
│   │   ├── kpi_categoria.csv
│   │   ├── kpi_estado.csv
│   │   └── kpi_mensal.csv
│   └── README.md
├── 03_gold/
│   ├── power_bi/
│   │   └── dashboard.pbix
│   ├── sql/
│   │   ├── 01_kpis_gerais.sql
│   │   ├── 02_receita_mensal.sql
│   │   └── 03_receita_por_estado.sql
│   └── README.md
└── README.md
```

### Pipeline Flow

```mermaid
flowchart LR
    A["Raw Olist CSVs (01_bronze)"] --> B["Python / Pandas EDA & Cleaning (02_silver)"]
    B --> C["Curated Fact & KPI CSVs (olist_processed)"]
    C --> D["PostgreSQL Analytical Queries (03_gold/sql)"]
    D --> E["Power BI Executive Dashboard (03_gold/power_bi)"]
```

---

## Business Questions & Key Results

The Gold layer (`03_gold/sql` and `dashboard.pbix`) answers core e-commerce business questions:
- **Overall Revenue & Order Volume:** Total GMV, average ticket, and order volume across the dataset (`01_kpis_gerais.sql`).
- **Seasonality & Growth:** Monthly revenue evolution and peak sales periods (`02_receita_mensal.sql`).
- **Regional Performance:** Revenue and order distribution across Brazilian states (`03_receita_por_estado.sql`).
- **Category & Logistics Insights:** Top-performing product categories and delivery performance tracked in Power BI.

---

## How to Reproduce

1. **Clone the repository:**
   ```bash
   git clone https://github.com/moura07/ecommerce-analytics.git
   cd ecommerce-analytics
   ```

2. **Run the Silver Layer (Python / Jupyter):**
   - Install dependencies (`pandas`, `jupyter`) and execute `02_silver/notebooks/01_eda_limpeza.ipynb` to reproduce the curated datasets in `02_silver/olist_processed/`.

3. **Load & Query the Gold Layer (PostgreSQL):**
   - Import the processed CSVs from `02_silver/olist_processed/` into your PostgreSQL instance.
   - Execute the analytical scripts in `03_gold/sql/` (`01_kpis_gerais.sql`, `02_receita_mensal.sql`, `03_receita_por_estado.sql`).

4. **Open the Dashboard (Power BI):**
   - Open `03_gold/power_bi/dashboard.pbix` in Power BI Desktop and update the data source connection if needed.
