# Can wearable gait data improve predictions of longitudinal motor change in Parkinson's disease?

ENGG 680 term project. We test whether four baseline wearable gait features improve predictions of the 12-month change in **MDS-UPDRS Part III** (motor severity) in people with Parkinson's disease, compared with using the baseline clinical score alone.

The analysis uses the open-access **Mobilise-D Clinical Validation Study (CVS)** dataset.

## Repository contents

| Path | Description |
|------|-------------|
| `parkinsons_gait_updrs_prediction.ipynb` | Full analysis notebook (data preparation, modelling, evaluation, figures). Saved with outputs. |
| `figures/` | Figures produced by the notebook |
| `requirements.txt` | Python dependencies |

The raw data is **not** included in this repository. The Mobilise-D CVS dataset is licensed under CC BY-NC-ND 4.0, so please download it directly from Zenodo (instructions below).

## Dataset

**Mobilise-D Clinical Validation Study (CVS) dataset**
Becker, C. et al. (Mobilise-D Consortium), Zenodo, 30 June 2026.

- Record: https://zenodo.org/records/21060991
- DOI: [10.5281/zenodo.21060991](https://doi.org/10.5281/zenodo.21060991)
- License: [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)

The dataset contains repeated clinical assessments and digital mobility outcomes (DMOs) from a lower-back wearable sensor, recorded at visits T1 to T5 for people with Parkinson's disease and other conditions.

### Download instructions

The notebook needs only two of the files in the Zenodo record:

| File | Size | Direct download |
|------|------|-----------------|
| `Clinical Data.zip` | ~5.2 MB | [download](https://zenodo.org/records/21060991/files/Clinical%20Data.zip?download=1) |
| `Aggregated DMO Data.zip` | ~4.7 MB | [download](https://zenodo.org/records/21060991/files/Aggregated%20DMO%20Data.zip?download=1) |

You can also download them from the command line:

```bash
curl -L -o "Clinical Data.zip"        "https://zenodo.org/records/21060991/files/Clinical%20Data.zip?download=1"
curl -L -o "Aggregated DMO Data.zip"  "https://zenodo.org/records/21060991/files/Aggregated%20DMO%20Data.zip?download=1"
```

Put both zip files, **without unzipping them**, in the same folder as the notebook. Keep the exact filenames, including the spaces. Some browsers or Google Drive may rename them (for example to `Clinical_20Data.zip`), so rename them back if that happens. In Google Colab, the notebook asks you to upload both files if it can't find them.

The Zenodo record also contains a `Data Dictionary.zip` that explains each variable. It is useful for reference but the notebook does not need it.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook parkinsons_gait_updrs_prediction.ipynb
```

Run the cells in order. The notebook can also be opened in Google Colab.

## Methods summary

- **Cohort:** Parkinson's disease participants with baseline (T1) weekly aggregated gait data and valid MDS-UPDRS III scores at T1 and T3, about 12 months apart. 422 of the 532 PD participants with baseline gait data matched.
- **Target:** change in MDS-UPDRS III (T3 − T1).
- **Features:**
  - *Clinical only:* baseline MDS-UPDRS III
  - *Clinical + gait:* the baseline score plus walking speed (`ws_1030_avg_w`), cadence (`cadence_all_avg_w`), stride length (`strlen_1030_avg_w`) and stride duration (`strdur_all_avg_w`)
- **Models:** Ridge regression and Random Forest (scikit-learn), each compared against a no-change baseline and a median-change baseline.
- **Evaluation:** an 80/20 participant-level split (337 train / 85 test, seed 42). Models were compared using 5-fold cross-validation repeated 5 times on the training set, with a Nadeau–Bengio corrected resampled t-test. The held-out test set was scored with 5,000-sample bootstrap confidence intervals.
- **Supplementary analysis:** binary classification of substantial worsening (≥ 10 points), reported with confusion matrices and AUC.

## Key results

| Model | CV MAE | Test MAE | Test R² |
|-------|-------:|---------:|--------:|
| Ridge – Clinical only | 8.72 | 8.99 | 0.100 |
| Ridge – Clinical + Gait | 8.69 | 9.45 | 0.045 |
| Random Forest – Clinical only | 9.00 | 8.98 | 0.071 |
| Random Forest – Clinical + Gait | 8.69 | 9.01 | 0.112 |
| No-change baseline | 9.17 | 10.14 | −0.123 |
| Median-change baseline | 8.99 | 9.62 | −0.034 |

Adding the four gait features did not significantly improve prediction. The corrected t-test gave p = 0.83 for Ridge and p = 0.15 for Random Forest, and the bootstrap confidence intervals on the test set include zero. All models beat the no-change baseline by only a small margin, and their predictions were strongly compressed toward the mean.

![MAE comparison](figures/Figure1_MAE_comparison.png)

## Team

Sophia Trombetta, Krina Liaridis, Isabel Cameron, Sherri Tabinski

## Acknowledgements

The data come from the Mobilise-D project. Please cite the dataset (DOI above) if you use it, and follow the terms of its CC BY-NC-ND 4.0 license.
