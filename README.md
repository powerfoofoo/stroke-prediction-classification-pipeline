# Stroke Prediction and Classification Pipeline

**Original FYP title:** Towards Integrated Stroke Diagnosis Support: Clinical Risk Prediction with XGBoost and CT Subtype Classification with ResNet

Final-year data science project by Yun Han Foo. The project explores two independent tasks: predicting the stroke label from tabular health features and classifying brain CT slices as normal, bleeding or ischemic. It is an academic research project.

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

## Research notes

The [notebook audit](docs/notebook-audit.md) documents the source revisions, historical metrics, missing inputs, leakage findings and reconstruction choices. The package contains source notebooks and aggregate result tables. Data files, per-record predictions, images and model checkpoints are kept locally.

**Research status:** Prediction reruns completed; historical CT performance remains unverified. Not intended for clinical use.
