# Rush Workforce Analysis | Insights
Checking for what drives employee performance, engagement and retention in order to improve workforce morale and productivity

### Table of Content
- [Project Overview](#project-overview)  
- [Tools and Technologies](#tools-and-technologies)
- [Dataset Overview](#dataset-overview)
- [Data Cleaning and Preparation](#data-cleaning-and-preparation)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [Future Work](#future-work)

### Project Overview
This project analyses employee data from RUSH to understand the factors influencing workforce performance, engagement, and retention. The goal is to identify patterns within the organisation’s workforce and highlight areas that may require attention to improve employee experience and overall productivity.

The dataset contains employee-level information including demographics, departmental structure, performance ratings, engagement scores, training records, and employment status. Using Excel, the data was cleaned, structured, and analysed to uncover trends and relationships across these areas.

The analysis focuses on three key questions:

* What factors influence employee performance?
* What drives employee engagement across departments?
* What contributes to employee retention and turnover?

Insights from this analysis are intended to support better decision-making around workforce management, training, and employee experience within the organisation.

### Tools and Technologies
* Excel

### Dataset Overview
The dataset contains 3,000 employee records across 36 columns after cleaning. Each row represents an individual employee, while the columns capture different aspects of the workforce, including demographics, employment details, performance metrics, engagement scores, and training information.

Key categories of data include:
* Employee Information: Employee ID, gender, age, age group
* Organisational Structure: Department, position, location
* Performance Metrics: Performance score, employee rating
* Engagement Metrics: Engagement score, satisfaction score, work-life balance
* Training Data: Training type, training outcome, training cost, training duration
* Employment Status: Active or terminated employees
This structure allows for analysis across multiple dimensions, including performance, engagement, and retention.

Sample Preview
| Employee_ID | Department | Age | Performance_Score | Engagement_Score | Training_Outcome| Exit_Flag |
|-------------|------------|-----|-------------------|------------------|-----------------|-----------------|
|3427|Production|56|Fully Meets|1|Failed|Active|
|3428|Prodction|60|Fully Meets|2|Incomplete|Active|
|3429|Sales|60|Fully Meets|1|Failed|Active|

<img width="1780" height="704" alt="cleaned data" src="https://github.com/user-attachments/assets/056419ec-b82a-44cf-9f1c-d452bab06104" />

### Data Cleaning and Preparation
The dataset was cleaned and prepared in Excel to ensure accuracy and consistency before analysis.

Key steps taken:
* Removed duplicates : Duplicate employee records were identified and removed to avoid distortion in analysis.
* Handled inconsistent date formats : Date fields (such as Date of Birth) contained multiple formats. These were standardised using Excel functions to ensure proper date recognition.
* Standardised categorical data : Inconsistencies in text fields such as department, location, and training outcomes were reviewed and corrected where necessary.
* Removed irrelevant columns : Redundant fields (e.g., duplicate location indicators and unclear categorical columns) were dropped to improve clarity and focus.
* Created calculated columns : New fields such as Age and Age Group were derived to support demographic and trend analysis.
* Validated data types : Numerical and categorical fields were checked to ensure they were correctly formatted for analysis.

### Exploratory Data Analysis


### Key Insights
* Workforce is heavily concentrated in Production, which may affect management and employee experience
* Employee performance is stable, with most employees rated “Fully Meets”
* Employee exits slightly exceed active employees, indicating a retention challenge
* Employees aged 30–39 account for the highest turnover
* Engagement is higher in smaller departments and lower in larger ones
* Training completion is associated with better employee retention
  
### Recommendations
* Focus on improving engagement in large departments like Production
* Provide better support for employees during training
* Investigate turnover in the 30–39 age group
* Improve how engagement is measured
* Maintain current performance management practices

### Future Work
This analysis focused on employee performance, engagement, and retention. A key next step is to extend the analysis to recruitment in order to better understand how hiring strategies impact workforce outcomes and organisational costs.

Future analysis will focus on:
* Recruitment cost optimisation : Analyse hiring costs across different channels to identify opportunities to reduce spending while maintaining candidate quality.
* Talent sourcing effectiveness : Evaluate which recruitment channels (e.g., job boards, referrals, agencies) produce the most successful and retained employees.
* Quality of hire analysis : Assess how newly hired employees perform over time to determine which recruitment strategies lead to stronger performance and retention.
* Time-to-hire and efficiency : Examine the hiring process to identify delays and improve efficiency in attracting and onboarding talent.
* Employer visibility and reach : Explore ways to improve the organisation’s presence in the talent market to attract a larger and more suitable candidate pool without significantly increasing costs.

This would provide a more complete view of the employee lifecycle, linking hiring decisions with performance, engagement, and long-term retention.









