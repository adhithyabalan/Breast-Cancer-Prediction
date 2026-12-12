# Breast Cancer Prediction Using Machine Learning

## About the Project

This project focuses on predicting breast cancer diagnosis using machine learning algorithms. It classifies cases into two categories:

- **Benign (B):** Non-cancerous
- **Malignant (M):** Cancerous

The project explores diagnostic data, applies preprocessing techniques, trains multiple machine learning models, and compares their performance.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn

## Project Workflow

1. Data Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Selection
5. Train-Test Splitting
6. Feature Scaling using StandardScaler
7. Handling Imbalanced Data using SMOTE
8. Model Training
9. Model Evaluation and Comparison

## Machine Learning Algorithms

Seven algorithms are implemented:

1. K-Nearest Neighbors (KNN)
2. Support Vector Classifier (SVC)
3. Random Forest
4. Decision Tree
5. Logistic Regression
6. Gradient Boosting
7. Naive Bayes

## Evaluation Metrics

The models are compared using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

## Project Structure

```text
Breast_Cancer_Prediction/
│
├── BreastCancer_ML_project (1).ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── screenshots/
```

## How to Run

1. Download or clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook in VS Code or Jupyter Notebook.
4. Place the required dataset in the project folder.
5. Update the dataset path in the notebook if necessary.
6. Run the notebook cells in order.

## Author

Machine Learning Project – Breast Cancer Prediction

## Disclaimer

This project is developed for educational purposes only. It is not intended for medical diagnosis or clinical decision-making.

## Project Screenshots

### 1. Diagnosis Distribution
![Diagnosis Distribution](screenshots/diagnosis_distribution.png)

### 2. Correlation Heatmap
![Correlation Heatmap](screenshots/correlation_heatmap.png)

### 3. Model Performance Comparison
![Model Comparison](screenshots/model_comparison.png)

### 4. Confusion Matrix
![Confusion Matrix](screenshots/confusion_matrix.png)