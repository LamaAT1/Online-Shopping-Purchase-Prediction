# Online Shopping Purchase Prediction
CS3072 Data Science Using Python | Fall 2026

## Project
Classify whether an online shopping session ends in a purchase, compare Logistic Regression, Decision Tree and Random Forest to a majority-class baseline, and interpret the selected classifier.

## Structure
- `Final_Report.ipynb`: complete report, code and executed outputs
- `data/online_shoppers_intention.csv`: original UCI data
- `requirements.txt`: tested dependency versions

## Run
Open the notebook in Jupyter or Google Colab. In Jupyter, install requirements using `pip install -r requirements.txt`, then run all cells from the repository root. In Colab, upload the CSV alongside the notebook (or keep the supplied data folder). The notebook uses seed 42. Minor numerical differences may occur across library versions.

## Data source and license
Sakar, C. & Kastro, Y. (2018), Online Shoppers Purchasing Intention Dataset, UCI Machine Learning Repository. https://doi.org/10.24432/C5F88Q. CC BY 4.0. The included CSV is unchanged. The notebook removes exact duplicates for analysis, reserves a separate test set, and excludes PageValues from its main predictors.

## Codebook
| Variable | Type | Meaning |
|---|---|---|
| Administrative | Count | Administrative pages visited |
| Administrative_Duration | Continuous | Time on administrative pages |
| Informational | Count | Information pages visited |
| Informational_Duration | Continuous | Time on information pages |
| ProductRelated | Count | Product pages visited |
| ProductRelated_Duration | Continuous | Time on product pages |
| BounceRates | Continuous | Page bounce metric |
| ExitRates | Continuous | Page exit metric |
| PageValues | Continuous | Transaction-related page metric; sensitivity only |
| SpecialDay | Continuous | Proximity to a special shopping day |
| Month | Categorical | Visit month |
| OperatingSystems | Categorical | Operating system identifier |
| Browser | Categorical | Browser identifier |
| Region | Categorical | Region identifier |
| TrafficType | Categorical | Traffic source identifier |
| VisitorType | Categorical | New, returning or other visitor |
| Weekend | Categorical | Weekend flag |
| Revenue | Binary target | Purchase occurred (1=yes, 0=no) |

## Team
Team members: Lama Alturki (LamaAT1) and Yara Mohammad (iiYARA). See CONTRIBUTING.md for the planned 50/50 division of work. Each member should complete and commit their own tasks; the plan is not a record of completed contributions.
