# Credit Card Fraud Detection

## Project Objective
Detect fraudulent credit card transactions using machine learning techniques.

## Dataset
- Original dataset contains **284,807 transactions**.
- Features V1–V28 are anonymized for privacy.
- `Amount` is the transaction amount.
- `Class` is the target variable: 0 = Normal, 1 = Fraud.
- **Fraud transactions are extremely rare (~0.17%).**

### Dataset Access
- The full dataset can be downloaded from Kaggle: [Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud?resource=download)
- Place the file `creditcard.csv` in the `data/` folder.

---

## Project Steps

1. **Exploratory Data Analysis (EDA)**  
   - Understand dataset structure, missing values, and distribution.
   - Visualize class imbalance with plots.
   
2. **Data Preprocessing**  
   - Handle missing values (if any).  
   - Scale `Amount` column for better model performance.  
   - Separate features (`X`) and target (`y`).

3. **Train-Test Split**  
   - 80% training, 20% testing.
   - Use stratification to maintain class distribution.

4. **Model Training**  
   - **Logistic Regression**  
     - Baseline model, with and without class balancing.  
   - **Random Forest with SMOTE**  
     - SMOTE (Synthetic Minority Over-sampling Technique) balances the rare fraud class.  
     - Random Forest captures complex patterns in the data.

5. **Evaluation & Metrics**  
   - Accuracy, Precision, Recall, F1-score.
   - Confusion matrix and ROC-AUC curve for model performance analysis.

6. **Feature Importance Analysis**  
   - Identify top features driving fraud detection (e.g., V14, V10, V4, V12, V17).

---

## Key Insights
- Fraud transactions are extremely rare (~0.17%).
- Logistic Regression catches frauds with high recall but low precision.
- Random Forest with SMOTE balances recall and precision (F1 ~0.83 for fraud).
- Top features driving fraud detection: V14, V10, V4, V12, V17.

---

## How to Run
1. Install required libraries:
```bash
pip install -r requirements.txt
