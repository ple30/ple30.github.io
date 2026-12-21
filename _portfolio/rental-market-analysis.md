---
title: "Rental Market Analysis Group Project"
excerpt: "Unimelb MAST30034: Scraping Melbourne rental listings with **BeautifulSoup** and combining them with Victorian government data to identify the drivers of weekly rent (**ANOVA**), predict rental prices with **scikit-learn ML models** (**Random Forest**, **Gradient Boosting**), forecast suburb rent growth with **ARIMA** time-series models, rank suburbs by liveability, and present the results in an interactive **Shiny** dashboard."
collection: portfolio
date: 2024-10-30
---
- Scraped Melbourne rental listings from Domain.com.au with BeautifulSoup and merged them with Victorian government open data, engineering geospatial features such as distance to the nearest train station (GeoPandas, OpenRouteService API)
- Used ANOVA tests to show that suburb and property type significantly affect weekly rent, then built and compared scikit-learn models (linear regression, decision trees, random forests, gradient boosting) to predict rental prices and classify listings into price bands
- Applied ARIMA time-series models to forecast rental price growth across Melbourne suburbs, validated with time-series cross-validation
- Developed a weighted liveability score for suburbs combining health, learning, safety, quality-of-life and affordability metrics

- [**Code**](https://github.com/ple30/real-estate-project.git)
