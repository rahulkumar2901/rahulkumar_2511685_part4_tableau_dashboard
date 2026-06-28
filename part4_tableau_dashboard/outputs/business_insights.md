# Business Insights

## Introduction

The Tableau dashboard was developed to analyse different aspects of business performance, including sales, profitability, customer behaviour, shipping efficiency, discounts, and product returns. The dashboard combines KPI cards, calculated fields, and interactive visualizations to provide useful business insights for management. The following observations were made based on the analysis.

---

# Calculated Fields Used

Several calculated fields were created in Tableau to support the dashboard analysis.

### Profit Margin

**Formula**

Profit / Sales

**Purpose**

This calculated field measures how much profit is earned for every unit of sales. It helps compare profitability across different products and categories.

---

### Cost

**Formula**

Sales − Profit

**Purpose**

This field estimates the cost associated with each sale and provides a better understanding of business expenses.

---

### Average Order Value

**Formula**

Sales / Count of Orders

**Purpose**

This metric measures the average revenue generated from each customer order and helps evaluate customer purchasing behaviour.

---

### Return Rate

**Formula**

Returned Orders / Total Orders

**Purpose**

Return Rate measures product quality and customer satisfaction by calculating the percentage of returned orders.

---

### Shipping Delay Bucket

The Shipping Delay Bucket categorises deliveries into:

* Fast Delivery
* Standard Delivery
* Delayed Delivery

This makes shipping performance easier to analyse than using raw delivery days.

---

# Business Insight 1 – Sales Trend

### Observation

The Monthly Sales Trend chart shows that sales fluctuate throughout the year rather than remaining constant.

### Data Evidence

The line chart displays noticeable variation in monthly sales values, indicating that business performance changes over different months.

### Business Interpretation

Sales are influenced by seasonal demand and customer buying patterns. Some months generate significantly higher revenue than others.

### Recommended Action

Investigate the reasons for high-performing months and apply similar marketing or promotional strategies during lower-performing months.

---

# Business Insight 2 – Regional Performance

### Observation

Sales performance varies across different regions.

### Data Evidence

The Regional Performance chart ranks regions according to total sales, making it easy to identify both high-performing and low-performing regions.

### Business Interpretation

Certain regions contribute a larger share of total revenue, while others have growth potential.

### Recommended Action

Study the factors contributing to high-performing regions and explore opportunities to improve sales in weaker regions.

---

# Business Insight 3 – Category and Sub-Category Profitability

### Observation

Not all product categories contribute equally to business profit.

### Data Evidence

The Category Profitability chart shows clear differences in profit among categories and sub-categories.

### Business Interpretation

Some products generate higher profits despite similar sales volumes. This suggests that product mix has a significant impact on overall profitability.

### Recommended Action

Increase focus on highly profitable categories and review pricing or cost strategies for lower-performing products.

---

# Business Insight 4 – Customer Segment Behaviour

### Observation

Customer segments contribute differently to overall sales performance.

### Data Evidence

The Customer Segment worksheet compares sales across Consumer, Corporate, and Home Office customers.

### Business Interpretation

Some customer groups generate more business than others and may represent the company's most valuable customers.

### Recommended Action

Develop targeted marketing strategies for high-value customer segments while identifying opportunities to improve engagement with lower-performing segments.

---

# Business Insight 5 – Discount Impact on Profit

### Observation

Higher discounts generally reduce profitability.

### Data Evidence

The Discount vs Profit scatter plot shows that many high-discount transactions are associated with lower profits.

### Business Interpretation

While discounts may increase sales volume, excessive discounting can significantly reduce business profitability.

### Recommended Action

Review the discount policy and identify an optimal discount range that balances sales growth with profit generation.

---

# Business Insight 6 – Shipping Performance

### Observation

Most customer orders fall within the Standard Delivery category, while a smaller number experience delivery delays.

### Data Evidence

The Shipping Performance chart groups deliveries into Fast Delivery, Standard Delivery, and Delayed Delivery using the Shipping Delay Bucket calculated field.

### Business Interpretation

The majority of deliveries are completed within the expected delivery period, but delayed deliveries may affect customer satisfaction.

### Recommended Action

Investigate the causes of delayed deliveries and improve logistics planning to increase the proportion of fast deliveries.

---

# Business Insight 7 – Return Pattern

### Observation

Return rates differ across product categories.

### Data Evidence

The Return Analysis chart compares returned and non-returned orders while also displaying the Return Rate for each category.

### Business Interpretation

Higher return rates may indicate product quality issues, incorrect customer expectations, or shipping-related problems.

### Recommended Action

Conduct a detailed investigation into categories with high return rates and identify opportunities to improve product quality and customer satisfaction.

---

# Business Insight 8 – Business Opportunity and Risk

### Observation

The dashboard highlights both profitable business opportunities and operational risks.

### Data Evidence

The combined analysis of Sales Trend, Category Profitability, Discount vs Profit, Shipping Performance, and Return Analysis provides a comprehensive view of business performance.

### Business Interpretation

High-performing categories and regions represent opportunities for future business growth, while excessive discounts, delayed deliveries, and high return rates represent operational risks.

### Recommended Action

Management should regularly monitor these KPIs through the dashboard to support data-driven decision-making and quickly identify areas requiring corrective action.

---

# Overall Business Interpretation

The dashboard demonstrates that business performance cannot be evaluated using sales alone. Profitability, customer behaviour, shipping efficiency, discounts, and return rates all contribute to overall business success.

The calculated fields developed during this project, such as Profit Margin, Cost, Average Order Value, Return Rate, and Shipping Delay Bucket, provide additional analytical capability beyond the original dataset.

Interactive filters and action filters allow managers to explore specific regions, customer segments, shipping modes, and product categories, making the dashboard suitable for both high-level executive reporting and detailed business analysis.

---

# Conclusion

The Tableau dashboard successfully transforms raw sales data into meaningful business insights. The combination of calculated fields, KPI cards, interactive filters, and well-designed visualizations enables managers to monitor business performance, identify trends, evaluate profitability, and make informed business decisions. The analysis also highlights several opportunities for improving sales performance, reducing operational risks, and enhancing customer satisfaction.
