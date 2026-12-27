# COVID-19 Global Dashboard | Tableau Data Analytics Project
> **Live Interactive Dashboard:** [View COVID-19 Analytics Dashboard on Tableau Public](https://public.tableau.com/app/profile/subhadip.talukdar/viz/COVID-19_Global_Dashboard/Dashboard1)
## Introduction

I recently completed a **COVID-19 Global Dashboard project using Tableau**, focused on analyzing the global impact of the COVID-19 pandemic from January to July 2020.

The project analyzes historical COVID-19 datasets to understand global case distribution, deaths, recoveries, active cases, regional differences, and pandemic-related trends.

The goal was not simply to create charts, but to transform raw pandemic data into meaningful analytical insights through interactive dashboards, geographical visualizations, historical trend analysis, and forecasting.

## Project Objective

- Analyze global COVID-19 confirmed cases, deaths, recoveries, and active cases.
- Identify the countries most affected by the pandemic.
- Compare COVID-19 cases across different WHO regions.
- Analyze daily new cases and moving averages.
- Calculate and compare Case Fatality Rate (CFR).
- Explore testing rates in relation to confirmed cases.
- Analyze monthly and regional case distribution.
- Understand country-wise cases per million population.
- Analyze week-over-week growth in confirmed cases.
- Explore future trends using historical case data.
- Develop interactive dashboards for global pandemic analysis.

## Project Goal

**Raw Data → Data Preparation → Analysis → Visualization → Insights**

The primary goal was to develop interactive Tableau dashboards that transform complex COVID-19 datasets into meaningful visual insights.

The dashboards aim to:

- Provide an overview of the global COVID-19 situation.
- Monitor important pandemic-related KPIs.
- Compare country-wise and regional performance.
- Identify historical patterns and trends.
- Explore relationships between testing and confirmed cases.
- Support data-driven understanding through interactive visualizations.

## Repository Structure

```text
COVID-19-Global-Dashboard/
│
├── 📁 Data/
│   ├── covid_2020_01.csv
│   ├── covid_2020_02.csv
│   ├── covid_2020_03.csv
│   ├── covid_2020_04.csv
│   ├── covid_2020_05.csv
│   ├── covid_2020_06.csv
│   ├── covid_2020_07.csv
│   ├── country_population.csv
│   ├── covid_19_clean_complete.csv
│   └── country_wise_latest.csv
│
├── 📁 Dashboard/
│   ├── Dashboard_1.png
│   ├── Dashboard_2.png
│   └── COVID-19_Global_Dashboard.twbx
│
└── 📄 README.md
```

## Folder Description

| Folder/File | Description |
|---|---|
| `Data/` | Contains the CSV datasets used for COVID-19 analysis |
| `Dashboard/` | Contains Tableau workbook and dashboard screenshots |
| `README.md` | Complete project documentation and analysis |

## Dataset Overview

The project uses **2 Tableau Data Sources with 11 CSV file references** for comprehensive COVID-19 data analysis.

### Data Source 1 (DS1) – Monthly COVID-19 Data

Contains 8 CSV file references:

- covid_2020_01.csv
- covid_2020_02.csv
- covid_2020_03.csv
- covid_2020_04.csv
- covid_2020_05.csv
- covid_2020_06.csv
- covid_2020_07.csv
- country_population.csv

**Data Preparation:**

- Combined 7 monthly COVID-19 datasets using UNION (All).
- Performed a LEFT JOIN with the country_population dataset.
- Join Condition: Country/Region = Country.

### Data Source 2 (DS2) – Global COVID-19 Data

Contains 3 CSV file references:

- covid_19_clean_complete.csv
- country_population.csv
- country_wise_latest.csv

**Data Preparation:**

- Organized datasets using Tableau's logical data model.
- Used relationships to connect the datasets.
- Maintained separate logical tables for flexible analysis.

### Key Data Fields

- Date
- Country/Region
- Confirmed Cases
- Deaths
- Recovered Cases
- Active Cases
- New Cases
- New Deaths
- New Recoveries
- WHO Region
- Population
- Total Tests

The datasets provide a foundation for analyzing global pandemic statistics, country-wise performance, regional distribution, and historical COVID-19 trends.

## Tools & Technologies

- **Tableau:** Interactive dashboard development and data visualization.
- **Microsoft Excel:** Dataset inspection and data preparation.
- **UNION:** Combining monthly COVID-19 datasets.
- **LEFT JOIN:** Integrating country population information.
- **Tableau Relationships:** Connecting multiple datasets.
- **Calculated Fields:** Creating custom analytical metrics.
- **LOD Expressions:** Performing advanced level-of-detail calculations.
- **Table Calculations:** Analyzing trends and moving averages.
- **Parameters:** Enabling interactive dashboard functionality.
- **Forecasting:** Exploring future daily new case trends.
- **KPI Analysis:** Monitoring important pandemic-related indicators.
- **Data Visualization:** Presenting global and regional analytical insights.

## Dashboard Overview

The **COVID-19 Global Dashboard** consists of two interactive Tableau dashboards that provide a comprehensive view of global pandemic statistics, geographical distribution, historical trends, and regional comparisons.

It contains:

- Global COVID-19 KPI cards.
- Case Fatality Rate (CFR) analysis.
- Global Cases per Million Map.
- Top 5 Countries by Confirmed Cases.
- Top 5 Countries by Deaths.
- Country-wise COVID-19 Ranking.
- WHO Region-wise Case Fatality Rate.
- Daily New Cases Trend.
- 7-Day Moving Average Analysis.
- Monthly Regional New Cases.
- Testing Rate vs. Confirmed Cases Analysis.
- Daily New Cases Forecasting.

## Key Dashboard Metrics

| Metric | Value |
|---|---:|
| Latest Confirmed Cases | 16.48M |
| Latest Deaths | 654.04K |
| Latest Recovered Cases | 9.47M |
| Latest Active Cases | 6.36M |
| Case Fatality Rate (CFR) | 3.97% |
| Interactive Tableau Dashboards | 2 |
| Tableau Data Sources | 2 |
| CSV File References | 11 |

## Global COVID-19 Analysis

The dashboard provides an overview of the global COVID-19 situation through important pandemic-related indicators.

The analysis focuses on:

- Total Confirmed Cases
- Total Deaths
- Total Recovered Cases
- Total Active Cases
- Case Fatality Rate (CFR)
- Global Cases per Million Population

The displayed dashboard highlights **16.48M Confirmed Cases**, **654.04K Deaths**, **9.47M Recovered Cases**, and **6.36M Active Cases**.

The KPI section helps understand the overall scale of the pandemic through a consolidated view of global statistics.

## Country-Wise Analysis

The dashboard compares COVID-19 statistics across different countries to identify the most affected regions.

It analyzes:

- Country-wise Confirmed Cases.
- Country-wise Deaths.
- Top 5 Countries by Confirmed Cases.
- Top 5 Countries by Deaths.
- Country-wise COVID-19 Ranking.
- Cases per Million Population.

The geographical map provides a visual representation of COVID-19 cases per million population, helping explore differences in pandemic impact across countries.

## Regional Analysis

The dashboard compares COVID-19 statistics across different WHO regions.

It includes:

- WHO Region-wise Confirmed Cases.
- Regional Deaths and Recoveries.
- Regional Active Cases.
- WHO Region-wise Case Fatality Rate.
- Month-wise Regional New Cases.

This analysis provides a comparative view of pandemic distribution and historical case patterns across WHO regions.

## Historical Trends & Forecasting

The dashboard analyzes historical COVID-19 case trends from January to July 2020.

It focuses on:

- Daily New Cases Trend.
- 7-Day Moving Average Analysis.
- Confirmed Cases Trend.
- Deaths Trend.
- Recovered Cases Trend.
- Active Cases Trend.
- Month-wise Regional New Cases.
- Daily New Cases 14-Day Forecast.

The moving average helps understand daily case patterns while reducing short-term fluctuations.

The forecasting visualization explores potential future daily new case trends using historical case data.

## Testing & Case Fatality Analysis

The dashboard explores the relationship between COVID-19 testing rates and confirmed cases.

It compares:

- Tests per Thousand.
- Cases per Million.
- Country-wise testing rates.
- Case Fatality Rate across WHO regions.

The analysis helps explore differences in testing levels and confirmed case distribution across countries.

## Key Insights

1. The dashboard highlights **16.48M global confirmed cases**.
2. Total reported deaths reached **654.04K**.
3. Total recovered cases stood at **9.47M**.
4. Global active cases were **6.36M**.
5. The calculated Case Fatality Rate was **3.97%**.
6. Country-wise comparisons help identify the countries most affected by COVID-19.
7. The global cases per million map provides geographical insights into pandemic distribution.
8. WHO region-wise analysis allows comparisons of regional case distribution and fatality rates.
9. Daily new cases and 7-day moving averages help identify historical pandemic trends.
10. Testing rates can be compared with confirmed cases across countries.
11. Monthly regional analysis provides insights into changes in case distribution over time.
12. The 14-day forecast explores potential future daily new case trends.

## Conclusions

This project demonstrates how historical COVID-19 data can be transformed into interactive analytical dashboards using Tableau.

The dashboards provide a consolidated view of:

**Global Cases → Country-Wise Analysis → Regional Comparison → Historical Trends → Testing Analysis → Forecasting**

Through this project, I strengthened my practical skills in Tableau, data preparation, data analysis, calculated fields, LOD expressions, table calculations, parameters, and forecasting.

It also helped me understand how effective data visualization can transform complex datasets into meaningful insights and communicate important patterns through interactive dashboards.

## Author

**Subhadip Talukdar**

**Excel | SQL | Python | Pandas | NumPy | Matplotlib | Tableau | Data Visualization | Dashboard Development | Data Analysis**
