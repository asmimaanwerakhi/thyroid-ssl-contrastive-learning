
# Paper 1: Analysis and Interpretability of Machine Learning Models to Classify Thyroid Disease

### Problems Addressed by the Research

1. **Class Imbalance:** Addressed the imbalance between normal and thyroid-affected patients using cluster-based hybrid data balancing techniques (K-means + SMOTE + ENN and K-means + SMOTE + KNN).

2. **Black-box Model Interpretability:** Addressed the lack of transparency in ML-based thyroid diagnosis using SHAP and Shapash for global and local explanations.

3. **Lack of Expert Validation:** Addressed the gap between AI-generated explanations and medical knowledge by comparing XAI-based feature importance with opinions collected from doctors and medical students.

## 1. Abstract
Thyroid disease classification plays a crucial role in early diagnosis and effective treatment of thyroid disorders. Machine learning (ML) techniques have demonstrated remarkable potential in this domain, offering accurate and efficient diagnostic tools. Most of the real-life datasets have imbalanced characteristics that hamper the overall performance of the classifiers. Existing data balancing techniques process the whole dataset at a time that sometimes causes overfitting and underfitting. However, the complexity of some ML models, often referred to as "black boxes," raises concerns about their interpretability and clinical applicability. This paper presents a comprehensive study focused on the analysis and interpretability of various ML models for classifying thyroid diseases. In our work, we first applied a new data-balancing mechanism using a clustering technique and then analyzed the performance of different ML algorithms. To address the interpretability challenge, we explored techniques for model explanation and feature importance analysis using eXplainable Artificial Intelligence (XAI) tools globally as well as locally. Finally, the XAI results are validated with the domain experts. Experimental results have shown that our proposed mechanism is efficient in diagnosing thyroid disease and can explain the models effectively. The findings can contribute to bridging the gap between adopting advanced ML techniques and the clinical requirements of transparency and accountability in diagnostic decision-making.

## 2. Dataset Description

The study utilizes clinical and demographic features for thyroid disease classification. The dataset contains patient-related information, medication history, clinical conditions, and thyroid-related laboratory measurements.

### 2.1 Dataset Features

The following 22 variables were identified from the dataset description.

| No. | Feature Name | Feature Type | Description |
|---:|---|---|---|
| 1 | Age | Float | Age of the patient |
| 2 | Sex | Float | Patient's sex (Male or Female) |
| 3 | on_thyroxine | Float | Whether the patient is taking thyroxine |
| 4 | query_on_thyroxine | Float | Whether the patient has a query related to thyroxine treatment |
| 5 | on_antithyroid_medication | Float | Whether the patient takes antithyroid medication |
| 6 | sick | Float | Whether the patient is sick |
| 7 | Pregnant | Float | Whether the patient is pregnant |
| 8 | thyroid_surgery | Float | Whether the patient has undergone thyroid surgery |
| 9 | I131_treatment | Float | Whether the patient has received I131 treatment |
| 10 | query_hypothyroid | Float | Whether the patient reports or queries hypothyroidism |
| 11 | query_hyperthyroid | Float | Whether the patient reports or queries hyperthyroidism |
| 12 | lithium | Float | Whether the patient has a history of lithium use |
| 13 | goitre | Float | Whether the patient has a goitre |
| 14 | tumor | Float | Whether the patient has a tumor |
| 15 | Unnamed:22 | Float | Unnamed column containing NULL values |
| 16 | psych | Float | Indicator of a psychological condition |
| 17 | TSH | Float | Thyroid-stimulating hormone measurement |
| 18 | T3_measured | Float | Indicates whether the T3 test was performed |
| 19 | TT4_measured | Float | Indicates whether the TT4 test was performed |
| 20 | T4U_measured | Float | Indicates whether the T4U test was performed |
| 21 | FTI_measured | Float | Indicates whether the FTI test was performed |
| 22 | Outlier_label | Object | Reported thyroid classification label (Yes/No); target definition requires verification |

### 2.2 Feature Categories

The features can be grouped into the following categories:

- **Demographic Features:** Age, Sex
- **Medication-related Features:** on_thyroxine, query_on_thyroxine, on_antithyroid_medication, I131_treatment, lithium
- **Medical History:** sick, Pregnant, thyroid_surgery, goitre, tumor, psych
- **Clinical Query Features:** query_hypothyroid, query_hyperthyroid
- **Laboratory-related Features:** TSH
- **Measurement Indicators:** T3_measured, TT4_measured, T4U_measured, FTI_measured
- **Target Variable:** Outlier_label

## 3. Data Preprocessing

- **Train-Test Split:** 80:20 ratio.
- **K-means Clustering:** Training data divided into 5 clusters.
- **Optimal Cluster Selection:** Elbow Method.
- **Oversampling:** SMOTE.
- **Undersampling:** ENN and KNN-based methods.
- **Hybrid Balancing:** SMOTE+ENN and SMOTE+KNN.
- **Testing Data:** Original testing data kept unchanged.





### Model Building (ML Classifiers)

- **Total ML Models:** 9 classifiers.
- **Cross-Validation:** 5-fold cross-validation.
- **Models Used:**
  1. Adaptive Boosting (AdaBoost)
  2. Decision Tree (DT)
  3. Extreme Gradient Boosting (XGBoost)
  4. Extra Tree Classifier (ETC)
  5. K-Nearest Neighbors (KNN)
  6. Logistic Regression (LR)
  7. Multilayer Perceptron (MLP)
  8. Random Forest (RF)
  9. Support Vector Machine (SVM)

### Explainable AI (XAI)

- **SHAP:** Used for global and local model interpretability and feature contribution analysis.
- **Shapash:** Used for interactive visualization of feature importance and individual prediction explanations.
- **Purpose:** To understand how different features influence model predictions and improve model transparency.

### Domain Expert Survey

- **Medical Experts:** 5 doctors interviewed to select and rank important features.
- **Medical Students:** Final-year medical students surveyed using a questionnaire.
- **Feature Rating:** 1–5 scale (5 = more important, 1 = less important).
- **Purpose:** To incorporate medical domain knowledge into feature importance assessment.

### Ethical Considerations

- Written informed consent obtained from all survey participants.




### Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- AUC (Area Under the Curve)
- ROC Curve
- Precision-Recall Curve
- Confusion Matrix

### Experimental Setup

- **Cross-Validation:** 5-fold cross-validation.
- **Hyperparameter Tuning:** GridSearchCV.
- **Train-Test Split:** 80:20.
- **Testing:** Models evaluated on the original, unchanged testing dataset.
- **Classifiers:** 9 ML models.
- **Balancing Comparison:** Proposed methods compared against SMOTE, NearMiss, SMOTE+ENN, and SMOTE+KNN.

### Results and Performance

- **Best Classifier:** XGBoost (XGB).
- **Best Proposed Balancing Technique:** K-means + SMOTE + ENN.
- **Alternative Technique:** K-means + SMOTE + KNN.
- **XGBoost Performance:** The discussion reports 98.84% F1-score and 99.90% AUC for the proposed scheme.
- **SMOTE+KNN:** XGBoost achieved 98.91% accuracy using this existing balancing technique.
- **Comparison:** K-means+SMOTE+ENN performed better overall than K-means+SMOTE+KNN.
- **Other Findings:** Tree-based classifiers generally performed better than statistical and neural-network-based classifiers.

### Explainability Results

- **Best Model Explained:** XGBoost.
- **XAI Tools:** SHAP and Shapash.
- **Global Feature Importance:** TSH was identified as the most important feature.
- **Other Important Features:** Sex, TT4_measured, FTI_measured, on_thyroxine, T3_measured, and T4U_measured.
- **Global Explainability:** Used to understand overall feature importance and feature contributions.
- **Local Explainability:** Used to explain individual patient predictions.

### Expert Validation Results

- **Doctor Interviews:** 5 Bangladeshi doctors participated.
- **Online Survey:** 30 participants responded, representing approximately 30% of over 100 invited participants.
- **Rating Scale:** 1–5 for feature importance.
- **Validation:** XAI feature rankings were compared with medical experts' opinions.
- **Finding:** Most high-ranked features showed agreement between XAI results and expert opinions, although some differences appeared in medium- and low-ranked features.

### Limitations and Future Work

- The study focused on binary thyroid disease classification.
- The authors proposed evaluating their balancing techniques on multi-label datasets in future research.
- Distributed learning techniques were suggested for developing a global healthcare model without centralizing data.

### Research Gap / Relevance to My Proposed Research

- The study focuses on traditional ML classifiers rather than self-supervised contrastive learning.
- It addresses class imbalance through cluster-based hybrid sampling techniques.
- It uses SHAP and Shapash for global and local explainability.
- It validates feature importance using medical expert opinions.
- Its binary classification setting differs from the proposed multiclass thyroid disorder classification.
- Self-supervised contrastive representation learning and label-efficiency evaluation remain potential directions for further investigation.