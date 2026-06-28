# Chart Selection Justification

# Introduction

The objective of this project was to create meaningful Tableau visualizations that answer important business questions and support managerial decision-making. While designing the workbook, I focused on selecting the most appropriate chart type for each business problem instead of using charts only for visual appeal.

Seven worksheet views were created to analyse different aspects of the sales data. Five of these worksheets were included in the Executive Dashboard to maintain a clean and uncluttered layout, while the remaining two worksheets provide additional analytical insights.

The dashboard follows Tableau visualization best practices by using appropriate chart types, consistent colours, readable labels, proper sorting, interactive filters, and an action filter for drill-down analysis.

---

# 1. Monthly Sales Trend

**Chart Type:** Line Chart

### Business Question

How have sales changed over time, and are there any monthly or seasonal trends?

### Why this chart type?

A line chart is the most appropriate choice for time-series data because it clearly shows continuous changes in sales across months. It allows users to identify growth, decline, and seasonal fluctuations more easily than a bar chart.

### Fields Used

* **Columns:** Order Date (Month)
* **Rows:** SUM(Sales)
* **Colour:** Blue line (single measure)
* **Label:** Monthly sales value
* **Filter:** Region, Customer Segment, Ship Mode, Year

### Design Principles Applied

* Chronological ordering of months.
* Simple single-colour line to maintain focus.
* Currency formatting for the Y-axis.
* Minimal gridlines to reduce clutter.
* Clear and descriptive title.

### Mistakes Avoided

* Did not use a bar chart for time-series data.
* Did not overcrowd the chart with unnecessary labels.
* Avoided inconsistent date ordering.
* Avoided excessive colours that distract from the trend.

---

# 2. Regional Performance View

**Chart Type:** Horizontal Bar Chart

### Business Question

Which regions contribute the highest sales, and which regions require improvement?

### Why this chart type?

A horizontal bar chart is ideal for comparing sales across regions because differences in bar lengths are easy to compare. Horizontal bars also improve readability of category names.

### Fields Used

* **Rows:** Region
* **Columns:** SUM(Sales)
* **Colour:** Blue
* **Label:** Sales Amount
* **Filter:** Year, Customer Segment, Ship Mode

### Design Principles Applied

* Regions sorted from highest to lowest sales.
* Consistent colour scheme.
* Data labels displayed for easy interpretation.
* Adequate spacing between bars.

### Mistakes Avoided

* Avoided pie charts because exact comparison is difficult.
* Avoided unsorted bars.
* Avoided unnecessary 3D effects.
* Used a common zero baseline to ensure fair comparison.

---

# 3. Category Profitability View

**Chart Type:** Horizontal Bar Chart

### Business Question

Which product categories and sub-categories generate the highest profit?

### Why this chart type?

Profit comparison requires ranking multiple categories. A horizontal bar chart provides the clearest comparison while allowing long category and sub-category names to remain readable.

This worksheet was also configured as the dashboard **Action Filter**.

### Fields Used

* **Rows:** Category, Sub-Category
* **Columns:** SUM(Profit)
* **Colour:** Green
* **Label:** Profit Value
* **Filter:** Region, Year, Ship Mode
* **Action:** Used as Dashboard Filter

### Design Principles Applied

* Hierarchical grouping of Category and Sub-Category.
* Descending profit sorting.
* Green colour associated with profitability.
* Clear hierarchy between category and sub-category.

### Mistakes Avoided

* Avoided random category ordering.
* Avoided overcrowding with unnecessary labels.
* Avoided mixing sales and profit in one chart.
* Avoided multiple colour schemes.

---

# 4. Customer Segment View

**Chart Type:** Horizontal Bar Chart

### Business Question

Which customer segment contributes the highest business performance?

### Why this chart type?

Customer segments are categorical values. A horizontal bar chart allows easy comparison of sales or profit across segments.

### Fields Used

* **Rows:** Customer Segment
* **Columns:** SUM(Sales)
* **Colour:** Blue
* **Label:** Sales Value
* **Filter:** Region, Year, Ship Mode

### Design Principles Applied

* Segments sorted by performance.
* Consistent formatting with other comparison charts.
* Readable labels.
* Minimal visual clutter.

### Mistakes Avoided

* Avoided pie charts for comparison.
* Avoided unnecessary legends.
* Avoided inconsistent colours.

### Dashboard Decision

Although this worksheet was created successfully, it was not included in the Executive Dashboard because other visualizations provided more valuable executive-level insights while keeping the dashboard uncluttered.

---

# 5. Shipping Performance View

**Chart Type:** Stacked Horizontal Bar Chart

### Business Question

How effective are different shipping modes, and what is the distribution of delivery delays?

### Why this chart type?

Shipping performance involves comparing both total orders and delivery delay categories. A stacked bar chart effectively shows the composition of Fast Delivery, Standard Delivery, and Delayed Delivery within each shipping mode.

### Fields Used

* **Rows:** Ship Mode
* **Columns:** COUNT(Order ID)
* **Colour:** Shipping Delay Bucket
* **Labels:** Total Orders
* **Filter:** Region, Year, Customer Segment

### Design Principles Applied

* Green = Fast Delivery
* Orange = Standard Delivery
* Red = Delayed Delivery
* Logical colour progression.
* Consistent sorting of shipping modes.

### Mistakes Avoided

* Avoided using too many colours.
* Avoided separate charts for each shipping mode.
* Avoided confusing legends.

---

# 6. Discount vs Profit View

**Chart Type:** Scatter Plot

### Business Question

Does increasing discount affect profitability?

### Why this chart type?

A scatter plot is the most appropriate chart for analysing the relationship between two continuous numerical variables. It allows users to identify positive or negative relationships between Discount and Profit.

### Fields Used

* **Columns:** Discount
* **Rows:** Profit
* **Colour:** Profit Status
* **Detail:** Individual observations
* **Filter:** Region, Category, Year

### Design Principles Applied

* Individual points represent observations.
* Colour differentiates profit conditions.
* Simple layout emphasises the relationship.
* Clean axis formatting.

### Mistakes Avoided

* Avoided bar charts for correlation analysis.
* Avoided misleading trend interpretation.
* Removed duplicate trend lines to improve clarity.

### Dashboard Decision

This worksheet was excluded from the Executive Dashboard because it is better suited for detailed analytical investigation rather than high-level executive reporting.

---

# 7. Return Analysis View

**Chart Type:** Stacked Horizontal Bar Chart

### Business Question

Which product categories experience the highest return rate?

### Why this chart type?

A stacked bar chart allows returned and non-returned orders to be compared within each category while also showing the overall distribution of returns.

### Fields Used

* **Rows:** Category
* **Columns:** COUNT(Order ID)
* **Colour:** Returned Status
* **Label:** Total Orders and Return Percentage
* **Filter:** Region, Year, Customer Segment

### Design Principles Applied

* Green indicates successful orders.
* Red indicates returned orders.
* Return percentage displayed for better interpretation.
* Categories arranged for easy comparison.

### Mistakes Avoided

* Avoided pie charts for multiple categories.
* Avoided showing percentages without actual order counts.
* Maintained a common axis scale.

---

# Dashboard Design Justification

Although seven worksheet views were created, only five charts were included in the final Executive Dashboard. This decision was made to maintain a clean layout and avoid overwhelming users with excessive information.

The dashboard follows a clear visual hierarchy:

1. KPI cards provide an overall business summary.
2. Monthly Sales Trend shows business performance over time.
3. Regional Performance compares geographical sales.
4. Category Profitability identifies profitable product groups.
5. Shipping Performance evaluates operational efficiency.
6. Return Analysis highlights quality and customer satisfaction.

This arrangement allows users to move naturally from high-level performance to detailed operational insights.

---

# Dashboard Design Principles

The following visualization principles were followed throughout the dashboard:

* Correct chart type selected for each business question.
* Clear visual hierarchy using KPI cards followed by detailed analysis.
* Minimal clutter by limiting the dashboard to the most relevant charts.
* Consistent colour palette across all visualizations.
* Clear titles, readable labels, and appropriate number formatting.
* Descending sorting for easier comparison.
* Interactive filters (Region, Customer Segment, Ship Mode, and Year) for flexible analysis.
* Action filter using the Category Profitability chart to enable drill-down analysis.
* Consistent axis scales to avoid misleading comparisons.
* Focus on business interpretation rather than decorative formatting.

---

# Conclusion

The charts selected in this project were chosen based on the type of data and the business questions they answer. Appropriate chart selection, consistent formatting, interactive filtering, and simple design principles helped create a dashboard that is easy to understand and useful for business decision-making. While all seven worksheet views support detailed analysis, the final Executive Dashboard presents the five most relevant visualizations in a clean and executive-friendly format.
