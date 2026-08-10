# E-Commerce Sales & Profit Analysis --- Excel

## Project Overview

This project analyzes an e-commerce/superstore dataset using **Microsoft
Excel** to understand sales performance, profitability, discounting,
customers, shipping, pricing, product performance, and regional
performance.

The project was built as an end-to-end **Data Analyst portfolio
project**, starting from raw data preparation and feature engineering
and progressing through Pivot Table analysis, Pivot Charts, and an
interactive KPI dashboard with slicers.

## Business Objective

The main objective is to answer practical business questions such as:

-   Which products and categories generate the most sales?
-   Which products and categories generate the most profit?
-   Where are losses occurring?
-   How do sales and profit change over time?
-   Which regions and states perform best?
-   Are high discounts associated with lower profitability?
-   Which customers and segments contribute the most value?
-   How does shipping performance vary?
-   Which products have high sales but low profit?
-   Which pricing and markup patterns deserve attention?

## Dataset

The working dataset contains **9,994 transaction rows** and 53
analytical columns after feature engineering.

The project covers order information, customer information, geography,
product information, sales, quantity, discount, profit, shipping, and
derived business metrics.

### Core fields

-   Order ID
-   Order Date
-   Ship Date
-   Customer ID / Customer Name
-   Segment
-   Country / City / State / Region
-   Product ID / Product Name
-   Category / Sub-Category
-   Sales
-   Quantity
-   Discount
-   Profit
-   Ship Mode

## Data Preparation & Cleaning

The project included several data preparation steps:

1.  Converted and standardized order dates.
2.  Handled dates stored as either numeric Excel dates or text.
3.  Extracted country code from Order ID.
4.  Created order year, month, and quarter.
5.  Created shipping year, month, and quarter.
6.  Split customer names into first name and last name.
7.  Calculated the gap between order and shipping dates.
8.  Identified negative shipping gaps and created a corrected shipping
    date.
9.  Calculated actual shipping-day, month, and year gaps.
10. Checked and structured fields for Pivot Table analysis.

### Date standardization

A conditional Excel formula was used so that numeric dates were
preserved while text dates were converted into valid Excel dates.

### Country code extraction

Country code was derived from the Order ID using `LEFT` and `FIND`.

### Shipping-date correction

Records where the shipping date appeared before the order date were
identified and adjusted before calculating the actual shipping gap.

## Feature Engineering

Additional analytical variables were created to support business
analysis.

### Time features

-   Order Year
-   Order Month
-   Order Quarter
-   Shipping Year
-   Shipping Month
-   Shipping Quarter

### Customer features

-   Customer First Name
-   Customer Last Name

### Operational features

-   Days Gap
-   Corrected Shipping Date
-   Actual Days Gap
-   Months Gap
-   Year Gap

### Financial features

-   Profit %
-   Profit Per Unit
-   Discount %
-   Discount Amount
-   Sales After Discount
-   Markup %
-   Estimated Cost Price
-   Cost per Unit
-   Selling Price per Unit

### Business segmentation features

-   Profit Bucket
-   Discount Bucket
-   Sales Bucket
-   Quantity Bucket
-   Loss/Profit Status
-   Product Price Segment

These engineered fields made it possible to perform deeper business
analysis without repeatedly rebuilding calculations.

## Pivot Table Analysis

The workbook contains dedicated Pivot Table analysis sections across
nine analytical areas.

### 1. Sales Performance

Questions 1--8 cover:

-   Highest-selling products
-   Sales by category
-   Revenue by sub-category
-   Sales by region
-   Revenue by state
-   Sales by city
-   Sales trends over time
-   Orders by shipping mode

### 2. Profit Analysis

Questions 9--15 cover:

-   Top profit-generating products
-   Loss-making products
-   Profit by category
-   Profit by region
-   Loss-making states
-   Profit vs. loss distribution
-   Profit bucket distribution

### 3. Discount Analysis

Questions 16--20 cover:

-   Products receiving the highest discounts
-   Average discount by category
-   Discount vs. sales relationship
-   Revenue by discount bucket
-   Discounting by region

### 4. Quantity Analysis

Questions 21--24 cover:

-   Highest-selling products by quantity
-   Quantity by category
-   Revenue by quantity bucket
-   Most frequently used shipping mode

### 5. Customer Analysis

Questions 25--30 cover:

-   Highest-sales customers
-   Highest-profit customers
-   Revenue by customer segment
-   Profitability by segment
-   Sales by country
-   Average order value by region

### 6. Shipping Analysis

Questions 31--34 cover:

-   Average shipping time
-   Fastest shipping mode
-   Regions with the longest delivery time
-   Monthly shipping-delay trend

### 7. Pricing Analysis

Questions 35--40 cover:

-   Highest product markup
-   Average markup by category
-   Premium vs. low-priced products
-   Highest selling price per unit
-   Highest estimated cost price
-   Highest profit per unit

### 8. Distribution Analysis

Questions 41--45 cover:

-   Sales bucket distribution
-   Discount bucket distribution
-   Quantity bucket distribution
-   Profit bucket distribution
-   Loss vs. profit status
-   Product price segment distribution

### 9. Advanced Interview Analysis

Questions 46--50 focus on more analytical business scenarios:

-   High-sales, low-profit products
-   High-discount, low-profit categories
-   High-revenue, low-profit regions
-   Shipping mode and profitability
-   Best-performing months for sales and profit

## KPI Dashboard

The final workbook includes an interactive **Sales and Profit Analysis**
dashboard.

### Dashboard KPIs

-   Total Sales
-   Total Profit
-   Total Orders
-   Profit Margin %

### Dashboard visuals

-   Sales Trend
-   Profit Trend
-   Sales by Category
-   Profit/Profitability comparison
-   Top 10 Selling Products
-   Top 10 Products by Profit
-   Top 10 States by Sales
-   Sales by Region
-   Discount / Profit / Markup analysis

### Interactive filters

The dashboard uses slicers for:

-   Order Year
-   Order Month
-   Region

This allows the user to interactively filter the dashboard and
investigate performance across different periods and regions.

## Key Findings

The underlying analysis shows several useful business patterns.

### 1. Sales growth strengthened in the later years

Sales after discount increased from approximately **\$406.7K in 2011**
to **\$632.5K in 2014**, indicating strong overall growth toward the end
of the period.

### 2. Technology is the strongest category by sales and profit

Technology generated approximately **\$713.5K in sales after discount**
and **\$145.5K in profit**, making it the strongest category in the
analysis.

### 3. Furniture requires profitability attention

Furniture generated approximately **\$618.5K in sales after discount**,
but only about **\$18.5K in profit**, substantially below Technology and
Office Supplies.

This indicates that revenue alone does not represent business
performance and that category-level profitability should be monitored.

### 4. West is the strongest region

The West generated approximately **\$632.1K in sales after discount**
and **\$108.4K in profit**, making it the strongest region in the
dataset.

### 5. Discounting is associated with weaker profitability

The transaction-level correlation between discount and profit is
approximately **-0.22**, indicating a negative relationship.

The high-discount bucket generated approximately **\$130.4K in sales
after discount but a loss of about \$125.0K**, while the no-discount
bucket generated approximately **\$321.0K in profit**.

This suggests that aggressive discounting should be carefully
controlled.

### 6. A small number of products drive substantial value

The **Canon imageCLASS 2200 Advanced Copier** is the strongest product
by both sales and profit in the underlying analysis, generating
approximately **\$56.0K in sales after discount** and **\$25.2K in
profit**.

### 7. High revenue does not always mean high profitability

The advanced analysis identifies products that generate relatively high
sales while ranking low on profit. These products are candidates for
further investigation of pricing, discounting, product cost, and
shipping economics.

## Business Recommendations

Based on the analysis:

1.  **Review discount strategy** for products and categories where high
    discounts are associated with weak or negative profit.
2.  **Investigate Furniture profitability**, particularly products with
    high revenue but low margins.
3.  **Protect and expand high-performing Technology products** while
    monitoring their pricing and discount levels.
4.  **Investigate high-sales/low-profit products** individually rather
    than evaluating performance using sales alone.
5.  **Use regional profitability alongside revenue** when deciding where
    to focus sales and marketing efforts.
6.  **Monitor shipping performance** because unusually long delivery
    times can affect customer experience and operating costs.
7.  **Use product-level margin analysis** when setting prices instead of
    relying only on revenue rankings.

## Tools & Skills Demonstrated

-   Microsoft Excel
-   Data Cleaning
-   Data Transformation
-   Feature Engineering
-   Excel Formulas
-   Pivot Tables
-   Pivot Charts
-   Slicers
-   KPI Dashboard Design
-   Business Analysis
-   Exploratory Data Analysis
-   Sales Analysis
-   Profitability Analysis
-   Discount Analysis
-   Customer Analysis
-   Shipping Analysis
-   Pricing Analysis
-   Data Visualization
-   Business Recommendations

## Project Workflow

``` text
Raw Dataset
    ↓
Data Cleaning & Validation
    ↓
Date / Customer / Shipping Transformation
    ↓
Feature Engineering
    ↓
Business Segmentation
    ↓
Pivot Table Analysis
    ↓
Pivot Charts
    ↓
KPI Dashboard + Slicers
    ↓
Business Insights
    ↓
Business Recommendations
```

## Portfolio Files

-   `Superstore.xlsx` --- Complete Excel analysis workbook
-   `Dashboard.jpg` --- KPI dashboard preview

## Important KPI Validation Before Publishing

There are two definitions worth checking before the final portfolio
upload:

1.  The current dashboard shows **9,994 Total Orders**, which is the
    number of transaction rows. The dataset contains **5,009 distinct
    Order IDs**. For a professional portfolio, either rename the KPI to
    **Order Lines / Transactions** or calculate distinct Order ID for
    **Total Orders**.
2.  The dashboard displays Total Sales using **Sales After Discount**,
    while the displayed 12% margin appears to use original Sales. For
    consistency, either calculate Profit Margin using the same sales
    measure as the KPI or clearly label the measures.

These are small but important data-analyst quality checks.

## Conclusion

This project demonstrates an end-to-end Excel analytics workflow rather
than only dashboard creation. It combines data preparation, feature
engineering, structured business questions, Pivot Table analysis,
visualization, interactive filtering, KPI reporting, and actionable
recommendations.

The final dashboard is designed to provide a management-level summary
while the underlying workbook preserves the detailed analytical work
used to reach the conclusions.
