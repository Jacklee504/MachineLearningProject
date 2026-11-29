# HELOC Credit Performance Project

[Repository Link](https://github.com/Jacklee504/MachineLearningProject)

```text
Can credit history predict whether a HELOC record is labelled as having Good or Bad credit performance?
```

Both learned models outperformed the dummy baseline on ROC-AUC. Random forest had slightly higher mean Bad recall and F1 in cross-validation, while logistic regression had higher mean ROC-AUC.

## Project structure

- src/ contains the data audit, baseline, and model comparison scripts. The main script is src/model_comparison.py.
- docs/ contains the proposal, audit, results, confusion matrix, data statement, model card, and reflective changelog.
- private/ holds the dataset locally and is excluded from Git.

## Setup and run

Tested on macOS with Python 3.12. Package versions are pinned in [requirements.txt](src/requirements.txt).

From the project directory, create the dataset folder.

```bash
mkdir -p private
```

Download the [FICO HELOC dataset from Kaggle](https://www.kaggle.com/datasets/averkiyoliabev/home-equity-line-of-creditheloc) and save the CSV as private/heloc_dataset_v1.csv. Then run the commands below. The audit summarises the dataset, the baseline sets a reference score, and the model comparison prints the final metrics and saves the random forest confusion matrix.

```bash
python3.12 -m venv .venv
source .venv/bin/activate

python -m pip install -r src/requirements.txt

python src/data_audit.py
python src/baseline.py
python src/model_comparison.py
```

## Documentation

- [Baseline Results](docs/baseline_results.md).
- [Model Comparison Results](docs/model_comparison.md).
- [Data Statement](docs/data_statement.md)
- [Model Card](docs/model_card.md)
- [Reflective Changelog](docs/reflective_changelog.md)

[Random forest confusion matrix](docs/random_forest_confusion_matrix.png)

## Assistance Declaration

I made use of ChatGPT/Codex when trying to find suitable datasets, as well as for creating a plan for each milestone so that I could work efficiently. I implemented the plans independently, using the plans as guidance. 

I used it to assist in the data audit as I was unsure of exactly what should be measured. I got it then to verify my data_audit implementation to ensure it was correct.

I also used it to clean up formatting of output such as for the model comparison tables, as I wanted the information to be clear.

I also used ChatGPT to create a high level summary of titles to cover in my Final Report, as the Project Brief was unclear as to what was to be covered. I asked it to provide me with a headings structure, which it gave me. Apart from the headings, nothing of the report is in any way AI generated. 