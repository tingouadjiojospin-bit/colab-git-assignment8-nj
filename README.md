# Supervised Learning: Ontario Elementary School Mathematics Classification

## Project Overview
This repository contains a Google Colab notebook (`Supervised_Learning_Classification_Colab.ipynb`) and a two-page executive report (`Rapport_Apprentissage_Supervise_Classification.docx`) evaluating supervised machine learning classifiers on the **Ontario School Information and Student Demographics (SIF 2024–2025)** dataset.

The objective is to classify Ontario elementary schools into **High Provincial Mathematics Achievement (`>= 50%` of Grade 6 students meeting the provincial standard)** versus **Below-Threshold Achievement (`< 50%`)** using school-level demographic, linguistic, and socio-economic features.

## Repository Contents
- `Supervised_Learning_Classification_Colab.ipynb`: Complete Google Colab notebook covering preprocessing, EDA, model training (Logistic Regression, RBF SVM, Random Forest), evaluation, and pipeline serialization.
- `Rapport_Apprentissage_Supervise_Classification.docx`: Structured two-page report summarizing preprocessing, EDA, comparative model metrics, visual diagnostics, and production deployment/monitoring architecture.
- `README.md`: Setup and execution instructions.

## Setup and Execution Instructions
1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/ontario-school-math-classification.git
   cd ontario-school-math-classification
   ```
2. **Install dependencies (or open directly in Google Colab):**
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn openpyxl joblib
   ```
3. **Run the notebook:**
   - Upload `new_sif_data_2024_25_final_en_oct_2026.xlsx` to your Colab workspace (or local working directory).
   - Open `Supervised_Learning_Classification_Colab.ipynb` in Google Colab or Jupyter Notebook and run all cells (`Runtime > Run all`).
