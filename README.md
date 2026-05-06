🌍 AQI Index Analysis Project

📌 Project Overview
Air pollution is a major environmental and public health issue. This project analyzes real-time air quality data to calculate and visualize the Air Quality Index (AQI) across different regions.

The project demonstrates an end-to-end data analytics workflow using Excel and Power BI, focusing on identifying pollution trends, major pollutants, and actionable insights.


🎯 Objectives
- Clean and prepare real-time air pollution datasets
- Calculate AQI using pollutant sub-index methodology
- Analyze air quality across cities, states, and time
- Identify major pollutants contributing to poor air quality
- Build an interactive Power BI dashboard


📊 Dataset Description
The dataset includes:
- Country, State, City, Station
- Date (Last Update)
- Latitude & Longitude
- Pollutants: PM2.5, PM10, SO2, NO2, CO, NH3
- Min, Max, Average pollutant values


🧹 Data Cleaning (Excel)
- Converted CSV to Excel format
- Standardized column names
- Handled missing values (kept as blanks)
- Removed duplicates using key columns
- Ensured consistent data types


🔗 Data Modeling (Power BI)
- Merged datasets using Append Queries
- Created Fact Table: `Fact_AirQuality`
- Built Date Table using DAX
- Created AQI Breakpoint Table
- Established relationships between tables


🧮 AQI Calculation
- Calculated pollutant sub-index values
- Final AQI = Maximum sub-index
- Classified AQI into:
  - Good
  - Satisfactory
  - Moderate
  - Poor
  - Very Poor
  - Severe


📈 Dashboard Features
- AQI Gauge
- AQI by State & City
- Pollutant Contribution Analysis
- AQI Trend Over Time
- Category Distribution
- Interactive Filters


🔍 Analysis Performed

1. Descriptive Analysis
- Identified AQI levels across cities
- Found severe pollution in urban areas
- PM2.5 and PM10 as dominant pollutants

2. Diagnostic Analysis
- Causes: vehicle emissions, industries, dust
- High AQI linked to dense population areas

3. Predictive Analysis
- AQI likely to remain high without intervention
- Urban areas expected to worsen

4. Prescriptive Analysis
- Promote electric vehicles
- Control industrial emissions
- Increase green cover
- Implement pollution control policies


🌟 Real-World Impact
- Supports government decision-making
- Helps health agencies issue warnings
- Assists urban planning


📌 Conclusion

This project provides a comprehensive analysis of air pollution using AQI. It highlights key pollution sources, trends, and actionable insights, making it a valuable decision-support tool.
