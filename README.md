# Wayfair — Customer Segmentation and Business Analytics

**Blearn Academy | Data Analytics Course Project**

## Project Description

This project presents an end-to-end data analytics study of an e-commerce business using Python. It analyzes customer purchasing behaviour, sales performance, product profitability, customer segmentation, acquisition channels, geographic patterns, discounts, shipping fees, and order outcomes.

By integrating customer, order, order-item, and product datasets, the project aims to identify meaningful business patterns and translate analytical findings into actionable recommendations.

> **Dataset note:** The source datasets were provided by the course instructor and are not included in this repository. Authorized copies must be obtained before running the notebook. Do not upload or redistribute the datasets without permission.

## 1. Project Objectives

- Analyze customer purchasing behaviour and identify repeat-purchase patterns.
- Segment customers using Recency, Frequency, and Monetary (RFM) analysis.
- Evaluate sales, product, and category performance.
- Identify valuable customer segments and customers who may be at risk of becoming inactive.
- Analyze acquisition channel performance and customer contribution.
- Examine geographic differences in sales, cancellations, and returns.
- Understand discount and shipping-fee patterns and their relationship with business performance.
- Develop data-driven recommendations to support customer retention, marketing, and business decisions.

## 2. Dataset Information

The analysis uses four related datasets covering **1 January 2024 to 31 December 2025**.

| Dataset | Records | Key Information |
|---|---:|---|
| Customers | 3,600 | Customer details, signup date, state, acquisition channel |
| Orders | 9,207 | Order date, customer ID, status, payment method, discount, shipping fee |
| Order Items | 15,608 | Product ID, quantity, unit price, discount amount |
| Products | 90 | Product name, category, list price, unit cost |

The datasets are connected using customer, order, and product identifiers to create an integrated dataset for analysis.

## 3. Methodology

The project follows a structured data analytics workflow:

1. **Business Understanding:** Defined the business problem, analytical objectives, project scope, and key business questions.
2. **Data Exploration:** Examined the four datasets, their structure, data types, missing values, and distributions.
3. **Data Cleaning:** Addressed data quality issues and prepared the datasets for analysis.
4. **Data Validation:** Checked identifiers, relationships, numerical values, categorical fields, and business rules.
5. **Data Integration:** Combined the related datasets into an analysis-ready structure.
6. **Feature Engineering:** Created analytical variables and business performance measures.
7. **Exploratory Data Analysis:** Investigated sales, customer behaviour, products, categories, and order outcomes.
8. **RFM Analysis:** Segmented purchasing customers using Recency, Frequency, and Monetary metrics.
9. **Business Performance Analysis:** Evaluated acquisition channels, geographic performance, discounts, shipping fees, cancellations, and returns.
10. **Business Interpretation:** Summarized key findings, developed recommendations, and documented analytical limitations.

### Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 4. Key Business Findings

The following findings are based on the completed analysis.

| Area | Key Finding |
|---|---|
| Annual Performance | Completed-order net sales increased from **851,157.95 in 2024** to **1,030,922.13 in 2025**, representing a **21.12% increase**. Total product profit increased by **27.51%**. |
| Monthly Performance | November recorded the highest monthly net sales in both years: **100,615.89** in November 2024 and **130,028.93** in November 2025. |
| Repeat Customers | 1,318 repeat customers generated approximately **92.16% of completed-order net sales** and **92.11% of product profit**. |
| RFM Segmentation | Champions represented **13.24% of RFM customers** and contributed **32.77% of Monetary value**. At-risk Valuable customers represented **10.65% of customers** and **26.02% of Monetary value**. |
| Category Performance | Furniture generated the highest category net sales (**322,916.36**) and product profit (**149,122.72**). Storage recorded the highest category profit margin (**55.60%**). |
| Acquisition Channels | Organic Search generated the highest channel net sales (**773,800.21**) and product profit (**379,912.34**). Referral recorded the highest net sales per purchasing customer (**1,104.99**). |
| Returns | Furniture recorded an **11.72% return rate**. |
| Discount Analysis | Average product profit per discounted completed order was **73.35**, compared with **116.02** for non-discounted completed orders. This is an observational comparison and does not establish causation. |
| Customer Concentration | The top 10 customers contributed **7.40% of completed-order net sales**. |

## 5. RFM Customer Segmentation

RFM analysis was performed using three customer behaviour metrics:

- **Recency:** How recently a customer made a completed purchase.
- **Frequency:** How many completed purchases a customer made.
- **Monetary:** The customer's completed-order net sales contribution.

The analysis groups customers with at least one completed order into behavioural segments.

### Important Segment Findings

| Segment | Customer Share | Monetary Contribution | Interpretation |
|---|---:|---:|---|
| Champions | 13.24% | 32.77% | Valuable customers with strong purchasing behaviour. |
| At-risk Valuable | 10.65% | 26.02% | Customers with substantial historical monetary contribution who may need re-engagement. |

Other segments are documented in the notebook's RFM analysis.

## 6. Visualization Overview

The project includes **28 visualizations** covering customer behaviour, sales, product performance, acquisition channels, geography, discounts, and order outcomes.

Selected visualizations are presented below. The complete collection, including descriptions and interpretations, is available in the separate **[Visualizations.md](Visualizations.md)** document.

### RFM Segment Performance

![RFM segment performance](images/chart_07.png)

### Customer Cohort Monthly Activity

![Customer cohort activity heatmap](images/chart_08.png)

This heatmap represents calendar-month purchasing activity by signup cohort; it should not be interpreted as elapsed-month retention.

### Monthly Business Performance

![Monthly business performance](images/chart_12.png)

### Category Performance

![Category performance dashboard](images/chart_22.png)

### Acquisition Channel Performance

![Acquisition channel performance](images/chart_26.png)

### Discount Performance

![Discount performance comparison](images/chart_23.png)

![Discount range performance](images/chart_24.png)

### Statewise Cancellation and Return Analysis

![Cancellation and return rates by state](images/chart_15.png)

### Top 15 Products by Product Profit

![Top 15 products by product profit](images/chart_27.png)

### Annual Business Performance

![Annual business performance](images/chart_28.png)

## 7. Business Recommendations

Based on the findings, the following business recommendations were developed:

- **Customer Retention:** Develop targeted retention strategies for Champions and re-engagement campaigns for At-risk Valuable customers.
- **Repeat Purchases:** Create a second-purchase journey for customers who have made only one purchase.
- **Return Management:** Investigate the reasons behind the relatively high Furniture return rate and identify opportunities to improve product and customer experience.
- **Discount Optimization:** Evaluate promotions based on sales, order volume, and product profitability rather than revenue alone.
- **Product Strategy:** Use category and product-level sales, profit, margin, and units sold to support assortment decisions.
- **Acquisition Strategy:** Evaluate acquisition channels using customer contribution and customer quality. Additional marketing expenditure data is required to calculate CAC and channel ROI.
- **Geographic Analysis:** Consider sales contribution, customer counts, cancellation rates, and return rates when evaluating state-level performance.
- **Order Management:** Investigate shipping-fee and payment-method patterns associated with cancellations.

These recommendations are proposed actions rather than proven outcomes. Pilot testing and follow-up measurement are required to evaluate their effectiveness.

## 8. Limitations

- The dataset covers a supplied historical period and does not include later customer activity.
- RFM analysis includes customers with at least one completed order.
- Recency is calculated using **1 January 2026** as the reference date.
- Acquisition expenditure is unavailable; therefore, CAC and marketing ROI cannot be calculated.
- Discount comparisons are observational and do not establish causal relationships.
- Return reasons, customer feedback, and detailed fulfilment or product-quality information are unavailable.
- Return status is recorded at order level, making it difficult to isolate the specific returned item in multi-product orders.
- RFM Monetary value represents net sales, not customer-level profit.
- Product-level profit excludes other operating expenses and should not be interpreted as company-wide net profit.
- State-level rates should be interpreted alongside the underlying order counts.
- Recorded shipping fees do not represent actual shipping costs.
- Payment-method and shipping-fee cancellation patterns indicate associations, not causation.
- The analysis does not establish the reasons behind changes in business performance.
- Recommendations require pilot testing and additional data to measure actual business impact.

## 9. Project Setup and Requirements

### Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- jupyter

### Installation

Clone the repository and move into the project directory:

```bash
git clone <your-github-repository-url>
cd <repository-folder>
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Running the Project

1. Obtain authorized copies of the four source datasets.
2. Create a `data/` directory in the project root.
3. Place the following CSV files inside it:
   - `customers.csv`
   - `orders.csv`
   - `order_items.csv`
   - `products.csv`
4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Navigate to `notebook/rfm_customer2.ipynb` and run the cells.

The notebook reads the datasets from `../data` relative to its own directory.

## 10. Future Improvements

- Develop interactive dashboards using Power BI, Tableau, or Plotly.
- Explore customer retention and repeat-purchase behaviour over time.
- Incorporate marketing expenditure to evaluate acquisition cost and channel ROI.
- Investigate return reasons and product-level return patterns using more detailed data.
- Develop predictive models for customer churn and repeat purchasing.
- Automate the analytical workflow for future datasets.

## 11. Project Presentation

The project presentation provides a summary of the business problem, analytical approach, key findings, and recommendations.

[View the Wayfair STAR Presentation](presentation/Wayfair_STAR_Presentation_Revised_v2%20%281%29.pptx)

## 12. Contact

**Navneeth V P**

- **GitHub:** [Add your GitHub profile](https://github.com/)
- **LinkedIn:** [Add your LinkedIn profile](https://www.linkedin.com/)

---

**Project completed as part of the Data Analytics course at Blearn Academy.**
