**Instructions to Run the Project**

**Step 1**: Open the Notebook
Open this GitHub repository.
Download  EDS_PROJECT.ipynb. 
Open https://colab.research.google.com/.
Upload the downloaded notebook.

**Step 2**: Install the Required Libraries
The project uses the following Python libraries:
pandas
numpy
requests
matplotlib
seaborn
scikit-learn
Run the following command in a Colab code cell to install them:
!pip install -r requirements.txt

**Step 3**: Get the API Key
Open the XKDR India Air Quality Database website:
https://www.xkdr.org/system/india-air-quality-database
Follow the instructions to get an API key.
Copy the API key.
Run the cell that asks for the API key.
Enter your API key when prompted.

**Step 4**: Collect the Dataset
Run the data collection cells in the notebook.
The notebook collects air-quality data for Hyderabad, Delhi, Mumbai, Bengaluru and Chennai.
It collects data for PM2.5, PM10, NO2, SO2, CO and Ozone for the year 2024.
The collected data is saved as air_quality_collected_2024.csv.
Run the following code in a new cell to download the dataset:
from google.colab import files
files.download("air_quality_collected_2024.csv")
Save the downloaded CSV file on your computer.

**Step 5**: Upload the Dataset
Continue running the notebook.
When the upload option appears, upload air_quality_collected_2024.csv.
The notebook cleans the data and performs data analysis
It also creates graphs and calculates AQI values.

**Step 6**: Generate and Download the Second Dataset
Continue running the notebook cells.
The notebook calculates AQI values and performs city-wise daily AQI analysis.
It generates city_daily_aqi_for_ML.csv and station_level_aqi.csv.
The notebook automatically downloads city_daily_aqi_for_ML.csv.
Save this downloaded file on your computer.

**Step 7**: Upload the Second Dataset
Continue to the machine learning section.
When the upload prompt appears, upload city_daily_aqi_for_ML.csv.
The notebook prepares the data for machine learning and performs feature engineering.

**Step 8**: Run the Machine Learning Models
Continue executing the notebook cells in order.
The notebook trains and compares five regression models.
The models are evaluated using MAE, RMSE and R².
The selected model is compared with the persistence baseline.
The notebook also performs prediction and cross-city generalisation analysis.

**Step 9**: View the Final Results
After executing all the cells, the notebook displays:
Data analysis and visualisations.
City-wise pollution comparisons.
AQI prediction results.
Model performance comparisons.
Prediction error analysis.
Cross-city generalisation results.

