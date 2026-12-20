# High School Student Performance — Exploratory Analysis & Predictive Modeling

**Mohamed Farouk** · [Open the executed notebook](student-performance.ipynb) · [Source data on Kaggle](https://www.kaggle.com/datasets/mohamed1970/high-school-students-performance-dataset)

Does a missed exam change how we read a class average? Does recording the absence help a classifier predict the final result? This example uses 2,000 synthetic records across 15 subjects to explore both questions.

## What the data show

In Grade 1, Section A, five students missed Algebra II. Including their absences as zeros moved the mean from 10.15 to 9.90. Across the nine sections, the within-grade rankings were unchanged.

For the prediction exercise, only Algebra II, English Literature and World History are available. The positive outcome is **Fail**. Each fold contributes equally to the means below.

| Model | ROC AUC ↑ | Average precision ↑ | Brier score ↓ |
| --- | ---: | ---: | ---: |
| Training prevalence | 0.5000 | 0.3893 | 0.2382 |
| Logistic regression with median-filled scores | 0.7132 | 0.6195 | 0.2058 |
| Same model with three absence indicators | 0.7307 | 0.6613 | 0.1968 |

Absence indicators improved ranking in all five folds. The magnitude varied from +0.0072 to +0.0398 ROC AUC.

## Validation choices

- The 2,000 rows contain 1,630 distinct student IDs. Rows sharing an ID or an identical three-exam input profile stay together, including indirect links. This yields 1,561 groups.
- The training portion of each fold determines medians and scaling. Total, identifiers, names, demographics and the other twelve subjects are excluded from the predictors.
- The observed pass labels separate at a total of 150. Even partial scores contribute to that total. There is no documented exam timeline, so the exercise cannot establish early warning performance.

## Run it

Download `Students_Performance_Dataset.csv` from the source above and place it beside the notebook or in `data/`. The Kaggle input directory is also supported.

```sh
python -m pip install numpy pandas matplotlib scikit-learn jupyterlab
python -m jupyterlab student-performance.ipynb
```

Select **Run → Run All Cells**. The notebook checks the input schema, outcome labels and separation of validation groups. The source CSV is not included.

These fictional records are intended for teaching and software practice. Do not use the results for student assessment or education policy.
