# Hotel Revenue Optimization

## Overview

This project analyzes hotel booking data to identify demand patterns, cancellation behavior, and key revenue drivers. The objective is to support data-driven pricing strategies and improve overall revenue performance.

---

## Objective

* Understand booking demand trends and seasonality
* Analyze cancellation patterns and their impact on revenue
* Identify factors influencing hotel revenue
* Provide actionable pricing and business recommendations

---

## Dataset

* Source: Kaggle – Hotel Booking Demand Dataset
* Contains approximately 119,000 booking records for city and resort hotels
* Includes features such as booking dates, customer details, stay duration, and pricing (ADR)

---

## Project Workflow

### 1. Data Cleaning

* Handled missing values in columns such as `children`, `country`, and `agent`
* Removed irrelevant features such as `company`
* Filtered invalid records (e.g., zero guests, incorrect pricing)

### 2. Feature Engineering

* Created `total_guests`, `total_nights`, and `total_revenue`
* Constructed a proper `arrival_date` column
* Derived features such as `season`, `lead_time_category`, and `stay_category`

### 3. Exploratory Data Analysis

* Analyzed booking trends across months and seasons
* Compared performance between city and resort hotels
* Studied customer booking behavior and stay patterns

### 4. Cancellation Analysis

* Identified segments with high cancellation rates
* Analyzed the relationship between lead time and cancellations
* Estimated revenue loss due to cancellations

### 5. Revenue Analysis

* Evaluated revenue across hotel types, seasons, and customer segments
* Analyzed the relationship between ADR, stay duration, and revenue
* Identified key drivers of revenue performance

---

## Key Insights

* Demand and revenue peak during summer months, indicating strong seasonality
* Long lead-time bookings have a higher probability of cancellation
* City hotels generate higher overall revenue due to higher booking volume
* Longer stays contribute significantly to total revenue

---

## Business Recommendations

* Implement dynamic pricing based on seasonal demand patterns
* Introduce non-refundable or partially refundable booking options
* Provide incentives for longer stays to increase total revenue
* Adjust pricing strategies based on booking lead time

---

## Tech Stack

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Jupyter Notebook / Google Colab

---

## Project Structure

```
Hotel-revenue-optimisation/
│
├── notebooks/
│   └── hotel_analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Notebook

The detailed analysis and implementation are available in:
`notebooks/hotel_analysis.ipynb`

---

## Conclusion

This project demonstrates how data analysis can be applied to understand customer behavior, reduce revenue loss due to cancellations, and optimize pricing strategies in the hospitality domain.
