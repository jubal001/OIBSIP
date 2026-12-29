# Titanic Dataset Cleaning and Preprocessing

## Project Overview

This project was completed as part of the Oasis Infobyte Data Analytics Internship.

The project focuses on cleaning and preprocessing the Titanic passenger dataset to improve data quality, consistency and reliability.

The analysis identifies missing values, duplicate records, inconsistent data formats and potential outliers.

## Project Objectives

- Inspect the Titanic dataset.
- Identify missing values.
- Detect duplicate records.
- Handle missing data appropriately.
- Standardise categorical and text variables.
- Validate data types.
- Investigate potential outliers.
- Compare data quality before and after cleaning.
- Export the cleaned dataset.

## Dataset

Source: Kaggle Titanic Competition

Original dataset: 891 records and 12 columns.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
DataAnalytics-L1-CleaningData/
├── data/
│   ├── titanic.csv
│   └── titanic_cleaned.csv
├── notebooks/
│   └── Titanic_Data_Cleaning.ipynb
├── outputs/
│   ├── missing_values_before_cleaning.png
│   ├── outliers_before_treatment.png
│   ├── missing_values_comparison.png
│   └── data_quality_comparison.csv
└── README.md
```

## Data Cleaning Methodology

### Missing Values

- Age: Median imputation.
- Embarked: Mode imputation.
- Cabin: Cabin availability indicator created; original column excluded from the final analytical dataset.

### Duplicate Records

No duplicate records were identified in the original dataset.

### Data Standardisation

Text columns were standardised to ensure consistency.

### Outlier Detection

The Interquartile Range method was used to investigate potential outliers in Age and Fare. Valid observations were retained.

## Results

The original dataset contained 891 records and 12 columns.

After preprocessing, the final analytical dataset contained 891 records and 12 columns, with no missing values or duplicate records.

## Conclusion

The project demonstrates the importance of data quality assessment, appropriate missing-value treatment, data standardisation and outlier investigation.

The resulting dataset is more consistent and suitable for further analytical work.

## Author

**Sambo Jubal KpeiNom**

Data Analytics Intern  
Oasis Infobyte Internship Programme