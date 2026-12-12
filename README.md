# Identifying language models from synthetic health records

Can the numbers in a synthetic hospital record reveal which language model generated it? In this team project, we used multiclass logistic regression to distinguish four anonymized generators. On the same 480 local holdout records, accuracy rose from **76.67% to 94.17%**.

[Read the executed notebook](ehr_classification.ipynb) · [View the holdout confusion matrix](figures/confusion_matrix.png)

## What makes a number useful?

A heart rate of 105 carries several clues. Its magnitude places it above 90, its final digit is 5, and the exact value 105 may occur unusually often. We tested whether these clues improved predictions while keeping the classifier fixed.

| Feature set | What the classifier sees | Development accuracy |
| --- | --- | ---: |
| Baseline | Standardized measurements, missingness flags and one-hot encoded categories | 78.33% |
| Bins | Baseline plus one-hot encoded quantile intervals | 89.79% |
| Bins + rounding | Bins plus the last digits of four measurements and the first decimal digit of length of stay | 90.26% |
| All features | All previous features plus one-hot encoded exact numerical values | **91.98%** |

![Mean four-fold development accuracy for the four feature sets](figures/model_comparison.png)

The table reports the fixed baseline and the best mean four-fold score for each enhanced feature set. We tested 5, 10 and 20 requested bins with two regularization settings (C = 0.1 and 1). The selected pipeline used all features, 20 requested bins and C = 0.1. These comparisons include tuning, so differences between rows do not isolate the effect of one feature.

## Evaluation

The dataset comes from the Kaggle classroom competition *Who is who in EHR generation?* Each of the four generators contributed 600 labeled records. We excluded IDs and used a stratified split with 1,920 development records and 480 holdout records.

Each training fold independently determined imputation medians, scales, bin boundaries and encoding categories. Exact values seen fewer than three times in a training fold were grouped together.

The selected model classified **452 of 480** holdout records correctly. The holdout was excluded from the parameter search, although early exploratory work looked at summaries of the full labeled dataset. Five-fold accuracy on all labeled records averaged 92.83%. Grouping records by age so that validation ages were absent from training gave 91.31%. These checks reuse labeled data and are supplementary.

All scores are local. Age, vital signs and missingness differ between the labeled data and the competition test set. The task measures generator identification on synthetic records and has no clinical prediction objective.

## Run locally

The saved notebook includes the results. Reproduction requires access to the original competition files, which are excluded from this repository. Place `train.csv`, `test.csv` and `sample_submission.csv` beside the notebook.

From the project directory, create and activate a virtual environment. The following commands use Windows PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open `ehr_classification.ipynb` and run all cells in order. The notebook regenerates both figures and writes a local `submission.csv` containing 1,600 predictions. The analysis was tested with Python 3.14.6 and the package versions listed in [requirements.txt](requirements.txt).
