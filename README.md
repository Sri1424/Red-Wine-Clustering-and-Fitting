# Red Wine Clustering and Fitting

## Project Overview

This project investigates the physicochemical properties of red wine using
exploratory data analysis, K-means clustering and regression fitting.
The main objective is to identify chemical profiles and examine the
relationship between alcohol content and wine density.

## Dataset

The Red Wine Quality dataset was obtained from the UCI Machine
Learning Repository.

- Original records: 1,599
- Cleaned records: 1,359
- Identical records removed: 240
- Variables: 12
- Missing values: 0

Dataset source:
https://archive.ics.uci.edu/dataset/186/wine+quality

## Project Objectives

- Clean and prepare the dataset for statistical analysis.
- Explore distributions and relationships between variables.
- Identify suitable clusters using K-means clustering.
- Determine the optimal number of clusters using elbow and silhouette methods.
- Predict cluster membership for new wine profiles.
- Perform linear and quadratic regression fitting.
- Generate predictions with confidence and prediction intervals.

## Python Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Statsmodels

## Methodology

1. Data loading, inspection and cleaning.
2. Descriptive statistics and exploratory data analysis.
3. Pearson correlation analysis.
4. Feature standardisation using StandardScaler.
5. Cluster optimisation using elbow and silhouette methods.
6. K-means clustering and inverse transformation of centroids.
7. Prediction of five new wine profiles.
8. Linear and quadratic regression fitting.
9. Regression evaluation and prediction uncertainty.
10. Exporting figures and analytical results.

## Results

| Metric | Result |
|---|---:|
| Optimal number of clusters | 3 |
| Silhouette score | 0.3413 |
| Alcohol-density correlation | -0.505 |
| Linear regression test R² | 0.2634 |
| Quadratic regression test R² | 0.2697 |
| Linear regression RMSE | 0.001623 |
| Linear regression MAE | 0.001242 |
| Test prediction interval coverage | 96.32% |

## Cluster Distribution

| Cluster | Records | Percentage |
|---|---:|---:|
| Cluster 1 | 209 | 15.38% |
| Cluster 2 | 756 | 55.63% |
| Cluster 3 | 394 | 28.99% |

## Generated Visualisations

- Figure 1: Red wine quality distribution.
- Figure 2: Alcohol and density scatter plot.
- Figure 3: Pearson correlation heatmap.
- Figure 4: Elbow and silhouette analysis.
- Figure 5: K-means clustering, centroids and predictions.
- Figure 6: Regression fitting with confidence intervals and error bars.
- Additional figure: Regression residual diagnostics and Q-Q plot.

## How to Run

1. Download the Python notebook from this repository.
2. Open the notebook in Google Colab.
3. Select Runtime and Run all.
4. Upload the winequality-red.csv dataset when prompted.
5. Execute all code cells.
6. Download the generated output ZIP file.

## Key Findings

Three clusters were identified based on alcohol, volatile acidity
and sulphate measurements. Alcohol and density demonstrated a
moderate negative relationship.

The quadratic regression model performed slightly better than the
linear model. However, both models have limited predictive power.
The silhouette score indicates modest cluster separation, and
regression diagnostics suggest unequal residual variance.

## Conclusion

The project demonstrates the application of data preparation,
statistical visualisation, clustering, regression fitting and
prediction techniques. Further analysis using additional predictors
and cross-validation could improve model reliability.

## References

- Cortez et al. (2009). Modeling wine preferences by data mining
  from physicochemical properties.
- UCI Machine Learning Repository (2009). Wine Quality Dataset.
- Pedregosa et al. (2011). Scikit-learn: Machine Learning in Python.
- Rousseeuw (1987). Silhouettes: A graphical aid to the interpretation
  and validation of cluster analysis.
- Pennsylvania State University (n.d.). STAT 501: Regression Methods.

## Academic Information

University: University of Hertfordshire

Assessment: Clustering and Fitting Report

Assessment Weighting: 20%

Programming Language: Python

Development Environment: Google Colab
