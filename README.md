# Water Quality Prediction and Analysis

**VOIS AICTE Batch 2 (2026–2027) — Major Project**

## 1. Project Overview

Water quality is an important factor in protecting public health. It depends on several physical and chemical properties, including pH, hardness, dissolved solids, chloramines, sulfate, conductivity, organic carbon, trihalomethanes and turbidity.

This project focuses on analysing water-quality measurements and predicting whether a water sample is potable or non-potable using machine learning classification algorithms.

The project uses the Water Potability Dataset (`water_potability.csv`) and demonstrates a complete machine learning workflow, including data inspection, data cleaning, exploratory data analysis, visualization, preprocessing, model training, evaluation, feature importance analysis and sample prediction.

## 2. Project Details

| Category             | Description                                                  |
| -------------------- | ------------------------------------------------------------ |
| Project Title        | Water Quality Prediction and Analysis Using Machine Learning |
| Organization         | VOIS AICTE Batch 2 (2026–2027)                               |
| Domain               | Artificial Intelligence and Machine Learning (AI/ML)         |
| Project Theme        | Water Quality Analysis and Potability Prediction             |
| Project Type         | Major Project – Machine Learning                             |
| Programming Language | Python                                                       |
| Platform             | Google Colab / Jupyter Notebook                              |
| Dataset              | Water Potability Dataset                                     |

## 3. Project Objectives

The main objectives of this project are:

- To understand and analyse water-quality measurements.
- To inspect dataset dimensions, data types, missing values and duplicate records.
- To handle missing values using median imputation without data leakage.
- To perform exploratory data analysis and visualize important patterns.
- To analyse the distribution of potable and non-potable samples.
- To train and compare Logistic Regression, Decision Tree and Random Forest classifiers.
- To evaluate model performance using accuracy, precision, recall, F1-score and confusion matrices.
- To identify important water-quality features using feature importance analysis.
- To test sample water readings and generate potability predictions.
- To save the trained model and evaluation outputs.

## 4. Problem Statement

Water quality depends on several physical and chemical parameters working together. However, raw datasets do not directly explain how these measurements relate to water potability.

The dataset also contains missing values and an uneven distribution of potable and non-potable samples, making data preparation and classification challenging.

This project addresses these challenges by cleaning and analysing water-quality data, developing machine learning classification models and evaluating their ability to predict the Potability label using measured water parameters.

## 5. Dataset Description

**Dataset File:** `water_potability.csv`

**Dataset Dimensions:** 3,276 rows × 10 columns

The dataset contains nine input features and one target variable.

### Input Features

1. pH
2. Hardness
3. Solids
4. Chloramines
5. Sulfate
6. Conductivity
7. Organic_carbon
8. Trihalomethanes
9. Turbidity

### Target Variable

**Potability**

- `0` – Non-potable
- `1` – Potable

### Dataset Observations

- Total records: 3,276
- Total columns: 10
- Duplicate records: 0
- Missing values are present in pH, Sulfate and Trihalomethanes.

| Feature         | Missing Values | Missing Percentage |
| --------------- | -------------: | -----------------: |
| Sulfate         |            781 |             23.84% |
| pH              |            491 |             14.99% |
| Trihalomethanes |            162 |              4.95% |

Missing values are handled using median imputation inside the machine learning pipelines. The imputation statistics are learned from the training data only.

### Potability Class Distribution

| Class           | Samples | Percentage |
| --------------- | ------: | ---------: |
| Non-potable (0) |   1,998 |     60.99% |
| Potable (1)     |   1,278 |     39.01% |

The dataset has a moderately uneven class distribution, so multiple evaluation metrics are considered instead of relying only on accuracy.

## 6. Tools and Technologies

- **Python:** Main programming language.
- **Pandas:** Dataset loading, manipulation and analysis.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization and charts.
- **Seaborn:** Statistical visualizations and heatmaps.
- **Scikit-learn:** Data preprocessing, machine learning and model evaluation.
- **Joblib:** Saving and loading the trained model.
- **Google Colab / Jupyter Notebook:** Development and execution environment.

## 7. Machine Learning Algorithms

Three classification algorithms are implemented:

### 1. Logistic Regression

A classification algorithm used as a baseline model to predict the potability class.

### 2. Decision Tree Classifier

A tree-based classification algorithm that learns decision rules from water-quality measurements.

### 3. Random Forest Classifier

An ensemble learning algorithm that combines multiple decision trees to produce classification predictions.

## 8. Project Workflow

The project follows these steps:

1. Import required Python libraries and set reproducibility.
2. Load the Water Potability Dataset.
3. Understand and validate the dataset.
4. Perform data-quality checks and cleaning.
5. Conduct exploratory data analysis.
6. Prepare input features and target labels.
7. Split the dataset into training and testing sets using stratified sampling.
8. Build preprocessing pipelines with median imputation and scaling where required.
9. Train Logistic Regression, Decision Tree and Random Forest models.
10. Evaluate and compare model performance.
11. Select the model according to the F1-score-based selection rule.
12. Examine feature importance and model diagnostics.
13. Test a sample water reading.
14. Save the trained model and project output files.
15. Load the saved model and demonstrate a new prediction.

## 9. Data Visualization

The project includes visualizations to understand water-quality measurements, class distribution, feature relationships and model performance.

The visualizations include:

- Potability class distribution bar chart.
- Water-quality feature distribution histograms.
- Correlation heatmap.
- Feature box plots by potability.
- Potability class proportions pie chart.
- Missing-value heatmap.
- Violin plots.
- Feature distributions by potability.
- pH vs Sulfate scatter plot.
- Relationships between features using a pair plot.
- Confusion matrix heatmaps.
- Model performance comparison.
- ROC curve.
- Precision-Recall curve.
- F1-score threshold line chart.
- Decision Tree and Random Forest feature importance charts.
- Combined top-five feature importance chart.

The corresponding result images are stored in the `Screenshot Results/` folder.

## 10. Model Evaluation and Results

The models are evaluated using an 80:20 stratified train-test split.

- Training samples: 2,620
- Testing samples: 656
- Random state: 42

The following metrics are used:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### Model Performance Comparison

| Model               | Accuracy | Precision | Recall | F1-score |
| ------------------- | -------: | --------: | -----: | -------: |
| Logistic Regression |   0.6098 |    0.0000 | 0.0000 |   0.0000 |
| Decision Tree       |   0.6021 |    0.4884 | 0.4102 |   0.4459 |
| Random Forest       |   0.6631 |    0.6259 | 0.3398 |   0.4405 |

### Key Findings

- Decision Tree achieved the highest F1-score of **0.4459** and was selected according to the notebook's model-selection rule.
- Random Forest achieved the highest accuracy of **0.6631** and precision of **0.6259**.
- Logistic Regression predicted all test samples as non-potable and did not identify any potable test samples.
- The results demonstrate why accuracy alone is not sufficient for evaluating classification models.

### Important Features

**Decision Tree – Top Three Features:**

1. Chloramines – 0.1530
2. Hardness – 0.1497
3. pH – 0.1427

**Random Forest – Top Three Features:**

1. pH – 0.1339
2. Sulfate – 0.1283
3. Hardness – 0.1211

These feature-importance values describe how the trained models use the input features. They do not establish cause-and-effect relationships.

## 11. Project Output Files

The notebook creates a folder named `water_quality_project_outputs` containing the following files:

| File Name                            | Description                                              |
| ------------------------------------ | -------------------------------------------------------- |
| `best_water_potability_model.joblib` | Saved selected preprocessing and classification pipeline |
| `model_comparison.csv`               | Model performance comparison                             |
| `tree_feature_importance.csv`        | Tree-based model feature importance                      |
| `water_quality_cleaned.csv`          | Dataset after duplicate removal                          |
| `test_set_predictions.csv`           | Actual and predicted test-set labels                     |
| `data_quality_report.csv`            | Dataset quality information                              |

The notebook also validates the saved artifacts and creates:

`water_quality_project_outputs_final.zip`

## 12. Project Folder Structure

```text
AICTE Major Project/
│
├── README.md
├── water_potability.csv
│
├── VOIS_Major_Project_Water_Quality_Prediction_and_Analysis.ipynb
│
├── Major_Project_WaterQualityPrediction.docx
│
├── N.V.Yasasvi_VOIS_Major_Project_Water_Quality_Prediction_and_Analysis_PPT_Submission.pptx
│
├── water_quality_project_outputs_final.zip
│
└── Screenshot Results/
    ├── Combined top-five feature importance chart.png
    ├── Confusion matrix heatmaps.png
    ├── Correlation heatmap.png
    ├── Decision Tree and feature importance.png
    ├── F1-score threshold line chart.png
    ├── Feature distributions by potability.png
    ├── Features by potability.png
    ├── Missing-value heatmap.png
    ├── Model performance.png
    ├── pH vs Sulfate.png
    ├── Potability class distribution.png
    ├── Potability class proportions.png
    ├── Precision-Recall curve.png
    ├── Random Forest feature importance.png
    ├── Relationships between features.png
    ├── Violin plots.png
    └── Water-quality feature distributions.png
```

## 13. How to Run the Project

### Option 1: Google Colab

1. Open the final `.ipynb` notebook in Google Colab.
2. Upload `water_potability.csv` when prompted.
3. Select **Runtime → Restart session**.
4. Select **Runtime → Run all**.
5. Wait for all cells to execute successfully.
6. Check the generated visualizations, model evaluation results and sample prediction.
7. Verify that the `water_quality_project_outputs` folder and final ZIP archive are created.

### Option 2: Local Python Environment

1. Install Python and the required libraries.
2. Keep the dataset and Python source file in the project directory.
3. Ensure the dataset path in the code points to `water_potability.csv`.
4. Execute the Python source file using your Python environment.

Required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

## 14. Project Conclusion

This project demonstrates how machine learning can be applied to analyse water-quality measurements and predict water potability labels.

The dataset was inspected, cleaned and explored using statistical analysis and visualizations. Missing values were handled through median imputation inside preprocessing pipelines. Logistic Regression, Decision Tree and Random Forest classifiers were trained and evaluated using multiple classification metrics.

Decision Tree achieved the highest F1-score, while Random Forest achieved the highest accuracy and precision. Feature-importance analysis also highlighted important water-quality measurements used by the tree-based models.

The project provides practical experience in data preprocessing, exploratory data analysis, machine learning classification, model evaluation and prediction.

However, the model's performance is limited to the available dataset and experimental configuration. The predictions cannot guarantee actual drinking-water safety.

## 15. Limitations and Future Scope

### Limitations

- The dataset contains missing values in some water-quality features.
- The potable and non-potable classes are not equally distributed.
- The model performance is moderate, and identifying potable samples remains challenging.
- The results are based on one stratified train-test split.
- The dataset may not represent every water source, location, season or contaminant.
- The model has not been validated using independent laboratory measurements.

### Future Scope

- Use larger and more diverse water-quality datasets.
- Explore additional machine learning algorithms.
- Apply hyperparameter tuning and cross-validation for model selection.
- Improve the identification of potable samples.
- Validate the model using independent datasets.
- Develop a user-friendly application for entering water-quality measurements and viewing predictions.

## 16. Important Disclaimer

**This project is developed for educational and machine-learning analysis purposes only.**

A prediction of `Potable (1)` does not prove that water is safe to drink. The model must not be used as the sole basis for drinking-water safety decisions.

Actual water safety must be assessed through appropriate certified laboratory testing and applicable drinking-water standards.

---

**Project:** Water Quality Prediction and Analysis 

**Program:** VOIS AICTE Batch 2 (2026–2027)

**Project Type:** Major Project
