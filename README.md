# Machine Learning Laboratory Examination 2026

## Repository contents
- `easy.ipynb` — Q1 DS04 Housing Prices: OLS using area and furnishing status.
- `moderate.ipynb` — Q2 DS10 Glass Classification: scaled/unscaled KNN, engineered `Na_plus_K`, validation selection among k = 3, 5, 9.
- `hard.ipynb` — Q3 DS02 Students Performance: OLS and KNN with scores + demographics versus demographics only, with 3-fold training CV.
- `requirements.txt` — Python dependencies.
- `data/` — place the downloaded CSV files here locally. Dataset files are intentionally excluded from version control.

## Dataset retrieval
Download the datasets from the Kaggle pages assigned in the examination and place the CSVs in `data/` using these exact filenames:
1. `data/Housing.csv` — DS04 Housing Prices.
2. `data/glass.csv` — DS10 Glass Identification.
3. `data/StudentsPerformance.csv` — DS02 Students Performance in Exams.

Sources:
- Housing Prices: https://www.kaggle.com/datasets/yasserh/housing-prices-dataset
- Glass Identification: https://www.kaggle.com/datasets/uciml/glass
- Students Performance in Exams: https://www.kaggle.com/datasets/spscientist/students-performance-in-exams

Check that the downloaded files have the expected columns shown in the first data-inspection cells. Do not commit datasets if the examiner or dataset licence restricts redistribution.

## Setup
Python 3.10+ is recommended.

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

Open and run `easy.ipynb`, `moderate.ipynb`, and `hard.ipynb` from top to bottom. Keep the CSV files in the `data/` directory relative to the notebooks.

## Reproducibility and evaluation
- Fixed random seed: `42`.
- Train/test split: 80:20.
- Classification split is stratified when feasible.
- Confirmed exact duplicates are removed before splitting (one row in the glass dataset; none in the supplied housing and student datasets).
- Imputation, encoding, scaling and PCA are fitted inside training pipelines/folds.
- The test partition is reserved for final evaluation and is not used for model selection.
- Q2 selects k from 3, 5 and 9 using a validation subset of the training partition.
- Q3 uses 3-fold cross-validation on the training partition to compare OLS and KNN and select KNN k.
- Regression reports MAE, RMSE and R² plus actual-versus-predicted plots and a training-mean baseline.
- Classification reports accuracy, macro precision, macro recall, macro-F1 and a confusion matrix.

## Student details
Before submission, add your name and roll number here if required by your examiner. The repository folder should be named exactly with your roll number if the submission portal requires that structure.
