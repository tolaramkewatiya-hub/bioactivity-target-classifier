# Drug Bioactivity Target Classifier (QSAR Model) 🧬🤖

This repository contains an industry-standard Machine Learning classification pipeline designed for computer-aided drug discovery (CADD). It functions as a **2D-QSAR (Quantitative Structure-Activity Relationship)** classifier to predict whether chemical compounds are biologically active or inactive against the **Acetylcholinesterase** enzyme—a critical human protein target linked to Alzheimer's disease.

---

## 📋 Project Overview
Traditional biological assays to test molecular activity are expensive and time-consuming. This pipeline leverages data engineering and ensemble machine learning to screen chemical libraries computationally. By mapping molecular features to structural data, the model classifies prospective hit compounds with high statistical confidence.

---

## 🛠️ Tech Stack & Tooling
* **Core Language:** Python 3
* **Machine Learning:** Scikit-Learn (Random Forest Classifier)
* **Data Science & Analytics:** Pandas, NumPy
* **Data Visualization:** Seaborn, Matplotlib

---

## 🧬 Pipeline Architecture
1. **Data Procurement:** Benchmarked bioactivity assay data originally curated from the ChEMBL database.
2. **Target Engineering:** Label-encoded continuous bioactivity metrics (`pIC50` thresholds) into a clean binary classification problem (`1` for Active, `0` for Inactive).
3. **Feature Matrix:** Utilized structural molecular descriptors in the form of PubChem Fingerprints as the primary feature subset ($X$).
4. **Data Splitting:** Applied a stratified 80/20 Train/Test split to preserve the natural active/inactive compound ratio across both sets.
5. **Model Training & Optimization:** Trained an ensemble **Random Forest Classifier** optimized to intercept non-linear structural properties while controlling overfitting.

---

## 📊 Evaluation & Validation Metrics
The model delivers robust generalization capabilities on completely unseen testing data:

* **Overall Model Accuracy:** `79.97%`
* **Test Set Generalization:** `79.44%`
* **True Inactive Predictions (Specificity):** `441 Compounds` successfully classified.
* **True Active Predictions (Sensitivity):** `310 Compounds` successfully identified as prospective hits.

The tight convergence between the training insights and test set validation confirms that the model successfully intercepted the key chemical fingerprints required for enzymatic binding.
