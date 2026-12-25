# Customer churn project report

## Question and data

This project asks whether customer records aggregated over the first nine months can identify customers whose recorded churn status is positive in month 12. The UCI Iranian Churn dataset contains 3,150 rows and 14 columns, including the churn label. The CSV has no customer identifier or timestamps, so customer identity and measurement timing cannot be verified from the file.

## Audit and preparation

The audit found no missing values. It found 300 exact duplicate rows beyond their first copies and 14 repeated feature profiles with conflicting churn labels. Seven `Charge Amount` values were 10, while the source documentation describes values from 0 to 9. These records were flagged and retained because their cause could not be established. Churn accounts for 15.71% of rows.

Rows with matching feature profiles, ignoring `Status`, were assigned to the same side of a group-aware split. Training contains 2,515 rows with 15.67% churn. Testing contains 635 rows with 15.91% churn. No matching profile groups cross the split.

## Model comparison

The majority-class baseline predicted no churn for every test row and had zero churn recall. Five-fold group-aware cross-validation on the training data produced these mean scores.

| Model | F1 | Balanced accuracy | ROC AUC | Average precision |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression with Status | 0.643 | 0.861 | 0.936 | 0.756 |
| Logistic regression without Status | 0.605 | 0.844 | 0.929 | 0.753 |
| Random forest with Status | 0.859 | 0.942 | 0.983 | 0.920 |
| Random forest without Status | 0.840 | 0.927 | 0.978 | 0.892 |

The random forest with `Status` had the highest mean scores in this comparison. Its test results were accuracy 0.950, precision 0.785, recall 0.941, F1 0.856, balanced accuracy 0.946, ROC AUC 0.988, and average precision 0.952. Of 101 customers who churned, it identified 95 and missed 6. It also incorrectly flagged 26 of 534 customers who did not churn.

Permutation importance measured by average precision ranked `Complains`, `Status`, and `Subscription Length` highest for this model. The comparison without `Status` shows its contribution to these results. Feature importance describes model reliance, not the effect of changing a customer's circumstances.

## Interpretation and limits

The test set was also inspected during logistic model comparison. Its scores and permutation rankings are exploratory. No untouched final holdout remains for an independent performance claim. The source documentation describes a three-month gap between feature collection and the churn label, but the CSV has no timestamps to verify it. The dataset represents an Iranian telecom company, and the results do not establish performance for other populations. No retention intervention, cost, or business impact was measured.

The notebooks contain the analysis and code. See the repository README for the dataset source and reproduction steps.
