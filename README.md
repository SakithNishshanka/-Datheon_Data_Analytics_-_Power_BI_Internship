# Datheon Data Analytics & Power BI Internship

I used Python and Power BI to explore two business questions. Where does a retail business earn its profit, and which telecom customers are most likely to leave?

## Project guide

| Task | Business question | Tools |
| --- | --- | --- |
| [01 · Superstore sales analysis](./Task_01_Superstore_Sales_Analysis/) | How do sales and profit vary by category, region and customer segment? | Python, pandas, Matplotlib |
| [02 · Executive sales and profit dashboard](./Task_02_Power_BI_Dashboard/) | Which regions and products contribute most to sales and profit? | Power BI Desktop, Power Query, DAX |
| [03 · Customer cohort and churn analysis](./Task_03_Customer_Churn_Analysis/) | How does churn vary by tenure, contract, payment method and support plan? | Python, pandas, Matplotlib, Seaborn |

Tasks 1 and 2 each contain a copy of the same Superstore dataset, `superstore_sales.csv`. This keeps the source data beside each project. Task 3 uses the IBM Telco Customer Churn dataset, `telco_customer_churn.csv`.

## 01 · Superstore sales analysis

I checked the sales records for duplicates and missing values, then grouped sales and profit by product category, region and customer segment. I plotted monthly sales and compared discounts with profit on individual sales records.

**Technology led sales at $836,154.03**, ahead of Furniture at $741,999.80 and Office Supplies at $719,047.03. The discount chart also showed several large losses at discounts of 70% and 80%. I would review those transactions by product before changing discount limits.

## 02 · Executive sales and profit dashboard

The dashboard has two pages. Start with **Executive Overview** to filter by date and region, then open **Product Profitability** to compare sales, profit and margin across categories and subcategories.

| Total sales | Total profit | Profit margin |
| ---: | ---: | ---: |
| $2.30M | $286.40K | 12.47% |

These rounded figures cover the full dataset. To investigate a region, select it in the slicer and expand a category in the profitability matrix. Look for products with high sales but low or negative profit.

## 03 · Customer cohort and churn analysis

Of 7,043 customers, **1,869 left (26.54%)** and **5,174 stayed (73.46%)**. I grouped customers by months of service and contract type, then compared churn across payment methods, monthly charges and support plans.

| Customer group | Observed churn rate |
| --- | ---: |
| Fiber optic without technical support | 49.37% |
| Fiber optic with technical support | 22.63% |
| Electronic check | 45.29% |
| Automatic credit card payment | 15.24% |

The retention heatmap shows the percentage of customers marked as having stayed in each group. For customers in their first 12 months, that share was **48.65%** on month-to-month contracts and **89.52%** on one-year contracts. The groups represent a snapshot of different customers, so the chart cannot show how the same customers behaved over time.

### Retention recommendations

- **Improve onboarding.** Check in with new month-to-month customers during their first billing cycle to resolve setup or billing problems.
- **Test a support offer.** Offer a trial of technical support to a sample of fiber optic customers and compare subsequent churn with a similar group that received no offer.
- **Review payment difficulties.** Ask electronic check users about billing issues and explain optional automatic payment methods.

These comparisons identify groups worth investigating. They do not establish what caused customers to leave.

## How to run the projects

**Python notebooks (Tasks 1 and 3)**

1. Open the task folder and keep the notebook and its CSV file together.
2. Open the notebook in Jupyter or Google Colab. In Colab, upload the CSV to the session as well.
3. Check that the path in `pd.read_csv()` points to the CSV file. Run the cells from top to bottom.

For a local Python environment, install the notebook tools and libraries with the following command.

```bash
python -m pip install jupyter pandas matplotlib seaborn
```

**Power BI dashboard (Task 2)**

1. Open the `.pbix` file in Power BI Desktop.
2. If the original data path is unavailable, use **Data source settings** to select the copy of `superstore_sales.csv` in the Task 2 folder.
3. Refresh the data and clear the date and region filters to compare your results with the full dashboard totals above.
