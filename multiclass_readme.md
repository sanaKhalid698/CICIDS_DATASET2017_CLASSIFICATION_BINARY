#  MULTI CLASS CLASSIFICATION OF CICIDS2017 dataset using SVM

## Overview
This Jupyter Notebook (**`ASS02_Phase02.ipynb`**) implements a **multi-class Support Vector Machine (SVM)** classifier **from scratch** for **network intrusion detection**.  
It leverages the **CIC-IDS2017** dataset, which includes **benign** and various **attack traffic types** such as:

- DDoS  
- PortScan  
- Bot  
- FTP-Patator  
- SSH-Patator  
- DoS variants (Hulk, GoldenEye, Slowloris, Slowhttptest, Heartbleed)  
- Web Attacks (Brute Force, XSS, SQL Injection)  
- Infiltration  

The notebook demonstrates every step of the machine learning workflow — from **data preprocessing** to **SVM kernel implementation**, **evaluation**, and **robustness testing**.

---

## Key Features
- **Custom SVM Implementation**  
  - `BinarySVM` and `MulticlassSVM` classes implemented from scratch.  
  - Supports **Linear**, **Polynomial**, and **RBF** kernels.  
  - Optimized using **gradient descent** (hinge loss).  

- **Comprehensive Preprocessing**
  - Data cleaning, balancing, and normalization.
  - Outlier removal using **Z-score**.
  - **Imputation** for missing values using mean.
  - **PCA** for dimensionality reduction.
  - **VIF** calculation for multicollinearity analysis.

- **Evaluation Metrics**
  - Accuracy, Precision, Recall, F1-Score  
  - Confusion Matrix  
  - ROC Curves (One-vs-Rest)  
  - Gradient checking for implementation validation.  

- **Manual Train-Test Split**
  - 80/20 split handled manually without external libraries.  

- **Robustness Testing**
  - Re-evaluation on **noisy data** (Gaussian noise injection).

---

## 🧾 Dataset Information

**Dataset:** [CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)  
Contains network flow records captured over five weekdays with both benign and malicious activity.

### Files Used
| Filename | Description |
|-----------|-------------|
| `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv` | DDoS Attacks |
| `Friday-WorkingHours-Afternoon-PortScan.pcap_ISCX.csv` | Port Scans |
| `Friday-WorkingHours-Morning.pcap_ISCX.csv` | Botnet Activity |
| `Monday-WorkingHours.pcap_ISCX.csv` | Benign Traffic |
| `Thursday-WorkingHours-Afternoon-Infilteration.pcap_ISCX.csv` | Infiltration Attacks |
| `Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv` | Web Attacks (Brute Force, XSS, SQL Injection) |
| `Tuesday-WorkingHours.pcap_ISCX.csv` | FTP/SSH Patator |
| `Wednesday-workingHours.pcap_ISCX.csv` | DoS Variants (Hulk, GoldenEye, Slowloris, Slowhttptest, Heartbleed) |

Balanced samples (e.g., ~3000 per attack type) are extracted to prevent class imbalance.

---

## Requirements

### Python Version
`Python 3.12.3` or later

### Required Libraries
```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn
