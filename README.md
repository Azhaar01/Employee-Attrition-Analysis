# Employee Attrition Analysis

An interactive Excel dashboard analyzing employee attrition across 600 employee records, with an overall attrition rate of 18.83%. It examines attrition patterns across tenure, overtime, job satisfaction, department, and city, highlighting key findings to support data-driven retention decisions.

## Project Workflow

### 1. Data Cleaning & Preparation
- Reviewed and prepared the dataset for analysis.
- Identified 32 potential outliers in MonthlySalary using the IQR method. Retained these values without modification, as they may represent valid salary differences across job levels.
- Created calculated columns using Excel formulas:
  - Attrition Flag
  - Employment Status
  - Age Group
  - Tenure (Days)
  - Tenure (Years)
  - Tenure Categories

### 2. Data Analysis
- Used PivotTables and Excel formulas to calculate key metrics.
- Analyzed attrition across tenure, overtime, job satisfaction, department, and city.
- Compared employee groups to identify attrition patterns.

### 3. Dashboard Development
- Created PivotCharts to visualize workforce metrics and attrition patterns.
- Added interactive Slicers to filter the dashboard.
- Organized the dashboard into sections to present the analysis clearly.

### 4. Key Findings & Recommendations
- Identified employee groups with higher attrition rates.
- Summarized key findings based on the analysis.
- Developed recommendations to support employee retention decisions.

## Dashboard Preview
![Workforce Overview](Images/workforce-overview-screenshot.png)


![Attrition Analysis](Images/attrition-analysis-screenshot.png)


![Executive Summary](Images/Executive-summary.png)

## Key Findings

- **Overall Attrition:** 18.83% of employees left the organization.
- **Tenure:** Attrition reached 100% among employees with less than one year of service.
- **Overtime:** Employees with overtime had a higher attrition rate (32.35%) compared to those without overtime (11.87%).
- **Job Satisfaction:** Attrition decreased from 30.99% at satisfaction score 1 to 10% at score 5.
- **Department & City:** Customer Service – Jeddah recorded the highest attrition rate at 33.33%, followed by Operations – Dammam at 30.61%.

## Tools & Technologies

- Microsoft Excel
- Data Cleaning
- Excel Formulas
- PivotTables
- PivotCharts
- Slicers
- Interactive Dashboard Development
