Banking Analytics Dashboard | Power BI

Project Overview :
This project focuses on analyzing banking data using Power BI. It explores customer distribution, transaction activity, investment patterns, and branch-level financial performance through an interactive dashboard.

Tools & Technologies:
- Microsoft Power BI
- Power Query (Data Cleaning and Transformation)
- DAX (Data Analysis Expressions)
- Data Modeling and Relationships

Dataset
The project uses three related datasets:
- Bank Data: Branch ID, city, region, firm revenue, expenses, and profit margins.
- Customer Data: Customer ID, age, customer type, city, region, bank name, and branch ID.
- Transaction Data: Transaction ID, customer ID, account type, balances, transaction amounts, investment amounts, investment types, and transaction dates.

Data Cleaning and Preparation
Data cleaning and transformation were performed using Power Query.

Key steps included:
- Handling missing values in customer and branch data.
- Replacing missing branch revenue values with the column mean.
- Replacing missing customer ages with the median.
- Filling missing customer types with the most frequent category.
- Replacing missing customer cities with "Unknown".
- Removing unnecessary whitespace and cleaning text fields.
- Checking duplicate IDs and validating relationships between datasets.

Data Modeling:
Created relationships between the three tables:

- Bank Data → Customer Data (Branch ID)
- Customer Data → Transaction Data (Customer ID)

This relational model supports analysis across branches, customers, and transactions.

Key Performance Indicators (KPIs)
The dashboard includes:

- Total Transaction Amount: 25.43M
- Total Customers: 10,000
- Total Investment Amount: 256M
- Total Bank Revenue: 514.07M
- Net Bank Profit: 248.75M
- Total Branches: 1,000

Dashboard Features:
- Transaction Value by Account Type
- Monthly Transaction Trends
- Investment Distribution by Type
- Customer Distribution by Type
- Revenue vs Expenses by Region
- Interactive Region, Account Type, and Transaction Date slicers
- Key Business Insights

Dashboard Preview

"Banking Analytics Dashboard" (dashboard.png)

Key Business Insights:
- The dataset contains 10,000 unique customers.
- Transaction activity is analyzed across different account types.
- Investment activity is distributed across the recorded investment types.
- Branch-level revenue and expenses are compared across regions.
- Monthly transaction trends help examine changes in transaction activity over time.

Business Recommendation:
Monitor transaction trends, investment preferences, and regional revenue-versus-expense performance to identify opportunities for improved banking performance.

Project Files:
- "Banking_Analytics_Dashboard.pbix" — Power BI dashboard file.
- "dashboard.png" — Dashboard screenshot.

Disclaimer:
This project is intended for educational and portfolio purposes. The analysis reflects the supplied dataset and should not be interpreted as actual financial performance of a real bank.
