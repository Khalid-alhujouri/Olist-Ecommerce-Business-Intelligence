# Olist E-Commerce Business Intelligence

## Project overview
An interactive Power BI portfolio project exploring Brazilian e-commerce sales, customer behavior, product performance, logistics and customer experience using the Olist public dataset.

## Dashboard pages
- **Sales Overview:** sales trends, order volume, average order value, cancellations, payment methods and delivery status.
- **Product & Customer Analysis:** product category performance, items sold, customer retention and sales by state.
- **Logistics & Customer Experience:** delivery duration, on-time and late delivery rates, freight costs and customer reviews.

## Tools and techniques
Power BI Desktop, Power Query, DAX, relational data modeling, calendar-based filtering and interactive visualizations.

## Key findings
Based on the dashboard results observed during development (rounded):
- Recorded product value: BRL 13.59 million, excluding freight.
- Delivered-order product value: BRL 13.22 million.
- Approximately 99,441 orders across all statuses.
- Repeat customer rate: 3.12%.
- On-time delivery rate: 93.23%; late delivery rate: 6.77%, among delivered orders with valid delivery dates.
- Average delivery duration: 12.50 days.
- Average review score: 4.09 out of 5.

## Business recommendations
- Investigate low repeat purchasing and test customer retention initiatives.
- Prioritize investigation of states and months with high late delivery rates, accounting for order volumes.
- Examine the association between delivery performance and customer ratings.
- Review product category and geographic sales concentration when planning commercial initiatives.

## How to open
Download `Olist-Ecommerce-Business-Intelligence.pbix` and open it in Microsoft Power BI Desktop. Use the date slicers to explore the report. Refreshing the model may require downloading the original source files and updating their local paths.

## Data source
[Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Limitations
This is a historical portfolio analysis, not an audited financial report. Product value and payment value represent different measures; recorded product value includes items across order statuses unless filtered. The final reporting model and all measures have not been independently recalculated. Check source dataset licensing and redistribution permissions before publishing the embedded data publicly.
## Dashboard Preview

### 1. Sales Performance Overview

![Sales Overview](Sales%20Overview.png)

### 2. Product & Customer Analysis

![Product and Customer Analysis](Product%20%26%20Customer%20Analysis.png)

### 3. Logistics & Customer Experience

![Logistics and Customer Experience](Logistics%20%26%20Customer%20Experience.png)

