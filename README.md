# Internship Projects — Machine Learning and Data Analysis

## 1. Project Overview

This repository contains four practical assignments completed during an internship focused on **Machine Learning, Data Analysis, and Natural Language Processing (NLP)**.

The assignments cover different machine learning problems, including classification, regression, customer churn prediction, and sentiment analysis.

Each task is organized in a separate folder containing its Jupyter Notebook, generated results, and dataset where applicable.

## 2. Project Structure

```text
internship/
│
├── README.md
│
├── task1/
│   ├── results/
│   └── task1_iris_pipeline.ipynb
│
├── task2/
│   ├── data/
│   │   └── housing.csv
│   ├── results/
│   └── Task2_California_Housing_Regression.ipynb
│
├── task3/
│   ├── data/
│   │   └── Telco-Customer-Churn.csv
│   ├── results/
│   └── Task_3_Customer_Churn.ipynb
│
└── task4/
    ├── data/
    │   └── sentiment_reviews.csv
    ├── results/
    └── Task_4_Sentiment_Classification.ipynb
```

**Note:** Task 1 does not contain a separate `data` folder because the Iris dataset is defined directly in the notebook code. Therefore, no external dataset file is required for Task 1.

## 3. Project Descriptions

### Task 1 — Iris Classification

**Objective:** Develop machine learning classification models to predict Iris flower species based on their measurements.

**Main activities:**
- Dataset definition and inspection.
- Exploratory Data Analysis (EDA).
- Data visualization and correlation analysis.
- Classification using Logistic Regression and Decision Tree.
- Model evaluation using classification reports and confusion matrices.
- Decision boundary visualization.

**Generated outputs:**
- Dataset information and summary.
- Species distribution data and visualization.
- Correlation heatmap.
- Pairplot.
- Classification reports.
- Model performance metrics.
- Confusion matrices.
- Predictions.
- Decision boundary plots.

### Task 2 — California Housing Regression

**Objective:** Develop regression models to estimate housing values using the California Housing dataset.

**Main activities:**
- Dataset loading and exploration.
- Data preprocessing.
- Feature engineering.
- Correlation analysis.
- Multicollinearity analysis using Variance Inflation Factor (VIF).
- Regression modeling using:
  - Ordinary Least Squares (OLS).
  - Ridge Regression.
  - Lasso Regression.
- Model evaluation and residual analysis.

**Generated outputs:**
- Dataset preview and summary.
- Correlation heatmap.
- VIF analysis.
- Model evaluation metrics.
- Predictions.
- Model evaluation plots.
- Residual distribution plots.

### Task 3 — Customer Churn Prediction

**Objective:** Develop a classification workflow to predict customer churn using the Telco Customer Churn dataset.

**Main activities:**
- Dataset loading and inspection.
- Data preprocessing and feature preparation.
- Random Forest classification.
- Cross-validation.
- Model evaluation.
- ROC curve analysis.
- Feature importance analysis.

**Generated outputs:**
- Dataset preview and summary.
- Classification reports.
- Confusion matrices.
- Model evaluation metrics.
- Predictions.
- ROC curve visualization.
- Feature importance results.

**Implementation note:** XGBoost was unavailable in the local development environment because of a missing runtime dependency. The notebook was adapted to continue with the available Random Forest workflow. Therefore, XGBoost was not successfully evaluated in this environment.

### Task 4 — NLP Sentiment Classification

**Objective:** Apply Natural Language Processing techniques to classify customer reviews into positive, negative, and neutral sentiment categories.

**Main activities:**
- Text cleaning and preprocessing.
- TF-IDF feature extraction.
- Label encoding.
- Classification using:
  - Multinomial Naive Bayes.
  - Logistic Regression.
- Model evaluation.
- Custom sentiment prediction function.
- Comparison of predictions from both models.

**Dataset information:**
- Total reviews: 10.
- Positive reviews: 5.
- Negative reviews: 4.
- Neutral reviews: 1.

**Generated outputs:**
- Cleaned reviews.
- Sentiment distribution visualization.
- Model metrics.
- Model comparison chart.
- Classification reports.
- Custom prediction comparison.

**Evaluation limitation:** The dataset contains only 10 reviews. All observations were used for training, without an independent test set. Consequently, the reported accuracy represents training performance and should not be interpreted as generalization performance on unseen data. The small dataset size and class distribution also limit the conclusions that can be drawn.

## 4. Tools and Technologies

The following programming tools and libraries were used throughout the projects:

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Experiment development and execution |
| pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| scikit-learn | Machine learning and model evaluation |
| statsmodels | Statistical analysis and VIF |

TF-IDF was also used for text feature extraction in Task 4.

## 5. How to Run the Projects

### Requirements

- Python 3.12 or a compatible version.
- Visual Studio Code with the Jupyter extension, or Jupyter Notebook.
- Required Python libraries.
- The corresponding datasets stored in each task's `data` folder, where applicable.

### Installing Dependencies

The main libraries can be installed using:

```bash
python3 -m pip install numpy pandas matplotlib seaborn scikit-learn statsmodels jupyter
```

### Running the Notebooks

1. Open the main `internship` folder in Visual Studio Code.
2. Open the notebook corresponding to the desired task.
3. Select the appropriate Python kernel.
4. For Tasks 2, 3, and 4, ensure that the corresponding CSV dataset is available in the task's `data` folder.
5. For Task 1, no external dataset file is needed because the Iris dataset is defined directly in the notebook.
6. Run the notebook cells in order, starting from the first cell.
7. Check the corresponding `results` folder to access the generated outputs.

## 6. Results Organization

Each task contains a separate `results` directory where the outputs generated by the notebook are stored.

Depending on the task, these files include:

- CSV files containing dataset summaries, processed data, predictions, and evaluation metrics.
- PNG files containing visualizations and model evaluation plots.
- TXT files containing classification reports and experiment summaries.

This organization makes the results easier to access, review, and compare.

## 7. Conclusion

The four internship assignments provided practical experience in applying machine learning and data analysis techniques to different types of datasets and prediction problems.

The projects covered the complete experimental workflow, including data preparation, exploratory analysis, feature engineering, model implementation, evaluation, visualization, and result organization.

They also provided experience in interpreting model performance, identifying dataset limitations, and handling software dependencies during implementation.

This repository brings together the notebooks, applicable datasets, and generated results for all four internship assignments.