# Diabetes Prediction: ChatGPT vs Claude (Random Forest and XGBoost)

MSc Machine Learning and Neural Networks – Individual Assignment

Sruthy Shibu | Student ID: 25024661

## About
This project predicts whether a patient has diabetes (yes/no) using Random Forest and XGBoost.
All code was written by two genAI tools, ChatGPT and Claude, from the same prompts.
Each tool's code is in its own notebook, so the two can be compared.

## Files
| File | Description |
|---|---|
| `MSc_report` (on Canvas) | Full report with results and comparison |
| `MLNN_assignment_data_2026A.xlsx` | Original (messy) patient dataset, 776 rows |
| `chatgpt_notebook.ipynb` | Code written by ChatGPT |
| `claude_notebook.ipynb` | Code written by Claude |

Each notebook covers: data cleaning → EDA plots → baseline models (80/20 and 70/30 splits) → hyperparameter tuning (5-fold CV, F1) → evaluation plots (confusion matrices, F1 vs number of trees, ROC curves, feature importance).

## How to run
1. Open a notebook in Google Colab (File → Upload notebook).
2. Click **Runtime → Run all**.
3. When asked, upload `MLNN_assignment_data_2026A.xlsx`.
4. Run the cells in order, as each cell uses results from the one before.

Notes:
- All libraries (pandas, numpy, scikit-learn, xgboost, matplotlib, seaborn) are pre-installed in Colab.
- The tuning cell can take a few minutes.
- Random seed 42 is used throughout, so results are reproducible.
- The ChatGPT notebook keeps data in memory, so it must always be run from the first cell.
- The Claude notebook saves intermediate files (CSV and JSON) that later cells read.
- Results may differ very slightly with different library versions.

## Main results (70/30 test set, tuned models)
| Notebook | Model | F1 | ROC-AUC |
|---|---|---|---|
| ChatGPT | Random Forest | 0.651 | 0.826 |
| ChatGPT | XGBoost | 0.640 | 0.824 |
| Claude | Random Forest | 0.655 | 0.825 |
| Claude | XGBoost | 0.651 | 0.824 |

The two models performed almost equally. Glucose, BMI and age were the strongest predictors.
