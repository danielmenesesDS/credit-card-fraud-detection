
# Credit Card Fraud Detection using Autoencoders

<p align="center">
  <b>Anomaly Detection | Deep Learning | Financial Risk</b>
</p>

## Project Overview

This project implements an anomaly detection approach for credit card fraud identification using an Autoencoder neural network.

The main objective is to identify potentially fraudulent transactions by learning the patterns and characteristics of legitimate transactions and detecting unusual behavior through reconstruction errors.

The model is trained exclusively on normal transactions, allowing it to learn their underlying patterns without requiring fraudulent examples during training.

## Objectives

- Analyze and understand credit card transaction patterns.
- Explore the distribution and imbalance of fraudulent and legitimate transactions.
- Apply data preprocessing and feature standardization.
- Develop an Autoencoder architecture for anomaly detection.
- Identify suspicious transactions using reconstruction errors.
- Evaluate model performance using classification metrics.

## Dataset

The project uses the Credit Card Fraud Detection dataset.

**Source:** [Credit Card Fraud Detection Dataset](https://github.com/nsethi31/Kaggle-Data-Credit-Card-Fraud-Detection)

The dataset contains anonymized transaction features, transaction amounts, timestamps, and a binary target variable.

| Variable | Description |
|---|---|
| V1 - V28 | Anonymized transaction features |
| Time | Seconds elapsed between transactions |
| Amount | Transaction amount |
| Class | Transaction label (0: Normal, 1: Fraud) |

The dataset presents a highly imbalanced classification problem, with fraudulent transactions representing a small proportion of all observations.

## Methodology

### 1. Exploratory Data Analysis

- Analysis of class distribution.
- Examination of transaction amounts and timestamps.
- Visualization of feature distributions for normal and fraudulent transactions.
- Comparison of transaction patterns across both classes.

### 2. Data Preprocessing

- Removal of the Time feature.
- Standardization of transaction amounts.
- Feature scaling using StandardScaler.
- Separation of input features and target labels.
- Stratified train-test split (70% training and 30% testing).
- Selection of normal transactions for Autoencoder training.

### 3. Autoencoder Architecture

A fully connected Autoencoder was implemented using TensorFlow and Keras.

The architecture consists of:

**Encoder**
- Input layer.
- Dense layer with 20 neurons and Tanh activation.
- Dense layer with 14 neurons and ReLU activation.

**Decoder**
- Dense layer with 20 neurons and Tanh activation.
- Output layer with ReLU activation.

**Model configuration**

| Parameter | Value |
|---|---|
| Optimizer | Adam |
| Loss Function | Mean Squared Error (MSE) |
| Batch Size | 32 |
| Maximum Epochs | 50 |
| Validation Split | 20% |
| Early Stopping | Patience = 5 |
| Training Data | Normal transactions only |

### 4. Anomaly Detection

The trained Autoencoder reconstructs the input transactions.

The reconstruction error is calculated using the Mean Squared Error (MSE):

Transactions with reconstruction errors above the selected threshold are classified as potential fraud cases.

**Decision threshold: 0.8**

- MSE ≤ 0.8: Normal transaction.
- MSE > 0.8: Potentially fraudulent transaction.

The threshold was selected with the objective of prioritizing fraud detection recall.

## Results

The model was evaluated on the training and testing datasets using classification metrics and confusion matrices.

### Test Set Performance

| Metric | Normal | Fraud |
|---|---:|---:|
| Precision | 1.00 | 0.01 |
| Recall | 0.88 | 0.86 |
| F1-Score | 0.94 | 0.02 |
| Support | 85,295 | 148 |

**Overall test accuracy: 88%**

### Key Findings

- The model achieved a fraud recall of 86%, identifying a large proportion of fraudulent transactions.
- Fraud precision was approximately 1%, indicating a high number of false positive predictions.
- The selected reconstruction threshold prioritizes sensitivity to potentially fraudulent transactions.
- Accuracy alone is not sufficient to evaluate performance in highly imbalanced datasets.

These results highlight the trade-off between detecting fraudulent transactions and minimizing false alarms.

## Technologies & Libraries

- **Programming Language:** Python
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Deep Learning:** TensorFlow, Keras
- **Data Visualization:** Matplotlib, Seaborn
- **Model Evaluation:** Classification Report, Confusion Matrix, Precision-Recall Curve

## Project Structure

```text
credit-card-fraud-detection/
│
├── notebooks/
│   └── Deteccion_de_Anomalias_Tarjetas_de_Credito.ipynb
│
├── README.md
└── .gitignore
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/danielmenesesDS/credit-card-fraud-detection.git
```

2. Install the required libraries:

```bash
pip install pandas numpy scikit-learn tensorflow matplotlib seaborn tqdm
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Execute the notebook cells sequentially.

The dataset is loaded directly from its public GitHub source within the notebook.

## Author

**Daniel Fernando Meneses Correa**

Physics Engineering Student | Data Science | Machine Learning | Financial Analytics

- **GitHub:** [danielmenesesDS](https://github.com/danielmenesesDS)
- **LinkedIn:** [Daniel Meneses](https://www.linkedin.com/in/daniel-meneses-5bb893161/)
- **Email:** [danfmc06@gmail.com](mailto:danfmc06@gmail.com)

---
<p align="center">
  <i>Exploring Machine Learning applications in financial services and risk detection.</i>
</p>
