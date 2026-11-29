# Multi-City Air Quality Analysis and Next-Day AQI Forecasting Using Machine Learning

An Exploratory Data Science group project analysing air quality across five Indian cities and evaluating machine-learning models for next-day Air Quality Index (AQI) prediction.

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1NWsu11Hco_kjwHHGHLyL1NYK5Pfd2tSS)

## Project overview

This project studies daily air-quality measurements for **Hyderabad, Delhi, Mumbai, Bengaluru, and Chennai** during **1 January–31 December 2024**. It covers six pollutants: PM2.5, PM10, NO2, SO2, CO, and ground-level ozone.

The workflow includes data collection from the XKDR India Air Quality Database API, data cleaning and aggregation, exploratory data analysis, CPCB-methodology AQI estimation, and comparison of regression models for next-day AQI forecasting.

## Objectives

- Compare pollutant concentrations and trends across five Indian cities.
- Study monthly, weekday/weekend, and pollutant-correlation patterns.
- Estimate city-day AQI values using the CPCB methodology.
- Train and compare models for next-day AQI prediction.
- Compare the selected model against a persistence baseline.
- Examine how well models generalize between cities.

## Dataset

| Item | Details |
|---|---|
| Source | [XKDR India Air Quality Database](https://airquality.xkdr.org/) API |
| Period | 1 January–31 December 2024 |
| Cities | Hyderabad, Delhi, Mumbai, Bengaluru, Chennai |
| Pollutants | PM2.5, PM10, NO2, SO2, CO, Ozone |
| Initial records | 202,795 rows, 10 columns |
| Final city-day dataset | 1,830 records |

The study aggregates monitoring-station measurements to daily city-level pollutant values. The report describes missing-value and duplicate checks, numeric/date conversion, removal of invalid and negative measurements, and IQR-based outlier inspection. IQR-flagged high values were retained because they could reflect genuine pollution episodes.

## Methodology

1. Collect daily pollutant measurements from the XKDR API.
2. Clean and preprocess station-level records.
3. Perform exploratory analysis and visualisation.
4. Estimate AQI using CPCB pollutant breakpoints and linear interpolation for PM2.5, PM10, NO2, and SO2.
5. Construct a next-day AQI target and historical features, including previous-day AQI, rolling AQI average, AQI change, pollutant measurements, seasonal features, city, and station count.
6. Train and compare five regression models using chronological train/validation/test partitions.
7. Select the model on validation MAE and evaluate on the held-out test data.
8. Compare with a persistence baseline and conduct cross-city generalization experiments.

### Models compared

- Linear Regression
- Ridge Regression
- Random Forest Regressor
- Extra Trees Regressor
- Gradient Boosting Regressor

The report describes median imputation and standard scaling for numerical features, one-hot encoding for city, and a chronological split of approximately 70% training, 15% validation, and 15% testing, with a one-day gap between partitions.

## Key findings reported

- Delhi had the highest median PM2.5 concentration (77.57 µg/m³); Chennai had the lowest (21.46 µg/m³).
- PM2.5 and PM10 had strong positive correlations: Pearson 0.95 and Spearman 0.96.
- Ridge Regression had the lowest validation MAE (17.117) and was selected for final evaluation.
- On the test set, Ridge Regression achieved **MAE 20.092, RMSE 31.525, and R² 0.930**.
- The persistence baseline achieved MAE 20.034, RMSE 32.755, and R² 0.924. Thus, Ridge performed better on RMSE and R², but not on MAE.
- Cross-city results varied substantially, suggesting that a model trained in one city may not transfer equally well to another.

**AQI caveat:** The AQI values in this project are estimates calculated using the CPCB methodology. They should not be interpreted as official CPCB city AQI values.

## Repository structure

```text
.
├── README.md
├── research-paper.docx
├── notebooks/
│   └── air-quality-analysis.ipynb   # Export the linked Colab notebook here
└── data/
    └── README.md                    # Document dataset provenance and access
```

The notebook and raw data are not included in this initial upload because they have not yet been exported/provided as files. Add the actual notebook and any redistributable data files before describing the repository as fully reproducible.

## Run the notebook

1. Open the [Google Colab notebook](https://colab.research.google.com/drive/1NWsu11Hco_kjwHHGHLyL1NYK5Pfd2tSS).
2. In Colab, choose **File → Download → Download .ipynb**.
3. Place the downloaded file at `notebooks/air-quality-analysis.ipynb` in this repository (create the `notebooks` folder if needed).
4. Open it in Google Colab or Jupyter Notebook and run the cells in order.
5. Ensure the notebook includes its package-installation/setup cells and clear instructions for obtaining the input data.

The notebook's exact dependencies and data-loading requirements should be recorded after the notebook is added. Do not assume a fixed package list until those cells have been checked.

## Team

Exploratory Data Science group project, Mahindra University (2026).

- Urja Singh
- Riddhi Singh
- Rohan Siddharth
- Kriti Kulkarni

## References

1. Kumar, K., & Pande, B. P. (2023). *Air pollution prediction with machine learning: A case study of Indian cities*. International Journal of Environmental Science and Technology, 20, 5333–5348. https://doi.org/10.1007/s13762-022-04241-5
2. Bedi, S., Katiyar, A., Krishnan, N. M. A., & Kota, S. H. (2024). *Utilizing LSTM models to predict PM2.5 levels during critical episodes in Delhi, the world's most polluted capital city*. Urban Climate, 53, Article 101835. https://doi.org/10.1016/j.uclim.2024.101835
3. XKDR Forum. (2026). *India Air Quality Database*. https://airquality.xkdr.org/
4. Central Pollution Control Board. (2014). *National Air Quality Index: Development of a unified air quality reporting and public health communication framework for India*. https://app.cpcbccr.com/ccr_docs/FINAL-REPORT_AQI_.pdf

## Notes

This repository contains academic project material. AQI figures are project estimates and are not official CPCB city AQI values. Verify data licensing and redistribution conditions before committing raw downloaded datasets.
