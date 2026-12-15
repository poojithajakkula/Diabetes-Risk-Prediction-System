# 🩺 Diabetes Risk Prediction System Using Machine Learning

## 📌 Project Overview

The **Diabetes Risk Prediction System** is a Data Science and Machine Learning project that aims to classify patient records into three diabetes risk categories: **Low, Moderate, and High**.

This project uses patient demographic details, clinical measurements, lifestyle habits, and medical history to explore patterns in diabetes risk and develop a supervised machine learning classification model.

The project focuses on data cleaning, Exploratory Data Analysis (EDA), feature selection, model development, and performance evaluation.

## 🎯 Project Objectives

- Analyze patient health and lifestyle data.
- Perform Exploratory Data Analysis (EDA).
- Identify and handle missing values.
- Understand patterns in diabetes risk categories.
- Select relevant features for prediction.
- Build and compare machine learning classification models.
- Evaluate model performance using suitable metrics.

## 📂 Dataset Description

The dataset contains **50,000 records and 42 columns**.

| Dataset Information | Details |
|---|---|
| Total Records | 50,000 |
| Total Columns | 42 |
| Target Variable | Diabetes_Risk |
| Target Categories | Low, Moderate, High |
| Duplicate Records | 0 |

### Features included

- Demographic information
- Body measurements
- Blood glucose and HbA1c readings
- Blood pressure and cholesterol levels
- Physical activity and exercise habits
- Diet and sleep information
- Lifestyle habits
- Medical history

## 🔍 Exploratory Data Analysis (EDA)

The following analysis is included in the project:

- Dataset structure and dimensions.
- Data types and statistical summaries.
- Missing value analysis.
- Duplicate record checking.
- Target variable distribution.
- Numerical feature distributions.
- Categorical feature analysis.
- Risk category comparison.
- Correlation analysis.

### Target Variable Distribution

| Risk Category | Records | Percentage |
|---|---:|---:|
| High | 36,593 | 73.19% |
| Moderate | 12,937 | 25.87% |
| Low | 470 | 0.94% |

**Key Observation:** The dataset has an imbalanced target distribution, with High-risk records forming the majority and Low-risk records representing less than 1% of the dataset.

## 🧹 Data Preprocessing

The planned preprocessing workflow includes:

- Handling missing numerical values using median imputation.
- Handling missing categorical values using most-frequent imputation.
- Encoding categorical variables using One-Hot Encoding.
- Scaling numerical features where required.
- Excluding identifier columns.
- Reviewing and excluding potential target leakage features.

### Feature Selection

The following columns are excluded from the initial model inputs:

- Patient_ID
- Diabetes_Risk_Score
- AI_Health_Recommendation
- Doctor_Consultation_Needed
- BMI_CATEGORY

The remaining features should also be reviewed to ensure that they do not contain information derived from the target variable.

## 🤖 Machine Learning Algorithms

The project considers the following supervised classification algorithms:

1. **Logistic Regression** – A classification algorithm used as a baseline model.
2. **Decision Tree Classifier** – A tree-based algorithm that learns decision rules from the data.
3. **Random Forest Classifier** – An ensemble algorithm that combines multiple decision trees.

## 📊 Model Evaluation

The models are intended to be evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Macro F1-Score
- Balanced Accuracy
- Confusion Matrix

Because the target classes are imbalanced, special attention will be given to macro F1-score and class-specific recall, particularly for the Low-risk category.

*Actual model performance results will be added after running and evaluating the models.*

## 🔄 Project Workflow

1. Data Collection
2. Dataset Inspection
3. Data Cleaning
4. Exploratory Data Analysis
5. Feature Selection
6. Data Preprocessing
7. Train-Test Split
8. Model Building
9. Model Evaluation
10. Model Comparison

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| Google Colab | Development environment |
| Jupyter Notebook | Interactive analysis |

## 📁 Project Structure

```text
Diabetes-Risk-Prediction/
│
├── README.md
├── diabetes_risk_prediction.ipynb
├── diabetes_risk_prediction_dataset.csv
│
├── documentation/
│   └── Diabetes_Risk_Prediction_Project_Report.docx
│
├── images/
│   ├── target_distribution.png
│   ├── missing_values.png
│   └── correlation_heatmap.png
│
└── requirements.txt
```

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
3. Upload the dataset if it is not included in the repository.
4. Install the required Python libraries.
5. Run the notebook cells in sequence.
6. Review the EDA visualizations and model evaluation results.

## 💡 Key Learning Outcomes

- Understanding real-world tabular datasets.
- Performing data cleaning and preprocessing.
- Exploring data using statistical techniques.
- Handling imbalanced classification datasets.
- Building supervised machine learning models.
- Evaluating classification performance.

## ⚠️ Limitations

- The dataset contains an imbalanced target variable.
- Model performance depends on the quality and source of the dataset labels.
- Potential target leakage must be investigated.
- Predictions represent dataset classifications, not clinically validated diagnoses.

**Disclaimer:** This project is developed for educational and portfolio purposes only. It is not a medical diagnostic tool and should not be used to make healthcare decisions.

## 👩‍💻 Author

**Poojitha Jakkula**

Aspiring Data Scientist | Data Analytics | Machine Learning

GitHub: https://github.com/poojithajakkula

---

⭐ If you find this project interesting, feel free to explore the repository!
