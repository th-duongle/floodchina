# 🌊 Flood Vulnerability Modeling in China (1990–2023)

*A Machine Learning + Time Series Analysis Project*

**🌧 Overview**

This project analyzes the drivers of flood occurrences in China between 1990 and 2023 using a combination of supervised learning, unsupervised learning, and time-series forecasting. Using EM-DAT disaster data merged with World Bank socioeconomic and environmental indicators, the analysis explores patterns, correlations, and predictive models for flood frequency. The project aims to minimize the financial impact of disasters by providing insights and forecasts that allows for proactive moving of assets, altering agricultural plans, and implementing evacuation and preparedness measures. 

--- 

**📌 Key Techniques**

- Regression Models: Ridge, Lasso, Random Forest, Gradient Boosting, XGBoost

- Time Series: SARIMA forecasting

- Unsupervised Learning: PCA, K-Means

- EDA: Correlation analysis, temporal trends, clustering

  

**💻 Tech Stack**: Python, Pandas, NumPy, Scikit-Learn, XGBoost, Statsmodels, Matplotlib, Seaborn

---
**🗂 Dataset**

- Sources: EM-DAT, World Bank

- Variables: CO₂ emissions, GDP, forest coverage, population, freshwater withdrawal, mining index, urbanization
---
**🔍 Highlights**

- XGBoost achieved the best performance

- Mining activity, freshwater withdrawal, and GDP were the strongest flood predictors

- PCA revealed temporal clustering corresponding to China’s economic development phases

- SARIMA identified weak seasonality but captured short-term temporal structure

---

**📚 Results**

- Ensemble models outperform linear models

- Flood frequency is linked to industrialization and resource use

- Predictive power limited by small annual dataset


