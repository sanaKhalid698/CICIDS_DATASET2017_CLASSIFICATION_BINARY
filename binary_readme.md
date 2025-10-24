# Binary Classification on CICIDS2017 Dataset - Phase 01: Data Preparation

This repository contains a Jupyter Notebook **`Ass02_Phase01 (1).ipynb`** that performs **data cleaning, preprocessing, feature engineering, and binary classification** on a subset of the **CICIDS2017 Intrusion Detection Dataset**.  
The task focuses on distinguishing between **benign** and **attack** network traffic (binary labels: `0 = Benign`, `1 = Attack`).

---

## Overview

The notebook processes CSV files from the CICIDS2017 dataset (Tuesday, Wednesday, and Friday working hours).  
It performs:

- Loading and merging multiple CSV files  
- Cleaning duplicates, NaN, and infinite values  
- Converting multiclass labels to binary (Benign vs. Attack)  
- Checking class balance (Attack/Benign ratio ≈ 1.15)  
- Removing correlated and multicollinear features  
- Applying **PCA** for dimensionality reduction  
- Training **Logistic Regression (Gradient Descent)**  
- Visualizing **loss curve**, **confusion matrix**, and **ROC curve**

**Dataset size:**  
- After cleaning: `(142122, 79)`  
- After PCA (95% variance retained): `(142122, 21)`

---

## Dataset Details

**Dataset:** [CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)

**Files used:**
- `Tuesday-WorkingHours.pcap_ISCX.csv`
- `Wednesday-workingHours.pcap_ISCX.csv`
- `Friday-WorkingHours-Morning.pcap_ISCX.csv`

**Attack Types Covered:**  
DoS Hulk, DoS slowloris, DoS Slowhttptest, and Botnet.

**Label Mapping:**

| Original Label | Binary Label |
|----------------|--------------|
| BENIGN | 0 |
| DoS Hulk / DoS slowloris / DoS Slowhttptest / Bot | 1 |

**Final Distribution:**
- Attack (`1`): ~76,223 samples  
- Benign (`0`): ~65,899 samples  

> Place the dataset CSV files in the `/content` directory (for Google Colab), or update paths for local runs.

---

## Data Preparation Steps

1. **Data Cleaning:** Removed duplicates, NaN, and infinite values.  
2. **Outlier Detection:** Initially via Z-score (threshold=3), later adjusted to retain data.  
3. **Feature Scaling:** Standardization using `StandardScaler`.  
4. **Correlation Analysis:** Dropped 39 features with correlation > 0.8.  
5. **Multicollinearity Check:** Removed features with **VIF > 5**.  
6. **Dimensionality Reduction:** PCA retained 95% variance (21 components).  
7. **Train-Test Split:** 80% train, 20% test (`random_state=42`).  
8. **Model Training:** Logistic Regression using Gradient Descent (1000 epochs).  
9. **Hyperparameter Tuning:**  
   - Learning rates: `[0.01, 0.05, 0.1]`  
   - Regularization (λ): `[0.0, 0.1]`  
   - **Best:** `lr = 0.1`, `λ = 0.0`

---

## Results

### Performance on Clean Data
| Metric | Score |
|--------|--------|
| **Accuracy** | 0.9383 |
| **Precision** | 0.9553 |
| **Recall** | 0.9131 |
| **F1-score** | 0.9338 |

### Performance on Adversarial Data
| Metric | Score |
|--------|--------|
| **Accuracy** | 0.9284 |

**Visual Insights:**
- **Loss Curve:** Decreased from `0.6931 → 0.2022` over 1000 epochs.  
- **Confusion Matrix:** High true positive and true negative rates.  
- **ROC Curve:** True Positive Rate ≈ 0.9, False Positive Rate ≈ 0.1.  
- **Top PCA Components:** PC2, PC3, PC5 carried most variance.

---

## Dependencies

Install all required packages using:

```bash
pip install pandas numpy matplotlib scikit-learn scipy statsmodels
