# Self-Supervised Contrastive Learning for Thyroid Disorder Classification

A research project exploring self-supervised contrastive learning for label-efficient and explainable multiclass thyroid disorder classification using multicenter clinical data.

## Research Objectives
- Learn meaningful clinical representations using self-supervised contrastive learning.
- Reduce dependency on labeled medical data.
- Perform multiclass thyroid disorder classification.
- Improve model interpretability using explainable AI techniques.
- Evaluate model generalization across multiple clinical centers.

## Status
🚧 Research in progress.

## Technologies
Python · Machine Learning · Deep Learning · Self-Supervised Learning · Explainable AI

## Disclaimer
This project is intended for research and educational purposes only, not for clinical diagnosis.

## Daily Progress

### Day 1 - 23 November 2026

Literature review of four relevant thyroid disease classification papers was completed.

#### Papers reviewed

1. **Advancing thyroid care: An accurate trustworthy diagnostics system with interpretable AI and hybrid machine learning techniques**
   - Reviewed hybrid thyroid classification using RDKVT and RDKST classifiers.
   - Examined SMOTE-ENN class balancing, Univariate and Information Gain feature selection, and SHAP-based explainability.
   - Identified TSH, T3, TT4, FTI, and T3 measurement status as influential features.

2. **Analysis and Interpretability of Machine Learning Models to Classify Thyroid Disease**
   - Reviewed binary thyroid classification using nine traditional machine learning models.
   - Examined cluster-based balancing with K-means + SMOTE + ENN and K-means + SMOTE + KNN.
   - Studied SHAP and Shapash explanations and expert validation of feature importance.

3. **A Transparent AI-Driven Multiclass Decision Support System for Thyroid Risk Prediction Using Machine Learning and Deep Learning Approaches**
   - Reviewed a five-class thyroid classification study using 9,172 samples and 31 features.
   - Examined feature selection using ETC, Mutual Information, and RFE.
   - Compared supervised ML and DL models and analyzed SHAP/LIME explanations.
   - Identified TSH, T3, TT4, T4U, FTI, age, and referral or treatment information as important variables.

4. **Explainable Machine Learning With Hybrid Feature Selection for Thyroid Disease Classification: A Case Study in Bangladesh**
   - Reviewed five-class classification using 348 real clinical records from NINMAS, Bangladesh.
   - Examined VT--MI feature selection, SMOTE within cross-validation folds, and leakage-safe patient-level splitting.
   - Studied 12 supervised and ensemble classifiers, with CatBoost and the Bagging Ensemble achieving the reported best accuracy.
   - Reviewed SHAP and LIME explanations, confidence intervals, calibration analysis, and multicenter validation recommendations.

#### Key outcomes

- The reviewed studies commonly use TSH, T3, TT4, FT4, FTI, T4U, age, medication history, and measurement indicators.
- Class imbalance is commonly handled using SMOTE, SMOTE-ENN, undersampling, or hybrid sampling approaches.
- Feature selection and ensemble methods can improve or preserve performance, but their benefits vary by dataset and model.
- SHAP is widely used for global and local interpretability; LIME and Shapash are used for additional post-hoc explanations.
- Most existing studies use supervised ML/DL models and binary or five-class outcomes.
- Important gaps remain for self-supervised contrastive pretraining, label-efficiency evaluation, clinically valid multiclass labeling, multicenter validation, and external generalization.