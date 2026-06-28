
# Business Analytics Assignment – Tableau Dashboard Project

## Project Title

**Executive Sales Performance Dashboard using Tableau**

---

# Business Problem Summary

The objective of this project is to build an interactive Tableau dashboard that helps business managers monitor sales performance and identify important business trends. The dashboard provides a single view of sales, profit, customer orders, regional performance, product profitability, shipping performance, and product returns.

Instead of analysing raw transactional data manually, decision-makers can use the dashboard to quickly understand business performance, identify problem areas, and make informed decisions.

---

# Dataset Description

The dataset contains transactional sales data for a retail business. Each record represents an individual customer order.

The dataset includes information such as:

* Order Date
* Ship Date
* Customer ID
* Customer Name
* Customer Segment
* Region
* State
* City
* Category
* Sub-Category
* Product
* Sales
* Profit
* Quantity
* Shipping Mode
* Returned Status

The dataset contains both dimensions and measures, allowing different types of business analysis.

### Data Types Identified

### Date Fields

* Order Date
* Ship Date

These fields were used for monthly sales trend analysis and shipping delay calculations.

---

### Geographic Fields

* Region
* State
* City

These fields were used for regional sales analysis.

---

### Categorical Fields

* Category
* Sub-Category
* Product
* Customer Segment
* Ship Mode
* Returned Status

These fields were used for comparisons across business categories.

---

### Numerical Measures

* Sales
* Profit
* Quantity

These fields were used to calculate KPIs and business metrics.

---

### Binary / Flag Fields

* Returned Status (Returned / Not Returned)

This field was used to calculate Return Rate and build the Return Analysis chart.

---

# Assumptions Made During Data Inspection

The following assumptions were made while working with the dataset:

* Each row represents one completed order transaction.
* Sales and Profit values are accurate and already cleaned.
* Returned Status contains only two values: Returned and Not Returned.
* Order Date and Ship Date are valid date fields.
* Shipping delay is calculated using the difference between Ship Date and Order Date.
* Missing values were assumed to be minimal and did not significantly affect dashboard analysis.

---

# Tableau Workbook Description

The Tableau workbook contains:

### KPI Sheets

* KPI – Total Sales
* KPI – Total Profit
* KPI – Total Orders
* KPI – Return Rate

---

### Dashboard Charts

1. Sales trend view
2. Regional performance view
3. Category profitability view
4. Customer segment view
5. Discount vs profit view
6. Shipping performance view
7. Return analysis view

---

### Executive Dashboard

The final Executive Dashboard combines all KPIs, 5 charts, filters, and interactions into a single interactive business dashboard.

---

#  Calculated Fields Created

The following calculated fields were created in Tableau.

---

## 1. Profit Margin

**Formula**

```tableau
SUM([Profit]) / SUM([Sales])
```

**Purpose**

Shows the percentage of sales converted into profit.

---

## 2. Cost

**Formula**

```tableau
SUM([Sales]) - SUM([Profit])
```

**Purpose**

Calculates the estimated cost associated with sales.

---

## 3. Average Order Value

**Formula**

```tableau
SUM([Sales]) / COUNTD([Order ID])
```

**Purpose**

Calculates the average revenue generated per order.

---

## 4. Return Rate

**Formula**

```tableau
SUM(
IF [Returned Status]="Returned"
THEN 1
ELSE 0
END
)
/COUNT([Order ID])
```

**Purpose**

Measures the percentage of returned orders.

---

## 5. Shipping Delay Bucket

**Formula**

```tableau
IF [Shipping Delay Days] <=2 THEN "Fast Delivery"

ELSEIF [Shipping Delay Days] <=5 THEN "Standard Delivery"

ELSE "Delayed Delivery"

END
```

**Purpose**

Groups delivery performance into meaningful business categories.

---

## Additional Calculated Field

### Shipping Delay Days

Used to calculate the number of days between Order Date and Ship Date before classifying deliveries into buckets.

---

# Dashboard Components

The Executive Dashboard includes:

## KPI Cards

* Total Sales
* Total Profit
* Total Orders
* Return Rate

---

## Charts

* Monthly Sales Trend (Line Chart)
* Sales by Region (Horizontal Bar Chart)
* Profit by Category & Sub-Category (Bar Chart)
* Shipping Performance by Delivery Speed (Stacked Bar Chart)
* Return Analysis by Category (Stacked Bar Chart)

---

# Filters and Interactions Used

## Interactive Filters

The dashboard contains the following filters:

* Ship Mode
* Region
* Year of Order Date
* Customer Segment

These filters update all KPIs and charts simultaneously.

---

## Action Filter

The dashboard also includes an action filter.

**Source Chart**

Profit by Category & Sub-Category

**Action**

When a user selects any category or sub-category, all remaining charts and KPI cards automatically update to display information only for the selected category.

This enables detailed interactive business analysis.

---

# Key Business Insights

The dashboard provides several useful business insights:

* Monthly sales fluctuate throughout the year, indicating seasonal demand.
* South region contributes the highest sales among all regions.
* Technology products generate the highest overall profit.
* Standard Class shipping accounts for most deliveries.
* Furniture has the highest return percentage among all product categories.
* Office Supplies has the largest order volume but a comparatively lower return rate.
* Business users can quickly identify profitable product categories and regions using dashboard interactions.

---

# Dashboard Story Summary

The dashboard is designed to guide users through business performance in a logical sequence.

1. KPI cards provide an overall business summary.
2. Monthly Sales Trend shows sales performance over time.
3. Regional Sales compares geographical performance.
4. Category Profitability identifies the most profitable products.
5. Shipping Performance evaluates delivery efficiency.
6. Return Analysis highlights product categories with higher return rates.
7. Interactive filters and action filters allow users to drill down into specific business segments.

This flow helps managers move from overall performance to detailed analysis.

---

# Assumptions and Limitations

## Assumptions

* Dataset represents completed business transactions.
* All monetary values are recorded in Indian Rupees.
* Returned Status correctly identifies returned orders.
* Shipping delay is calculated using Order Date and Ship Date.

---

## Limitations

* Dashboard analysis depends entirely on the available dataset.
* No forecasting or predictive analytics has been performed.
* External business factors such as promotions, inflation, or competitor actions are not included.
* Customer satisfaction and inventory information are outside the scope of this project.

---

# Screenshots Included

The project submission includes screenshots of:

* Executive Dashboard
* Monthly Sales Trend
* Sales by Region
* Profit by Category & Sub-Category
* Filter Interaction (Action Filter Demonstration)

These screenshots demonstrate the functionality and design of the Tableau dashboard.

---

# Software Used

* Tableau Public
* Microsoft Excel
* Markdown

---

# Conclusion

This project demonstrates how Tableau can be used to transform raw sales data into an interactive Executive Dashboard. By combining KPIs, calculated fields, interactive filters, action filters, and multiple visualizations, the dashboard enables business users to monitor performance, identify trends, and make data-driven decisions effectively.
