# Real Estate Price Prediction: A Bias-Variance Analysis

## Project Overview

This project investigates the bias-variance tradeoff in machine learning using a real estate dataset. The objective is to predict house prices from housing and location characteristics while examining how model complexity influences prediction performance.

Rather than focusing on maximizing predictive accuracy, the primary goal is to understand the relationship between bias, variance, and model generalization.

---

## Research Question

How does model complexity affect bias, variance, and prediction performance in a real estate price prediction problem?

---

## Dataset

The dataset contains 414 real estate transactions and includes the following variables:

| Variable | Description |
|-----------|-------------|
| X1 transaction date | Transaction date |
| X2 house age | Age of the house |
| X3 distance to the nearest MRT station | Distance to public transportation |
| X4 number of convenience stores | Number of nearby convenience stores |
| X5 latitude | Geographic latitude |
| X6 longitude | Geographic longitude |
| Y house price of unit area | House price per unit area (target variable) |

The dataset contains no missing values.

---

## Methodology

### Data Preparation

The following preprocessing steps were performed:

- Loaded the dataset
- Removed the ID column (`No`)
- Checked for missing values
- Split the data into training and testing sets (80/20)

### Models

Three regression models with increasing complexity were trained:

1. **Linear Regression**
2. **Polynomial Regression (Degree 2)**
3. **Decision Tree Regression**

---

## Results

| Model | Train RMSE | Test RMSE |
|---------|---------|---------|
| Linear Regression | 9.117 | 7.315 |
| Polynomial Regression | 7.635 | 6.393 |
| Decision Tree | 0.671 | 8.114 |

### Generalization Gap

| Model | Gap (Test RMSE - Train RMSE) |
|---------|---------|
| Linear Regression | -1.802 |
| Polynomial Regression | -1.242 |
| Decision Tree | 7.443 |

---

## Bias-Variance Analysis

### Linear Regression

Linear Regression produced the highest training error among the models, suggesting that the model may be too simple to capture all patterns in the data. This behavior is associated with relatively higher bias.

### Polynomial Regression

Polynomial Regression reduced both training and testing errors compared to Linear Regression. The model captured additional nonlinear relationships while maintaining good generalization performance.

### Decision Tree Regression

The Decision Tree achieved an extremely low training error but a substantially higher testing error. This large gap indicates overfitting and is characteristic of high variance.

---

## Conclusion

The results demonstrate the bias-variance tradeoff in practice.

- Increasing model complexity reduced training error.
- Excessive complexity led to overfitting and higher variance.
- Polynomial Regression achieved the best balance between bias and variance.
- The lowest testing error was obtained by the Polynomial Regression model, indicating the strongest generalization performance.

This project highlights the importance of selecting an appropriate model complexity rather than simply minimizing training error.

---

## Tools and Libraries

- Python
- Pandas
- Scikit-learn
- JupyterLab

---

## Project Structure

```text
├── realestate.csv
├── bias_variance_analysis.ipynb
└── README.md
```