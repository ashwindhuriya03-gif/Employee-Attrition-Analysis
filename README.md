# Employee Attrition Analysis Dashboard

## Project Overview

This project focuses on analysing employee attrition using Microsoft Power BI. The dashboard provides an interactive overview of workforce data, helping identify employee turnover patterns across different departments, age groups, salary slabs, job roles, and educational backgrounds.

The report includes department-wise analysis for Human Resources, Research & Development, and Sales, enabling users to explore workforce trends and gain meaningful business insights through interactive visualisations.

## Tools & Technologies

- Microsoft Power BI Desktop – Dashboard development and data visualisation.
- Power Query – Data cleaning and transformation.
- DAX (Data Analysis Expressions) – Calculated measures and KPI development.
- CSV – Dataset source.

## Dataset Description

The project uses an employee attrition dataset containing 2,500 employee records and 17 columns.

The dataset includes the following attributes:

- Employee ID
- Age and Age Group
- Attrition Status
- Department
- Education Field
- Employee Satisfaction
- Gender
- Job Role
- Monthly Income
- Salary Slab
- Overtime
- Performance Rating
- Years at Company
- Attrition Month
- Attrition Count

## Data Preparation & Transformation

Data preparation and transformation were performed using Power Query in Power BI.

Key activities included:

- Imported the employee dataset from a CSV file.
- Reviewed column names and data types.
- Checked the dataset for data consistency.
- Prepared categorical and numerical fields for analysis.
- Organised employee attributes for effective filtering and visualisation.
- Created calculated measures using DAX for KPIs and attrition analysis.

## Dashboard Features

The dashboard includes the following analytical components:

- **KPI Cards:** Total Employees, Total Attrition, Attrition Rate, Average Salary, Average Age, and Average Years at Company.
- **Department Filters:** Interactive navigation between Human Resources, Research & Development, and Sales.
- **Age Group Analysis:** Employee attrition across different age categories.
- **Salary Analysis:** Attrition distribution across salary slabs.
- **Gender Analysis:** Male and female employee attrition comparison.
- **Job Role Analysis:** Attrition count across different job roles.
- **Education Analysis:** Attrition distribution by educational background.
- **Monthly Analysis:** Employee attrition trends across different months.
- **Years at Company Analysis:** Attrition patterns based on employee tenure.

## Key Business Insights

Based on the overall dataset analysis:

- Overall Attrition: 389 employees left the organisation, representing approximately 16% of the workforce.
- Department Analysis: Research & Development recorded the highest attrition with 271 employees.
- Age Group: Employees aged 26–35 recorded the highest attrition count of 169.
- Salary Analysis: The 5k–10k salary slab recorded the highest attrition count of 205.
- Job Role: Laboratory Technicians recorded the highest attrition count of 104.
- Gender Analysis: Male employees accounted for 227 attrition records, compared to 162 female employees.
- Education Analysis: Marketing and Technical Degree backgrounds together represented approximately 92% of employee attrition.

## Project File

The repository contains the following project resources:

```
Background Image/
│   └── Image.jpg
│
├── Dataset/
│   └── Employees Attrition Records.csv
│
├── Screenshots/
│   ├── screenshot1.PNG
│   ├── screenshot2.PNG
│   ├── screenshot3.PNG
│   └── screenshot4.PNG
│
Employees Attrition Record Dashboard.pbix
│
README.md
```

## Dashboard Preview

This section showcases the interactive dashboard views, highlighting overall employee attrition and department-wise workforce analysis.

### Overall Dashboard
![Overall HR Analytics Dashboard](Screenshots/screenshot1.PNG)

### Human Resources Department
![Human Resources Dashboard](Screenshots/screenshot2.PNG)

### Research & Development Department
![Research and Development Dashboard](Screenshots/screenshot3.PNG)

### Sales Department
![Sales Dashboard](Screenshots/screenshot4.PNG)

## 9. Learning Outcomes

Through this project, I gained practical experience in:

- Developing interactive dashboards using Microsoft Power BI.
- Cleaning and transforming data using Power Query.
- Creating calculated measures using DAX.
- Working with different types of data visualisations.
- Designing KPI cards and interactive department filters.
- Analysing employee attrition and identifying business trends.
- Presenting data-driven insights through business intelligence reporting.

## 10. Conclusion

This project demonstrates how Microsoft Power BI can be used to transform raw employee records into meaningful business insights.

By analysing employee attrition across departments, demographics, salary categories, and job roles, the dashboard provides a comprehensive overview of workforce trends and helps identify potential areas for improving employee retention.
