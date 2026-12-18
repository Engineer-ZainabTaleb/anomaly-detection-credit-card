# Anomaly Detection in Credit Card Transactions

## Project Overview

This project applies unsupervised machine learning to identify potentially fraudulent credit card transactions using the Isolation Forest algorithm.

The model learns patterns from transaction features without using fraud labels during training. The `Class` column is reserved for evaluating the model's predictions.

The project focuses on detecting unusual transaction patterns in a highly imbalanced dataset, where fraudulent transactions represent a very small proportion of all transactions.

## Project Objectives

- Explore transaction data and understand feature distributions.
- Inspect data types and missing values.
- Prepare and scale numerical features.
- Apply the Isolation Forest algorithm for anomaly detection.
- Evaluate predictions using precision, recall, F1-score, and a confusion matrix.
- Analyze the challenges of detecting fraud in imbalanced datasets.

## Dataset

The project uses the [Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) from Kaggle.

Download `creditcard.csv` and place it inside the `data/` folder.

The dataset contains:

- 284,807 credit card transactions.
- 31 columns.
- 28 anonymized features (`V1`–`V28`).
- `Time`: Time elapsed between each transaction and the first transaction.
- `Amount`: Transaction amount.
- `Class`: Target label (0 = legitimate, 1 = fraudulent).

**Note:** The `Class` column is not used to train the unsupervised model. It is used only for evaluation.

## Technologies and Libraries

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook

## Methodology

1. **Data Exploration:** Inspect the dataset, feature distributions, and class imbalance.
2. **Data Preprocessing:** Prepare numerical features and apply scaling.
3. **Model Training:** Train an Isolation Forest model to identify unusual transaction patterns.
4. **Anomaly Detection:** Generate predictions and identify transactions classified as anomalies.
5. **Model Evaluation:** Compare predictions with actual labels using classification metrics and a confusion matrix.
6. **Results Analysis:** Examine the model's ability to identify fraudulent transactions and its limitations.

## Model Evaluation

The model is evaluated using:

- Precision
- Recall
- F1-score
- Confusion Matrix

Since the dataset is highly imbalanced, accuracy alone is not a reliable measure of fraud detection performance.

### Results

The model produced the following confusion matrix on the evaluation set:

| | Predicted Legitimate | Predicted Fraud |
|---|---:|---:|
| Actual Legitimate | 54,979 | 1,885 |
| Actual Fraud | 15 | 83 |

Key evaluation metrics:

| Metric | Result |
|---|---:|
| Precision | 4.22% |
| Recall | 84.69% |
| F1-score | 8.04% |

The model detected approximately 85% of fraudulent transactions in the evaluation set. However, its low precision indicates that many legitimate transactions were also classified as potential fraud.

This highlights an important challenge in anomaly detection: identifying a high proportion of fraudulent transactions while limiting false positives.

## Project Structure

```text
Anomaly Detection/
├── data/
│   └── creditcard.csv
├── notebooks/
│   └── anomaly_detection.ipynb
├── outputs/
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/Engineer-ZainabTaleb/anomaly-detection-credit-card-.git
```

Navigate to the project folder:

```bash
cd anomaly-detection-credit-card-
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Download the dataset

Download the Kaggle dataset and place `creditcard.csv` inside the `data/` folder.

### 5. Run the notebook

Open `notebooks/anomaly_detection.ipynb` in VS Code or Jupyter Notebook.

Select your Python virtual environment as the kernel and run the notebook cells in order.

## Key Learning Outcomes

- Understanding unsupervised machine learning.
- Applying Isolation Forest for anomaly detection.
- Working with highly imbalanced datasets.
- Understanding precision, recall, and F1-score.
- Interpreting confusion matrices and false positives.
- Evaluating machine learning models beyond accuracy.

## Limitations and Future Improvements

- Experiment with other anomaly detection algorithms, such as Local Outlier Factor (LOF).
- Tune model parameters to improve anomaly detection performance.
- Explore Average Precision as an additional evaluation metric.
- Investigate strategies to reduce false positive predictions.

## Author

**Zainab Taleb**
