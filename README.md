# Credit Card Transaction Dashboard

An analysis of credit card transactions and customer details using **SQL Server** and **Power BI**.

## Objective

To track credit card revenue and transaction activity, and to compare them across card categories, spending types and customer groups.

## Tools

- **SQL Server Management Studio (SSMS):** database creation and CSV import
- **Power BI:** data visualization and interactive reporting

## Dataset

| Table | Contents | Main columns |
|---|---|---|
| `cc_detail` | Card and transaction data | `Client_Num`, `Card_Category`, `Annual_Fees`, `Week_Start_Date`, `Total_Trans_Amt`, `Total_Trans_Ct`, `Interest_Earned`, `Exp_Type`, `Use_Chip` |
| `cust_detail` | Customer data | `Client_Num`, `Customer_Age`, `Gender`, `Education_Level`, `Customer_Job`, `Income`, `Cust_Satisfaction_Score` |

Both tables share the `Client_Num` column.

## Dashboard

The report, **Credit Card Transaction Report**, includes:

**Key metrics**
- Revenue
- Interest earned
- Total transaction amount
- Total transaction count

**Visuals**
- Revenue, interest earned and annual fees by card category (table)
- Quarterly revenue and transaction count
- Revenue by expenditure type
- Revenue by education level
- Revenue by customer job
- Revenue by chip usage method
- Customer acquisition cost by card category

**Filters**
- Quarter
- Week start date
- Gender
- Income group
- Card category

## How to Run

### Requirements
- SQL Server 2017 or later, with SSMS
- Power BI Desktop
- Data files: `credit_card.csv`, `customer.csv`, `cc_add.csv`, `cust_add.csv`

### Steps

1. Open `SQL_Query_Financial_Dashboard_SSMS.sql` in SSMS.
2. Run the statements that create and select the `ccdb` database.
3. Run the two `CREATE TABLE` statements.
4. Update the file paths in the `BULK INSERT` commands. The paths must be accessible to the SQL Server instance.
5. Run `SET DATEFORMAT dmy;` for dates in day-month-year format.
6. Run the `BULK INSERT` commands for `credit_card.csv` and `customer.csv`.
7. Run the `BULK INSERT` commands for `cc_add.csv` and `cust_add.csv` to add the week 53 data.
8. Open `Credit_Card_Transaction_Report.pbix` in Power BI Desktop, update the data source connection if needed, and click **Refresh**.

## Repository Files

| File | Description |
|---|---|
| `SQL_Query_Financial_Dashboard_SSMS.sql` | Creates the database and tables, and imports the data |
| `Credit_Card_Transaction_Report.pbix` | Power BI dashboard |
| `README.md` | Project documentation |


