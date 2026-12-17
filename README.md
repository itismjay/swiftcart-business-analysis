# SwiftCart Nigeria: E-Commerce Performance & Operations Analysis

## Project Overview

SwiftCart Nigeria is a fictional e-commerce business operating across multiple product categories, sales channels, and locations in Nigeria.

Despite collecting transactional data, management lacked clear insights into the factors influencing revenue performance, customer purchasing behaviour, and operational efficiency. Fluctuating sales, delivery delays, and increasing cancellations and returns presented challenges that required further investigation.

This project analyzes SwiftCart's transactional data to evaluate business performance, identify operational inefficiencies, and uncover opportunities for improvement. The findings are presented through an interactive, three-page Power BI dashboard, supported by Python-based data preparation and an executive presentation.

## Business Objectives

The analysis focuses on four key business areas:

1. **Sales & Business Performance:** Evaluate revenue trends, identify top-performing products and categories, and compare performance across locations and sales channels.
2. **Customer & Market Insights:** Examine customer purchasing behaviour, repeat purchase patterns, and geographic market performance.
3. **Order & Delivery Operations:** Assess cancellation and return rates, evaluate delivery performance against promised dates, and identify potential operational bottlenecks.
4. **Strategic Decision-Making:** Translate analytical findings into actionable recommendations to improve business performance and operational efficiency.

## Tools & Technologies

| Tool | Application |
|---|---|
| Python (Pandas, NumPy) | Data cleaning, transformation, and exploratory analysis |
| Power BI | Data visualization and interactive dashboard development |
| DAX | Measures and business performance calculations |
| Power Query | Data transformation and modelling |
| PowerPoint | Executive presentation of findings and recommendations |

## Data Preparation & Cleaning

Python was used to inspect, clean, and prepare the raw transactional dataset before visualization and analysis in Power BI.

Key preparation activities included:

- **Data Profiling:** Examined dataset dimensions, data types, summary statistics, and data quality issues.
- **Missing Values:** Identified missing values in critical fields and applied appropriate handling methods.
- **Data Standardization:** Standardized categorical fields, including state names, product categories, and sales channels.
- **Date Transformation:** Converted date fields into appropriate datetime formats to support time-based analysis.
- **Feature Engineering:** Derived relevant metrics and indicators, including delivery delays and order status classifications.
- **Data Quality Checks:** Investigated duplicate order IDs and anomalous revenue and quantity values.

## Key Findings & Business Insights

### 1. Sales & Business Performance

- **Total Revenue:** ₦1.37 billion generated from approximately 10K orders and 19K units sold, with 8K delivered orders.
- **Average Order Value:** ₦138.44K.
- **Revenue Concentration:** Electronics (₦526M) and Home & Living (₦297M) are the leading revenue-generating categories, followed by Office Supplies (₦212M).
- **Top Products:** Smart Watches (₦111M), Wireless Earbuds (₦106M), and Bluetooth Speakers (₦105M).
- **Geographic Performance:** Lagos leads with ₦372.75M in revenue, followed by Abuja (₦308.69M) and Rivers (₦225.94M).
- **Sales Channels:** Revenue is relatively evenly distributed across Marketplaces (25.54%), Websites (24.22%), Mobile App (25.12%), and Social Media (25.12%).

### 2. Customer & Market Insights

- **Customer Base:** Approximately 2K customers.
- **Repeat Purchasing:** A repeat purchase rate of 84.85%, with an average of four orders per customer.
- **Channel Performance:** Websites (2,509 orders) and Marketplaces (2,487 orders) record slightly more orders than Mobile App (2,457) and Social Media (2,447).
- **Geographic Loyalty:** Lagos records the highest repeat purchase rate at 80.55%, followed by Abuja (25.98%) and Rivers (20.11%).
- **Average Order Value:** Monthly AOV remains relatively stable, fluctuating between ₦127.5K and ₦141.9K.

### 3. Order & Delivery Operations

The operational analysis revealed significant opportunities for improvement:

- **Revenue at Risk:** Approximately ₦251M associated with cancelled and returned orders.
- **Cancellation Rate:** 9.52%.
- **Return Rate:** 9.99%.
- **Delivery Reliability:** Only 55.49% of orders were delivered on time, while approximately 4K orders experienced delays.
- **Average Delivery Delay:** Three days.
- **Channel Performance:** The Mobile App records the highest return rate (10.47%) and cancellation rate (8.28%) among the sales channels.
- **Delivery and Returns:** Late orders record substantially higher return rates (18.33%–18.61% across channels) compared with on-time orders (approximately 3.4%–3.7%).
- **Geographic Delivery Performance:** Edo records the highest on-time delivery rate at 58.53%, followed by Rivers (55.48%), while Oyo has the lowest rate at 54.27%.

## Dashboard Preview

The Power BI dashboard consists of three interactive pages, providing an overview of SwiftCart's sales performance, customer behaviour, and operational efficiency.

### 1. Sales & Business Performance
Overview of revenue trends, product and category performance, geographic sales distribution, and sales channel contributions.

![Sales & Business Performance Dashboard](dashboard-screenshot/SwiftCart-Dashboard-1.png)

### 2. Customer & Market Insights
Analysis of customer purchasing behaviour, repeat purchase patterns, order distribution, and market performance across locations.

![Customer & Market Insights Dashboard](dashboard-screenshot/SwiftCart-Dashboard-2.png)

### 3. Order & Delivery Operations
Evaluation of cancellations, returns, delivery delays, on-time delivery performance, and operational bottlenecks.

![Order & Delivery Operations Dashboard](dashboard-screenshot/SwiftCart-Dashboard-3.png)


## Strategic Recommendations

Based on the findings, the following actions are recommended:

1. **Improve Logistics & Fulfillment:** Prioritize delivery reliability by investigating the causes of delays across locations and sales channels. The substantial difference in return rates between late and on-time orders makes delivery performance a key area for intervention.

2. **Investigate Mobile App Performance:** Conduct a review of the mobile purchasing experience, checkout process, and order fulfilment to understand the channel's comparatively high cancellation and return rates.

3. **Introduce Proactive Delivery Communication:** Implement automated order-status updates and delay notifications to keep customers informed and improve the delivery experience.

4. **Strengthen Customer Retention:** Leverage the strong repeat purchasing performance in Lagos through targeted loyalty initiatives, personalized offers, and customer retention campaigns.

5. **Investigate Product-Level Returns:** Examine return patterns across high-revenue categories, particularly Electronics and Home & Living, to identify potential issues involving product quality, packaging, damaged goods, or differences between product descriptions and customer expectations.


## How to Explore the Project

1. Access the Python notebook to review the data preparation and cleaning process.
2. Open the Power BI `.pbix` file to explore the interactive dashboard.
3. Use the available slicers, including Month and Category, to investigate different business segments.
4. Review the executive presentation for a concise summary of the findings and recommendations.

---

**Prepared by:** Marvellous Jacob  
**Role:** Data Analyst
