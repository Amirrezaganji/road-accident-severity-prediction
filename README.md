# Road Accident Severity Classification

An end-to-end Data Mining project that explores road accident data and applies machine learning techniques to predict accident severity.

> **Course project — Data Mining**

## Overview

This project formulates road accident severity prediction as a multiclass classification problem. Using an instructor-provided dataset, the project explores accident-related features, prepares the data, selects informative features, and evaluates multiple machine learning classifiers.

The main objective is to compare different classification approaches and identify a model that performs well across severity classes.

## Project Workflow

The notebook implements the following workflow:

1. **Data Exploration** — inspect dataset structure, feature distributions, missing values, duplicate records, and correlations.
2. **Data Preprocessing** — clean the data and prepare numerical, categorical, and boolean features.
3. **Feature Engineering** — transform and prepare relevant input features for classification.
4. **Feature Selection** — use Mutual Information to identify informative features.
5. **Model Training** — train and compare multiple machine learning classifiers.
6. **Model Evaluation** — assess performance using accuracy, precision, recall, F1-score, and confusion matrices.

## Models Evaluated

The following classifiers are implemented and compared:

- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)

**Macro F1-score** is used as an important evaluation metric when comparing model performance across severity classes.

## Repository Structure

```text
road-accident-severity-prediction/
│
├── data/
│   └── raw/
│       ├── group_10_train.csv
│       └── group_10_test.csv
│
├── notebooks/
│   └── accident_severity_analysis.ipynb
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset

The dataset was provided by the course instructor and contains the data used for training and evaluation.

The target variable is `y`, which represents the accident severity class.

The dataset files used by the notebook are:

- `group_10_train.csv`
- `group_10_test.csv`

**Note:** The dataset is subject to the course instructor's distribution policy. Please ensure that you have permission to share it publicly before redistributing these files.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Amirrezaganji/road-accident-severity-prediction.git
cd road-accident-severity-prediction
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/accident_severity_analysis.ipynb
```

Make sure the dataset files are available in `data/raw/` before running the notebook.

## Model Evaluation

The following results were obtained on the validation split:

| Model | Accuracy | Macro F1 | Weighted F1 |
|:---|---:|---:|---:|
| Decision Tree | 0.8094 | 0.6052 | 0.8314 |
| Random Forest | 0.8578 | **0.7155** | 0.8678 |
| KNN | **0.8819** | 0.7134 | **0.8800** |

Random Forest achieved the highest Macro F1-score among the evaluated models, while KNN achieved the highest validation accuracy.

The notebook also reports the following held-out test results for the selected Random Forest model:

| Metric | Score |
|:---|---:|
| Accuracy | 0.86 |
| Macro F1-score | 0.71 |
| Weighted F1-score | 0.87 |

These results are based on the recorded notebook outputs and may vary depending on the data and execution environment.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Notes

- The Jupyter Notebook contains the main project implementation and analysis.
- Model evaluation results are reported based on the notebook outputs.
- The dataset is instructor-provided and subject to its distribution policy.
- This project was developed as part of a university Data Mining course.