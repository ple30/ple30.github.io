---
title: "NYC Taxi Trip Duration Prediction"
excerpt: "Unimelb MAST30034: Predicting NYC yellow taxi trip durations from pickup and dropoff locations and times, accounting for weather conditions and public holidays, processing the data with **PySpark** and fitting **Linear Regression** and **Random Forest** models (**PySpark MLlib**) for each borough."
collection: portfolio
date: 2024-08-30
---
- Built a PySpark pipeline to download, clean and filter NYC TLC yellow taxi trip records (Dec 2022 to May 2023 for training, Jan to Mar 2024 for testing), removing outliers such as implausible trip durations and speeds
- Merged the trip data with hourly Visual Crossing weather data and engineered features including weekend and public holiday flags
- Visualised how average taxi speed varies by hour, temperature, rain, snow, wind and visibility, and mapped pickup and dropoff speeds across taxi zones with Folium choropleth maps
- Fitted linear regression and random forest models for each borough with PySpark MLlib, evaluated with mean absolute error (MAE as low as 3.8 minutes in Manhattan)

- [**Code**](https://github.com/ple30/nyc-taxi-rides.git)
