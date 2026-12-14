
# Road Accident Severity Classification

A university Data Mining project that applies exploratory data analysis and machine learning to classify road-accident severity using an instructor-provided dataset.

## Project overview

The notebook follows an end-to-end classification workflow:

- Exploratory data analysis (EDA), including missing values, duplicate rows, feature distributions, and correlations
- Data cleaning and feature engineering
- Feature selection using Mutual Information
- Preprocessing of numerical, categorical, and boolean features
- Training and comparison of Decision Tree, Random Forest, and K-Nearest Neighbors (KNN)
- Model evaluation using accuracy, precision, recall, macro F1, weighted F1, and confusion matrices
- Prediction on a held-out test set

## Repository structure

```text
road-accident-severity-prediction/
├── notebooks/
│   └── accident_severity_analysis.ipynb
├── data/
│   └── (instructor-provided CSV files; not tracked by Git)
├── models/
│   └── (generated model artifacts; not tracked by Git)
├── outputs/
│   └── (generated prediction files; not tracked by Git)
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset

The dataset was provided by the course instructor and is not included in this repository. The files may contain data subject to course or distribution restrictions, so they should not be uploaded publicly without explicit permission.

To run the notebook, obtain the files through the course and place these exact filenames in the `data/` directory:

- `group_10_train.csv`
- `group_10_test.csv`

The target column is named `y`. The notebook treats it as a multiclass classification target; the meaning of the encoded class values should be interpreted using the course dataset documentation.

## Setup

Python 3.10 or newer is recommended.

```bash
git clone <your-repository-url>
cd road-accident-severity-prediction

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

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

Open `notebooks/accident_severity_analysis.ipynb` after placing the CSV files in `data/`.

## Validation results

The notebook's validation split produced the following results:

| Model | Accuracy | Macro F1 | Weighted F1 |
|---|---:|---:|---:|
| Decision Tree | 0.8094 | 0.6052 | 0.8314 |
| Random Forest | 0.8578 | **0.7155** | 0.8678 |
| KNN | **0.8819** | 0.7134 | **0.8800** |

Random Forest was selected as the best model by macro F1, while KNN achieved the highest overall validation accuracy. This distinction is useful when evaluating a multiclass problem with imbalanced classes.

The recorded held-out test evaluation in the notebook reports:

- Accuracy: 0.86
- Macro F1: 0.71
- Weighted F1: 0.87

These values are reproduced from the notebook outputs and may vary if the data, environment, or implementation changes.

## Notes

- The notebook is the primary source of the implementation.
- Model artifacts and prediction CSV files are generated locally and are excluded from version control.
- Dataset files are intentionally excluded; only publish them if you have permission.

