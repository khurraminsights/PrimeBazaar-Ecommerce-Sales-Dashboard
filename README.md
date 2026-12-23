# PrimeBazaar E-commerce Sales Analytics | Power BI

**Business question:** Which states and merchandise groups contribute sales and profit, and how does performance vary by quarter?

An independent portfolio report exploring the store scenario named Anmol in the report file. The report uses order attributes with sales-detail measures to present sales, quantities and profitability in a compact interactive view. It is not an operational report commissioned by an identified retailer.

![Dashboard preview](https://github.com/user-attachments/assets/8971bcb1-c5f6-4407-8964-f2965b46d7b6)

## Report file and workflow

- [Power BI Desktop report (.pbix)](./Anmol%20Ecommerce%20Sales%20Dashboard.pbix)
- Open the saved report in Power BI Desktop before refreshing. The original order/detail source files are not separately provided; refresh may depend on local source paths.

## Analytical coverage

| Business question | Report evidence |
| --- | --- |
| Where are sales concentrated? | Amount by state and by customer |
| Which products contribute profit? | Profit by merchandise subcategory |
| How does profit change over time? | Monthly profit, filtered by quarter |
| Which products and payment methods account for unit volume? | Quantity by category and payment mode |
| What are the selected period's headline totals? | Amount, profit, quantity and an Avg-field card |

![Saved model schema](https://github.com/user-attachments/assets/b39289fa-c7f5-43b4-bc3c-8b8eb13ff621)

## Metric validation and interpretation

Inspection of the saved report layout confirms the use of Orders and Details fields. Three points matter for accurate reporting:

- The customer-ranking chart uses **CustomerName** even though its displayed title repeats the state chart title. Interpret it as customer sales, not salesperson performance.
- The payment-mode chart aggregates Quantity. Its shares represent units, not transaction counts or customer preferences.
- The Avg card sums a field called Avg. A true average order value should use total amount divided by the distinct count of valid orders, after confirming the order ID and order-detail relationship. Until that definition is verified, do not interpret the card as average order value.

Validate totals against order-line grain, check for duplicate order IDs in the order header, and retain relevant quarter and state filters. Confirm how discounts and returns are represented before computing profit margin.

## Decision use

A commercial analyst could compare product profit with sales, investigate low-profit months and review trading concentration by state. These are follow-up questions, not evidence of stockouts, campaign effects or observed business impact.

The source dataset and exact model calculations have not been independently reconciled. Numerical findings are therefore not asserted here.

**Khurram Naveed** · [Portfolio](https://khurraminsights.github.io/Portfolio-/) · [LinkedIn](https://www.linkedin.com/in/khurram-naveed-0083851aa/)
