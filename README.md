# 🛍️ Customer Shopping Behavior Analysis

An end-to-end data analysis project exploring shopping behavior across **3,900 customer transactions**, using **Python** for cleaning and EDA, **PostgreSQL (SQL)** for business-question analysis, and **Power BI** for interactive visualization.

---

## 📌 Project Overview

This project analyzes customer shopping behavior to uncover insights into spending patterns, customer segments, product preferences, and subscription behavior — with the goal of guiding strategic business decisions.

**Workflow:** `CSV Data` → `Python Cleaning & EDA` → `PostgreSQL Analysis` → `Power BI Dashboard`

---

## 🗂️ Dataset Summary

| Detail | Value |
|---|---|
| Rows | 3,900 |
| Columns | 18 |
| Missing Data | 37 values in `Review Rating` |

**Key features:**
- **Demographics:** Age, Gender, Location, Subscription Status
- **Purchase details:** Item Purchased, Category, Purchase Amount, Season, Size, Color
- **Shopping behavior:** Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type

---

## 🧰 Tech Stack

- **Python** (pandas) — data cleaning & exploratory data analysis
- **PostgreSQL** — business-question SQL analysis
- **Power BI** — interactive dashboard
- **Jupyter Notebook** — `DL_EDA1.ipynb`

---

## 🧹 Data Cleaning & Feature Engineering (Python)

Performed in [`DL_EDA1.ipynb`](DL_EDA1.ipynb):

- **Data Loading:** Imported the dataset with `pandas`.
- **Initial Exploration:** Used `df.info()` and `.describe()` for structure and summary statistics.
- **Missing Data Handling:** Imputed missing `Review Rating` values using the **median rating per product category**.
- **Column Standardization:** Renamed all columns to `snake_case`.
- **Feature Engineering:**
  - Created an `age_group` column by binning customer ages (Young Adult, Adult, Middle-aged, Senior).
  - Created a `purchase_frequency_days` column, converting purchase frequency text (e.g., "Weekly", "Monthly") into numeric day intervals.
- **Data Consistency Check:** Verified `discount_applied` and `promo_code_used` were redundant (identical values) and dropped `promo_code_used`.
- **Database Integration:** Loaded the cleaned DataFrame into **PostgreSQL** using `sqlalchemy` for downstream SQL analysis.

---

## 🗄️ SQL Business Analysis

All queries are available in [`SQL_Query.sql`](SQL_Query.sql). Below is a summary of the 10 business questions answered:

| # | Business Question | Key Finding |
|---|---|---|
| 1 | Total revenue: Male vs Female customers | Male: **$157,890**  ·  Female: **$75,191** |
| 2 | Discount users spending above average | 839 customers |
| 3 | Top 5 products by average review rating | Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), Skirt (3.78) |
| 4 | Standard vs Express shipping — avg purchase | Standard: $58.46  ·  Express: $60.48 |
| 5 | Subscribers vs non-subscribers spend | Non-subscribers generate far more total revenue ($170,436 vs $62,645) despite similar avg spend |
| 6 | Top 5 products with highest discount rate | Hat (50%), Sneakers (49.66%), Coat (49.07%), Sweater (48.17%), Pants (47.37%) |
| 7 | Customer segmentation (New/Returning/Loyal) | Loyal: 3,116  ·  Returning: 701  ·  New: 83 |
| 8 | Top 3 products per category | e.g., Clothing → Blouse, Pants, Shirt |
| 9 | Repeat buyers (>5 purchases) & subscription likelihood | 2,518 non-subscribers vs 958 subscribers among repeat buyers |
| 10 | Revenue by age group | Young Adult ($62,143) leads, followed by Middle-aged, Adult, Senior |

---

## 📊 Power BI Dashboard

An interactive **Customer Behavior Dashboard** was built in Power BI to visualize the insights derived from the SQL analysis.

![Customer Behavior Dashboard](images/dashboard.png)

**Dashboard highlights:**
- **KPI cards:** 3.9K total customers, $59.76 average purchase amount, 3.75 average review rating
- **Subscription split:** 27% subscribed vs 73% not subscribed
- **Revenue & Sales by Category:** Clothing leads across both metrics
- **Revenue & Sales by Age Group:** Young Adults contribute the most revenue and sales
- **Interactive filters:** Subscription Status, Gender, Category, and Shipping Type slicers for dynamic exploration

The Power BI source file is available at [`Project.pbix`](Project.pbix).

---

## 💡 Business Recommendations

- **Boost Subscriptions** — Promote exclusive benefits to convert non-subscribers.
- **Customer Loyalty Programs** — Reward repeat buyers to move them into the "Loyal" segment.
- **Review Discount Policy** — Balance sales boosts with margin control, especially for high discount-rate products (Hat, Sneakers, Coat).
- **Product Positioning** — Highlight top-rated and best-selling products (Gloves, Sandals, Boots, Blouse, Jacket) in campaigns.
- **Targeted Marketing** — Focus efforts on high-revenue age groups (Young Adults) and Express-shipping users.

---

## 📁 Repository Structure

```
├── customer_shopping_behavior.csv          # Raw dataset (3,900 rows, 18 columns)
├── DL_EDA1.ipynb                           # Python data cleaning & EDA notebook
├── SQL_Query.sql                           # PostgreSQL business-question queries
├── Project.pbix                            # Power BI dashboard file
├── Customer_Shopping_Behavior_Analysis.pdf # Full project report
├── images/
│   └── dashboard.png                       # Power BI dashboard screenshot
└── README.md
```

---

## 🚀 How to Reproduce

1. Clone the repo and open `DL_EDA1.ipynb` in Jupyter to run the cleaning & EDA pipeline.
2. Load the cleaned data into PostgreSQL and run the queries in `SQL_Query.sql`.
3. Open `Project.pbix` in Power BI Desktop to explore the interactive dashboard.

---

## 📄 Full Report

See [`Customer_Shopping_Behavior_Analysis.pdf`](Customer_Shopping_Behavior_Analysis.pdf) for the complete write-up with all query outputs and screenshots.
