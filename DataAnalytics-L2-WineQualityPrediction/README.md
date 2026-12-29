# Wine Quality Prediction Using Machine Learning

## Project Overview

This project uses machine learning classification techniques to predict wine quality categories based on the physicochemical properties of red wine.

The project applies data cleaning, exploratory data analysis, feature preparation, model training, and evaluation to identify patterns in wine characteristics and predict quality levels.

## Objectives

- Explore and understand the Red Wine Quality dataset.
- Clean and prepare the dataset for machine learning.
- Analyse the distribution of wine quality scores.
- Group wine quality scores into Low, Medium, and High categories.
- Train and evaluate three machine learning classification models.
- Compare model performance and identify influential features.

## Dataset

**Source:** [UCI Machine Learning Repository – Wine Quality Dataset](https://archive.ics.uci.edu/dataset/186/wine%2Bquality)

**Dataset used:** Red Wine Quality (`winequality-red.csv`)

- Original records: 1,599
- Original features: 11 physicochemical variables
- Target variable: Wine quality
- Duplicate records removed: 240
- Records after duplicate removal: 1,359

### Features

The dataset contains the following chemical properties:

- Fixed acidity
- Volatile acidity
- Citric acid
- Residual sugar
- Chlorides
- Free sulfur dioxide
- Total sulfur dioxide
- Density
- pH
- Sulphates
- Alcohol

## Data Preparation

The following preprocessing activities were performed:

1. Loaded the dataset using Pandas.
2. Inspected the dataset structure and data types.
3. Checked for missing values and duplicate records.
4. Removed duplicate records.
5. Created three wine quality categories:
   - Low: Quality scores of 4 or below.
   - Medium: Quality scores from 5 to 6.
   - High: Quality scores of 7 and above.
6. Separated the independent variables from the target variable.
7. Split the dataset into 80% training data and 20% testing data using stratification.
8. Applied StandardScaler to prepare features for SGD and SVC models.

## Machine Learning Models

Three classification algorithms were trained:

1. Random Forest Classifier
2. SGD Classifier
3. Support Vector Classifier (SVC)

Class weighting was used to help address the imbalance in the target categories.

## Model Evaluation

The models were evaluated using accuracy, precision, recall, F1-score, and confusion matrices.

| Model | Accuracy | Macro F1-Score |
|---|---:|---:|
| Random Forest | 81.99% | 0.60 |
| SGD Classifier | 68.01% | 0.55 |
| SVC | 69.12% | 0.56 |

### Key Findings

- Random Forest achieved the highest accuracy of 81.99%.
- Random Forest also recorded the highest macro F1-score of 0.60.
- SGD and SVC achieved higher macro recall than Random Forest.
- Sulphates, alcohol, and volatile acidity were the three most influential features in the Random Forest model.
- The imbalance in wine quality categories remains an important limitation when interpreting the results.

## Project Structure

```text
DataAnalytics-L2-WineQualityPrediction/
│
├── data/
│   └── winequality-red.csv
│
├── notebooks/
│   └── Wine_Quality_Prediction.ipynb
│
├── outputs/
│   ├── wine_quality_distribution.png
│   ├── wine_quality_categories.png
│   ├── random_forest_confusion_matrix.png
│   ├── sgd_confusion_matrix.png
│   ├── svc_confusion_matrix.png
│   ├── model_accuracy_comparison.png
│   ├── random_forest_feature_importance.png
│   ├── model_comparison.csv
│   └── feature_importance.csv
│
└── README.md
```

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Conclusion

This project demonstrates how machine learning can be applied to classify wine quality using its chemical properties.

Among the three evaluated models, Random Forest achieved the strongest overall results based on accuracy and macro F1-score. The analysis also revealed important chemical features that contributed to the model's predictions.

The project provided practical experience in data preprocessing, exploratory data analysis, classification, model evaluation, and interpretation of machine learning results.

## Author

**Sambo Jubal KpeiNom**

Data Analytics Internship – OASIS INFOBYTE (OIBSIP)