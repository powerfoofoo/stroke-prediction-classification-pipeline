# Input data

Keep all dataset files local and use their original distribution terms.

## Tabular prediction

Place these files under `data/prediction/`.

| File | Use | Local rows verified |
| --- | --- | ---: |
| `train.csv` | Labeled competition training data | 15,304 |
| `test.csv` | Unlabeled competition inputs | 10,204 |
| `healthcare-dataset-stroke-data.csv` | Optional labeled reference data for XGBoost augmentation | 5,110 |

The competition files are from Kaggle Playground Series Season 3 Episode 2. The `id` column preserves test export order, and `stroke` is the binary target in labeled tables. [Kaggle competition and data](https://www.kaggle.com/competitions/playground-series-s3e2/data)

## CT classification

Use the FYP distribution of `Brain_Stroke_CT_Dataset`, with the expected structure below. The three development categories contain 6,650 PNGs in total. Use the plain PNGs from each class directory.

```text
data/Brain_Stroke_CT_Dataset/
├── Normal/PNG/
├── Bleeding/PNG/
├── Ischemia/PNG/
└── External_Test/
    ├── PNG/
    └── labels.csv
```

- For a fresh patient-grouped run, supply a CSV with `path,patient_id` columns and one row per development image. Paths are relative to the CT directory, for example `Normal/PNG/example.png`. Set `PATIENT_MANIFEST` to this file.
- To evaluate an existing trusted checkpoint, set `MODE = 'checkpoint'`, select its architecture in `MODEL`, set `CHECKPOINT`, and use `SPLIT_MANIFEST` with the original `path,split` membership. Accepted split values are `train` and `validation`.
- The image-level option is exploratory. The sorted image-level split of the local archive has exact duplicates across training and validation and fails the notebook overlap check. Use a verified, duplicate-free split.
- The optional binary evaluation maps the three-class argmax to Normal or Abnormal. The original archive has a development–external duplicate, so the strict check rejects it until the overlap is resolved and any revised evaluation set is documented.

The supplemental `Patients_CT` trauma cohort uses hemorrhage and fracture annotations. It can support a separate hemorrhage study. Only the FYP's three-class dataset is used by this notebook.
