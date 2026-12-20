# Air Quality Analysis of Indian Cities

## Problem Statement
Analyze AQI across Indian cities to find the most and least polluted cities and monthly/seasonal patterns.

## Dataset
CPCB air quality data (Kaggle): 10,521 records, 268 cities, 30 states, 7 pollutants. 357 rows with missing pollutant values were removed (10,164 used).

## Tools
Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook

## Key Findings
- Most polluted cities: Cuddalore (157), Karwar (156), Raebareli (153) average AQI
- Cleanest cities: Chennai, Delhi, Bengaluru (average AQI below 75)
- AQI stays around 140-147 for most months, peaking in September (146.8)
- Sharp drop in July (53.6), consistent with monsoon rainfall
- Winter has the highest seasonal AQI (143.0)
- AQI shows almost no linear correlation with temperature, humidity or wind speed (about 0) in this dataset

## Limitations
- 37% of records are from July, so monthly/seasonal averages are approximate
- Data is mostly from 2026, so year-wise trends were not analyzed
- Weather columns show near-zero correlation, so no weather conclusions were drawn

## How to Run
pip install pandas matplotlib seaborn notebook
jupyter notebook