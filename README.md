# Hospital Readmission Prediction

### Machine Learning | Python | Google Colab | Google Sheets | Power BI

## Project Overview

Hospital Readmission Prediction is a Machine Learning project that aims to identify patients who are at risk of being readmitted to a hospital within 30 days after discharge.

The project uses historical hospital patient data to train a classification model and predict readmission risk. The prediction results are integrated with Google Sheets and visualized through an interactive Power BI dashboard.

## Problem Statement

Hospital readmissions can increase healthcare costs and create additional challenges for hospitals and patients.

Identifying patients who are likely to be readmitted can help healthcare professionals plan appropriate follow-up care and improve patient management.

## Project Objectives

- Analyze historical hospital patient data.
- Prepare and preprocess the dataset.
- Identify important patient-related features.
- Build a Machine Learning classification model.
- Predict 30-day hospital readmission risk.
- Export prediction results to Google Sheets.
- Visualize patient analytics using Power BI.

## Machine Learning Architecture

The project follows five major stages:

1. **Data Ingestion** – Loading historical hospital data.
2. **Data Preparation** – Handling missing values, duplicates, and categorical data.
3. **Feature Engineering** – Selecting relevant features for prediction.
4. **Model Training** – Training and comparing classification algorithms.
5. **Model Evaluation** – Evaluating model performance using standard classification metrics.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| Google Colab | Model development and execution |
| Google Sheets | Prediction data storage |
| Power BI | Interactive dashboard |

## Project Workflow

Hospital Dataset (CSV)

↓

Google Colab

↓

Data Preparation and Feature Engineering

↓

Machine Learning Model Training

↓

Readmission Risk Prediction

↓

Google Sheets Integration

↓

Power BI Dashboard

## Model Evaluation

The model will be evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Recall and F1-score are particularly important when evaluating the identification of potentially high-risk patients.

## Power BI Dashboard

The dashboard will present key healthcare insights, including:

- Total Patients
- Predicted High-Risk Patients
- Readmission Rate
- Actual vs Predicted Readmissions
- Readmission by Age Group
- Readmission by Diagnosis
- Model Performance Metrics

## Google Sheets Integration

Google Colab exports processed patient data and prediction results into Google Sheets.

Whenever the notebook is executed, the latest results are written to the connected spreadsheet. Power BI can retrieve updated data through refresh.

## Repository Structure

```text
hospital-readmission-prediction/
│
├── README.md
├── Hospital_Readmission_Prediction.ipynb
├── dashboard/
│   └── hospital_readmission_dashboard.pbix
│
└── screenshots/
    └── dashboard.png
```

## How to Run

1. Open the Google Colab notebook.
2. Upload or access the hospital dataset.
3. Execute the notebook cells in sequence.
4. Train and evaluate the Machine Learning models.
5. Connect Google Sheets and export prediction results.
6. Open the Power BI dashboard.
7. Refresh the data to view updated results.

## Project Status

In Development

## Disclaimer

This project is developed for educational and analytical purposes. Predictions are not medical diagnoses and should not replace professional clinical judgment.

## Author

**Padma Sree R**

B.Tech – Artificial Intelligence and Data Science

GitHub: [Padmasree96](https://github.com/Padmasree96)
