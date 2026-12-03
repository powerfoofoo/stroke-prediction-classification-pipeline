# Stroke FYP notebook audit

The two uploaded notebooks are the historical record. Cell numbers below are one-based positions in those files. The repaired copies contain reconstructed, clean-run workflows. Cached outputs remain with the originals. The FYP presentation was used to cross-check which metrics were reported.

## 1. Clinical prediction

| Historical result | Mean validation ROC AUC | Out-of-fold ROC AUC |
| --- | ---: | ---: |
| Logistic regression, five folds | 0.884238 | 0.883831 |
| XGBoost, ten folds | 0.890559 | 0.889839 |

The cached results in cells 43, 63 and 71 agree with presentation p. 50. These runs have not been independently reproduced.

| Cells | Finding |
| --- | --- |
| 1–15 | The notebook installs only part of its dependencies. The original environment also imports pandas, NumPy, scikit-learn, SciPy, statsmodels, Matplotlib, seaborn, XGBoost, Folium and LightGBM. Mounting Drive does not resolve the relative CSV filenames. Cell 2 is empty. Cell 14 uses annotations in place of assignments, and cell 15 supplies the intended lists. |
| 42–54 | Logistic regression fits encoding and scaling within each fold. Cell 51 tags the data source by index membership and can mislabel training predictions if train and test IDs overlap. Histogram agreement in cells 51–52 cannot validate calibration, test discrimination or absence of leakage. |
| 56–65 | XGBoost adds the original labeled dataset to every training fold, despite an unused positive-only configuration flag. It imputes that source before concatenation, uses a fixed feature list and creates interactions that the fitted model subsequently excludes. The feature-selection search, parameter search and their data boundaries are absent. Cell 65 is a separate early-stopping diagnostic using the last loop fold. |
| 68–74 | The code inserts an unfitted scaler into every XGBoost pipeline, then refits every model on the final fold's training variables while extracting importance. The CSV export consumes those mutated models. The earlier cached OOF AUC is computed before those mutations. Treat the historical CSV and importance chart as unverified. |

**Leakage and reproducibility.** The visible model feature lists exclude the ID and stroke target, and the OOF probabilities are assigned to their held-out rows. Exact/near duplicates, shared patients, synthetic-to-source dependence and feature selection or tuning on evaluation data remain unresolved. The competition test CSV has no labels in this workflow. Use the same folds for comparative claims and independent labeled data for external performance.

**Reconstruction.** The copy retains the visible model families, fold counts, seed, XGBoost parameters and fixed XGBoost feature list. It uses fold-local imputation and an explicit category encoding. Augmentation is opt-in and filters exact matching feature vectors across source datasets. New OOF metrics, fold importance and CSV predictions come from the same fitted models. The repaired run omits the historical EDA and last-fold learning-curve diagnostic, which remain in the original.

### Local prediction files

The local `PREDICTION .ipynb` has 51 cells. Its cached logistic regression OOF AUC matches the uploaded version at 0.883831, while its XGBoost OOF AUC is 0.887245. The 74-cell uploaded notebook reports 0.889839, which matches the presentation.

The three local input CSVs match the expected schema and the visible notebook counts. The training CSV has 15,304 unique IDs, including 632 stroke cases. The unlabeled test CSV has 10,204 unique IDs, with zero train–test ID overlap. The reference CSV has 5,110 labeled records. Across the ten raw input features, 187 reference rows have an exact match in the competition train or test CSV. No exact feature vectors repeat within competition train or across competition train and test. The reference overlap makes historical augmentation provenance important.

The sample and saved submission CSVs have the same IDs and row order as the test CSV. The saved submission probabilities differ from the uploaded notebook's cached `Prediction.csv` preview and reported range, so its generating run remains unidentified. The VS Code workspace file references the prediction folder and a sibling CT folder.

### Fresh prediction runs

The repaired notebook ran on Python 3.10.9, pandas 2.2.3, scikit-learn 1.3.2 and XGBoost 2.1.3.

| Run | Mean validation ROC AUC | Out-of-fold ROC AUC | Out-of-fold average precision |
| --- | ---: | ---: | ---: |
| Logistic regression, competition data | 0.884234 | 0.883870 | 0.253239 |
| XGBoost, competition data | 0.887244 | 0.886740 | 0.264741 |
| XGBoost, with 4,923 filtered reference rows | 0.889829 | 0.889592 | 0.275301 |

The reconstructed augmented XGBoost run is within 0.000247 OOF AUC of the historical result. The preprocessing and augmentation differ, so an exact historical rerun is still unverified. Both exported CSVs contain 10,204 valid probabilities in the original test ID order.

## 2. CT classification

| Model | Reported validation accuracy | Reported macro F1 |
| --- | ---: | ---: |
| Baseline ResNet-11 | 92.50% | 0.9200 |
| ResNet-101 | 98.30% | 0.9766 |
| ResNeXt-50 32×4d | 97.50% | 0.9662 |
| WideResNet-101-2 | 97.20% | 0.9629 |

These are the presentation p. 50 comparison values. Page 46 reports a ResNet-101 best checkpoint accuracy of 98.20%, and p. 45 reports a baseline best checkpoint accuracy of 97.56%. Original cell 80 separately caches 94.00% accuracy on 200 external images using binary Normal/Abnormal labels. The comparison table, checkpoint summaries and binary external result require split, checkpoint and metric provenance before reconciliation.

| Cells | Finding |
| --- | --- |
| 1–27 | Most early install cells target a separate virtual environment without switching the running kernel. The source also requires a compatible torch/torchvision pair, OpenCV, tqdm, torchsummary, Pillow, scikit-learn and the plotting/data libraries, plus timm for EfficientNet-B3 and openpyxl if reading Excel labels. Cell 10 calls torch before import. Dataset paths depend on a Colab Drive mount. |
| 17–28 | The original split stratifies individual PNGs into 5,652 training and 998 validation images. The unsorted PNG enumeration makes split identity depend on file order. The seed does not control all training and augmentation randomness. Same-patient slices or duplicates may cross the split. The notebook loads plain PNGs for modeling and applies random augmentation to the training set. |
| 46–80 | Baseline validation averages batches equally, so a smaller final batch gets disproportionate weight. The baseline training call is enclosed in a string despite cached training output. The loss trace shows a 50-vs-49 length failure. History and checkpoint state do not reliably support replay from a fresh kernel. The external evaluation merges subtype predictions after argmax and allows unmatched rows. |
| 83–119 and 139–159 | Cached failures include missing imports and model variables, a loader wrapper without a dataset attribute, inconsistent history names, CUDA OOM and a CPU classifier head attached after device transfer. ResNeXt and WideResNet call a missing shared `train_model` definition. Several copies of the ResNet-101 trainer obscure which revision produced any saved result. |
| 120–135 | The checkpoint comparison references EfficientNet-B3, but its training recipe and 300-pixel validation dataset are missing. Some comparison code uses the shared loader for every architecture. The original Grad-CAM registers a deprecated backward hook, keeps hooks attached and uses positional indices that depend on validation ordering. |

**Leakage and reproducibility.** The supplied evidence does not establish patient-level separation within the development dataset or independence from the external set. Identical PNG bytes are only one overlap test. Model selection on validation makes its best accuracy a selection metric. Qualitative Grad-CAM overlays do not establish lesion overlap or localization accuracy.

**Reconstruction.** The copy retains the class mapping, baseline architecture, augmentation and 384-pixel inputs, and supports fresh training of the four reported architectures through one trainer. It uses smaller configurable batches, sample-weighted metrics and a new output directory. It supports patient-grouped splitting, a supplied historical split, or an explicit exploratory image-level split. It records split membership and checks exact PNG overlap. Optional paths evaluate a compatible trusted checkpoint, the external binary dataset and Grad-CAM. The shared training recipe and regenerated splits can change results. The EfficientNet-B3 experiment remains unresolved.

### Local and supplemental CT files

The local classification folder contains a 35-cell baseline notebook and a 72-cell notebook with several transfer-learning experiments. Both are distinct from the uploaded 159-cell historical notebook. No checkpoint or historical split manifest was found in the local FYP tree.

The original CT directory has 6,650 development PNGs and 200 external PNGs. All passed the image integrity check. All 200 external IDs match unique labels. Byte hashing found 20 duplicate groups overall, including one group spanning development and external test. Applying the repaired notebook's sorted image-level split produces two duplicate groups across training and validation. This split differs from the historical unsorted enumeration, so the historical split's overlap count remains unknown.

The additional Computed Tomography Images for Intracranial Hemorrhage Detection and Segmentation dataset is a separate traumatic brain injury cohort. The local diagnosis file links all 2,501 annotated slices to existing brain-window files across 82 patient IDs. The annotations record hemorrhage types and fractures. The cohort could support a separate patient-grouped hemorrhage detection or segmentation study, or an explicitly scoped bleeding stress test. It cannot recover the original CT split or supply ischemic stroke labels. The supplied `split_data.py` flattens images and masks for segmentation and constructs no patient-disjoint evaluation split.

## Verification status

Both repaired files were validated as notebook JSON, and every code cell was compiled. Small synthetic checks exercised prediction CSV validation, CT split-manifest loading and cross-split duplicate rejection. Two fresh prediction runs completed on local data. The packaged baseline model and Grad-CAM code also passed a CPU smoke check on one local CT slice using random weights. Historical classification checkpoint evaluation and Grad-CAM reproduction remain blocked by the missing weights and split provenance.
