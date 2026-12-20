# Urban Air Quality (PM2.5) Forecasting Dashboard

### Time Series Analysis and Predictive Air Quality Monitoring for Bengaluru

## Project Overview

This project focuses on analyzing historical air pollution data and exploring PM2.5 forecasting for Bengaluru, Karnataka, using Time Series Analysis and Microsoft Power BI.

The project aims to identify historical pollution trends, seasonal variations, and changes in air quality through an interactive dashboard.

The dashboard provides insights into PM2.5 concentrations, Air Quality Index (AQI) categories, and other major air pollutants.

## Project Objectives

- Analyze historical PM2.5 concentrations in Bengaluru.
- Identify daily, monthly, and yearly pollution trends.
- Examine seasonal variations in air quality.
- Analyze AQI categories and pollutant concentrations.
- Explore time series forecasting for future PM2.5 levels.
- Develop an interactive Power BI dashboard.
- Present environmental data through meaningful visualizations.

## Dataset Description

**Dataset:** India Air Quality: Hourly AQI 2015–2026 (CPCB)

**Source:** Kaggle (CPCB-based air quality data)

**Dataset Link:**
https://www.kaggle.com/datasets/naresh0689/india-air-quality-hourly-aqi-2015-2026-cpcb

### Dataset Overview

| Attribute | Description |
|-----------|-------------|
| Geographical Coverage | 307 Indian cities |
| Monitoring Stations | 606 |
| Original Dataset Period | April 2015 – November 2026 |
| Selected City | Bengaluru, Karnataka |
| Selected File | city_day.csv |
| Data Frequency | Daily |
| Target Variable | PM2.5 Concentration |
| Measurement Unit | µg/m³ |

### Important Dataset Features

- Date
- City
- PM2.5
- PM10
- NO₂
- SO₂
- O₃
- AQI
- AQI Category

The original dataset contains measurements from multiple Indian cities. For this project, only Bengaluru records were selected.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Kaggle
- Time Series Analysis

## Project Methodology

### 1. Data Collection

- Downloaded the Indian air quality dataset from Kaggle.
- Selected `city_day.csv` for daily air quality analysis.
- Focused on Bengaluru city-level observations.

### 2. Data Preprocessing

- Imported the CSV dataset into Power BI.
- Filtered the City column to Bengaluru.
- Prepared date and pollutant fields for analysis.
- Examined missing values and data consistency.
- Created Year and Month attributes for temporal analysis.

### 3. Exploratory Data Analysis

Analyzed:

- Historical PM2.5 concentrations
- Average PM2.5 levels
- Maximum PM2.5 concentrations
- Average AQI
- Monthly pollution variations
- Yearly air quality comparisons
- AQI category distribution

### 4. Time Series Analysis

Time Series Analysis was used to explore changes in PM2.5 concentrations over time.

The analysis focuses on:

**Trend Analysis**
- Examining long-term changes in PM2.5 concentrations.

**Seasonal Analysis**
- Comparing pollution patterns across different months.

**Yearly Analysis**
- Comparing average PM2.5 levels across years.

**Forecasting**
- Exploring the prediction of future PM2.5 concentrations.

### 5. PM2.5 Forecasting

**Target Variable:** PM2.5 Concentration

**Forecasting Horizon:** 30 Days

**Forecasting Tool:** Power BI

The intended forecasting visualization includes:

- Historical PM2.5 observations
- Forecasted PM2.5 concentrations
- Future dates
- Confidence intervals

**Implementation Note:**

The initial forecasting visualization requires correction because it uses yearly aggregated values rather than a continuous daily time series.

A validated 30-day forecast should use daily dates and appropriate PM2.5 concentration measures.

Forecast accuracy has not yet been independently established.

## Power BI Dashboard

The interactive dashboard contains KPI cards, analytical charts, and filters.

### KPI Cards

1. Latest PM2.5 Concentration
2. Average PM2.5 Level
3. Maximum PM2.5 Recorded
4. Average Air Quality Index (AQI)

### Dashboard Visualizations

**1. Historical PM2.5 Concentration Trend**
- Displays changes in pollution concentrations over time.

**2. Monthly Average PM2.5 Pattern**
- Helps examine seasonal variations.

**3. Year-wise Average PM2.5 Concentration**
- Compares pollution levels across different years.

**4. AQI Category Distribution**
- Displays the distribution of air quality categories.

**5. Average Concentration of Major Air Pollutants**
- Compares PM2.5, PM10, NO₂, SO₂, and O₃.

**6. Monthly PM2.5 Pollution Heatmap**
- Highlights months and years with higher or lower PM2.5 concentrations.

**7. PM2.5 Forecast Visualization**
- Intended to display estimated future PM2.5 concentrations.

### Interactive Features

- Year Filter
- Month Filter
- AQI Category Filter
- Interactive Charts
- KPI Cards

## Dashboard Results

The following values were displayed in the project dashboard screenshot.

| KPI | Displayed Value |
|-----|-----------------|
| Latest/Current PM2.5 | 23.80 µg/m³ |
| Average PM2.5 | 33.21 µg/m³ |
| Maximum PM2.5 | 73.84 µg/m³ |
| Average AQI | 88.07 |

These values represent the selected dashboard data and may change when filters are applied.

### AQI Category Distribution

| AQI Category | Percentage |
|--------------|------------|
| Satisfactory | 65.97% |
| Moderate | 30.65% |
| Good | 3.38% |

### Key Observations

- PM2.5 concentrations vary across different months.
- Monthly comparisons help identify periods of higher and lower pollution.
- Yearly comparisons provide insights into long-term air quality variations.
- AQI category analysis summarizes the distribution of pollution conditions.
- The heatmap provides a visual comparison of PM2.5 concentrations across months and years.

## How to Explore the Project

1. Download the Power BI dashboard file (`.pbix`) if available.
2. Open it using Microsoft Power BI Desktop.
3. Explore the historical PM2.5 visualizations.
4. Use Year, Month, and AQI Category filters.
5. Examine the KPI cards and pollution heatmap.
6. Review the project report for methodology and findings.

## Limitations

- Forecast accuracy depends on historical data quality.
- Missing observations may affect time series analysis.
- City-level averages may hide differences between monitoring stations.
- Weather conditions and traffic data are not directly included in the forecasting model.
- The initial forecast visualization requires correction and validation.

## Future Scope

- Implement ARIMA and SARIMA forecasting models.
- Compare different forecasting techniques.
- Evaluate forecast accuracy using MAE and RMSE.
- Integrate real-time air quality measurements.
- Include temperature, humidity, and wind speed.
- Extend the dashboard to multiple Indian cities.
- Develop automated air quality monitoring and alert systems.

## Conclusion

This project demonstrates the application of Time Series Analysis and Power BI to urban air quality monitoring.

By analyzing historical PM2.5 concentrations, monthly patterns, yearly variations, and AQI categories, the dashboard provides an interactive approach to understanding air pollution in Bengaluru.

The project also establishes a foundation for developing and evaluating future PM2.5 forecasting models.

## Academic Project

**Project Title:** Urban Air Quality (PM2.5) Forecasting Using Time Series Analysis

**Study Area:** Bengaluru, Karnataka

**Subject:** Time Series Analysis

**Project Type:** Academic Mini Project

**Institution:** Sapthagiri NPS University

---

**Data Source:** India Air Quality: Hourly AQI 2015–2026 (CPCB), available on Kaggle.

**Note:** This is an academic data analytics project. Forecasted values, once implemented, are statistical estimates and should not be treated as official air 
