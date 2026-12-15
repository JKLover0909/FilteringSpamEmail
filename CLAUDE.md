# CLAUDE.md

## Overview
Spam email classification using text features (Bag-of-Words / TF-IDF / word2vec idea) with classical ML and a neural network. Single-notebook project (course assignment).

## Layout
- `pythonspamemail/Codespamemail.ipynb` — main notebook (nltk, scikit-learn, xgboost); `ANSWER*.csv`, `x.csv`, `y.csv` are intermediate/result files.
- `TrainData/spam/`, `TrainData/notspam/` — labelled training emails (`<n>_spam.txt`, `<n>_notspam.txt`).
- `TestData_nolabel/Testdata/` — unlabelled test emails (`<n>_unknown.txt`).
- `x.zip` — archived extra notebook from the group assignment.

## Commands
- Open and run: `jupyter notebook pythonspamemail/Codespamemail.ipynb`
- Dependencies: `pip install nltk scikit-learn xgboost matplotlib numpy tabulate` and `nltk.download(...)` for the corpora the notebook requests.

## Rules
- Do not modify or rename files in `TrainData/` or `TestData_nolabel/` (labels come from file names/folders).
- Never commit secrets or personal data; the email corpora are treated as read-only data.
- The notebook reads and writes paths relative to its own folder (`../TrainData/...`, `../TestData_nolabel/Testdata`, `x.csv`, `y.csv`); run Jupyter so it starts in `pythonspamemail/` (the default). Keep new paths relative; nltk corpora go to nltk's default data folder via `nltk.download`.
