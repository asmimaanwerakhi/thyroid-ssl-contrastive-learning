# Self-Supervised Contrastive Learning for Thyroid Disorder Classification

This repository documents a research project investigating whether contrastive representation learning can improve multiclass thyroid disorder classification using clinical, demographic, and laboratory tabular data.

The project is primarily focused on label-efficient and leakage-safe machine-learning research. It compares representation-learning methods with strong traditional baselines rather than assuming that deep learning or contrastive objectives automatically improve performance on small and heterogeneous tabular datasets.

## Research Scope

### Included

- Thyroid disease and thyroid disorder classification
- Clinical, demographic, medication-history, symptom, and laboratory variables
- Tabular patient-level datasets
- Logistic Regression, Random Forest, SVM, XGBoost, LightGBM, and CatBoost
- Feature selection and ensemble methods
- Supervised contrastive learning
- Label-independent tabular contrastive pretraining
- Metric learning, Siamese learning, triplet learning, and patient-similarity evaluation
- Class imbalance, missingness, calibration, explainability, and external validation

### Excluded

- Ultrasound image classification
- CT, MRI, and other medical imaging
- CNN or Vision Transformer-based image research
- Image-based multimodal learning

These areas may serve as contextual background, but they are not the primary methodological direction of this repository.

## Current Research Question

> Do contrastive representations improve macro-F1, minority-class performance, calibration, or label efficiency for thyroid tabular classification compared with properly tuned supervised baselines?

## Provisional Hypothesis

Contrastive learning may reduce performance loss when labeled thyroid records are limited and may improve minority-class separation. Any observed benefit will depend on clinically meaningful positive-pair construction, robust preprocessing, leakage control, class imbalance handling, and fair comparison with strong tree-based models.

## Draft Research Title

**When Does Contrastive Representation Learning Help Thyroid Tabular Classification? A Leakage-Aware Evaluation of Label Efficiency, Minority-Class Detection, and Robustness Against Tuned Tree Ensembles**

## Repository Structure

```text
thyroid-ssl-contrastive-learning/
|-- README.md
|-- .gitignore
|-- requirements.txt
|-- Lessons Must be Know.txt
|-- literature/
|   |-- new-literature-search/
|   |-- previous-reviews/
|   `-- papers/
|       |-- pdf/
|       `-- paper-notes/
|-- Paper1-contrastive-paperwork.txt
`-- literature reviews and research notes
```

### Literature Areas

- `literature/new-literature-search/` contains recent literature-search outputs and curated research links.
- `literature/previous-reviews/` contains earlier thyroid literature reviews.
- `literature/papers/pdf/` contains source PDFs and is excluded from Git tracking.
- `literature/papers/paper-notes/` contains structured notes for each paper and is excluded from Git tracking.
- `Paper1-contrastive-paperwork.txt` contains the consolidated research roadmap.

## Literature Categories

The current literature is organized across these categories:

1. **Thyroid-specific contrastive and metric learning**
   - No verified direct thyroid tabular contrastive-learning paper has yet been established.
   - Thyroid ultrasound contrastive work is kept separate as contextual imaging literature.

2. **Thyroid tabular machine learning**
   - Logistic Regression
   - Random Forest
   - SVM
   - XGBoost
   - LightGBM
   - CatBoost
   - Ensemble and stacking methods
   - Feature selection
   - SMOTE and other imbalance methods
   - SHAP and LIME explainability

3. **Medical tabular contrastive learning**
   - Electronic health records
   - Clinical and laboratory features
   - Longitudinal versus static patient records
   - Cross-source and patient-similarity objectives

4. **General tabular representation learning**
   - SCARF
   - SubTab
   - VIME
   - SAINT
   - Supervised Contrastive Learning
   - STUNT, SeBA, and nearest-neighbor positive-pair methods

5. **Related metric-learning approaches**
   - Siamese networks
   - Triplet learning
   - Prototype learning
   - k-nearest-neighbor representations
   - Retrieval and patient-similarity evaluation

## Candidate Datasets

| Dataset | Type | Notes |
|---|---|---|
| UCI Thyroid Disease Collection | Public tabular collection | Contains several related variants; file-level documentation and target definitions must be checked |
| OpenML Sick | Public binary tabular dataset | Derived thyroid Sick variant with laboratory values and missingness |
| OpenML ann-thyroid | Public multiclass tabular dataset | 3772 training and 3428 test records in the ANN-oriented variant |
| Kaggle thyroid copies | Derived public tabular data | Provenance and preprocessing must be verified; avoid citing a Kaggle copy as an original clinical study |
| NINMAS five-class dataset | Real private clinical records | 348 records; single-center; requires institutional access and external validation |
| Hu et al. routine-laboratory cohort | Real clinical research data | Large private cohort; useful as a clinical comparator rather than for direct reimplementation |

Dataset variants must not be combined as independent data without checking duplicate records, harmonized labels, preprocessing differences, and patient identity.

## Recommended Experimental Framework

### Baselines

- Logistic Regression
- Linear or RBF Support Vector Machine
- Random Forest
- Extra Trees
- XGBoost
- LightGBM
- CatBoost
- Simple MLP
- k-nearest-neighbor or prototype classifier

### Contrastive Experiments

- Direct supervised training
- Supervised contrastive learning
- SCARF-style instance discrimination
- SubTab feature-subset views
- VIME or mask-and-reconstruction pretraining
- Contrastive pretraining followed by classical ML
- Frozen versus fine-tuned representations
- Label-proportion experiments
- Minority-class and missingness-robustness experiments

### Label-Efficiency Settings

Test full-label and reduced-label settings, for example 50%, 25%, 10%, and 5% of labeled training records. The SSL/pretraining split must use only training-fold data.

### Evaluation

- Accuracy
- Macro-precision
- Macro-recall
- Macro-F1
- Weighted-F1
- Per-class precision and recall
- PR-AUC for minority classes
- Multiclass ROC-AUC
- Confusion matrix
- Brier score and calibration error
- Repeated stratified cross-validation
- Bootstrap or repeated-CV confidence intervals
- Paired statistical comparisons

Accuracy alone is not sufficient for imbalanced thyroid datasets. Macro-F1 and minority-class recall should be interpreted alongside PR-AUC and calibration.

## Selected Models and Planned Experiments

The following models and architectures are selected for the planned experiments. This list describes the research design; implementation and evaluation are still pending.

### Self-Supervised and Contrastive Models

1. **SCARF** — self-supervised contrastive learning for tabular data
2. **VIME** — self-supervised tabular learning
3. **SubTab** — multi-view self-supervised representation learning
4. **SAINT** — self-attention with contrastive pretraining for tabular data

### Traditional Machine-Learning Baselines

1. Random Forest (RF)
2. XGBoost
3. CatBoost

### Supervised and Semi-Supervised Models

1. Supervised MLP
2. FixMatch — semi-supervised learning
3. SupCon — supervised contrastive learning

### Proposed Hybrid Model: ThyroSCARF-CB

**ThyroSCARF-CB** combines a SCARF encoder with a CatBoost classifier:

- Train a SCARF encoder to learn contrastive representations.
- Extract learned embeddings for the downstream classification task.
- Combine the embeddings with original input features where specified by the experiment.
- Train CatBoost as the final classifier.

### Hybrid Experiments

| Experiment | Architecture |
|---|---|
| Hybrid-1 | SCARF + MLP |
| Hybrid-2 | SCARF embeddings + CatBoost |
| Hybrid-3 | Original features + SCARF embeddings + CatBoost |

## Leakage and Reproducibility Controls

- Split by patient or patient identifier whenever available.
- Keep an independent test set or external-center dataset untouched.
- Fit scaling, encoding, imputation, feature selection, balancing, and representation training inside training folds.
- Exclude target-derived fields and post-diagnosis information.
- Preserve measurement indicators and missingness only if clinically justified.
- Treat duplicate records and derived dataset variants carefully.
- Tune every model under the same compute and sample budget.
- Record random seeds, package versions, fold membership, and final hyperparameters.
- Prefer repeated cross-validation and paired uncertainty estimates.

## Strongest Near-Term Research Direction

The preferred first study is a leakage-safe ablation comparing:

1. supervised classical baselines;
2. supervised contrastive learning;
3. label-independent tabular contrastive pretraining; and
4. embeddings used with classical ML classifiers.

The comparison should include multiple positive-pair constructions, label-efficiency experiments, rare-class metrics, calibration, and an external or patient-disjoint holdout.

The contribution is publishable only if the study demonstrates a repeatable and clinically meaningful benefit or a robust, generalizable null result under statistically defensible evaluation. An accuracy-only result or a single public dataset will not be sufficient.

## Working Method for Paper Notes

Each source PDF should receive a structured text note containing:

1. Abstract
2. Research problem
3. Dataset
4. Variables and feature importance
5. Models and method
6. Results
7. Relevance to thyroid tabular ML and contrastive learning

PDF files and paper notes are intentionally excluded from Git tracking.

## Status

- Literature review is in progress.
- Core thyroid and tabular ML evidence has been collected.
- The research-title draft is complete.
- Model selection is complete.
- Experiment implementation has not yet been finalized.
- Dataset harmonization and leakage-safe split design are the next priorities.

## Disclaimer

This repository is for research and educational purposes only. Models developed here must not be used as a substitute for professional thyroid diagnosis or clinical decision-making.
