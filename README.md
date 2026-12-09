# Sales & Business Performance Analytics Dashboard

An end-to-end data analytics project using Python and Microsoft Power BI
to analyse sales, profitability, products, customers, orders, and
delivery performance.

## Project Overview

This project explores e-commerce sales data covering **2021--2025**
across **seven countries**: USA, UK, Germany, Canada, Australia, India,
and UAE.

Python is used for data preparation and analysis, while Microsoft Power
BI is used to build an interactive dashboard. A separate project report
documents the analysis, findings, and business recommendations.

## Project Objectives

-   Prepare sales-related datasets for analysis.
-   Calculate key business performance indicators (KPIs).
-   Analyse sales and profit trends over time.
-   Identify high-performing products and categories.
-   Understand customer contributions and segments.
-   Compare performance across countries and regions.
-   Analyse order, payment, and delivery performance.
-   Present findings through an interactive Power BI dashboard and
    project report.

## Project Requirements

### Functional Requirements

1.  Collect and work with sales, customer, product, order, and
    exchange-rate datasets.
2.  Inspect and prepare the data for analysis.
3.  Calculate revenue, profit, order volume, average order value, profit
    margin, and growth.
4.  Analyse product and category performance.
5.  Compare customer contributions and segments.
6.  Analyse sales and profitability across countries and regions.
7.  Explore monthly and yearly business trends.
8.  Create an interactive Power BI dashboard.
9.  Document insights, limitations, and business recommendations.

### Expected Deliverables

-   Dataset files.
-   Python notebooks for data cleaning and currency exchange.
-   Power BI dashboard.
-   Dashboard screenshots.
-   Project report.
-   Project documentation and requirements file.

## Project Folder Structure

The repository is organised as follows:

``` text
SALES PROJECT/
│
├── DASHBOARD-SCREENSHOTS/
│   └── Dashboard screenshots
│
├── DATASET/
│   ├── customers
│   ├── datasets
│   ├── exchange_rates
│   ├── order_items
│   ├── products
│   └── sales
│
├── PYTHON/
│   ├── Data Cleaning.ipynb
│   └── Exchanging Currency.ipynb
│
├── PROJECT-REPORT.pdf
├── Sales-Performance-Dashboard.pbix
├── requirements.txt
└── README.md
```

*The `.ipynb_checkpoints` folders created automatically by Jupyter are
not included in this structure.*

## Dataset Description

The `DATASET` folder contains the following files:

  File               Description
  ------------------ --------------------------------------------
  `customers`        Customer information
  `datasets`         Dataset information / supporting data file
  `exchange_rates`   Currency exchange-rate information
  `order_items`      Order item and product-level details
  `products`         Product information
  `sales`            Main sales and order information

The dataset covers **2021--2025** and includes records from **seven
countries**.

## Tools & Technologies

-   **Python** -- data preparation and analysis
-   **Pandas** -- data manipulation and analysis
-   **NumPy** -- numerical operations
-   **Jupyter Notebook** -- Python notebook environment
-   **Microsoft Power BI** -- interactive dashboard
-   **DAX** -- measures and KPI calculations
-   **Microsoft Excel** -- dataset inspection and supporting work

## Python Notebooks

The `PYTHON` folder contains:

-   **Data Cleaning.ipynb** -- notebook for data cleaning and
    preparation.
-   **Exchanging Currency.ipynb** -- notebook for currency exchange
    processing.

Open the notebooks in Jupyter Notebook or JupyterLab to review and run
the analysis. Update file paths if your local folder location is
different.

## Key Performance Indicators (KPIs)

  -----------------------------------------------------------------------
  KPI                                 Definition
  ----------------------------------- -----------------------------------
  Total Revenue                       Sum of the revenue field used in
                                      the analysis

  Total Profit                        Sum of the profit field used in the
                                      analysis

  Total Orders                        Count of distinct order IDs

  Total Customers                     Count of distinct customer IDs

  Average Order Value (AOV)           Total Revenue ÷ Total Orders

  Profit Margin                       (Total Profit ÷ Total Revenue) ×
                                      100

  Revenue YoY Growth                  Percentage change in revenue
                                      compared with the previous year

  Profit YoY Growth                   Percentage change in profit
                                      compared with the previous year
  -----------------------------------------------------------------------

## Power BI Dashboard

The Power BI file is **`Sales-Performance-Dashboard.pbix`**.

It contains six dashboard pages:

1.  **Business Overview** -- high-level KPIs and overall business
    performance.
2.  **Sales Analysis** -- sales and profit by region, country, channel,
    discount, and time.
3.  **Product Analysis** -- product and category performance, quantity,
    profit, and ratings.
4.  **Customer Analysis** -- customer contributions and customer-segment
    analysis.
5.  **Order Analysis** -- order status, payment status, order trends,
    and return analysis.
6.  **Delivery Analysis** -- delivery time, on-time performance, delays,
    and shipping methods.

The `DASHBOARD-SCREENSHOTS` folder contains visual references for the
dashboard.

## Key Project Results

The dashboard reports the following overall KPIs:

  Metric                              Result
  --------------------- --------------------
  Total Revenue           ₹13,861.57 million
  Total Profit             ₹5,975.44 million
  Total Orders                       138,116
  Total Customers                     24,911
  Average Order Value               ₹100.36K
  Profit Margin                       43.11%
  Revenue YoY Growth                  27.19%
  Profit YoY Growth                   27.25%

Additional observations from the analysis:

-   The South region recorded the highest regional revenue and profit.
-   November and December were the strongest months for revenue.
-   Electronics was the highest-revenue product category.
-   Average delivery time was 4.56 days.

*These figures reflect the project's dataset, calculations, and
dashboard filters.*

## Business Recommendations

-   Review discount strategies to balance order volume and
    profitability.
-   Focus on regions and product categories with strong performance.
-   Strengthen digital sales channels and customer experience.
-   Develop retention strategies for valuable and repeat customers.
-   Monitor cancellations, payment failures, and product returns.
-   Review shipping methods and delayed deliveries to improve customer
    experience.
-   Track KPIs regularly to identify changes in business performance.

## Installation & Requirements

The `requirements.txt` file lists the Python libraries needed for the
notebooks.

Install the dependencies from the project folder:

``` bash
pip install -r requirements.txt
```

The current requirements file should contain the libraries used by the
notebooks, for example:

``` text
pandas
numpy
```

If the notebooks use additional third-party Python libraries, add those
libraries to `requirements.txt`.

## How to Run the Project

1.  Download or clone the repository.
2.  Install the Python dependencies using
    `pip install -r requirements.txt`.
3.  Open the `PYTHON` folder.
4.  Open the required notebook in Jupyter Notebook or JupyterLab.
5.  Make sure the notebook file paths point to the `DATASET` folder.
6.  Run the notebook cells in order.
7.  Open `Sales-Performance-Dashboard.pbix` in Power BI Desktop to
    explore the dashboard.
8.  Refer to `PROJECT-REPORT.pdf` for the detailed project explanation,
    findings, and recommendations.

## Limitations

-   The analysis depends on the quality and completeness of the supplied
    datasets.
-   Currency-based comparisons depend on the exchange-rate data and
    conversion approach used in the project.
-   Results may change when different dashboard filters are applied.
-   Historical trends do not guarantee future business performance.

## Future Scope

-   Automate data refresh and reporting.
-   Add sales forecasting.
-   Develop customer retention and churn analysis.
-   Expand product and customer profitability analysis.
-   Improve delivery performance monitoring.

## Author

**Pranav Krushnat Dabane**\
**Project Domain:** Data Analytics \| Business Intelligence\
**Dataset Coverage:** 2021--2025

------------------------------------------------------------------------

Thank you for visiting this project repository.
