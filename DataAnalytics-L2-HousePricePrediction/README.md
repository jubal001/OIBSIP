# House Price Prediction Using Linear Regression

## Project Overview

This project uses supervised machine learning to predict house prices based on property characteristics. A Linear Regression model was developed using Python and Scikit-learn.

The project was completed as part of the Oasis Infobyte Internship Programme (OIBSIP), Data Analytics Track – Level 2.

## Objectives

- Explore and understand housing data.
- Identify missing values and duplicate records.
- Perform exploratory data analysis (EDA).
- Encode categorical variables.
- Examine relationships between housing features using correlation analysis.
- Train a Linear Regression model.
- Evaluate prediction performance using regression metrics.
- Interpret model coefficients and prediction errors.

## Dataset

- Records: 545
- Original columns: 13
- Target variable: `price`
- Missing values: 0
- Duplicate records: 0

### Features

The dataset contains property characteristics such as area, bedrooms, bathrooms, stories, road access, guestroom availability, basement, heating, air conditioning, parking, preferred area and furnishing status.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Methodology

1. Loaded and inspected the housing dataset.
2. Performed descriptive statistical analysis.
3. Checked missing values and duplicate records.
4. Conducted exploratory data analysis.
5. Encoded binary categorical variables and applied one-hot encoding to furnishing status.
6. Generated a correlation matrix and heatmap.
7. Separated independent variables (X) from the target variable (y).
8. Split the dataset into 80% training and 20% testing data.
9. Trained a Linear Regression model.
10. Generated house price predictions.
11. Evaluated model performance.
12. Analysed actual versus predicted values, residuals and model coefficients.

## Model Performance

The Linear Regression model achieved the following results on the test dataset:

| Evaluation Metric | Result |
|---|---:|
| Mean Squared Error (MSE) | 1,754,318,687,330.66 |
| Root Mean Squared Error (RMSE) | 1,324,506.96 |
| R-squared (R²) | 0.6529 |
| R-squared Percentage | 65.29% |

## Key Findings

- Area had the strongest positive correlation with house price (0.54).
- Bathrooms also showed a strong positive correlation (0.52).
- Air conditioning and stories demonstrated positive relationships with house prices.
- Unfurnished status showed a negative correlation with house price (-0.28).
- The model explained approximately 65.29% of the variation in test-set house prices.

## Project Structure

```text
DataAnalytics-L2-HousePricePrediction/
│
├── data/
│   └── Housing.csv
│
├── notebooks/
│   └── House_Price_Prediction.ipynb
│
├── outputs/
│   ├── house_price_distribution.png
│   ├── house_price_vs_area.png
│   ├── average_price_by_bedrooms.png
│   ├── correlation_heatmap.png
│   ├── actual_vs_predicted.png
│   ├── residual_plot.png
│   ├── actual_vs_predicted_values.csv
│   ├── model_coefficients.csv
│   └── model_evaluation_metrics.csv
│
└── README.md
```

## Conclusion

The project successfully developed a Linear Regression model for predicting house prices. The model achieved an R-squared score of 65.29%, demonstrating a moderate ability to explain variations in house prices.

The project provided practical experience in data cleaning, exploratory data analysis, categorical encoding, machine learning, model evaluation and interpretation.

## Author

**Sambo Jubal KpeiNom**

Data Analytics | Statistics | Artificial Intelligence and Machine Learning