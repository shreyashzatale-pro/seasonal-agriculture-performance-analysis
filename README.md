# 🌾 Seasonal Agriculture Performance Analysis

![Seasonal Agriculture Analysis — project cover](portfolio-cover.svg)

[Developer portfolio](https://github.com/shreyashzatale-pro) · [All projects](https://github.com/shreyashzatale-pro?tab=repositories)

## 📌 Project Overview

Seasonal Agriculture Performance Analysis is a Data Analytics project that studies how agricultural performance varies across different crop seasons in India.

The project analyzes agricultural data across the **Kharif, Rabi, and Zaid** seasons and examines the relationship between environmental conditions, resource usage, crop production, and economic performance.

The analysis uses Python-based data analytics, statistical testing, and data visualization techniques to identify important seasonal and regional patterns and provide data-driven recommendations for improving agricultural productivity and profitability.

---

## 🎯 Project Objectives

The main objectives of this project are:

- Analyze agricultural performance across different seasons.
- Compare crop yields between Kharif, Rabi, and Zaid seasons.
- Study the effect of environmental conditions on agricultural performance.
- Analyze irrigation and fertilizer usage.
- Examine crop production and profitability.
- Identify regional/state-level agricultural patterns.
- Study relationships between agricultural variables.
- Perform statistical tests to determine whether seasonal differences are significant.
- Identify factors associated with agricultural performance.
- Provide data-driven recommendations for improving agricultural efficiency and profitability.

---

## 📊 Dataset Information

The dataset contains approximately **4,000 agricultural farm records** covering multiple Indian states.

It contains **27 attributes** related to:

- Agricultural seasons
- States/regions
- Crops
- Rainfall
- Temperature
- Humidity
- Soil conditions
- Irrigation methods
- Water usage
- Fertilizer usage
- Crop production
- Yield
- Market prices
- Production costs
- Revenue
- Profitability
- Other agricultural performance indicators

### Seasons Covered

| Season | Period | Examples of Crops |
|---|---|---|
| Kharif | June – November | Rice, Maize, Cotton, Groundnut |
| Rabi | November – April | Wheat, Pulses |
| Zaid | April – June | Short-duration crops, Sugarcane |

---

## 🛠️ Technologies Used

### Programming Language
- Python 3

### Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn

### Development Environment
- Jupyter Notebook
- Visual Studio Code

### Version Control
- Git
- GitHub

---

## 🔍 Project Workflow

The project follows a structured Data Analytics workflow:

1. Data Loading
2. Initial Data Exploration
3. Data Cleaning
4. Data Preparation
5. Exploratory Data Analysis (EDA)
6. Seasonal Performance Analysis
7. Environmental Conditions Analysis
8. Resource Usage Analysis
9. Economic Performance Analysis
10. Crop-wise Analysis
11. Regional/State-wise Analysis
12. Correlation Analysis
13. Statistical Testing
14. Key Findings
15. Recommendations
16. Conclusion

---

# 📈 Analysis Performed

## 1. Data Loading & Initial Exploration

The dataset is loaded using Pandas and initially examined to understand:

- Number of rows and columns
- Data types
- Missing values
- Duplicate records
- Basic statistical properties
- Distribution of agricultural seasons

---

## 2. Data Cleaning & Preparation

The dataset is prepared for analysis by:

- Handling missing values
- Checking duplicate records
- Converting variables into appropriate data types
- Detecting potential outliers
- Preparing categorical variables
- Preparing numerical variables
- Creating derived analytical variables where required

---

## 3. Exploratory Data Analysis (EDA)

Exploratory analysis is performed to understand patterns and relationships within the agricultural dataset.

The analysis includes:

- Distribution analysis
- Seasonal comparisons
- Crop comparisons
- Regional comparisons
- Environmental condition analysis
- Resource consumption analysis
- Profitability analysis
- Correlation analysis

---

## 4. Seasonal Performance Analysis

The three major agricultural seasons are compared based on:

- Crop yield
- Production
- Water usage
- Fertilizer usage
- Revenue
- Costs
- Profit
- Profitability
- Environmental conditions

This helps identify which seasons perform better under different agricultural conditions.

---

## 5. Environmental Conditions Analysis

The project analyzes environmental variables such as:

- Rainfall
- Temperature
- Humidity
- Sunshine hours

These variables are compared across seasons to understand their relationship with crop performance.

### Key observations

- Kharif is strongly influenced by monsoon rainfall.
- Rabi generally benefits from cooler and more moderate temperatures.
- Zaid experiences higher temperatures and greater heat-related stress.
- Environmental conditions contribute to differences in seasonal crop performance.

---

## 6. Resource Usage Analysis

Resource utilization is analyzed using variables such as:

- Water usage
- Irrigation method
- Fertilizer usage
- Other agricultural inputs

Different irrigation methods such as:

- Flood irrigation
- Drip irrigation
- Sprinkler irrigation

are compared to understand resource efficiency.

---

## 7. Economic Performance Analysis

Economic performance is evaluated using:

- Production cost
- Revenue
- Profit
- Market price
- Profit margin
- Profit variability

The analysis helps identify seasons and crops that provide better economic returns.

---

## 8. Crop-wise Analysis

The project compares agricultural performance across different crops.

The analysis considers:

- Crop production
- Yield
- Water requirements
- Fertilizer requirements
- Production cost
- Revenue
- Profitability

### Key observations

- Sugarcane shows high production volumes but also has relatively high resource requirements.
- Wheat performs strongly during the Rabi season.
- Rice is predominantly associated with the Kharif season.
- Pulses generally have lower input requirements and can provide relatively stable margins.

---

## 9. Regional / State-wise Analysis

Agricultural performance is compared across different Indian states/regions.

The analysis investigates:

- Seasonal yield differences
- Crop distribution
- Resource usage
- Environmental conditions
- Regional profitability
- State-level agricultural patterns

Regional differences help identify areas where targeted agricultural interventions may be useful.

---

## 10. Correlation & Relationship Analysis

Correlation analysis is performed to investigate relationships between important agricultural variables.

Examples include relationships between:

- Rainfall and yield
- Temperature and yield
- Water usage and production
- Fertilizer usage and yield
- Market price and profit
- Production cost and profitability

Correlation analysis helps identify variables that may be associated with agricultural performance.

> **Note:** Correlation indicates association between variables and does not by itself prove causation.

---

# 🧪 Statistical Analysis

Statistical tests are used to determine whether observed differences are statistically significant rather than simply due to random variation.

### Kruskal-Wallis Test

The Kruskal-Wallis test is used to compare agricultural performance across the three seasons.

The test is useful when comparing multiple independent groups without assuming normally distributed data.

### Chi-Square Test

A Chi-Square test of independence is used to investigate the relationship between:

**Season × Irrigation Method**

The analysis determines whether irrigation method and agricultural season are statistically associated.

---

# 📊 Key Findings

The analysis identifies several important agricultural patterns.

### Seasonal Yield Differences

- Kharif benefits from higher natural rainfall and supports water-intensive crops.
- Rabi generally shows favorable conditions for crops such as wheat and pulses.
- Zaid experiences higher temperatures and greater dependence on irrigation.
- Statistical testing indicates significant differences in yield across seasons.

### Environmental Patterns

- Kharif records higher rainfall due to monsoon conditions.
- Zaid experiences higher average temperatures.
- Rabi generally has moderate temperatures and lower humidity.
- Zaid has relatively high sunshine exposure.

### Resource Usage

- Kharif farms generally use more water due to rainfall/flood-irrigation practices.
- Rabi and Zaid farms may require greater fertilizer inputs.
- Drip and sprinkler irrigation provide opportunities for improved water management.
- Rabi demonstrates strong water-use efficiency in the analyzed dataset.

### Economic Performance

- Kharif shows comparatively higher profit variability.
- Rabi crops such as wheat and pulses demonstrate competitive economic performance.
- Negative-profit observations indicate that input costs and market conditions can significantly affect farm profitability.
- Market prices have an important relationship with economic returns.

### Crop Patterns

- Sugarcane has high production volumes but also high resource requirements.
- Wheat performs strongly in the Rabi season.
- Rice is strongly associated with Kharif cultivation.
- Pulses provide relatively stable performance with comparatively lower input requirements.

### Regional Patterns

- Agricultural performance varies significantly across states.
- Northern agricultural regions show strong Rabi/wheat performance.
- Several southern regions show strong Kharif performance.
- State-level differences indicate the need for region-specific agricultural strategies.

---

# 💡 Recommendations

Based on the analysis, the following recommendations are proposed:

1. **Promote efficient irrigation**
   
   Encourage drip and sprinkler irrigation where suitable to reduce unnecessary water consumption.

2. **Improve soil health**
   
   Promote balanced fertilizer and nutrient-management practices to improve soil quality and yield stability.

3. **Encourage crop diversification**
   
   Farmers can diversify crop selection across seasons to reduce dependence on a single crop or season.

4. **Improve water management**
   
   Water-intensive crops should be supported with efficient irrigation and water-management strategies.

5. **Use weather-based planning**
   
   Weather and seasonal forecasts can help farmers make better decisions regarding crop selection and irrigation.

6. **Support climate-resilient agriculture**
   
   Heat- and rainfall-related risks should be considered when planning Zaid and Kharif cultivation.

7. **Develop targeted regional strategies**
   
   Agricultural policies should consider state-level environmental, crop, and resource-use differences.

8. **Improve market and price support**
   
   Better market access and appropriate price-support mechanisms can help reduce income volatility.

9. **Promote precision agriculture**
   
   Data-driven fertilizer, irrigation, and crop-management practices can improve resource efficiency.

10. **Further investigate negative-profit farms**
    
    Future analysis should examine the interaction between input costs, seed quality, pesticide use, crop selection, and market prices.

---

# 📌 Business / Agricultural Impact

This project demonstrates how Data Analytics can support agricultural decision-making.

The insights generated from the analysis can potentially help:

- Farmers
- Agricultural planners
- Government agencies
- Agribusiness organizations
- Researchers
- Agricultural consultants

make better decisions related to:

- Crop selection
- Irrigation
- Fertilizer usage
- Resource allocation
- Seasonal planning
- Risk management
- Profitability improvement

---

# 📂 Project Structure

```text
seasonal-agriculture-performance-analysis/
│
├── Seasonal_Agriculture_Performance_Analysis.ipynb
│
├── seasonal_agriculture_performance_dataset.csv
│
├── README.md
│
├── requirements.txt
│
└── .gitignore