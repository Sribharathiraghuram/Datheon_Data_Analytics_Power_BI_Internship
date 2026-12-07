# Customer Churn Analysis

## Project Overview
This project analyses customer churn in the telecommunications industry using the IBM Telco Customer Churn dataset. The objective is to identify customer segments with higher churn rates and develop data-driven customer retention recommendations.

## Objectives
- Calculate the overall customer churn rate.
- Analyse churn across different contract types and payment methods.
- Examine the relationship between monthly charges and customer churn.
- Group customers into tenure segments.
- Identify high-risk customer segments.
- Visualise churn and retention patterns.
- Provide strategic customer retention recommendations.

## Dataset
- **Source:** IBM Telco Customer Churn Dataset
- **Records:** 7,043 customers
- **Features:** 21 columns
- **Target Variable:** Churn

## Tools and Technologies
- Python
- Pandas
- Plotly
- Jupyter Notebook

## Key Analysis
- Overall churn rate analysis
- Contract type and payment method analysis
- Monthly charges comparison
- Customer tenure analysis
- Internet service and technical support analysis
- Online security analysis
- High-risk customer segment identification
- Churn and retention matrix visualisation

## Key Findings
- Overall customer churn rate is **26.54%**.
- Month-to-month contract customers have a higher churn rate (**42.71%**) than customers with two-year contracts (**2.83%**).
- Customers using electronic checks have a churn rate of **45.29%**.
- Customers in their first 12 months have a churn rate of **47.44%**.
- Fiber optic customers without technical support have a churn rate of **49.37%**.

## Recommendations
- Encourage customers to choose long-term contracts.
- Strengthen customer engagement during the first year.
- Investigate the reasons behind higher churn among electronic check users.
- Review pricing and service value for high-charge customers.
- Improve access to technical support and online security services.
- Monitor high-risk customer segments and introduce targeted retention strategies.

## Project Limitations
This analysis identifies associations between customer characteristics and churn; it does not establish causation. The dataset does not contain customer signup dates, so the retention matrix is based on contract type and tenure groups rather than traditional acquisition cohorts.

## Conclusion
The analysis highlights contract type, tenure, payment method, and service-related factors as important characteristics associated with customer churn. The findings can help telecommunications businesses develop targeted customer retention strategies.