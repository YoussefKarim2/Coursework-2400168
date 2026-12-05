# Adult income classification

This is the KH6001CMD Machine Learning coursework of Youssef Karim, student ID 2400168. It predicts whether a person earns more than $50K a year from 1994 US census data.

## Dataset

The data is the Adult dataset from the UCI Machine Learning Repository.

- Dataset page: https://archive.ics.uci.edu/dataset/2/adult
- DOI: https://doi.org/10.24432/C5XW20

The `data` folder holds two files. `adult-all.csv` is the full dataset, with adult.data and adult.test joined into 48,842 rows. `adult_subsample_2400168.csv` is my personal subsample. It keeps 75% of each income class, sampled with seed 2400168, and has 36,631 rows.

## Files

| File | Contents |
| --- | --- |
| `Coursework_2400168.ipynb` | All the code, in three parts that follow the three milestones, saved with its outputs |
| `Report_2400168.docx` | The written report |
| `data/` | The full dataset and my subsample |
| `figs/` | Figures saved by the notebook |
| `results/` | Result tables, with the Milestone 2 test results in `m2_test_results.csv` and the Milestone 3 comparison in `m3_comparison.csv` |

## How to run

1. Install Python 3.10 or later with pandas, numpy, scipy, scikit-learn, statsmodels, matplotlib, seaborn and joblib. The AI script in Part 3 uses joblib to save its model.
2. Open `Coursework_2400168.ipynb` from this folder and run all cells.
3. A full run takes about 45 minutes. Most of that time goes to the hyperparameter searches in Part 2.
