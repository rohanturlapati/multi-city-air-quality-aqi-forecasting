# Results and Analysis

## 1. Comparison of Air Pollution Across Cities
The analysis showed noticeable differences in pollution levels across the five cities. Delhi recorded higher PM2.5 concentrations compared to the other cities, while Chennai recorded lower median PM2.5 levels.

## 2. Relationship Between Pollutants
The correlation analysis showed a strong positive relationship between PM2.5 and PM10, with Pearson correlation of 0.95 and Spearman correlation of 0.96.

## 3. AQI Calculation Results
AQI was estimated using the CPCB methodology. The percentage of eligible station-days varied across cities:
•⁠  ⁠Bengaluru: 95.62%
•⁠  ⁠Chennai: 86.29%
•⁠  ⁠Delhi: 98.42%
•⁠  ⁠Hyderabad: 90.11%
•⁠  ⁠Mumbai: 87.99%

## 4. Machine Learning Model Performance
Five regression models were compared: Linear Regression, Ridge Regression, Random Forest, Extra Trees, and Gradient Boosting.
Ridge Regression achieved the lowest validation MAE of 17.117 and was selected for final evaluation.

## 5. Final Test Performance
| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Ridge Regression | 20.092 | 31.525 | 0.930 |
| Persistence Baseline | 20.034 | 32.755 | 0.924 |

Ridge Regression achieved better RMSE and R², while the persistence baseline had a slightly lower MAE.

## 6. City-wise Performance
The model achieved its lowest MAE in Hyderabad (9.312) and highest MAE in Delhi (44.340). This indicates that prediction accuracy varied across cities.

## 7. Cross-City Generalization
The cross-city experiment evaluated 20 training and testing city combinations. Results varied depending on the cities used, showing that pollution patterns learned in one city may not work equally well in another.

## 8. Conclusion
The results demonstrate differences in air pollution across the five cities and show the usefulness of machine learning for next-day AQI prediction. Ridge Regression performed well overall, although its performance was not better than the persistence baseline on every metric.

The detailed graphs and visualisations are included in the research paper and project notebook.
