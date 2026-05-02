# Credit Card Financial Dashboard

![Transaction Report](credit_card_transaction_report_page_image.jpg)

![Customer Report](credit_card_customer_report_page_image.jpg)

## Project Overview
This project contains a Power BI dashboard designed to provide comprehensive insights into credit card transactions and customer demographics. The dashboard helps in understanding customer spending behavior, revenue generation (interest earned, annual fees), and various customer segments.

## Reports
The dashboard is divided into two main reports:
1. **Credit Card Customer Report**: Focuses on the demographic profiles of the customers, including age, gender, education level, marital status, income, job type, and customer satisfaction scores.
2. **Credit Card Transaction Report**: Analyzes the transaction details, including credit limits, total transaction amounts/volumes, expense types (bills, food, fuel, etc.), activation status, and delinquent accounts.

## Data Sources
The dashboard is powered by two main datasets located in the `data/Credit Card Financial Dashboard/` directory:
- `credit_card.csv`: Contains credit card and transaction-level data.
  - *Key columns*: `Client_Num`, `Card_Category`, `Annual_Fees`, `Credit_Limit`, `Total_Trans_Amt`, `Exp Type`, `Interest_Earned`, etc.
- `customer.csv`: Contains demographic and socio-economic information about the cardholders.
  - *Key columns*: `Client_Num`, `Customer_Age`, `Gender`, `Income`, `Customer_Job`, `Cust_Satisfaction_Score`, etc.

## Project Structure
- `Credit_card_report.pbit`: The Power BI Template file used to generate the interactive dashboards.
- `credit_card_customer_report.pdf` / `credit_card_customer_report_page_image.jpg`: Static exports/snapshots of the Customer Dashboard.
- `credit_card_transaction_report.pdf` / `credit_card_transaction_report_page_image.jpg`: Static exports/snapshots of the Transaction Dashboard.
- `data/`: Contains the raw CSV data files powering the reports.

## Getting Started
To view and interact with the dashboard:
1. Ensure you have Microsoft Power BI Desktop installed.
2. Open the `Credit_card_report.pbit` file.
3. If prompted for data sources, point Power BI to the local `credit_card.csv` and `customer.csv` files inside the `data/` folder.
