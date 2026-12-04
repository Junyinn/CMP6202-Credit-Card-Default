# CMP6202 — Credit Card Default Prediction

Comparative study of supervised machine learning methods for predicting next-month credit card default, using historical financial data from Taiwan. Academic prototype for a technical credit-risk audience, not a lending decision system.

## Repository contents
- `CMP6202_Credit_Card_Default.ipynb`: executed Google Colab notebook, including model training, evaluation and saved outputs.
- `data/README.md`: dataset source, attribution and retrieval instructions.
- `figures/`: exported plots.
- `results/`: exported CSV tables.
- `requirements.txt`: Python dependencies (scikit-learn version recorded in the run; other versions were not recorded).

## Reproduce in Google Colab
1. Download the notebook from this repository and upload it to https://colab.research.google.com/.
2. Use a CPU runtime. To match the recorded scikit-learn version, run `%pip install scikit-learn==1.6.1` before importing scikit-learn, and restart the runtime if prompted.
3. Select Runtime > Run all. The notebook installs ucimlrepo and downloads the dataset automatically. If retrieval fails, upload the original UCI Excel workbook when prompted.
4. The notebook generates `credit_default.csv`, an `outputs/` directory and `CMP6202_extended_outputs.zip`.

## Dataset
Yeh, I. (2009). Default of Credit Card Clients. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H. CC BY 4.0. See [dataset details](data/README.md).

## Method
Stratified group-aware partitions, five-fold cross-validation, preprocessing pipelines, baseline and competing classifiers, feature engineering, grid search, threshold selection on validation data, held-out evaluation, permutation importance, calibration and bootstrap intervals.

## Results and limitations
The saved run selected a tuned Random Forest using cross-validated average precision. The original holdout was inspected during an earlier experiment; it is not fresh external validation. Identical financial predictor vectors can occur across partitions. Results should not be interpreted as evidence of suitability for modern lending decisions. See the notebook and `results/` for the numerical evidence.

## Attribution
The notebook was developed with assistance from OpenAI ChatGPT. The student must review, verify and explain the implementation and disclose the actual extent of AI assistance in the coursework report.
