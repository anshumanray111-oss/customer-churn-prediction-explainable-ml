# Customer Churn Prediction with Explainable Machine Learning

**Status:** Data audit and exploratory model comparison are complete. Results and limitations are documented below.

## Project question

Can customer records from the first nine months help identify customers whose recorded churn status is positive at month 12? The UCI dataset description specifies a three-month planning gap between the feature period and the churn label.

The analysis evaluates whether historical customer records can help prioritize customers for churn review. It compares predictive models and examines which recorded features they use most.

## Dataset

We selected the [Iranian Churn dataset from the UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/563/iranian%2Bchurn%2Bdataset). UCI describes each row as one customer, with customer attributes aggregated from the first nine months and the churn label recorded at month 12.

The dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit the source when reusing it:

> Iranian Churn [Dataset]. (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C5JW3Z.

Raw and processed data files are kept out of Git by default. The audit notebook documents the source data checks and handling decisions.

## Completed workflow

- Audited the data, target, class balance, duplicate profiles, and possible leakage.
- Explored feature distributions with charts.
- Compared a majority-class baseline, logistic regression pipelines, and random forests.
- Evaluated churn classification and measured permutation feature importance.
- Documented limitations and the exploratory nature of the test results.

## Exploratory results

The majority-class baseline had 0 recall for churn on the test set. Five-fold group-aware cross-validation on the training data gave these mean scores:

| Model | F1 | Balanced accuracy | ROC AUC | Average precision |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression with Status | 0.643 | 0.861 | 0.936 | 0.756 |
| Logistic regression without Status | 0.605 | 0.844 | 0.929 | 0.753 |
| Random forest with Status | 0.859 | 0.942 | 0.983 | 0.920 |
| Random forest without Status | 0.840 | 0.927 | 0.978 | 0.892 |

The random forest with Status performed best on these cross-validation measures. On 635 test rows, it achieved an F1 score of 0.856 and average precision of 0.952. It identified 95 of 101 churn cases and incorrectly flagged 26 customers who did not churn. Permutation importance ranked Complains, Status, and Subscription Length highest for this model.

These test results and feature rankings are exploratory because the test set was also used during model comparison. The dataset has no customer identifier or timestamps to independently verify customer identity or feature timing. Business impact has not been measured.

## Notebook screenshots

### Data audit: range and scale checks

The audit notebook checks recorded ranges and visualizes feature distributions. This screenshot shows the Call Failure and Seconds of Use histograms.

![Data audit notebook showing range checks and feature histograms](reports/images/data-audit-distributions.png)

### Exploratory permutation feature importance

The chart ranks eight features by the mean drop in average precision when their values are permuted. Complains, Status, and Subscription Length rank highest. These rankings describe model reliance on this dataset and do not establish causes of churn.

![Top eight features ranked by permutation importance](reports/images/permutation-feature-importance.png)

## Project structure

~~~text
data/
  raw/                 Downloaded source data (not tracked by Git)
  processed/           Derived data (not tracked by Git)
notebooks/             Step-by-step analysis notebooks
reports/               Summary report
src/                   Reserved for reusable project code
~~~

Read the [project report](reports/PROJECT_REPORT.md) for the audit findings, model comparison, and interpretation.

## Reproduce the notebooks

1. Download the Iranian Churn dataset from the UCI link above. Extract `Customer Churn.csv` to `data/raw/extracted/Customer Churn.csv` inside this project. The CSV is excluded from Git, so it must be supplied locally.
2. Set up the Python environment using the commands below, then open JupyterLab from the project folder.
3. In JupyterLab, select the Python kernel from `.venv`. Run `notebooks/01_data_audit.ipynb` and then `notebooks/02_data_preparation.ipynb` from the top. Each notebook reads the CSV directly and can run independently.

## Setup

The project currently uses Python 3.13.5. From the project folder, create and install the environment on Windows PowerShell:

~~~powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
~~~

## Limitations

- Model performance has been measured on this dataset only.
- Churn labels and feature timing come from the dataset documentation. The CSV has no timestamps to verify the timing independently.
- This observational dataset can show associations, not prove that a feature causes churn or that changing it will prevent churn.
- It does not show whether a retention action would work, what it costs, or what business outcome it would produce.

## License and attribution

The dataset has its own CC BY 4.0 terms and source citation above. No separate software license has been selected for this project's code.
