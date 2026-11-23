### Advancing thyroid care: An accurate trustworthy diagnostics system with interpretable AI and hybrid machine learning techniques

**Abstract**

The worldwide prevalence of thyroid disease is on the rise, representing a chronic condition that significantly impacts global mortality rates. Machine learning (ML) approaches have demonstrated potential superiority in mitigating the occurrence of this disease by facilitating early detection and treatment. However, there is a growing demand among stakeholders and patients for reliable and credible explanations of the generated predictions in sensitive medical domains. Hence, we propose an interpretable thyroid classification model to illustrate outcome explanations and investigate the contribution of predictive features by utilizing explainable AI. Two real-time thyroid datasets underwent various preprocessing approaches, addressing data imbalance issues using the Synthetic Minority Over-sampling Technique with Edited Nearest Neighbors (SMOTE-ENN). Subsequently, two hybrid classifiers, namely RDKVT and RDKST, were introduced to train the processed and selected features from Univariate and Information Gain feature selection techniques. Following the training phase, the Shapley Additive Explanation (SHAP) was applied to identify the influential characteristics and corresponding values contributing to the outcomes. The conducted experiments ultimately concluded that the presented RDKST classifier achieved the highest performance, demonstrating an accuracy of 98.98 % when trained on Information Gain selected features. Notably, the features T3 (triiodothyronine), TT4 (total thyroxine), TSH (thyroid-stimulating hormone), FTI (free thyroxine index), and T3_measured significantly influenced the generated outcomes. By balancing classification accuracy and outcome explanation ability, this study aims to enhance the clinical decision-making process and improve patient care.

### Problems Addressed by the Research

1. **Thyroid Classification:** Addressed the need for effective ML-based thyroid disease classification using clinical features.

2. **Class Imbalance:** Addressed the imbalance between affected and unaffected samples through hybrid data balancing techniques.

3. **Prediction Reliability:** Explored multiple ML classifiers and hybrid approaches to improve classification performance.

4. **Black-box Interpretability:** Used explainable AI techniques, including SHAP, to understand feature contributions and model predictions.

5. **Transparent Clinical Decision Support:** Aimed to develop a more interpretable and trustworthy AI-based thyroid diagnostic system.

## Dataset Features and Variable Analysis

The study utilized two thyroid-related datasets collected from public repositories, namely Kaggle and the UCI Machine Learning Repository.

### 1. Dataset Overview

| Dataset | Total Records | Total Features | Negative Cases | Positive Cases |
|---|---:|---:|---:|---:|
| Kaggle | 3,772 | 30 | 3,541 | 231 |
| UCI | 3,163 | 25 | 3,012 | 151 |

Both datasets contain demographic, clinical, medication-related, and thyroid laboratory test information. The target variable represents the thyroid disease classification.

### 2. Dataset Variables

**A. Primary Thyroid Laboratory Features**

These variables contain direct information about thyroid hormone levels and thyroid function.

| Variable | Full Name | Importance |
|---|---|---|
| TSH | Thyroid Stimulating Hormone | High |
| T3 | Triiodothyronine | High |
| TT4 | Total Thyroxine | High |
| T4U | Thyroxine Uptake | Medium–High |
| FTI | Free Thyroxine Index | High |
| TBG | Thyroxine Binding Globulin | Medium |

**B. Demographic Features**

| Variable | Full Name | Importance |
|---|---|---|
| Age | Patient Age | Medium |
| Sex | Patient Sex | Medium |
| Pregnant | Pregnancy Status | Conditional |
| Sick | Other Illness Status | Conditional |

**C. Medication and Medical History Features**

| Variable | Full Name | Importance |
|---|---|---|
| On-T | On Thyroxine Medication | Medium–High |
| QOT | Query on Thyroxine | Conditional |
| OAM | On Antithyroid Medication | Medium–High |
| Lithium | Lithium Medication | Conditional |
| TS | Thyroid Surgery History | Conditional |
| I131-T | Iodine-131 Treatment History | Conditional |
| Goiter | Goiter Indicator | Medium |
| Tumor | Tumor Indicator | Conditional |
| Hypopituitary | Hypopituitary Condition | Conditional |
| Psych | Psychiatric Condition | Conditional |

**D. Laboratory Measurement Indicators**

These variables indicate whether a particular laboratory test was performed.

| Variable | Full Name | Importance |
|---|---|---|
| TSH-M | TSH Measured | Medium |
| T3-M | T3 Measured | Medium–High |
| TT4-M | Total T4 Measured | Medium |
| T4U-M | T4U Measured | Medium |
| FTI-M | FTI Measured | Medium |
| TBG-M | TBG Measured | Medium |

**E. Additional Variables**

| Variable | Full Name | Importance |
|---|---|---|
| Referral Source (RS) | Source of Patient Referral | Low / To be evaluated |
| Class | Thyroid Disease Target Label | Target Variable (Y) |

*Note: The Kaggle dataset contains 30 features, whereas the UCI dataset contains 25 clinical and laboratory features. Some variables are not present in both datasets.*

### 3. Most Important Variables for Model Development

Based on the clinical relevance of thyroid biomarkers and the feature-importance findings reported in related literature, the following variables are recommended as initial high-priority candidates:

1. TSH
2. T3
3. TT4
4. FTI
5. T4U
6. TBG
7. Age
8. Sex
9. On-T
10. OAM
11. T3-M
12. TSH-M

These features can serve as an initial candidate set for thyroid disorder classification. Their actual predictive importance must be determined through feature selection and explainability experiments on the study dataset.

### 4. Recommended Feature Selection Techniques

The following methods can be investigated:

- Information Gain: To identify features with high information value regarding the target variable.
- Mutual Information: To measure the statistical dependency between input features and thyroid disease labels.
- Random Forest Feature Importance: To rank features according to their contribution to classification.
- SHAP (SHapley Additive exPlanations): To explain global and individual prediction contributions.

### 5. Important Dataset Limitation

The datasets described in this study primarily use binary target labels:

- Negative: No thyroid disease.
- Positive: Thyroid disease present.

Therefore, these datasets cannot automatically support multiclass classification of Normal, Hypothyroidism, Hyperthyroidism, Subclinical Hypothyroidism, and Subclinical Hyperthyroidism.

For multiclass thyroid disorder classification, a dataset containing reliable individual diagnostic labels is required. The target labels must not be artificially inferred from hormone measurements without clinically validated diagnostic criteria.

### 6. Relevance to the Proposed Research

These datasets provide useful clinical and laboratory features for developing thyroid disease prediction models. The proposed research can investigate self-supervised contrastive representation learning, limited-label fine-tuning, multiclass classification, and SHAP-based explainability.

A systematic comparison between full-feature and selected-feature models can also help determine whether a smaller set of clinical variables can maintain classification performance while improving model interpretability.

### Feature Selection Analysis

The study applied two feature selection techniques, Univariate Statistical Selection (UVS) and Information Gain Selection (IGS), to identify the most informative variables in the Kaggle and UCI thyroid datasets.

For the Kaggle dataset, T3 achieved the highest ranking under both UVS and IGS, followed by Age and TT4. Other relevant features included FTI, TSH, T3 measurement status, and thyroxine medication status.

For the UCI dataset, TT4 achieved the highest UVS score, whereas FTI obtained the highest IGS score. TSH, T3, and T4U were also consistently identified as important features.

The findings indicate that T3, TT4, TSH, and FTI are recurring high-priority features across both datasets. However, the relative importance of individual features varies depending on the dataset and feature selection technique.

These findings suggest that thyroid laboratory measurements, particularly T3, TT4, TSH, and FTI, may provide valuable information for thyroid disease classification. They can be considered candidate features for further evaluation in the proposed research.

**Research Implication:** The proposed study can investigate whether self-supervised contrastive learning improves classification performance when using all available clinical features compared with a selected subset of highly informative features.

## Selected Variables Based on Feature Selection

Based on the feature selection results obtained from the Kaggle and UCI thyroid datasets using UVS and Information Gain Selection (IGS), the following 12 variables were identified as important candidate features for thyroid disorder classification.

| No. | Variable | Description |
|---:|---|---|
| 1 | T3 | Triiodothyronine hormone level |
| 2 | TT4 | Total Thyroxine hormone level |
| 3 | TSH | Thyroid-Stimulating Hormone level |
| 4 | FTI | Free Thyroxine Index |
| 5 | T4U | Thyroxine Uptake |
| 6 | Age | Patient's age |
| 7 | Sex | Patient's sex |
| 8 | T3-M | Indicates whether the T3 measurement is available |
| 9 | TSH-M | Indicates whether the TSH measurement is available |
| 10 | TT4-M | Indicates whether the TT4 measurement is available |
| 11 | On-T | Indicates whether the patient is receiving thyroid medication |
| 12 | Psych | Indicates a history or presence of a psychological condition |

These 12 variables will be considered candidate input features for the proposed classification model. Their effectiveness will be evaluated experimentally by comparing model performance using the selected feature set against the full feature set.

**Note:** The selected variables are based on the reported feature-selection scores. Their final inclusion will depend on data availability, preprocessing requirements, and experimental validation. The target variable (class label) will be kept separate from the input features.


:::writing{variant="document" id="58321"}
### Machine Learning Models and Ensemble Techniques

The study initially employed three traditional machine learning classifiers: Random Forest (RF), Decision Tree (DT), and K-Nearest Neighbors (KNN). GridSearchCV was applied to optimize the hyperparameters of these classifiers through cross-validation. Subsequently, two hybrid ensemble classifiers, RDKVT and RDKST, were developed by combining the three baseline classifiers using Voting and Stacking techniques, respectively. The Voting approach combines predictions from multiple classifiers to determine the final output, whereas the Stacking approach utilizes a meta-classifier to learn from the predictions of the base models. This experimental design enables the comparison of individual machine learning classifiers with hybrid ensemble approaches for thyroid disease classification.
:::