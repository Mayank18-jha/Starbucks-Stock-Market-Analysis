# ☕ Starbucks Stock Market Analysis | Power BI

### 📊 An Interactive Financial Analytics Dashboard

An interactive Power BI dashboard designed to analyze Starbucks Corporation's historical stock market performance through financial data analysis, DAX calculations, and dynamic visualizations.

This project explores historical stock price movements, trading activity, daily returns, and market trends to understand how Starbucks has performed in the stock market over time.

---

## 📌 Project Overview

The Starbucks Stock Market Analysis project focuses on exploring historical stock market data and transforming raw financial information into meaningful business insights.

Using Microsoft Power BI, I developed an interactive dashboard that provides an overview of Starbucks' stock performance through KPIs, time-series analysis, market status distribution, and price comparisons.

The dashboard enables users to explore stock market trends across different years, quarters, and months.

## 🎯 Project Objectives

- Analyze Starbucks' historical stock price movements.
- Identify overall stock price trends over time.
- Calculate daily stock returns.
- Compare adjusted closing prices with regular closing prices.
- Analyze trading volume and market activity.
- Understand the distribution of positive, negative, and unchanged trading days.
- Build an interactive financial dashboard using Power BI.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data transformation and preparation |
| DAX | Calculated columns and financial calculations |
| Microsoft Excel / CSV | Dataset handling |
| GitHub | Project documentation and version control |

## 📂 Dataset Description

The dataset contains historical Starbucks stock market information.

### Dataset Columns

| Column | Description |
|---|---|
| Date | Trading date |
| Open | Opening stock price |
| High | Highest stock price during the trading day |
| Low | Lowest stock price during the trading day |
| Close | Closing stock price |
| Adj Close | Adjusted closing stock price |
| Volume | Number of shares traded |

### Additional Calculated Columns

I created three additional calculated columns using DAX in Power BI.

**1. Previous_Close**

Identifies the closing price of the previous trading day.

**2. Daily_Return**

Calculates the percentage change in closing price compared to the previous trading day.

Formula:

Daily Return = (Current Close - Previous Close) / Previous Close

**3. Market_Status**

Categorizes each trading day based on its daily return:

- Positive: Daily return greater than 0.
- Negative: Daily return less than 0.
- No Change: Daily return equal to 0.

## 📈 Dashboard Features

The dashboard contains the following analytical components:

### 1. Key Performance Indicators (KPIs)

- Highest Price
- Lowest Price
- Average Closing Price
- Total Trading Volume

### 2. Stock Price Trend

A time-series visualization representing Starbucks' average closing price over the years.

**Purpose:** Understand long-term stock price movements and identify historical trends.

### 3. Trading Days Distribution

A doughnut chart showing the distribution of trading days based on market status.

Categories:
- Positive
- Negative
- No Change

**Purpose:** Understand the frequency of positive and negative trading sessions.

### 4. Adjusted vs Closing Price

A comparative visualization of average adjusted closing prices and average closing prices.

**Purpose:** Understand the differences between adjusted and regular closing prices over time.

### 5. Monthly Average Price

A monthly comparison of average closing prices across January to December.

**Purpose:** Explore monthly price patterns and potential seasonal variations.

### 6. High vs Low Price

A comparison of maximum high prices and minimum low prices over different years.

**Purpose:** Understand historical price ranges and stock market volatility.

### 7. Interactive Filters

The dashboard includes dynamic slicers for:

- Year
- Quarter
- Month

Users can interactively filter the dashboard to explore different periods of Starbucks' stock market performance.

## 🧮 DAX Calculations

DAX was used to create calculated columns for additional financial analysis.

The main calculations include:

- Previous Closing Price
- Daily Percentage Return
- Market Status Classification

These calculations help transform historical stock data into meaningful financial indicators.

## 📷 Dashboard Preview

<img width="1322" height="733" alt="Screenshot 2026-12-18 132446" src="https://github.com/user-attachments/assets/b7eac927-e11d-4c08-acce-8fde8f604be0" />


## 💡 Key Analytical Insights

The dashboard helps explore several aspects of Starbucks' stock market performance:

- Long-term stock price growth and historical fluctuations.
- Differences between adjusted and regular closing prices.
- Distribution of positive and negative trading sessions.
- Monthly stock price patterns.
- Historical price ranges and trading activity.

The interactive filters allow users to investigate these patterns across different time periods.

## 🚀 How to Use This Project

1. Clone or download this repository.
2. Open the `.pbix` file using Microsoft Power BI Desktop.
3. If necessary, update the dataset source path.
4. Refresh the dataset.
5. Explore the dashboard using the Year, Quarter, and Month filters.

## 📚 Skills Demonstrated

- Data Analysis
- Financial Data Analysis
- Data Cleaning and Transformation
- Power BI Dashboard Development
- DAX Calculations
- Time-Series Analysis
- Data Visualization
- KPI Development
- Analytical Thinking

## 👨‍💻 Author

**Mayank Kumar Jha**

Data Analyst | Data Science Enthusiast

Interested in Data Analytics, Business Intelligence, Machine Learning, and Data-Driven Decision Making.

---

⭐ If you find this project interesting, consider giving this repository a star!

---
