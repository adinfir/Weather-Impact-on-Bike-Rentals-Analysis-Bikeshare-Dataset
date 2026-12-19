# Bike Sharing Dataset — Weather Impact on Bike Rentals Analysis

## Project Overview

This project analyzes the relationship between weather conditions and bike rental activity using the Bike Sharing Dataset. The analysis focuses on three areas: differences in average hourly rentals across weather conditions, the relationship between temperature and bike rentals, and the relationship between humidity, wind speed, and bike rentals.

By examining these weather variables, this project aims to understand how changes in environmental conditions are associated with bike rental demand. The findings provide insights that can support operational planning and help anticipate changes in bike availability under different weather conditions.

## Business Objectives

This project covers three business cases to examine the relationship between weather conditions and bike rental activity.

### Business Case 1: Weather Condition and Bike Rental Analysis

Objective: Compare average hourly bike rentals across different weather conditions to identify how rental activity varies between clear, cloudy, and rainy conditions.

### Business Case 2: Temperature and Bike Rental Relationship Analysis

Objective: Examine the correlation between temperature, feeling temperature, and total bike rentals to understand how these temperature variables are associated with rental activity.

### Business Case 3: Humidity and Wind Speed Relationship Analysis

Objective: Examine the correlation between humidity, wind speed, and total bike rentals to understand the relationship between these weather variables and rental activity.

## Dataset

This project uses the Bike Sharing Dataset, specifically the `hour.csv` file, which contains hourly bike rental records and corresponding weather information.

**Main Table Used:**

- `hour.csv` — Contains hourly bike rental records, including date, hour, weather conditions, temperature, humidity, wind speed, and rental counts.

**Data Scope:**

- The analysis covers hourly bike rental records from January 2011 to December 2012.
- The dataset contains 17,379 hourly observations and 17 columns.
- Each row represents the total bike rentals recorded during one hour.
- Weather analysis covers four weather conditions: Clear, Mist / Cloudy, Light Rain / Snow, and Heavy Rain / Snow.
- Temperature analysis includes Normalized Temperature and Normalized Feeling Temperature.
- Humidity and wind speed analysis uses Normalized Humidity and Normalized Wind Speed.
- Total Rentals (`cnt`) is used as the main rental metric.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## Analysis Workflow

1. **Import Libraries** — Import NumPy, Pandas, Matplotlib, Seaborn, Matplotlib Ticker, and SciPy for data processing, statistical analysis, and visualization.
2. **Data Gathering** — Load the `hour.csv` dataset from the GitHub repository.
3. **Data Understanding** — Examine the dataset structure, dimensions, data types, sample records, and descriptive statistics.
4. **Data Quality** — Assess missing values, duplicate records, and data type inconsistencies. No missing values or duplicate records were identified.
5. **Data Preparation**
   - Convert the `dteday` column from object to datetime.
   - Rename columns into more descriptive labels.
   - Convert categorical codes into readable labels for Season, Year, Month, Holiday, Day of Week, Working Day, and Weather Condition.
   - Rescale normalized weather variables using the dataset conversion factors: temperature × 41, feeling temperature × 50, humidity × 100, and wind speed × 67.
6. **Exploratory Data Analysis (EDA)**
   - **Weather Condition Analysis:** Calculate average hourly rentals for each weather condition and compare rental activity across the four categories.
   - **Temperature Analysis:** Examine the relationship between temperature, feeling temperature, and total rentals using correlation analysis and linear regression.
   - **Humidity and Wind Speed Analysis:** Examine the relationship between humidity, wind speed, and total rentals using correlation analysis and linear regression.

## Key Findings

### Business Case 1: Weather Condition and Bike Rental Analysis

- Clear weather recorded the highest average hourly rentals at approximately **205 rentals**, followed by Mist / Cloudy at **175 rentals**.
- Average hourly rentals decreased to approximately **112 rentals** under Light Rain / Snow and **74 rentals** under Heavy Rain / Snow.
- Heavy Rain / Snow was recorded on only **3 distinct dates**, so its average rental result should be interpreted cautiously due to the limited observations.

### Business Case 2: Temperature and Bike Rental Relationship Analysis

- Temperature showed a moderate positive correlation with total rentals, with a correlation coefficient of **0.4048**.
- Feeling Temperature also showed a similar positive correlation, with a correlation coefficient of **0.4009**.
- The regression models produced R-squared values of **0.1638** for Temperature and **0.1607** for Feeling Temperature, indicating that each model explains approximately 16% of the variation in total rentals.

### Business Case 3: Humidity and Wind Speed Relationship Analysis

- Humidity showed a negative correlation with total rentals, with a correlation coefficient of **-0.3229**. Higher humidity tended to be associated with fewer rentals.
- Wind speed showed a very weak positive correlation with total rentals, with a correlation coefficient of **0.0932**.
- The regression model for humidity produced an R-squared value of **0.1043**, while wind speed produced an R-squared value of **0.0087**. This indicates that humidity has a stronger relationship with total rentals than wind speed among these two variables.

## Dashboard Preview

The dashboard presents the main findings from the weather impact analysis, providing an overview of rental activity across different weather conditions and the relationships between weather variables and total bike rentals.

### Interactive Dashboard

**[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/adin4572/viz/WeatherImpactonBikeRentalsAnalysisBikeshareDataset/WeatherImpactonBikeRentalsAnalysisBikeshareDataset)**

### Dashboard Screenshot

![Dashboard Screenshot](Dashboard/Weather_Impact_on_Bike_Rentals_Analysis_Bikeshare_Dataset.png)

## Business Implications

The findings offer several areas worth considering:

- **Weather-Based Bike Availability:** Adjust bike availability according to weather conditions, as rental demand tends to be higher during clear weather than during heavy rain or snow.
- **Temperature Considerations:** Consider temperature changes in operational planning because higher temperatures tend to be associated with increased rental activity.
- **Humidity Monitoring:** Monitor humidity as one of the factors when estimating rental demand, particularly when humidity levels increase.
- **Wind Speed Considerations:** Avoid relying on wind speed as the sole basis for estimating rental demand because its relationship with total rentals is very weak.

## Repository Structure

```text
Weather-Impact-on-Bike-Rentals-Analysis/
├── README.md
├── Weather Impact on Bike Rentals Analysis.ipynb
└── Dashboard/
    └── Weather_Impact_on_Bike_Rentals_Analysis_Bikeshare_Dataset.png
```

## Conclusion

This project examines the relationship between weather conditions and bike rental activity through average hourly rental comparisons, correlation analysis, and linear regression.

The findings show that average hourly rentals are highest during clear weather and lowest during heavy rain or snow. Temperature has a moderate positive relationship with total rentals, while humidity has a negative relationship. Wind speed, on the other hand, shows only a very weak relationship with rental activity.

These findings provide a better understanding of how weather variables are associated with bike rental demand and can support weather-aware operational planning.

## Project Category

Data Analysis | Transportation | Weather Impact Analysis

**Dataset:** Bike Sharing Dataset
