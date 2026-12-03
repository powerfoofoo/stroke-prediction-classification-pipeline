# Stroke Prediction and Classification Pipeline

**Undergraduate Final Year Project (FYP) | Xiamen University Malaysia | Data Science**

**Author:** Yun Han Foo · **FYP grade point: 3.70** (author-reported)

**Final presentation title:** Towards Integrated Stroke Diagnosis Support: Clinical Risk Prediction with XGBoost and CT Subtype Classification with ResNet

**Original thesis proposal:** Dual-Model AI Framework for Independent Stroke Risk Prediction and CT-Based Subtype Classification (June 2025)

[Research proposal and objectives](docs/research-proposal.md) · [Original proposal (public PDF)](docs/research-proposal.pdf) · [Notebook audit](docs/notebook-audit.md) · [Data setup](data/README.md)

## Research overview

This undergraduate research investigates explainable AI for stroke-related prediction and CT subtype classification. The original proposal addressed model opacity, generalizability and the lack of paired clinical and imaging datasets. The final implementation consists of two complementary, independent pipelines rather than a fused patient-level diagnostic model.

### Workflow

```mermaid
flowchart TD
    A[Stroke AI research] --> B[Structured clinical data]
    A --> C[Brain CT images]
    B --> D[Fold-local preprocessing]
    D --> E[Logistic regression and XGBoost]
    E --> F[OOF evaluation and feature importance]
    C --> G[Image preprocessing and augmentation]
    G --> H[Residual CNN and transfer learning]
    H --> I[Subtype evaluation and optional Grad-CAM]
```

The clinical workflow predicts the dataset's binary stroke label; it does not establish prospective clinical risk. The imaging workflow classifies normal, bleeding and ischemic CT slices. Patient-level fusion, SHAP and attention mechanisms were proposed research directions but are not verified deliverables.

| Workflow | Methods | Verification |
| --- | --- | --- |
| [Tabular prediction](notebooks/01_stroke_risk_prediction.ipynb) | Logistic regression, XGBoost, fold-local preprocessing, out-of-fold evaluation and a fold ensemble | Both reconstructed runs completed on the original competition CSVs |
| [CT classification](notebooks/02_ct_stroke_classification.ipynb) | Residual CNN baseline, ResNet-101, ResNeXt-50, WideResNet-101-2 and optional Grad-CAM | Local inputs and duplicate checks verified. Historical checkpoint performance remains unverified |

## Results

### Prediction reruns

| Model and training data | Mean validation ROC AUC | Out-of-fold ROC AUC | Out-of-fold average precision |
| --- | ---: | ---: | ---: |
| Logistic regression, competition data | 0.884234 | 0.883870 | 0.253239 |
| XGBoost, competition data | 0.887244 | 0.886740 | 0.264741 |
| XGBoost, competition and filtered reference data | 0.889829 | 0.889592 | 0.275301 |

The historical FYP reported an XGBoost out-of-fold ROC AUC of **0.889839**. The reconstructed augmented run removed 187 reference rows that matched competition train or test features. The notebook also repairs an export bug by assembling test predictions from each fitted fold before calculating importance. Logistic regression uses five stratified folds and XGBoost uses ten. The competition test file is unlabeled.

[Competition-only metrics](results/prediction_competition_only.csv) · [Filtered-reference metrics](results/prediction_filtered_reference.csv)

### Historical CT results

| Model | Reported validation accuracy | Reported macro F1 |
| --- | ---: | ---: |
| Baseline ResNet-11 | 92.50% | 0.9200 |
| ResNet-101 | 98.30% | 0.9766 |
| ResNeXt-50 32×4d | 97.50% | 0.9662 |
| WideResNet-101-2 | 97.20% | 0.9629 |

These figures come from the FYP presentation comparison table. The detail slide separately lists **98.20%** for the ResNet-101 best checkpoint. The local CT archive has one exact PNG match between the development and external test folders. The original checkpoint and split are needed to investigate historical performance. The reconstructed notebook checks for exact overlaps and supports a patient-grouped split when patient IDs are available.

## Run the project

1. Set up the input files using the [data guide](data/README.md).
2. Create and activate a Python 3.10 environment from the repository root.
3. Install the requirements for the notebook you want to run and launch Jupyter.

```bash
python -m pip install -r requirements-prediction.txt
python -m notebook
```

Open the prediction notebook and run all cells. Set `AUGMENT_XGB = True` for the filtered-reference run. The two modes export distinct CSVs into `outputs/`. Each export uses an exclusive filename, so choose a fresh `OUTPUT_CSV` when repeating the same mode.

For classification, use `python -m pip install -r requirements-classification.txt` in its Python environment. Open the classification notebook and configure `PATIENT_MANIFEST`, `MODEL`, and `RUN_DIR` in the first code cell. The default training path may download ImageNet weights. Set `USE_IMAGENET_WEIGHTS = False` for a randomly initialized run. Use a fresh output directory for each experiment. The data guide explains supplied splits, checkpoints and external evaluation.

## Research notes and limitations

The [research proposal summary](docs/research-proposal.md) traces the original objectives and changes in methodology. The [notebook audit](docs/notebook-audit.md) documents the source revisions, historical metrics, missing inputs, leakage findings and reconstruction choices. The package contains source notebooks and aggregate result tables. Data files, per-record predictions, images and model checkpoints are kept locally.

**Research status:** Prediction reruns completed; historical CT performance remains unverified. Not intended for clinical use.
