# Dataset Documentation

## 1. Dataset Source

The air-quality data used in this project is collected from the XKDR India Air Quality Database.

Website: https://www.xkdr.org/system/india-air-quality-database

The data is collected using the database's API.

## 2. Data Collection

We collected air-quality measurements for five Indian cities:
1.⁠ ⁠Hyderabad
2.⁠ ⁠Delhi
3.⁠ ⁠Mumbai
4.⁠ ⁠Bengaluru
5.⁠ ⁠Chennai
The data covers the period from January 1, 2024, to December 31, 2024.

The project includes measurements for six pollutants:
1.⁠ ⁠PM2.5
2.⁠ ⁠PM10
3.⁠ ⁠NO2
4.⁠ ⁠SO2
5.⁠ ⁠CO
6.⁠ ⁠Ozone

A valid API key is used to access the data.

## 3. Data Processing

The collected data is processed using Python.

The following steps are performed:
•⁠  ⁠Checking missing values.
•⁠  ⁠Checking and handling duplicate records.
•⁠  ⁠Removing invalid and negative measurements.
•⁠  ⁠Converting dates into the required format.
•⁠  ⁠Grouping monitoring station readings by city and date.
•⁠  ⁠Creating separate columns for different pollutants.
•⁠  ⁠Analysing pollutant distributions and outliers.

## 4. Dataset Files

The project generates the following CSV files:
1.⁠ ⁠air_quality_collected_2024.csv – Contains the raw air-quality measurements collected from the database.
2.⁠ ⁠station_level_aqi.csv – Contains station-level AQI calculations for eligible monitoring stations.
3.⁠ ⁠city_daily_aqi_for_ML.csv – Contains city-wise daily AQI values and related features used for machine learning and next-day AQI prediction.

## 5. AQI Calculation

The Air Quality Index is calculated using the CPCB methodology.
The calculation uses PM2.5, PM10, NO2 and SO2 measurements. Pollutant sub-indices are calculated using concentration breakpoints, and the maximum valid sub-index is used as the overall AQI.
The station-level AQI values are then aggregated to create city-wise daily AQI values.
These are project-generated estimates and should not be treated as official CPCB city AQI values.

## 6. References

1.⁠ ⁠XKDR India Air Quality Database: https://www.xkdr.org/system/india-air-quality-database
2.⁠ ⁠Central Pollution Control Board (CPCB): https://cpcb.nic.in/

