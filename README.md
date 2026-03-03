# Heart Disease Prediction

This repository contains a Machine Learning project (`Rach_Shubh.ipynb`) focused on predicting the presence of heart disease in patients based on various medical attributes. The notebook explores the UCI Cleveland Heart Disease dataset, performs data preprocessing, trains multiple classification models, and evaluates their performance.

## Project Overview

The objective of this project is to build an accurate predictive model capable of classifying whether a patient has heart disease or not. This is a binary classification problem.

### Dataset

The dataset used is the [UCI Cleveland Heart Disease dataset](https://archive.ics.uci.edu/ml/datasets/heart+disease). It contains 14 attributes:

1. **age:** Age in years
2. **sex:** (1 = male; 0 = female)
3. **cp:** Chest pain type
4. **trestbps:** Resting blood pressure (in mm Hg on admission)
5. **chol:** Serum cholestoral in mg/dl
6. **fbs:** Fasting blood sugar > 120 mg/dl (1 = true; 0 = false)
7. **restecg:** Resting electrocardiographic results
8. **thalach:** Maximum heart rate achieved
9. **exang:** Exercise induced angina (1 = yes; 0 = no)
10. **oldpeak:** ST depression induced by exercise relative to rest
11. **slope:** The slope of the peak exercise ST segment
12. **ca:** Number of major vessels (0-3) colored by flourosopy
13. **thal:** 3 = normal; 6 = fixed defect; 7 = reversable defect
14. **target:** Diagnosis of heart disease (angiographic disease status)

> Note: The original dataset has target values ranging from 0-4. In this notebook, it is converted into a binary classification problem where `target > 0` represents the presence of heart disease (1) and `target = 0` represents its absence (0).

## Models Implemented

The following Machine Learning models were trained and evaluated in the notebook:

- **Logistic Regression**
- **K-Nearest Neighbors (KNN)**
- **Random Forest Classifier**

## Evaluation Metrics

To thoroughly assess the models, the following metrics were used:

- Accuracy Score
- Confusion Matrix
- ROC-AUC Score (Receiver Operating Characteristic - Area Under Curve)
- Classification Report

The notebook also visualizes feature importance to determine which medical attributes weigh most heavily in predicting heart disease.

## Setup and Installation

To run this notebook locally, ensure you have Python installed, then follow these steps:

1. **Clone the repository:**

   ```bash
   git clone <repository_url>
   cd heart-disease-prediction
   ```

2. **(Optional) Create a virtual environment:**

   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install the required dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Launch the Jupyter Notebook:**
   ```bash
   jupyter notebook Rach_Shubh.ipynb
   ```

## Author

- Shubham Khilari & Racheal kodiyan
