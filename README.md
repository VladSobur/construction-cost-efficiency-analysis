
# Project Budget Performance & Cost Efficiency Dashboard (Power BI)

Power BI dashboard analyzing construction project budget performance, focusing on cost overruns, budget utilization, and financial efficiency across projects. 
The report highlights projects exceeding budget and provides visibility into financial performance across the portfolio.

<img width="1439" height="808" alt="Project Budget Perfromance   Cost Efficience Dashboard" src="https://github.com/user-attachments/assets/c2d51a0f-632f-448d-bfd6-05b3e233545f" />


## Overview
This project is an end-to-end Power BI dashboard designed to analyze:

* Project budget vs actual spending
* Cost efficiency across projects
* Budget utilization and remaining budget
* Project-level financial performance

Key metrics included:

* Total Spend
* Total Allocated Budget
* Remaining Budget 
* Budget Used (%)
* Cost per Square Foot

The dashboard focuses on identifying cost overruns, monitoring budget usage, and evaluating financial efficiency across construction projects

## Business Problem
Construction companies often face:

* Budget overruns impacting profitability
* Limited visibility into project-level financial performance
* Difficulty identifying high-cost or inefficient projects
* Lack of centralized tracking for budget vs actual spending

This dashboard addresses key analytical questions:

* Are projects staying within allocated budgets?
* Which projects exceed budget and by how much?
* How does spending trend over time compared to budget?
* Which projects have the highest remaining budget?
* Which projects are the most expensive per square foot?

## Outcome & Key Business Insights

The analysis of an $85.56 million construction portfolio revealed the following:

* Budget utilization: $43.29M has been spent, representing 51% of the allocated budget, with $42.27M remaining.
* Cost overruns: Two projects exceeded their allocated budgets by approximately $310K combined, requiring targeted cost control and investigation.
* Spending concentration: The five highest-spending projects accounted for approximately 70% of total portfolio expenditures.
* Cost efficiency: Cost per square foot among the five most expensive projects ranged from $1,100 to $2,150, highlighting opportunities to investigate cost drivers and benchmark comparable projects.
* Financial risk: Comparing budget utilization, project completion, and spending trends provides a basis for identifying potential future budget overruns.

## Business Value

The dashboard provides management with a centralized financial monitoring tool to:
* Identify and prioritize financially at-risk projects.
* Support data-driven budget allocation decisions.
* Strengthen project cost controls and financial oversight.
* Benchmark construction costs across comparable projects.
* Proactively investigate spending anomalies before they escalate.

## Data Model
The dashboard is built using a star schema:
* **Fact Table**
  * `Fact_Cost`: stores actual costs and budget data.
The model is structured using a star schema to enable efficient filtering, aggregation, and scalable reporting across project dimensions.
    
* **Dimension Tables**
  * `Dim_Project`: project attributes (type, manager, size, status)
  * `DateTable`: time intelligence (year, month, year-month)


## Tools & Technologies
* Power BI
* DAX (Data Analysis Expressions)
* Power Query (data transformation)
* Star Schema data modeling




## Author

Vladimir Sobur, Project Controls Data Analyst (Power BI | DAX | Excel | Construction Cost Control)

## Note
The data is synthetic

