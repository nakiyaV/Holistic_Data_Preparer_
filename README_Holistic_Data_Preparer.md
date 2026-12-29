# Holistic Data Preparer
## Customer Credit Risk – Data Preprocessing and Feature Engineering

### 1. Project Overview
The **Holistic Data Preparer** project demonstrates an end-to-end data preprocessing workflow for a customer credit-risk dataset. It covers data acquisition from multiple formats, data understanding, missing-value treatment, outlier handling, feature engineering, categorical encoding, feature scaling, data transformation, and preparation of model-ready training and testing datasets.

The notebook also trains a baseline Logistic Regression model and reports test-set evaluation metrics.

### 2. Project Objectives
- Load and combine customer information from CSV, JSON, SQLite database, and a local API.
- Explore dataset structure, data types, missing values, duplicates, and target distribution.
- Compare missing-value handling techniques.
- Detect and treat outliers using statistical methods.
- Process mixed variables and date/time variables.
- Encode categorical variables.
- Perform binning and binarization.
- Apply feature scaling and mathematical transformations.
- Create useful features for credit-risk analysis.
- Prepare model-ready train and test datasets.
- Evaluate a baseline classification model.

### 3. Technologies and Libraries
- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- SQLite
- Python standard libraries: `json`, `threading`, `http.server`, `urllib`

Optional package:
- `ydata-profiling` – generates an HTML profiling report when installed.

### 4. Project Notebook Structure
The notebook `Holistic_Data_Preparer.ipynb` is organized into the following sections:

| Section | Topics |
|---|---|
| Part A | NumPy arrays, dimensions, shapes, and tensors |
| Part B | Data acquisition using CSV, JSON, SQLite, and a local API |
| Part C | Data understanding, quality checks, train/test split, and missing-value handling |
| Part D | Outlier detection and Winsorization |
| Part E | Mixed variables, date/time features, categorical encoding, binning, and feature engineering |
| Part F | Feature scaling |
| Part G | Log, reciprocal, square-root, Box-Cox, and Yeo-Johnson transformations |
| Part H | Preprocessing pipeline, Logistic Regression, evaluation metrics, and final output files |

### 5. Dataset Information
The notebook expects the following input files inside a `data/` directory:

- `transactions.csv` – customer transaction and credit-risk records.
- `customer_metadata.json` – customer metadata.
- `loan_history.db` – SQLite database containing a `repayment` table.
- `economic_indicators.json` – regional economic indicators used by the local API example.

**Important:** The notebook calls `generate_data.py` automatically if `data/transactions.csv` is missing. Make sure `generate_data.py` is present in the project root and creates all four input files in the `data/` folder before running the notebook. If these files were supplied separately with your assignment, place them in the expected locations.

### 6. Installation
Install Python 3.10 or later, then open a terminal in the project folder.

Create and activate a virtual environment (recommended):

**Windows**
```bash
py -m venv .venv
.venv\Scripts\activate
```

Install the required libraries:

```bash
py -m pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter ipykernel
```

Optional profiling package:

```bash
py -m pip install ydata-profiling
```

### 7. How to Run the Project
1. Extract or open the complete project folder.
2. Confirm that `Holistic_Data_Preparer.ipynb` is inside the project folder.
3. Confirm that `generate_data.py` and the required input data files are available as described in Section 5.
4. Open a terminal in the project folder.
5. Start Jupyter Notebook:

```bash
py -m notebook
```

6. Open `Holistic_Data_Preparer.ipynb`.
7. Select the correct Python kernel.
8. Run the notebook cells from top to bottom.
9. Review the generated charts and tables.
10. Check the `outputs/` directory for final results.

### 8. Main Preprocessing Methods Demonstrated

#### Missing-value handling
- Mean imputation
- Median imputation
- Most-frequent (mode) imputation
- Random-sample imputation demonstration
- K-Nearest Neighbours (KNN) imputation
- Iterative imputation using `IterativeImputer` (MICE-style demonstration)
- Missing-value indicators
- Complete Case Analysis

#### Outlier handling
- Z-score method
- Interquartile Range (IQR) method
- 1st and 99th percentile limits
- Winsorization through percentile clipping

#### Feature engineering and encoding
- Extracting numeric and alphabetic parts from mixed account codes
- Extracting year, month, day, and weekday from dates
- Ordinal encoding for education level
- Label encoding for gender
- One-hot encoding for nominal variables
- Income and repayment grouping
- Binning with quantile and K-Means strategies
- Binarization of credit score
- Debt-to-income and spending-related features

#### Scaling and transformation
- StandardScaler
- MinMaxScaler
- MaxAbsScaler
- RobustScaler
- Row-wise Normalizer
- Log transformation
- Reciprocal transformation
- Square-root transformation
- Box-Cox transformation
- Yeo-Johnson transformation

### 9. Output Files
After successful execution, the notebook writes results to the `outputs/` directory. The main expected outputs include:

- `data_quality_report.csv`
- `profiling_report.html` (only if `ydata-profiling` is installed)
- `imputation_comparison.csv`
- `outlier_summary.csv`
- `skew_summary.csv`
- `model_ready_train.csv`
- `model_ready_test.csv`
- `cleaned_dataset.csv`
- `summary.json`
- `charts/` – generated visualizations, including missing-value, outlier, binning, transformation, correlation, and confusion-matrix charts.

### 10. Model Evaluation
The notebook uses Logistic Regression as a baseline classifier and reports:
- ROC-AUC
- Recall
- Precision
- Confusion matrix

The actual metric values depend on the generated or supplied dataset and are printed when the notebook runs. Do not copy metric values from another run.

### 11. Important Notes
- Confirm that all expected input files and the `generate_data.py` script exist before running the notebook.
- The local API is started by the notebook on `127.0.0.1`; allow local loopback connections.
- The notebook uses a stratified train/test split. Preprocessing transformers in the final `ColumnTransformer` are fitted on the training set and then applied to the test set.
- This is an educational project, not a validated lending or credit decision system.
- Review outliers before removing or capping them; extreme values can sometimes be genuine observations.
- `IterativeImputer` is an iterative single imputation demonstration; it is not by itself a full multiple-imputation analysis.
- Do not use the model output to make real financial decisions without appropriate validation, governance, and domain review.

### 12. Conclusion
This project demonstrates how raw customer credit-risk data can be inspected, cleaned, transformed, and prepared for machine learning. It combines data handling, statistical preprocessing, feature engineering, and baseline model evaluation in one Jupyter Notebook workflow.

---
**Project:** Holistic Data Preparer  
**Domain:** Customer Credit Risk  
**Main file:** `Holistic_Data_Preparer.ipynb`
