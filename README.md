🏡 oakmere home store business analysis

Business Sales Analysis 2023 to 2024

An interactive Power BI dashboard analysing two years of sales, regional, product, customer and delivery performance for Oakmere Home, a UK home-goods retailer. It turns raw order data into clear, decision-ready insights for sales, marketing and logistics department.

📑 Table of Contents
Project Overview
Business Objectives
Dashboard Preview
Key Metrics (KPIs)
Page 1: Sales Overview
Page 2: Executive Summary (Customers & Logistics)
Key Insights
Recommendations
Interactivity & Filters
Tools & Technologies
Repository Structure
How to Use
Author
📌 Project Overview

Oakmere Home sells products across five categories (Garden & Outdoor, Home Office, Kitchen & Dining, Living Room Decor, and Bedding & Bath) to customers across eight UK regions. This project analyses sales from 2023 to 2024 to answer questions such as:

How much revenue, profit and order volume is the business generating?
Which regions and product categories drive the most revenue?
How do monthly sales trends compare year over year?
How much revenue comes from new vs. returning customers?
How well are regions and couriers performing on delivery time?

The report is split into two pages:

1	Overview	Revenue, orders, profit, margin, monthly trend, regional and category performance.
2	Executive Summary	Delivery time, customer type revenue, regional logistics and courier performance

🎯 Business Objectives
Track overall financial performance (revenue, orders, profit, profit margin).
Identify top and bottom performing regions and product categories.
Compare month-by-month revenue between 2023 and 2024 to spot seasonality and slowdowns.
Understand the split between new and returning customer revenue.
Evaluate delivery speed by region and by courier to improve customer experience.

🖼️ Dashboard Preview

### Page 1 – Overview
![Page 1 - Overview](images/page1-overview.png)

### Page 2 – Executive Summary
![Page 2 - Executive Summary](images/page2-executive-summary.png)

📊 Key Metrics (KPIs)
Sales KPIs (Page 1)
KPI	Value
Total Revenue	765.73K
Total Orders	7K
Total Profit	470.22K
Profit Margin	0.61 (≈ 61%)
Customer & Logistics KPIs (Page 2)
KPI	Value
Average Delivery Time	3.41
Revenue by New Customers	587.65K
Revenue by Returning Customers	214.03K

📈 Page 1: Sales Overview
Monthly Revenue Trend (2023 vs 2024)

A line chart comparing monthly revenue across the two years.

2024 started much stronger than 2023, climbing steadily from roughly 29K in January to a peak of about 44K in June.
In July 2024, revenue dropped sharply to around 30K and stayed in the 26K–30K range for the rest of the year.
2023 grew more gradually, peaking at about 36K in May, then recovering strongly in the second half to reach about 41K in December, which overtook 2024 from July onward.

Regional Revenue Analysis
1	London	181.46K
2	South East	135.68K
3	Midlands	124.35K
4	North West	95.54K
5	Yorkshire & North East	72.51K
6	South West	66.51K
7	Scotland	51.22K
8	Wales	38.47K

Revenue Performance Across Product Categories
1	Garden & Outdoor	204.56K
2	Home Office	181.63K
3	Kitchen & Dining	165.87K
4	Living Room Decor	110.04K
5	Bedding & Bath	103.64K

🚚 Page 2: Executive Summary (Customers & Logistics)
Regional Logistics Performance (Average Delivery Time)
Region	Avg. Delivery Time
Scotland	3.9
Yorkshire & North East	3.8
North West	3.8
Wales	3.6
London	3.2
South West	3.2
Midlands	3.2
South East	3.2

Courier Delivery Performance
Courier	Avg. Delivery Time
QuickRoute	6.5
ParcelPoint	3.2

Annual Revenue by Customer Type
Year	Customer Type	Revenue	Share of Total
2023	New Customers	323.9K	40.4%
2023	Returning Customers	69.28K	8.64%
2024	New Customers	263.75K	32.9%
2024	Returning Customers	144.75K	18.06%

💡 Key Insights
Profitability is strong. A profit margin of about 61% (470.22K profit on 765.73K revenue) indicates healthy pricing and cost control.
London is the largest market, contributing roughly 24% of total revenue. London, South East and Midlands together generate over 57%.
Wales and Scotland are the weakest regions by revenue, and Scotland also has the slowest average delivery time (3.9).
Garden & Outdoor leads all categories (about 27% of revenue), while Living Room Decor and Bedding & Bath trail behind.
2024 had a strong first half but a sharp slowdown after June, while 2023 finished the year strongly, suggesting a possible issue worth investigating in H2 2024 (stock, marketing, pricing, or delivery).
New customers drive most revenue, but the share from returning customers grew significantly, from about 8.6% of total revenue in 2023 to about 18.1% in 2024.
Courier performance varies widely. QuickRoute's average delivery time (6.5) is roughly double ParcelPoint's (3.2).
Northern regions and Scotland are slower to deliver (3.6–3.9) than southern regions and the Midlands (3.2).

✅ Recommendations
Investigate the H2 2024 revenue decline by reviewing campaigns, stock levels, pricing and customer churn from July onward.
Review the QuickRoute contract, or shift volume to ParcelPoint, to improve delivery times and customer satisfaction.
Improve logistics in Scotland, Yorkshire & North East, North West and Wales (for example regional fulfilment partners or better carrier allocation).
Grow underperforming regions (Wales, Scotland, South West) with targeted marketing and promotions.
Strengthen customer retention. Returning-customer revenue is growing, so loyalty programmes, email marketing and repeat-purchase offers could accelerate this.
Support high-potential categories such as Living Room Decor and Bedding & Bath with bundles and cross-selling alongside top sellers like Garden & Outdoor.
🎛️ Interactivity & Filters

The dashboard includes slicers so users can explore the data dynamically:

Page	Available Filters
Page 1 – Overview	Year, Region, Product Category
Page 2 – Executive Summary	Year, Region, Courier

All visuals cross-filter, so selecting a region, year, category or courier updates the KPIs and charts on that page.

🛠️ Tools & Technologies
Power BI – data modelling, DAX measures and interactive visuals
Data source: http://mockaroo.com/
Data preparation: (Excel,SQL,Power Query,Power BI.)

📁 Repository Structure
oakmere-home-sales-dashboard/
│
├── images/
│   ├── page1-overview.png
│   └── page2-executive-summary.png
│
├── data/                      # Dataset(s) used (if shareable)
├── Oakmere_Home_Sales.pbix    # Power BI report file
└── README.md

Prosper Nwaeze 📧 prospernwaeze098@gmail.com 🔗 linkedin.com/in/prosper-nwaeze-561273406  | github.com/NWAEZE19
