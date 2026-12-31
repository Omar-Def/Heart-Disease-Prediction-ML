# Heart Disease Prediction Using Machine Learning

## Project Overview
This project applies Machine Learning classification algorithms to predict the presence of heart disease using patient-related clinical data.

The project compares two classification models:
- K-Nearest Neighbors (KNN)
- Logistic Regression

The main objective is to preprocess the dataset, train the models, evaluate their performance, and compare the results using different evaluation metrics and visualizations.

## Dataset Description
The project uses the Heart Disease dataset (`heart.csv`).

- Original records: 1,025
- Original columns: 14
- Records after cleaning: 302
- Features: 13
- Target variable: 1

Target classes:
- `0`: No Disease
- `1`: Disease

## Data Preprocessing
The following preprocessing steps were performed:
1. Loaded the dataset using Pandas.
2. Checked for missing values.
3. Identified and removed 723 duplicate rows.
4. Visualized the target class distribution.
5. Separated input features (X) and target variable (y).
6. Split the data into 80% training and 20% testing sets.

## Machine Learning Models

### 1. K-Nearest Neighbors (KNN)
KNN predicts the class of a record based on its nearest data points.

The project initially used K = 5 and tested different K values from 1 to 20 to identify the best-performing value.

### 2. Logistic Regression
Logistic Regression estimates the probability of a record belonging to a particular class and is used here for binary classification.

## Model Evaluation
Both models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Additional visualizations were created to compare model performance and training versus testing accuracy.

## Results

| Model | Accuracy |
|---|---:|
| KNN (Initial, K = 5) | Approximately 62.30% |
| KNN (Best K = 8) | Approximately 68% |
| Logistic Regression | Approximately 80.33% |

Logistic Regression achieved higher accuracy than the initial KNN model in the reported test results.

The confusion matrix comparison also reported fewer false negatives for Logistic Regression (5) than for the initial KNN model (11).

## Technologies & Libraries
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Project Files
- `Heart_Disease_Classification_Final.ipynb` — Main project notebook.
- `heart.csv` — Dataset.
- `Heart_Disease_Project_Report.docx` — Project report.
- `Heart_Disease_Classification_Presentation_Final.pptx` — Project presentation.

## How to Run
1. Open the Jupyter Notebook in Google Colab.
2. Upload `heart.csv` when requested.
3. Run the notebook cells in order.
4. Review the model evaluation results and visualizations.

## Author
**Omar Muadh Al-Khaldi**

Jadara University  
Robotics and Artificial Intelligence Engineering

**Course:** Data Science and Artificial Intelligence Programming  
**Instructor:** Dr. Yazan Ajlouni  
**Academic Year:** 2026/2027

---

*This project was developed for academic learning purposes as part of a Machine Learning classification assignment.*
