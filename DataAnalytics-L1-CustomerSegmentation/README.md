# Customer Segmentation Analysis Using K-Means Clustering

## Project Overview

This project applies unsupervised machine learning to segment mall customers based on their annual income and spending scores.

The objective is to identify customer groups with similar characteristics and provide business insights that can support targeted marketing and customer engagement strategies.

## Objectives

- Explore and understand customer data.
- Perform data quality checks.
- Analyse customer demographics and spending patterns.
- Apply feature standardisation.
- Determine the appropriate number of clusters using the Elbow Method.
- Perform customer segmentation using K-Means.
- Evaluate clustering performance using the Silhouette Score.
- Interpret customer groups and recommend business strategies.

## Dataset

**Dataset:** Mall Customer Segmentation Dataset

**Source:** [Kaggle – Customer Segmentation Tutorial](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

The dataset contains 200 customer records and five variables:

| Variable | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousands of dollars |
| Spending Score (1-100) | Assigned spending score |

## Data Preparation

Initial inspection revealed:

- 200 customer records.
- 5 columns.
- No missing values.
- No duplicate records.

Annual income and spending score were selected as clustering features. CustomerID was excluded because it is an identifier rather than a behavioural feature.

StandardScaler was applied to standardise the selected variables before clustering.

## Methodology

1. Data loading and inspection.
2. Exploratory Data Analysis.
3. Customer demographic and spending analysis.
4. Feature selection.
5. Feature standardisation.
6. Elbow Method for cluster selection.
7. K-Means clustering.
8. Silhouette Score evaluation.
9. Customer segment profiling.
10. Business interpretation and recommendations.

## Model Development

**Algorithm:** K-Means Clustering

**Number of clusters:** 5

**Initialisation:** k-means++

**Random state:** 42

The Elbow Method was used to identify an appropriate cluster count. Five clusters were selected for the final segmentation.

## Results

The algorithm identified five customer segments:

| Cluster | Customers | Average Income (k$) | Average Spending |
|---|---:|---:|---:|
| 0 | 81 | 55.30 | 49.52 |
| 1 | 39 | 86.54 | 82.13 |
| 2 | 22 | 25.73 | 79.36 |
| 3 | 35 | 88.20 | 17.11 |
| 4 | 23 | 26.30 | 20.91 |

### Customer Segment Interpretation

- **Cluster 0 – Average Customers:** Moderate income and spending.
- **Cluster 1 – Premium Customers:** High income and high spending.
- **Cluster 2 – Enthusiastic Spenders:** Low income and high spending.
- **Cluster 3 – Potential Customers:** High income and low spending.
- **Cluster 4 – Budget-Conscious Customers:** Low income and low spending.

### Model Evaluation

The K-Means model achieved a Silhouette Score of **0.5547**, indicating reasonably separated customer groups.

## Business Recommendations

- Reward premium customers through loyalty programmes and exclusive offers.
- Retain enthusiastic spenders through affordable products and customer incentives.
- Target potential customers with personalised promotions.
- Offer budget-friendly products to budget-conscious customers.
- Maintain engagement with average customers through regular campaigns.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
DataAnalytics-L1-CustomerSegmentation/
│
├── data/
│   └── Mall_Customers.csv
│
├── notebooks/
│   └── Customer_Segmentation_Analysis.ipynb
│
├── outputs/
│   ├── customer_gender_distribution.png
│   ├── customer_variable_distributions.png
│   ├── income_vs_spending_score.png
│   ├── age_vs_spending_score.png
│   ├── elbow_method.png
│   ├── customer_segments.png
│   ├── cluster_profile_comparison.png
│   ├── customer_segmentation_results.csv
│   └── customer_segment_profiles.csv
│
└── README.md
```

## Conclusion

This project demonstrates how K-Means clustering can be used to identify meaningful customer groups from demographic and spending data.

The five identified segments provide useful insights that businesses can apply when designing customer retention, marketing, and promotional strategies.

## Author

**Sambo Jubal KpeiNom**

Data Analytics Internship – OASIS INFOBYTE (OIBSIP)