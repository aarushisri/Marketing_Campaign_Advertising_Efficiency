# Marketing Campaign Advertising Efficiency

## Overview

This project evaluates and compares the advertising efficiency of **Facebook Ads** and **Google AdWords** across daily campaign records from January 1 to December 31, 2019. By examining traffic generation, conversions, and cost-related metrics, the analysis aims to identify which platform delivers stronger returns on advertising spend to support data-driven budget allocation.

### Problem Statement
Which ad platform is more effective in terms of conversions, clicks, and overall cost-effectiveness?

---

## Dataset Description

The notebook loads a dataset from `/content/marketing_campaign.csv` containing **365 daily records** (covering all of 2019) and **17 columns** tracking campaigns across both platforms:

* **Temporal & Campaign Identifiers**: `Date`, `Facebook Ad Campaign`, `AdWords Ad Campaign`
* **Traffic & Engagement Metrics**: `Facebook Ad Views`, `Facebook Ad Clicks`, `Facebook Click-Through Rate (Clicks / View)`, `AdWords Ad Views`, `AdWords Ad Clicks`, `AdWords Click-Through Rate (Clicks / View)`
* **Conversion Metrics**: `Facebook Ad Conversions`, `Facebook Conversion Rate (Conversions / Clicks)`, `AdWords Ad Conversions`, `AdWords Conversion Rate (Conversions / Click)`
* **Cost Metrics**: `Cost per Facebook Ad`, `Facebook Cost per Click (Ad Cost / Clicks)`, `Cost per AdWords Ad`, `AdWords Cost per Click (Ad Cost / Clicks)`

---

## Dependencies

The analysis uses Python with the following libraries:

* `pandas` and `numpy` for data manipulation and numerical operations
* `matplotlib` and `seaborn` for data visualization
* `scipy.stats` for statistical functions
* `scikit-learn` (`LinearRegression`, `r2_score`, `mean_squared_error`) for regression and evaluation metrics
* `statsmodels` (`seasonal_decompose`, `coint`) for time series decomposition and cointegration testing

---

## Project Structure & Analysis Workflow

The provided Jupyter/Colab notebook covers the initial setup, exploration, and comparative conversion analysis:

1. **Business Problem**: Defines the objective of comparing Facebook Ads and Google AdWords on clicks, conversions, and cost efficiency.
2. **Importing Libraries & Loading Data**: Imports required packages, reads `marketing_campaign.csv` into `df` (with a backup copy `df_copy`), inspects shape, summary statistics, and data types, and converts `Date` to `datetime64[ns]`
3. **Comparing Campaign Performance**: Plots distributions (histograms with KDE) of clicks and conversions for both Facebook and AdWords, noting relatively symmetrical distributions without extreme outliers.
4. **Daily Conversion Volume Bucketing**: Categorizes daily conversions into four buckets (`less than 6`, `between 6 & 11`, `between 11 & 15`, and `greater than 15`) for both platforms, merges the counts, and visualizes the frequency of days per category using a grouped bar chart.

---

## Getting Started

1. Clone the repository and place `marketing_campaign.csv` in your working directory (or update the file path in `pd.read_csv(...)` if running outside Google Colab).
2. Install the required Python packages (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn`, `statsmodels`).
3. Open and run the notebook cells sequentially in Jupyter Notebook or Google Colab.

1. Clone the repository and place `marketing_campaign.csv` in your working director (or update the file path in `pd.read_csv(...)` if running outside Google Colab) .
2. Install the required Python packages (`pandas`, `numpy`, `matplotlib`, `seaborn`, `sci
