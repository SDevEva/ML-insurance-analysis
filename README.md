# Machine Learning Insurance Analysis

[![Repository](https://img.shields.io/badge/GitHub-Repository-blue.svg)](https://github.com/SDevEva/ML-insurance-analysis)

This repository contains a comprehensive Machine Learning workflow for analyzing travel insurance data. The project covers the end-to-end data science lifecycle, from exploratory data analysis (EDA) and data preprocessing to unsupervised and supervised machine learning tasks.

## 🚀 Project Overview

The main objective of this project is to analyze travel insurance data and build predictive models to:
1. Identify natural groupings in the data (Clustering).
2. Predict categorical outcomes, such as insurance claims or sales (Classification).
3. Forecast continuous values, such as net sales (Regression).

## 📂 Repository Structure

- `projet_ml_assurance.ipynb`: The main comprehensive Jupyter Notebook containing all the code for data processing, EDA, modeling, and evaluation.
- `projet6__1_.csv`: The dataset used for the analysis.
- `*.pkl`: Serialized machine learning models, scalers, and label encoders for deployment or reuse:
  - `model_classification.pkl` / `model_regression.pkl`
  - `scaler_classification.pkl` / `scaler_regression.pkl`
  - `le_agency.pkl`, `le_destination.pkl`, `le_product.pkl`
- `*.png`: Visualizations generated during the analysis, covering:
  - Data exploration and correlation analysis.
  - Clustering evaluations (K-Means Elbow method, Dendrograms, DBSCAN K-distance, GMM BIC).
  - Model performances (ROC curves, Confusion Matrices, Prediction vs. Real comparisons, Feature Importances).

## 📊 Machine Learning Methods Applied

### Unsupervised Learning (Clustering)
- **K-Means**: Segmenting data optimizing intra-cluster variance.
- **Hierarchical Clustering (CAH)**: Building a dendrogram to visualize nested groupings.
- **DBSCAN**: Density-based clustering to handle noise and non-spherical shapes.
- **Gaussian Mixture Models (GMM)**: Probabilistic model for soft clustering.

### Supervised Learning
- **Classification**: Comparing multiple algorithms to predict binary outcomes (e.g., whether a customer will claim their insurance). Focuses on metrics like Accuracy, F1-Score, and ROC-AUC.
- **Regression**: Predicting the Net Sales amount using regression algorithms. Evaluated using metrics like RMSE and R².

## 🛠️ Setup & Installation

To run this project locally:

1. Clone the repository:
   ```bash
   git clone https://github.com/SDevEva/ML-insurance-analysis.git
   cd ML-insurance-analysis
   ```

2. Install the required Python packages (e.g., using `pip`):
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook projet_ml_assurance.ipynb
   ```

## 📈 Visual Highlights
The notebook generates several descriptive visual plots to help understand the data topology:
- Principal Component Analysis (PCA) based visualizations for cluster alignments.
- Detailed feature importance graphs showing the key drivers behind model predictions.

---
*Created by [SDevEva](https://github.com/SDevEva)*