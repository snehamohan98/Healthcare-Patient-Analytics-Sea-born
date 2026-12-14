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
- Identified missing and blank values using Excel filters.
- Used Go To Special → Blanks to locate empty cells.
- Reviewed the missing values and handled them wherever necessary.
#### 3. Removing Duplicate Records
- Selected the dataset and used the Remove Duplicates option in Excel.
- Checked for duplicate records to avoid repeated entries.
- Removed duplicate records wherever identified. #### 4. Handling Invalid Values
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

=IF([@[Treatment Cost]]<10000,"Low Cost",IF([@[Treatment Cost]]<=30000,"Medium Cost","High Cost"))


  




