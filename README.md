# Mini Project
# Healthcare-Patient-Analytics
### 1. Project Overview
The Healthcare Patient Analytics project focuses on analyzing healthcare patient data using Microsoft Excel and Power BI.
Microsoft Excel was used for data inspection, data cleaning, data preprocessing, data transformation, calculated column creation, and Pivot Table analysis. Power BI was used to create interactive dashboards and visualizations to analyze patient-related information and identify meaningful insights.
This project demonstrates the end-to-end data analytics process, from data cleaning and preparation to data visualization and reporting.
### 2. Project Objective
The main objective of this project is to analyze healthcare patient data to identify meaningful patterns and insights related to patient treatment, recovery, and healthcare costs.

The key objectives are:

- To clean and preprocess the healthcare dataset using Microsoft Excel.
- To handle missing values, duplicate records, and invalid values.
- To perform data transformation and create a calculated column.
- To analyze patient data using Pivot Tables.
- To create interactive dashboards and visualizations using Power BI.
- To identify patterns in treatment costs, length of stay, recovery scores, and readmission risk.
- To support data-driven decision-making through data analysis and visualization.
### 4. Dataset Description
The dataset used in this project is the Healthcare Patient Analytics Dataset, which contains healthcare-related information about patients, including treatment costs, length of stay, recovery scores, visit types, and readmission risk.
The dataset was obtained from Kaggle and was used to perform data cleaning, preprocessing, analysis, and visualization.

- Dataset Source: Kaggle
Dataset Link: https://www.kaggle.com/datasets/abbas829/healthcare-patient-analytics-dataset
- Domain: Healthcare Analytics
- Data Type: Structured Data
### 5.Tools & Technologies
- Microsoft Excel
- Power BI
- Power Query
- DAX
### 5. Data Preprocessing
Before creating the Power BI dashboard, the healthcare patient dataset was cleaned and prepared using Microsoft Excel to improve data quality, consistency, and accuracy.

The following data preprocessing steps were performed:
#### 1. Data Inspection
- Inspected the dataset to understand its structure, column names, and data values.
- Reviewed the data for inconsistencies and errors.
- Checked the data types of each column
 #### 2. Handling Missing Values
- checked the dataset for missing values 
- Used Go To Special → Blanks to identify empty cells
- no missing values were found in the dataset
#### 3. Removing Duplicate Records
- Selected the dataset and used the Remove Duplicates option in Excel.
- Checked for duplicate records to avoid repeated entries.
#### 4. Handling Invalid Values
- Checked numerical columns for unexpected or invalid values.
- Reviewed categorical columns for inconsistent entries.
- Corrected invalid values wherever necessary.
#### 5. Data Type Correction
- Reviewed and corrected the data types of the columns.
- Applied appropriate number formats to numerical fields.
- Formatted the Treatment Cost column as currency.
- Ensured that date columns were in the correct date format.
#### 6. Data Transformation
- Converted the dataset into a structured Excel Table.
- Applied appropriate formatting to improve readability.
- Created a calculated column using the IF function to categorize treatment costs.
- Prepared the cleaned dataset for Pivot Table analysis and Power BI visualization.
#### 7. Creating a Calculated Column
- Created a new column named Cost Category in the Excel Table.
- Used the IF function to classify patients based on their Treatment Cost.
- Categorized treatment costs into three groups: Low Cost, Medium Cost, and High Cost.
- Applied the formula to automatically classify all records.
- Used the calculated column for further analysis.
#### Excel Formula:

```excel
=IF([@[Treatment Cost]]<10000,"Low Cost",IF([@[Treatment Cost]]<=30000,"Medium Cost","High Cost"))
```

# PHASE 2:  Interactive Dashboard Development Using Power BI

#### 1. Dashboard Overview
After completing data preprocessing, the cleaned dataset was used to develop an interactive Healthcare Analytics Dashboard using Microsoft Power BI Desktop
The dashboard was designed to explore:

- Patient demographics
- Treatment costs
- Department performance
- Regional patient distribution
- Readmission risk
- Recovery patterns

 The dashboard includes KPI cards, multiple visualizations, interactive slicers, and data filtering features to support effective healthcare data analysis.

 #### 2. KPI Cards
Created KPI cards using DAX measures to display key healthcare metrics.
- Total Patients: Created a measure using COUNT to calculate the total number of patients.
- Total Treatment Cost: Created a measure using SUM to calculate the overall treatment cost.
- Average Treatment Cost: Created a measure using AVERAGE to calculate the average treatment cost.
- Average Length of Stay: Created a measure using AVERAGE to calculate the average hospital stay duration.

 #### 3. DAX Measures
Created DAX measures to calculate key healthcare metrics used in KPI cards and dashboard visualizations.
##### 1. Total Patients
```dax
Total Patients = COUNT('Healthcare'[Patient ID])
```
##### 2. Total Treatment Cost
```dax
Total Treatment Cost = SUM('Healthcare'[Treatment Cost])
```
##### 3. Average Treatment Cost
```dax
Average Treatment Cost = AVERAGE('Healthcare'[Treatment Cost])
```
##### 4. Average Length of Stay
```dax
Average Length of Stay = AVERAGE('Healthcare'[Length of Stay])
```

#### 4.Dashboard Visualization
Developed multiple visualizations to analyze patient data and identify key healthcare insights.
##### 1. Patients by Department –Bar Chart:
- Used Department on the chart axis.
- Used Count of Patient ID to calculate the number of patients.
- Compared patient distribution across different departments.
- Identified departments with higher and lower patient counts.
##### 2. Patients by Region – Donut Chart
- Used Region to categorize patient data.
- Displayed patient distribution across East, North, South, and West regions.
- Compared the proportion of patients across different regions.
##### 3. Readmission Risk by Age – Column Chart
- Analyzed readmission risk across different age groups.
- Compared age-wise readmission risk patterns.
##### 4. Average Treatment Cost by Treatment Type – Bar Chart
- Compared average treatment costs across different treatment types.
- Used average treatment cost for cost analysis.
##### 5. Recovery Score by Department – Bar Chart
- Analyzed average recovery scores across different departments.
- Compared department-wise recovery performance.

  
#### 5. Interactive Dashboard Features – Slicers
Added interactive slicers to enable dynamic filtering and improve dashboard usability.

##### 1. Gender Slicer
- Added a slicer using the Gender field.
- Included Female and Male options.
- Enabled gender-wise patient data analysis.
##### 2. Region Slicer
- Added a slicer using the Region field.
- Included East, North, South, and West regions.
- Enabled region-wise data filtering and analysis.
##### 3. Age Group Slicer
- Added a slicer using the Age Group field.
- Enabled filtering of patient data based on different age groups.
- Supported age-wise analysis of healthcare metrics.
##### 4. Interactive Filtering
- Enabled dynamic filtering of dashboard visualizations using slicers.
- Allowed users to explore patient data based on selected criteria  

#### 6.Dashboard Design and Formatting
- Applied a consistent color theme to the dashboard.
- Added a background image to enhance dashboard appearance.
- Customized KPI cards with appropriate formatting.
- Added titles and labels to all visualizations.
- Adjusted chart sizes, alignment, and spacing.Designed a clean and user-friendly dashboard layout.

#### 7.Conclusion
The Healthcare Analytics Dashboard was successfully developed using Microsoft Power BI. It provides meaningful insights into patient demographics, treatment costs, department performance, regional distribution, readmission risk, and recovery patterns.
Interactive slicers allow users to explore the data based on gender, region, and age group. This project helped improve my skills in data visualization, dashboard development, and healthcare data analysis.















  





  




