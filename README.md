# HeartAttackPrediction
Heart Disease Prediction using Machine Learning and Synthetic Data Augmentation (CTGAN)

# 🫀 Heart Disease Prediction with Machine Learning & CTGAN
This project focuses on **predicting the presence of heart disease** using multiple **machine learning algorithms**, combined with **synthetic data augmentation** techniques to improve performance.  

## 🚀 Project Overview
- **Goal:** Classify patients as having heart disease or not, based on clinical attributes.  
- **Dataset:** Heart Disease dataset (augmented using **CTGAN** from the SDV library).  
- **Problem Type:** Binary classification (0 = No disease, 1 = Disease).  
- **Augmentation:** Synthetic data generated with `sdv.single_table.CTGANSynthesizer`.  

## 📊 Models & Results
Several classification models were tested before and after data augmentation.  

🔍 **Observations:**
- **Random Forest** and **Gradient Boosting** achieved the best generalization.  
- **Decision Tree** reached perfect scores but clearly **overfits**.  
- **SVM** and **KNN** underperformed on this dataset.  

## ⚙️ Tech Stack
- **Python 3.12**
- **Pandas, NumPy**
- **scikit-learn**
- **SDV (Synthetic Data Vault - CTGAN)**
- **Matplotlib / Seaborn (visualization)**
