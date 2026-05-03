# Public Health Data Pipeline

A complete ETL data pipeline analysing 1 million global health records 
using Python, Pandas, SQLite and Seaborn.

## What This Project Does
- Extracts 1M rows of global health data from CSV
- Cleans and transforms data with Pandas
- Checks for nulls and outliers
- Loads into SQLite database
- Analyses with SQL queries
- Visualises insights with Seaborn charts
- Compares health indicators across 6 major countries

## Tools Used
- Python
- Pandas
- SQLite
- Seaborn
- Matplotlib
- Jupyter Notebook

## Key Findings
- Parkinson's Disease has the highest mortality rate
- South Korea leads in healthcare quality
- 50 countries and 20 diseases tracked
- Average global recovery rate: 74.5%

## How to Run
1. Clone this repository
2. Install requirements: `pip install pandas seaborn matplotlib`
3. Place Global Health Statistics.csv in data/ folder
4. Open pipeline.ipynb in Jupyter Notebook
5. Run all cells from top to bottom