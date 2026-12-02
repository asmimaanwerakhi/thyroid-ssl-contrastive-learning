### Title: A Transparent AI-Driven Multiclass Decision Support System for Thyroid Risk Prediction Using Machine Learning and Deep Learning Approaches

## Abstract: 
	
Early and accurate diagnosis of thyroid disorders is essential due to their prevalence and health impact. To enhance interpretability in clinical settings, we propose a comprehensive workflow for transparent thyroid disease prediction using a multiclass classification problem with five diagnostic categories. A dataset of 9172 samples with 31 features was used to train various machine and deep learning models. A dual-layered framework combining Feature Selection (ETC, MI, RFE) and Explainable AI (SHAP, LIME) improved performance and transparency. Gradient Boosting achieved the highest accuracy (0.97). SHAP explained global feature influence, while LIME clarified individual predictions. Our approach supports interpretable, reliable AI-based diagnostic tools for thyroid disorder classification.


1. Problems Addressed
- Difficulty in thyroid disorder differentiation: Similar or
  subtle hormone-level variations can make it difficult to distinguish
  thyroid conditions and may contribute to misdiagnosis.
- Black-box ML predictions: High-performing models may not clearly
  explain why a particular diagnosis is predicted.
- Limited multiclass analysis in earlier studies: Many related
  studies focused on binary or limited-class thyroid prediction rather
  than distinguishing multiple diagnostic categories.
- Irrelevant or less useful features: Not all dataset variables
  contribute equally; feature selection was used to identify
  influential biomarkers and reduce dimensionality.
- Class imbalance: The dataset contained many more normal cases
  than several disease categories.
2. Dataset Description
- Source: Kaggle -- Thyroid Disease Dataset.
- Dataset size: Reported as 9,172 samples and 31 features. The
  preprocessing section also mentions 9,173 records; this discrepancy
  should be checked against the original dataset.
- Feature types: Boolean, integer, float, and string.
- Main clinical features: Age, sex, TSH, T3, TT4, T4U, FTI, TBG,
  and their corresponding measurement indicators.
- Other features: Medication status, pregnancy, thyroid surgery,
  I131 treatment, goitre, tumor, hypopituitary, psychological
  condition, referral source, and patient ID.
- Target: Thyroid diagnostic category.
Five Target Classes Used
The authors retained five target classes for the multiclass experiment:
1. Normal thyroid function
2. Primary hypothyroidism
3. Compensated hypothyroidism
4. Increased binding protein
5. Non-thyroidal illness syndrome (NTIS)
Important: These are the five classes used in the reported
classification experiment. The original dataset contains additional
diagnostic subcategories, but the authors filtered the target classes
for their experiment.
3. Data Preprocessing
- Class filtering: Retained selected target categories with
  sufficient representation.
- Class balancing: Random undersampling was applied to the
  dominant normal class, reducing it to 400 samples.
- Missing values: Missing values were handled during
  preprocessing; the exact imputation strategy should be checked in
  the implementation details.
- Categorical encoding: Label Encoding.
- Numerical scaling: StandardScaler.
- Feature scaling: Numerical variables were
  standardized/normalized before model training.
- Final dataset: 1,774 samples after class filtering and balancing
  (as reported by the authors).
- Train-test split: 80:20 ratio.
4. Feature Selection
Three feature selection techniques were evaluated:
  Method                  Type                    Configuration /
Selected Features
  Extra Trees Classifier  Embedded                200 estimators, max
(ETC)                                           depth 20; selected
features with
importance score >
0.015; 11 features

  Mutual Information (MI) Filter                  SelectKBest with
mutual_info_classif;
top 10 features
Recursive Feature       Wrapper                 Logistic Regression as
Elimination (RFE)                               base estimator; top 10
features
- Purpose: Reduce dimensionality, remove less informative
  variables, and improve interpretability.
- Comparison: Models were evaluated using both the original
  feature set and selected feature subsets.
- Observation: Feature selection did not improve every model; its
  effect varied across classifiers and methods.
5. Machine Learning Models
Six traditional ML models were evaluated:
1. Random Forest (RF)
2. Logistic Regression (LR)
3. Support Vector Machine (SVM)
4. AdaBoost (ADA)
5. Gradient Boosting Machine (GBM)
6. Multilayer Perceptron (MLP)
   - Hyperparameter tuning: GridSearchCV.
   - Tuning evaluation: Cross-validation; weighted F1-score was used
     for selecting parameters.
   - Main tuned parameters: Solver and regularization for LR; kernel
     and C for SVM; number of estimators and tree depth for RF/GB;
     learning rate and estimators for AdaBoost; hidden-layer
     configuration for MLP.
6. Deep Learning Models
Four DL architectures were evaluated:
1. Deep Neural Network (DNN)
2. Long Short-Term Memory (LSTM)
3. Convolutional Neural Network (CNN)
4. Hybrid CNN-LSTM
   - Optimizer: Adam.
   - Loss function: Categorical cross-entropy.
   - Batch size: 16.
   - Training duration: More than 100 epochs.
   - Tuning: Manual/empirical selection of network configurations,
     layers, neurons, filters, and dropout.
7. Explainable AI (XAI)
Two post-hoc XAI methods were used with the Gradient Boosting model:
- SHAP: Used for global, class-wise feature contribution analysis
  through beeswarm plots.
- LIME: Used for local explanations of individual patient
  predictions.
- Purpose: Explain which clinical features influence a prediction
  and how their influence differs across diagnostic classes.
Important Features Highlighted
- TSH
- T3
- TT4
- T4U
- FTI
- Age
- Referral source
- Thyroxine treatment status
Class-wise observations: - Primary hypothyroidism: Higher TSH and
lower TT4, T3, and FTI contributed toward this prediction. - Compensated
hypothyroidism: TSH was a major contributor. - Increased binding
protein: T4U, T3, TT4, and TSH were influential. - Non-thyroidal illness
syndrome: Low T3 was highlighted as an important predictor. - Normal
class: T3, T4U, and TSH showed notable contributions.
8. Evaluation Metrics and Experimental Results
- Metrics: Accuracy, precision, recall, F1-score, confusion
  matrix, and bootstrapped 95% confidence intervals.
- Original feature set -- best ML test accuracy:
  - Random Forest: 97.75%
  - Gradient Boosting: 97.75%
- Original feature set -- other ML results:
  - MLP: 94.08%
  - SVM: 93.24%
  - Logistic Regression: 92.11%
  - AdaBoost: 75.21%
- Feature selection results:
  - RF with RFE: 97.5% test accuracy.
  - RF with ETC: 97.5% test accuracy.
  - Gradient Boosting with ETC: 97.5% test accuracy.
  - MLP with RFE: 96.1% test accuracy.
- Deep learning -- original feature set:
  - CNN-LSTM: 94.93% (Table 6).
  - DNN: 94.93% (Table 6).
  - CNN: 94.37%.
  - LSTM: 91.27%.
- Deep learning after feature selection: DNN remained relatively
  stable, while CNN, LSTM, and CNN-LSTM performance declined under
  some feature-selection methods.
- Overall reported best model: Gradient Boosting, with
  approximately 97% accuracy in the abstract; the detailed
  original-feature results table reports 97.75%.
9. Main Findings
- Gradient Boosting and Random Forest achieved the strongest results
  among the traditional ML models.
- Feature selection affected different classifiers differently; it did
  not consistently improve accuracy.
- ETC was used to rank global feature importance and select 11
  features.
- DNN was comparatively resilient to feature reduction.
- SHAP provided global/class-wise explanations, while LIME explained
  individual predictions.
- The authors report that an endocrinologist considered the
  explanations understandable and clinically relevant.
10. Problems Addressed -- Summary
1. Multiclass thyroid prediction: Classified five thyroid-related
   diagnostic categories instead of limiting the task to a simple
   binary outcome.
2. Class imbalance: Reduced the dominant normal class through
   random undersampling.
3. Feature relevance: Compared ETC, MI, and RFE to select
   informative clinical variables.
4. Model performance comparison: Evaluated multiple ML and DL
   models using a common dataset and experimental setup.
5. Black-box interpretability: Used SHAP and LIME to explain global
   feature influence and individual patient predictions.
11. Limitations / Points to Verify
- The study uses a Kaggle dataset; external hospital validation or
  multicenter validation is not reported in the described experiments.
- Random undersampling removes many normal-class records, which may
  discard useful information.
- The dataset size is inconsistent in the paper: 9,172 samples in the
  abstract and dataset description versus 9,173 in the preprocessing
  discussion.
- The paper reports five selected classes, but the class-selection
  description and class-distribution table should be checked carefully
  when reproducing the experiment.
- The exact missing-value imputation procedure is not clearly
  specified in the extracted preprocessing description.
- The reported highest accuracy is rounded to 0.97 in the abstract,
  while the detailed table gives 0.9775 for RF and GB using the
  original feature set.
- The reported class-wise XAI findings are model explanations, not
  proof of causal clinical relationships.
- No self-supervised contrastive learning or label-efficiency
  experiment is reported.
12. Relevance to My Proposed Research
- Shared aspects: Thyroid multiclass classification,
  clinical/tabular features, feature selection, and SHAP-based
  interpretability.
- Different learning strategy: This paper uses supervised ML and
  DL models; the proposed research investigates self-supervised
  contrastive learning.
- Potential research direction: Evaluate whether contrastive
  pretraining can improve classification when only a small proportion
  of patient records have labels.
- Explainability: SHAP can be retained to explain the final
  classifier, while label-efficiency experiments can compare
  performance at different labeled-data proportions.
- Research distinction: The proposed work should clearly define
  clinically valid multiclass labels and evaluate label efficiency
  rather than claiming novelty from multiclass classification or SHAP
  alone.
13. Source
Ouartani, S., & Taleb, N. (2025). A Transparent AI-Driven Multiclass
Decision Support System for Thyroid Risk Prediction Using Machine
Learning and Deep Learning Approaches. Foundations of Computing and
Decision Sciences, 50(4), 473--509.

DOI: https://doi.org/10.2478/fcds-2025-0019

Full text:
https://reference-global.com/download/article/10.2478/fcds-2025-0019.pdf