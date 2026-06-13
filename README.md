# synent-task1-titanicdatacleaning-Yashvi
Data cleaning on Titanic dataset
# Titanic Dataset — Data Cleaning

## Problem Statement
The Titanic dataset contains raw passenger records with missing values, incorrect data types, and inconsistent column naming. The goal of this task is to clean the dataset so it becomes ready for downstream analysis or modeling.

## Dataset Details
- Source: Kaggle Titanic Dataset
- File: Titanic-Dataset.csv
- Records: 891 rows, 12 columns
- Key columns: PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked

## Approach

### 1. Handling Missing Values
- Age: Filled with median (robust to skew)
- Embarked: Filled with mode (categorical column)
- Cabin: Dropped entirely due to ~77% missing values

### 2. Removing Duplicates
- Checked for duplicate rows — none found in this dataset

### 3. Data Type Conversion
- Survived, Pclass, Sex → converted to category type
- Age → converted to integer

### 4. Column Renaming
- Renamed columns to more readable format:
  - PassengerId → Passenger_Id
  - Pclass → Passenger_Class
  - SibSp → Siblings_Spouses
  - Parch → Parents_Children
  - Fare → Ticket_Fare

### 5. Saving Cleaned Data
- Output saved as cleaned_titanic.csv

## Results
- Removed all null values from critical columns
- Standardized data types across the dataframe
- Dataset is now clean and analysis-ready
- Output: cleaned_titanic.csv

## Tools Used
- Python, Pandas, NumPy
- Jupyter Notebook
