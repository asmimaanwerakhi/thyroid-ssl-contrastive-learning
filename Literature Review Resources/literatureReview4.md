1. Title
Explainable Machine Learning With Hybrid Feature Selection for Thyroid
Disease Classification: A Case Study in Bangladesh
- Authors: Md. Minhajul Abedin, Arka Chakraborty, Sawrav Das,
  Manoshi Das Turjo, Aditta Chowdhury, and Mahdy Rahman Chowdhury.
- Journal: Engineering Reports
- Year: 2026
- DOI: https://doi.org/10.1002/eng2.70980
- First Published: 27 July 2026
- Study Location: National Institute of Nuclear Medicine and
  Allied Sciences (NINMAS), Dhaka, Bangladesh.
2. Abstract
The study proposes an explainable machine learning framework for
multiclass thyroid disease classification using real clinical records
collected from NINMAS, Dhaka, Bangladesh. The dataset contains 348
patient records representing five thyroid diagnostic categories:
euthyroid, clinical hyperthyroid, subclinical hyperthyroid, clinical
hypothyroid, and subclinical hypothyroid.

The authors investigate exploratory data analysis, feature engineering,
conventional and ensemble machine learning models, and a hybrid feature
selection method combining Variance Threshold (VT) and Mutual
Information (MI). The dataset is divided into 70% training and 30%
testing subsets, with 10-fold stratified cross-validation applied to the
training data.

In the full-feature baseline, CatBoost and Bagging Ensemble achieve
96.15% test accuracy, with a macro-F1 score of 94.90% and weighted-F1
score of 96.09%. The VT--MI feature selection approach reduces the
feature set while preserving the Bagging Ensemble's reported
performance. SHAP and LIME are used to explain model predictions,
identifying TSH and FT4 as the most influential biomarkers.

The study is limited by its relatively small, single-center dataset and
therefore recommends external validation using larger, multicenter
clinical datasets.
3. Problems Addressed by the Research
1. Limited real-world thyroid datasets: Many previous studies
   relied on public benchmark datasets such as UCI and Kaggle, which
   may not fully represent local clinical populations. This study uses
   patient records collected from a medical institute in Bangladesh.
2. Limited multiclass thyroid classification: Several earlier
   studies focused on binary or three-class classification. This study
   classifies five thyroid diagnostic categories, including clinical
   and subclinical conditions.
3. Irrelevant and redundant features: Using every available feature
   can increase model complexity and reduce interpretability. The
   authors introduce a hybrid feature selection method combining
   Variance Threshold and Mutual Information.
4. Class imbalance: The dataset contains substantially more
   euthyroid cases than some disease categories. SMOTE is applied to
   training folds to address this imbalance.
5. Data leakage and unreliable evaluation: The study uses
   patient-disjoint splitting and places preprocessing, feature
   selection, and SMOTE within the training pipeline to reduce leakage
   from validation and test data.
6. Black-box ML predictions: SHAP and LIME are used to explain
   global feature importance and individual patient predictions.
7. Insufficient reliability assessment: In addition to
   classification metrics, the study examines learning curves,
   bootstrap confidence intervals, and probability calibration.
4. Dataset Description
- Dataset Source: National Institute of Nuclear Medicine and
  Allied Sciences (NINMAS), Dhaka, Bangladesh.
- Collection Period: October--December 2024.
- Total Records: 348 patient records.
- Original Attributes: Reported as 29 attributes.
- Target Classes: 5.
- Data Type: Clinical, demographic, symptom-related,
  medication-related, and thyroid laboratory data.
- Data Access: Not publicly available due to privacy and
  institutional restrictions; available from the corresponding author
  on reasonable request.
4.1 Class Distribution
No. Thyroid Class                Number of Patients

  1 Euthyroid                                   217
  2 Clinical Hyperthyroid                        51
  3 Subclinical Hyperthyroid                     33
  4 Clinical Hypothyroid                         28
  5 Subclinical Hypothyroid                      19
    **Total**                               **348**
4.2 Main Dataset Features
The paper's feature table includes the following variables:
  Category                            Features
  Demographic                         Age, Age Criteria, Sex

  Medication and Treatment            On_Thyroxine, Query_On_Thyroxine,
On_Anti-Thyroid Medication, Thyroid
Surgery

  Symptoms and Physical Conditions    School/Job Performance Issue,
Tremor Issue, Bowel, Weight, Skin
Problem, Eye-sign, Appetite
Problem, Memory Problem, Sleep
Disorder

  Medical History                     Pregnant, M/H Problem,
Query_Hypothyroid,
Query_Hyperthyroid, Goiter,
Psychological Issue

  Laboratory Measurements             TSH Value, FT3 Value, FT4 Value

  Measurement Indicators              TSH_measured, FT3_measured,
FT4_measured

  Diagnosis-related fields            Provisional Diagnosis, Final
Diagnosis
Identifier                          Patient Serial ID
Target Variable: Final Diagnosis.

Important leakage prevention: Provisional Diagnosis was excluded
from the predictive feature set because it represents prior clinical
inference. Patient Serial ID was used only for patient-level grouping
and was not used as a model input.
5. Data Preprocessing
- EDA: Examined missing values, class distribution, feature types,
  outliers, numerical distributions, and feature relationships.
- Train-Test Split: 70:30 ratio.
- Patient-level Splitting: Group splitting based on patient serial
  ID to avoid patient-level data leakage.
- Training Records: 244.
- Testing Records: 104.
- Numerical Missing Values: KNN imputation (k = 4), using
  distance-weighted averaging.
- Categorical Missing Values: Most-frequent-category (mode)
  imputation.
- Categorical Encoding: One-Hot Encoding.
- Numerical Scaling: StandardScaler / z-score normalization.
- Class Balancing: SMOTE, applied only to training folds.
- SMOTE Neighbors: k = 2.
- Leakage Prevention: Imputation, encoding, scaling, feature
  selection, SMOTE, and model training were performed within the
  training pipeline. The independent test set was kept isolated.
6. Feature Selection
The study proposed a hybrid two-stage feature selection method called
VT--MI.
6.1 Variance Threshold (VT)
- Removes features with very low variance.
- Features with variance below 0.005 were excluded.
- Purpose: Remove nearly constant or minimally informative variables.
6.2 Mutual Information (MI)
- Applied after Variance Threshold.
- Measures the statistical dependency between each feature and the
  target class.
- Can capture both linear and nonlinear relationships.
- The top 15 features were retained.
6.3 Feature Selection Summary
  Stage     Method               Configuration
  Stage 1   Variance Threshold   Threshold = 0.005
Stage 2   Mutual Information   Select top 15 features
Final     Hybrid VT--MI        15 selected features
- Feature selection was performed only on training data within each
  cross-validation fold.
- The selected features included important thyroid biomarkers such as
  TSH, FT3, and FT4, along with symptom-related and medical-history
  variables.
- The paper does not provide a complete ranked list of all 15 selected
  features in the main textual description.
7. Machine Learning Models
The study evaluated 12 supervised ML classifiers and ensemble
approaches:
1. Logistic Regression (LR)
2. Support Vector Machine (SVM)
3. Naïve Bayes (NB)
4. K-Nearest Neighbors (KNN)
5. Decision Tree (DT)
6. Random Forest (RF)
7. AdaBoost
8. Bagging Ensemble
9. XGBoost
10. CatBoost
11. Voting Ensemble
12. Stacked Ensemble
7.1 Hyperparameter Optimization
- Technique: GridSearchCV.
- Validation: Stratified cross-validation on training data.
- Examples of Tuned Parameters:
  - Decision Tree: criterion, max_depth, min_samples_leaf,
    min_samples_split.
  - Logistic Regression: C, max_iter, penalty.
  - KNN: n_neighbors.
  - SVM: C and kernel.
  - Random Forest: n_estimators, max_depth, min_samples_split.
  - XGBoost: n_estimators, max_depth, learning_rate.
  - CatBoost: iterations, depth, learning_rate.
  - Bagging: base estimator and number of estimators.
7.2 Ensemble Approaches
- Bagging Ensemble: Decision Tree was used as the base estimator.
- Voting Ensemble: Soft voting using Logistic Regression, SVM, and
  Decision Tree.
- Stacked Ensemble: Logistic Regression, SVM, and Decision Tree as
  base learners, with Decision Tree as the final estimator.
8. Cross-Validation and Experimental Setup
- Train-Test Split: 70% training and 30% testing.
- Cross-Validation: 10-fold stratified cross-validation on the
  training set.
- Patient Separation: Patient-disjoint grouping based on unique
  patient serial ID.
- Experiment A: Model training using the full feature set.
- Experiment B: Model training using the selected VT--MI feature
  set.
- Class Balancing: SMOTE applied only within training folds.
- Final Evaluation: Independent hold-out test set.
- Purpose: Compare the effect of feature selection and assess
  model generalization while reducing data leakage.
9. Evaluation Metrics
The study used:
- Accuracy
- Precision
- Recall
- Macro-F1 Score
- Weighted-F1 Score
- Confusion Matrix
- ROC-AUC
- Cohen's Kappa
- Matthews Correlation Coefficient (MCC)
- Cross-validation mean and standard deviation
- Bootstrap 95% confidence intervals
- Brier Score and Expected Calibration Error (ECE)
10. Explainable AI (XAI)
Two XAI techniques were applied to interpret the best-performing Bagging
Ensemble model.
10.1 SHAP
- Used for global feature importance and feature contribution
  analysis.
- Beeswarm plots were used to visualize the direction and magnitude of
  feature contributions.
- Identified TSH and FT4 as the two most influential biomarkers.
- Age and symptom-based features had comparatively lower, but
  non-negligible, contributions.
10.2 LIME
- Used for local explanations of individual patient predictions.
- Explained how features contributed to a specific patient's predicted
  thyroid class.
- Elevated TSH was a major contributor to hypothyroid predictions.
- FT4 and TSH showed class-dependent contributions in hyperthyroid
  predictions.
- Some subclinical or borderline cases remained difficult to
  distinguish.
10.3 SHAP--LIME Comparison
- Both methods identified TSH and FT4 as dominant features.
- Reported global agreement: Spearman correlation ρ = 0.64.
- Reported p-value: 1.02 × 10⁻².
- SHAP was used to understand overall model behavior, while LIME was
  used for patient-specific explanations.
- Differences between the explanations were acknowledged; explanation
  values were not treated as definitive clinical rules.
11. Experimental Results
11.1 Results Without Feature Selection
  Model                   Test Accuracy
  CatBoost                       96.15%
Bagging Ensemble               96.15%
Random Forest                  95.19%
Decision Tree                  94.23%
XGBoost                        94.23%
Voting Ensemble                93.27%
SVM                            91.35%
Stacked Ensemble               90.38%
Logistic Regression            87.50%
AdaBoost                       86.54%
Naïve Bayes                    85.58%
KNN                            82.69%
11.2 Results With VT--MI Feature Selection
  Model                   Test Accuracy   Macro-F1
  Bagging Ensemble               96.15%     94.90%
Random Forest                  96.15%     92.83%
Decision Tree                  95.19%     93.38%
AdaBoost                       95.19%     93.88%
CatBoost                       95.19%     91.18%
XGBoost                        94.23%     89.71%
Voting Ensemble                93.27%     87.66%
Logistic Regression            91.35%     86.69%
Stacked Ensemble               89.42%     83.43%
SVM                            85.58%     77.30%
Naïve Bayes                    81.73%     77.55%
KNN                            80.77%     76.29%
11.3 Best Reported Performance
- Full-feature baseline: CatBoost and Bagging Ensemble both
  achieved 96.15% test accuracy.
- VT--MI feature selection: Bagging Ensemble retained 96.15% test
  accuracy.
- Macro-F1: 94.90%.
- Weighted-F1: 96.09%.
- Cohen's Kappa: 93.29%.
- MCC: 93.37%.
- Best internal cross-validation accuracy: Random Forest, 96.72%.
11.4 Robustness and Calibration
- Learning curves were used to examine overfitting.
- Bootstrap analysis reported mean accuracy of 96.12% with a 95%
  confidence interval of 92.3%--99.0%.
- Bootstrap macro-F1 was 94.59% with a 95% confidence interval of
  88.7%--99.1%.
- Calibration curves and Brier Score / Expected Calibration Error were
  used to assess prediction reliability.
- External validation was still recommended before clinical
  deployment.
12. Main Findings
1. The study demonstrated five-class thyroid disease classification
   using locally collected Bangladeshi clinical data.
2. CatBoost and Bagging Ensemble achieved the highest test accuracy of
   96.15% using the full feature set.
3. VT--MI feature selection reduced the feature set to 15 variables
   while preserving the Bagging Ensemble's 96.15% test accuracy.
4. TSH and FT4 were identified as the most influential biomarkers by
   SHAP and LIME.
5. Patient-disjoint splitting and training-fold-only preprocessing and
   SMOTE were used to reduce data leakage.
6. Learning curves, bootstrap confidence intervals, and calibration
   analysis provided additional reliability assessment.
7. Subclinical and borderline thyroid cases remained more difficult to
   classify than clearer clinical cases.
13. Problems Solved by the Research
  Research Problem                    Approach Used
  Limited local clinical data in      Collected real patient records from
previous studies                    NINMAS, Dhaka

  Limited binary or three-class       Classified five thyroid diagnostic
classification                      categories

  Redundant or low-information        Hybrid Variance Threshold + Mutual
features                            Information

  Imbalanced classes                  SMOTE within training folds

  Data leakage risk                   Patient-disjoint split and
leakage-safe ML pipeline

  Black-box predictions               SHAP and LIME
Uncertain model reliability         Cross-validation, bootstrap
confidence intervals, learning
curves, and calibration analysis
14. Limitations
- Small Dataset: Only 348 patient records were used.
- Single-center Data: Data were collected from NINMAS, limiting
  generalizability to other hospitals and populations.
- Class Imbalance: Euthyroid cases (217) substantially outnumbered
  subclinical hypothyroid cases (19).
- Subclinical Classification: Borderline and subclinical cases
  were more difficult to distinguish, and at least one subclinical
  hypothyroid instance was misclassified as euthyroid.
- No External Validation: The study used an internal hold-out test
  set; independent multicenter validation remains necessary.
- Data Availability: The clinical dataset is not publicly
  available because of privacy and institutional restrictions.
- Clinical Deployment: The authors describe the framework as
  preliminary and internally validated, not as a ready-to-deploy
  diagnostic system.
15. Future Work
- Collect larger datasets from multiple hospitals and diagnostic
  centers in Bangladesh.
- Perform external validation using independent clinical datasets.
- Explore privacy-preserving federated learning across healthcare
  institutions.
- Include additional clinical variables and longitudinal patient
  records.
- Improve reliability for borderline and subclinical thyroid cases.
16. Relevance to My Proposed Research
Similarities
- Both studies focus on thyroid disorder classification.
- Both consider multiclass thyroid diagnosis.
- Both use clinical/tabular patient data.
- Both include explainability as an important research objective.
- Both consider TSH and other thyroid hormone measurements as
  important clinical features.
Differences
  Research Component      This Paper              My Proposed Research
  Learning approach       Supervised ML and       Self-supervised
ensemble learning       contrastive learning

  Dataset                 348 real clinical       Dataset to be finalized
records from NINMAS     

  Classification          Five thyroid classes    Multiclass thyroid
classification

  Feature selection       VT--MI                  To be determined
experimentally

  Class balancing         SMOTE                   To be determined based
on dataset

  Explainability          SHAP and LIME           SHAP
Main research focus     Clinical multiclass     Label-efficient
prediction, feature     representation
selection, leakage      learning, multiclass
control, and            prediction, and
explainability          explainability
Potential Research Gap for My Work
- The study uses supervised ML models and does not investigate
  self-supervised contrastive pretraining.
- It does not report experiments comparing performance at different
  labeled-data proportions.
- Its dataset is small and single-center, so the proposed research
  should avoid claiming multicenter generalization unless independent
  center data are obtained.
- A possible extension is to investigate whether contrastive
  pretraining improves thyroid classification when only a limited
  proportion of patient labels is available.
- The proposed work should compare its label-efficiency performance
  against supervised baselines and use clinically valid diagnostic
  labels.
17. Source
Abedin, M. M., Chakraborty, A., Das, S., Turjo, M. D., Chowdhury, A., &
Chowdhury, M. R. (2026). Explainable Machine Learning With Hybrid
Feature Selection for Thyroid Disease Classification: A Case Study in
Bangladesh. Engineering Reports.
- DOI: https://doi.org/10.1002/eng2.70980
- Publisher page:
  https://onlinelibrary.wiley.com/doi/10.1002/eng2.70980
- Data source: National Institute of Nuclear Medicine and Allied
  Sciences (NINMAS), Dhaka, Bangladesh.