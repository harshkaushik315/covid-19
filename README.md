COVID-19 Data Analysis & Forecasting

Exploratory data analysis, visualization, and time-series forecasting on global COVID-19 case data, built with Python.

Overview

This project analyzes the spread of COVID-19 using the covid_19_clean_complete.csv dataset, covering confirmed cases, deaths, recoveries, and active cases across countries over time. It combines exploratory data analysis, country-level comparisons, time-series forecasting, and geographic visualization to explore how the pandemic progressed globally.

What This Project Does
Data Cleaning & Exploration — loads and inspects the dataset, renames columns for clarity, and checks structure/data types
Trend Analysis — aggregates confirmed cases and deaths by date to visualize the global trajectory of the pandemic over time
Country Comparison — compares confirmed case trends between the US and India using line plots
Recovery Analysis — ranks countries by average recovered cases
Forecasting — uses Facebook's Prophet library to forecast confirmed cases 7 days into the future
Geographic Visualization — builds choropleth maps (via Plotly) showing death counts by country, and density maps for country-specific case distribution (e.g., China, India)
Tools & Libraries
pandas / numpy — data manipulation
seaborn / matplotlib — statistical visualization
Prophet — time-series forecasting
Plotly Express — interactive choropleth and density maps
Dataset

covid_19_clean_complete.csv — daily COVID-19 case data by country/region (and state/province where available), including confirmed, deaths, recovered, and active case counts, along with latitude/longitude.

Place the CSV in the same directory as the notebook before running.

How to Run
Clone this repository
   git clone https://github.com/harshkaushik315/covid-19.git
Install dependencies
   pip install pandas numpy seaborn matplotlib prophet plotly
Open covid_19.ipynb in Jupyter Notebook / JupyterLab and run all cells
Key Findings
Global confirmed cases showed a steady, sustained upward trend over the observed period, with no clear plateau
The US and India show markedly different growth trajectories in confirmed cases over time
Forecasting with Prophet gives a short-term projection of case counts along with upper/lower confidence bounds
Death counts vary significantly by country, visualized via a global choropleth map
Future Improvements
Add train/test evaluation (e.g., MAE, RMSE) to validate forecast accuracy
Extend forecasting to deaths and recovered cases, not just confirmed cases
Build an interactive dashboard (e.g., with Streamlit or Dash) for exploring the data
Automate data refresh from a live COVID-19 API instead of a static CSV
Author

Harsh Kaushik
