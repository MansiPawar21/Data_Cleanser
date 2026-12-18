# Data_Cleanser
# Patient Health Records – Data Preprocessing and Feature Engineering

## 1. Project Overview

The **Patient Health Records – Data Preprocessing and Feature Engineering** project focuses on cleaning and preparing patient health data for further analysis and machine learning.

Real-world datasets often contain missing values, duplicate records, incorrect data types, and extreme values (outliers). These problems can affect the accuracy of data analysis and machine learning models.

In this project, we use Python to inspect a patient health dataset, identify data-quality problems, handle missing values, detect and treat outliers, and create a final clean dataset.

**Note:** The dataset used in this project is synthetic (sample data created for learning purposes). It does not contain real patient records and must not be used for medical diagnosis or clinical decisions.

## 2. Objectives

The main objectives of this project are:

- To understand and inspect the patient health dataset.
- To identify missing values in different columns.
- To apply different techniques to handle missing values.
- To detect outliers using statistical methods.
- To compare different outlier-treatment techniques.
- To improve the quality of the dataset.
- To perform basic feature engineering and prepare data for further analysis.
- To save the final cleaned dataset in CSV format.

## 3. Dataset Description

The project uses a CSV file named:

`patient_health_records_raw.csv`

The dataset contains 1,000 synthetic patient records and 9 columns.

| Column Name | Description |
|---|---|
| patient_id | Unique identification number of each patient |
| age | Age of the patient |
| gender | Gender category of the patient |
| region | Region of the patient |
| bmi | Body Mass Index value |
| blood_pressure | Blood pressure measurement |
| cholesterol | Cholesterol measurement |
| glucose | Glucose measurement |
| disease_risk | Target column representing disease risk (0 or 1) |

The dataset contains deliberately introduced missing values and extreme values to demonstrate data-preprocessing techniques.

## 4. Tools and Technologies Used

The following tools and Python libraries are used:

- **Python:** Main programming language.
- **Jupyter Notebook:** Used to write and execute Python code.
- **Pandas:** Used for reading, displaying, cleaning, and analysing data.
- **NumPy:** Used for numerical operations.
- **Matplotlib:** Used to create graphs and visualisations.
- **Scikit-learn:** Used for missing-value imputation techniques.

## 5. Project Implementation – Seven Parts

### Part 1: Load and Inspect the Dataset

In this part, we load the raw CSV dataset using Pandas.

We inspect the first few records, dataset shape, column names, data types, and statistical information.

This helps us understand the structure of the dataset and identify possible data-quality problems.

### Part 2: Identify Missing Values

In this part, we check whether the dataset contains empty or missing values.

We calculate:
- Number of missing values in each column.
- Percentage of missing values in each column.

We also create a bar chart to understand which columns contain more missing values.

### Part 3: Handle Missing Values

In this part, we apply different techniques to fill missing values.

The techniques include:

1. Median imputation – replaces missing numerical values with the median.
2. Mode or most-frequent imputation – replaces missing categorical values with the most common value.
3. Missing indicator with random sample imputation – records which values were missing and fills them using randomly selected existing values.
4. KNN imputation – estimates missing values using similar records.
5. Iterative imputation (MICE-style) – estimates missing numerical values through repeated modelling.

We compare the techniques to understand how they handle missing values.

### Part 4: Detect Outliers

In this part, we identify unusually high or low values in numerical columns.

We use three methods:

- Z-score method.
- Interquartile Range (IQR) method.
- 1st and 99th percentile method.

We also use boxplots to visualise the distribution of numerical values and identify potential outliers.

### Part 5: Handle Outliers

After detecting outliers, we compare different techniques to handle them.

The techniques include:

- Z-score-based row removal.
- IQR capping.
- Percentile capping.
- Winsorization-style capping.

These techniques help us understand how extreme values can affect the dataset.

The final workflow uses percentile-based capping to limit extreme numerical values while retaining patient records.

### Part 6: Compare Dataset Quality

In this part, we compare the dataset before and after preprocessing.

We check:
- Total number of rows.
- Total number of columns.
- Number of missing values.

We use tables and charts to understand how the preprocessing steps improve data quality.

### Part 7: Export and Validate the Final Dataset

In the final part, we save the cleaned dataset as a CSV file.

We also perform validation checks to confirm that:
- Missing values have been handled.
- Patient IDs are preserved.
- Duplicate patient IDs are not present.
- The disease risk target column is preserved.
- The original patient records are retained.

The final cleaned dataset is saved for future analysis.

## 6. Project Folder Structure

The project is organised into the following folders and files:

```text
Patient_Health_Data_Preprocessing_Project/
│
├── Patient_Health_Data_Preprocessing.ipynb
│
├── data/
│   └── patient_health_records_raw.csv
│
├── outputs/
│   ├── patient_health_records_clean.csv
│   ├── missing_value_summary.csv
│   ├── outlier_detection_summary.csv
│   └── quality_comparison.csv
│
├── reports/
│   ├── Project_Report.md
│   ├── Project_Report.pdf
│   └── missing_values_overview.png
│
├── README.md
│
└── requirements.txt
```

### Description of Important Files

- `Patient_Health_Data_Preprocessing.ipynb` – Main Jupyter Notebook containing all seven project parts and Python code.
- `patient_health_records_raw.csv` – Original dataset containing missing values and outliers.
- `patient_health_records_clean.csv` – Final cleaned dataset.
- `missing_value_summary.csv` – Summary of missing values.
- `outlier_detection_summary.csv` – Summary of detected outliers.
- `quality_comparison.csv` – Comparison of dataset quality before and after preprocessing.
- `Project_Report.pdf` – Project report in PDF format.
- `requirements.txt` – List of Python libraries required for the project.

## 7. Installation and Requirements

Before running the project, make sure Python and Jupyter Notebook are installed.

Install the required libraries using:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

You can also install all libraries listed in the requirements file:

```bash
pip install -r requirements.txt
```

## 8. How to Run the Project

Follow these steps to run the project:

**Step 1:** Download or extract the project ZIP file.

**Step 2:** Open the project folder.

**Step 3:** Open Command Prompt or Terminal inside the main project folder.

**Step 4:** Start Jupyter Notebook:

```bash
jupyter notebook
```

**Step 5:** Open the file:

`Patient_Health_Data_Preprocessing.ipynb`

**Step 6:** Run the notebook cells from top to bottom.

**Step 7:** After successful execution, check the `outputs` folder for the generated CSV files.

**Important:** Run the notebook from the main project folder so that the relative dataset path `data/patient_health_records_raw.csv` works correctly.

## 9. Expected Output

After running the notebook successfully, the project produces:

- A summary of the original dataset.
- Missing-value counts and percentages.
- Comparison of missing-value imputation methods.
- Outlier detection summaries.
- Outlier-treatment comparisons.
- Dataset quality comparison.
- Final cleaned patient health records CSV file.

The final workflow is designed to retain all 1,000 records, preserve the patient IDs and disease-risk labels, and remove missing values from the processed dataset.

## 10. Conclusion

This project demonstrates the importance of data preprocessing in data analysis and machine learning.

By completing the seven parts, we learn how to inspect a dataset, identify missing values, apply different imputation methods, detect and handle outliers, compare data quality, and export a clean dataset.

The project provides practical experience with Python, Pandas, NumPy, Matplotlib, and Scikit-learn.

The final cleaned dataset can be used for further educational analysis and machine-learning practice, subject to appropriate validation.

---

**Project Title:** Patient Health Records – Data Preprocessing and Feature Engineering

**Project Type:** Data Science / Data Preprocessing

**Programming Language:** Python

**Notebook:** Jupyter Notebook

**Dataset:** Synthetic Patient Health Records
