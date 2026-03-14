# 🚀 End-to-End Sales Data Pipeline & Analytics Dashboard

## 📌 Project Overview
This project demonstrates a complete data engineering lifecycle. I transformed a raw Kaggle sales dataset(Superstore Sales Dataset) into a structured SQLite database, applied business logic via SQL to calculate key performance indicators (KPIs), and built an interactive dashboard in Power BI.

The primary goal was to automate a manual reporting process, ensuring that any updates to the raw data would automatically flow through to the final visualizations.

## 🛠️ Tech Stack
* **Language:** Python 3.13
* **Database:** SQLite
* **Libraries:** Pandas, Openpyxl, Sqlite3
* **Visualization:** Power BI
* **Version Control:** Git & GitHub

## 🏗️ Pipeline Architecture
1.  **Data Ingestion (`1_ingest_data.py`):** Automated the loading of 9,000+ rows from `raw_data.csv` into a local SQLite database.
2.  **SQL Transformation (`2_queries.sql`):** * Cleaned column names with spaces (e.g., "Order ID").
    * **Feature Engineering:** Since the dataset lacked profit metrics, I implemented a 15% profit margin logic directly in SQL to generate `Estimated_Profit` and `Estimated_Cost`.
3.  **Data Export (`3_analytics.py`):** Bridged the SQL database back to Python to export a "Gold" standard Excel file for reporting.
4.  **Dashboarding:** Connected the final Excel output to Power BI to visualize sales trends and category performance.

## 📈 Key Insights
* Created a scalable system where a user can refresh the entire report by simply replacing the CSV file and running the scripts.
* Identified top-performing categories through SQL aggregation.
* Visualized profit distribution across different customer segments.

## 📂 Project Structure
```text
├── data/
│   └── raw_data.csv           # Raw source data
├── output/
│   └── clean_sales_data.xlsx  # Final processed data for Power BI
├── scripts/
│   ├── 1_ingest_data.py       # Database creation script
│   ├── 2_queries.sql          # SQL transformation logic
│   └── 3_analytics.py         # Automation & export script
└── README.md                  # Project documentation