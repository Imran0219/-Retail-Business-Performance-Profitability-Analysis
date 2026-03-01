# 🛒 Retail Business Performance & Profitability Analysis

> **Internship Project | Elevate Labs | Data Analyst Domain**
> A full end-to-end retail data analysis covering profitability, inventory, returns, and strategic business insights across 7 categories, 4 regions, and 12 cities.

---

## 📌 Project Overview

This project analyzes transactional retail data to uncover profit-draining categories, optimize inventory turnover, and identify seasonal product behavior. The analysis covers 2,000 orders across 7 product categories and 12 cities in India, generating actionable business intelligence through visual dashboards and SQL-style queries.

---

## 🎯 Objectives

- Identify high and low performing product categories by profit margin
- Analyze regional and city-level sales performance
- Detect slow-moving inventory (>60 days) and its impact on profitability
- Understand the effect of discounts on profit margins
- Discover seasonal trends in sales and product demand
- Build a Pareto analysis to identify which sub-categories drive 80% of profit
- Provide strategic recommendations for business growth

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Python** | Core analysis and scripting |
| **Pandas** | Data manipulation and aggregation |
| **NumPy** | Numerical computation |
| **Matplotlib** | Data visualization and dashboards |
| **Seaborn** | Statistical plots |

---

## 📁 Project Structure

```
retail-analysis/
│
├── retail_extended.py          # Main analysis script
│
├── output1_overview.png        # Dashboard 1 — Full Performance Overview
├── output2_deepdive.png        # Dashboard 2 — Deep Dive Analysis
├── output3_insights.png        # Dashboard 3 — SQL Queries & Strategy
│
└── README.md                   # Project documentation (this file)
```

---

## 📊 Dashboards Generated

### Dashboard 1 — Full Performance Overview
- 6 KPI cards (Revenue, Profit, Margin, Orders, Inventory Days, Return Rate)
- Profit margin by category (horizontal bar)
- Sales vs Profit grouped bar chart
- Monthly trend — Sales, Profit, Cost (line chart)
- Regional sales distribution (donut chart)
- Seasonal sales mix by category (stacked bar)
- Top 12 sub-categories by profit
- Discount % vs Profit Margin (scatter with trend line)
- Top 10 cities by revenue

### Dashboard 2 — Deep Dive Analysis
- Region × Category profit margin heatmap
- SubCategory × Region sales heatmap
- Inventory days distribution by category (box plots)
- Return rate by category
- Average revenue per unit by category
- Pareto analysis — sub-category profit contribution
- Category positioning bubble chart (Inventory vs Margin vs Sales)

### Dashboard 3 — SQL-Style Queries & Strategy
- Profit margin by region
- Top 5 cities by profit
- High discount (>15%) category impact
- Month-over-month profit growth rate
- Units sold vs returns by category
- Strategic recommendations table (7 actionable insights)

---

## 📈 Key Results

| Metric | Value |
|--------|-------|
| Total Revenue | ₹20.72M |
| Total Profit | ₹10.47M |
| Average Profit Margin | 50.6% |
| Average Return Rate | 12.9% |
| Slow-Moving Stock (>60 days) | 816 products |
| Best Performing Category | Books |
| Lowest Margin Category | Electronics |
| Best Performing Region | North |
| Highest Revenue City | Patna |

---

## 🔑 Key Insights

### ✅ Strengths
- **Books & Beauty** have the highest profit margins (>60%) with low return rates — ideal for increased marketing investment
- **North Region** consistently outperforms other regions across all categories
- **Mumbai & Pune** are top revenue-generating cities with strong growth potential

### ⚠️ Areas of Concern
- **Electronics** has the lowest margin due to a high cost base (68%) — supplier renegotiation is recommended
- **816 products** are slow-moving (>60 days inventory) — primarily in Furniture and Electronics
- **High discount products** (>15%) show a significant margin drop — discounts should be capped at 12%

### 💡 Strategic Recommendations
| Action | Focus Area | Recommendation |
|--------|-----------|----------------|
| 📈 Grow | Books & Beauty | Increase stock and marketing — highest ROI |
| ⚠️ Watch | Electronics | Renegotiate supplier contracts to reduce 68% cost base |
| 🧹 Clearance | Furniture | Bundle deals or discounts to clear 60+ day stock |
| 🎯 Focus | South Region | Expand product range — strong customer demand |
| 🚨 Alert | High Discount Items | Cap discounts at 12% to protect margins |
| 📦 Reorder | Food & Beverage | Fast-moving — ensure consistent restocking |
| 💡 Opportunity | West Region Cities | Mumbai & Pune — open new sub-categories |

---

## 🚀 How to Run

### Prerequisites
Make sure Python is installed. Then install dependencies:
```bash
pip install pandas numpy matplotlib seaborn
```

### Run the Analysis
```bash
python retail_extended.py
```

This will generate all 3 dashboard images in your working directory.

---

## 📋 Dataset

The dataset used is synthetically generated to simulate realistic retail transactional data with the following fields:

| Column | Description |
|--------|-------------|
| OrderID | Unique order identifier |
| Category | Product category (7 categories) |
| SubCategory | Product sub-category (4 per category) |
| Region | Sales region (North, South, East, West) |
| City | City of sale (12 cities across India) |
| Month | Month of transaction |
| Season | Season (Spring, Summer, Autumn, Winter) |
| Sales | Revenue from the order (₹) |
| Cost | Cost of goods sold (₹) |
| Profit | Net profit (₹) |
| InventoryDays | Days item was in inventory |
| Discount | Discount applied (%) |
| Units | Units sold |
| Returns | Units returned |
| ProfitMargin | Profit as % of Sales |
| ReturnRate | Returns as % of Units sold |

---

## 👤 Author

**Internship Project — Data Analyst Domain**
Elevate Labs Internship Program
February 2026

---

## 📄 License

This project is submitted as part of the Elevate Labs Internship Program.
For educational and internship evaluation purposes only.
