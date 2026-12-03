# Can wearable gait data improve predictions of longitudinal motor change in Parkinson's disease?

**Team:** Sophia Trombetta, Krina Liaridis, Isabel Cameron, Sherri Tabinski | **Course:** ENGG 680 Final Project, F26

| Notebook | Open |
|---|---|
| `updrs_change_prediction.ipynb` (main analysis) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/00Cameron/parkinsons-gait-updrs-prediction/blob/main/updrs_change_prediction.ipynb) |
| `exploratory_analyses.ipynb` (supplementary checks) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/00Cameron/parkinsons-gait-updrs-prediction/blob/main/exploratory_analyses.ipynb) |

## 1. Research question

Can four **baseline wearable gait features** improve predictions of the **12-month change in MDS-UPDRS Part III** (motor severity) in people with Parkinson's disease (PD), beyond what the baseline clinical score predicts alone?

The target is the change in MDS-UPDRS III from baseline (T1) to follow-up (T3): **T3 − T1**, where a positive value means worsening. Each model type is fitted twice, once with each set of inputs:

| Configuration | Inputs |
|---|---|
| **Clinical only** | baseline MDS-UPDRS III |
| **Clinical + gait** | baseline MDS-UPDRS III + walking speed, cadence, stride length and stride duration (weekly averages from a lower-back wearable) |

Both configurations are fitted with **Ridge regression** and **Random Forest** (scikit-learn). They are compared with two reference baselines:

- **No-change:** always predict 0.
- **Median-change:** always predict the median change in the training data.

The **primary result** is the paired difference in mean absolute error (MAE) between the clinical-only and clinical + gait models. It is tested with a Nadeau–Bengio corrected resampled t-test across 25 cross-validation folds and checked on a held-out test set with bootstrap 95% confidence intervals.

A **supplementary binary analysis** asks whether the models can identify **clinically meaningful worsening**: an increase of **at least 5 points**, based on the minimal clinically important worsening of 4.63 points reported by Horváth *et al.* (2015).

## 2. Dataset

**Mobilise-D Clinical Validation Study (CVS) dataset.** The dataset has repeated clinical assessments and digital mobility outcomes (DMOs) for people with PD and other conditions. The DMOs come from a single wearable sensor worn on the lower back. Assessments were made at visits T1 to T5.

* **Source and version:** Zenodo record 21060991, published 30 June 2026. https://zenodo.org/records/21060991
* **DOI:** [10.5281/zenodo.21060991](https://doi.org/10.5281/zenodo.21060991)
* **Citation:** C. Becker *et al.* (Mobilise-D Consortium), "Mobilise-D Clinical Validation Study (CVS) dataset," Zenodo, 2026.
* **License:** [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). Because of this license, **the raw data are not in this repository.** Download them from Zenodo yourself, following the steps in section 3.
* **Access:** public. No account or login is needed.
* **One independent case = one participant.** The analysis uses one row per participant, so the train/test split is at the participant level.

## 3. How to access the data

Both notebooks need the **same two files** from the Zenodo record:

| File (exact name) | Size | What it contains | Direct download |
|---|---|---|---|
| `Clinical Data.zip` | 5.2 MB | One CSV per clinical instrument across visits T1–T5. The notebooks use the cohort/site file (to find PD participants) and the MDS-UPDRS file (`T1-T5-study-instances-mds.csv`), which also holds the medication fields used in the exploratory notebook. | https://zenodo.org/records/21060991/files/Clinical%20Data.zip?download=1 |
| `Aggregated DMO Data.zip` | 4.7 MB | One nested zip per visit (`T1 Aggregated DMO Data.zip` … `T5 …`). The notebooks read the T1 weekly aggregates from inside it. | https://zenodo.org/records/21060991/files/Aggregated%20DMO%20Data.zip?download=1 |

The record's other files are **not needed**: `Walking Bout DMO Data.zip` (about 956 MB), `Main datasets for analysis.zip`, `Flowcharts.zip` and `ChangeLog.txt`. `Data Dictionary.zip` is helpful for looking up variable names such as `ws_1030_avg_w`, but the notebooks don't need it.

You can check your downloads against the MD5 checksums listed on the Zenodo record page.

### Important: filenames and unzipping

1. **Do not unzip either file.** The notebooks read both zips directly, including the T1 zip nested inside `Aggregated DMO Data.zip`.
2. **The filenames must match exactly, including the spaces:** `Clinical Data.zip` and `Aggregated DMO Data.zip`. The notebooks look for these names and stop with `FileNotFoundError` or `KeyError` if they differ.
3. **Check the file sizes.** If a download is only a few KB, Zenodo returned a web page instead of the file. Download it again, or use the API link `https://zenodo.org/api/records/21060991/files/Aggregated%20DMO%20Data.zip/content` (and similarly for the other file).
4. **Watch out for automatic renaming.** Some tools change the names when they save the files:

   | You might see | Caused by | Rename it to |
   |---|---|---|
   | `Clinical_20Data.zip`, `Aggregated_20DMO_20Data.zip` | Google Drive downloads (the space was URL-encoded as `%20` and then mangled) | `Clinical Data.zip`, `Aggregated DMO Data.zip` |
   | `Clinical%20Data.zip` | some browsers or `wget` without `-O` | `Clinical Data.zip` |
   | `Clinical Data (1).zip` | downloading or uploading a second copy | `Clinical Data.zip` (delete the old copy first) |

   How to rename:
   * **Windows:** right-click the file → **Rename**. Or in Command Prompt: `ren "Clinical_20Data.zip" "Clinical Data.zip"`
   * **macOS:** click the file in Finder and press **Return**. Or in Terminal: `mv Clinical_20Data.zip "Clinical Data.zip"`
   * **Linux:** `mv Clinical_20Data.zip "Clinical Data.zip"`
   * **Google Colab:** see section 5.

## 4. Repository map

```
.
├── README.md                          # this file
├── requirements.txt                   # packages for running locally in Jupyter
├── updrs_change_prediction.ipynb      # MAIN ANALYSIS: models, CV, paired test, held-out test,
│                                      #   binary analysis; Tables 1–3, S1 and Figures 1, 2, S1
├── exploratory_analyses.ipynb         # gait correlations and collinearity, medication state,
│                                      #   exclusions/attrition, noise control, stable-medication check
└── results/
    ├── figures/                       # PNG figures produced by the notebooks
    └── tables/                        # every table from both notebooks as CSV (see section 8)
```

Both notebooks are saved **with their outputs**, so every table and figure can be viewed on GitHub or in Colab without running anything. The data zips are listed in `.gitignore` so they can't be committed by accident.

## 5. Running in Google Colab (how the project was developed)

We developed and ran the project in **Google Colab** on a free **CPU** runtime. No GPU is needed. Colab already has every package the notebooks use (NumPy, pandas, SciPy, scikit-learn and Matplotlib), so there is nothing to install.

**Open a notebook.** Click a Colab badge at the top of this page. You can also go to [colab.research.google.com](https://colab.research.google.com) → **File → Open notebook → GitHub**, paste `00Cameron/parkinsons-gait-updrs-prediction`, and choose the notebook. To keep your own editable copy, use **File → Save a copy in Drive**.

**Each notebook runs on its own.** The exploratory notebook repeats the main notebook's data preparation and train/test split (same seed), so it doesn't depend on the main notebook having been run first. Each Colab session needs the two data zips, added with **one** of the three options below.

### Option A: Upload when prompted (the default)

1. Download the two zips to your computer (section 3) and check their names.
2. In Colab, choose **Runtime → Run all**.
3. The first code cell checks whether the zips are present. If they aren't, a **Choose Files** button appears under that cell. Select **both** files at once (hold Ctrl or Cmd), then wait until the upload reaches 100%.
4. The rest of the notebook then runs automatically.

### Option B: Download straight from Zenodo inside Colab (fastest, avoids renaming)

Add a new code cell **above** the first code cell, with this content, and run it before **Run all**:

```python
!wget -q -O "Clinical Data.zip"       "https://zenodo.org/api/records/21060991/files/Clinical%20Data.zip/content"
!wget -q -O "Aggregated DMO Data.zip" "https://zenodo.org/api/records/21060991/files/Aggregated%20DMO%20Data.zip/content"
!ls -l *.zip    # expect about 5.2 MB and 4.7 MB
```

The `-O` flag saves the files under the correct names, so the upload prompt is skipped.

### Option C: Keep the data in Google Drive (persists between sessions)

Files you upload to Colab are deleted when the runtime disconnects. To avoid uploading them again each time, put both zips in a Drive folder, for example `MyDrive/ENGG680/`. Then add this cell above the first code cell:

```python
from google.colab import drive
drive.mount('/content/drive')
DATA_DIR = "/content/drive/MyDrive/ENGG680"   # change to your folder
!cp "$DATA_DIR/Clinical Data.zip" "$DATA_DIR/Aggregated DMO Data.zip" /content/
!ls -l /content/*.zip
```

If Drive shows the files with mangled names such as `Clinical_20Data.zip`, the copy step can rename them for you:

```python
!cp "$DATA_DIR/Clinical_20Data.zip"            "/content/Clinical Data.zip"
!cp "$DATA_DIR/Aggregated_20DMO_20Data.zip"    "/content/Aggregated DMO Data.zip"
```

### Fixing names after uploading to Colab

If the files were uploaded under the wrong names, open the **Files** panel (the folder icon in the left sidebar). There you can right-click a file → **Rename file**, or run:

```python
!mv "Clinical_20Data.zip" "Clinical Data.zip"
!mv "Aggregated_20DMO_20Data.zip" "Aggregated DMO Data.zip"
```

Then rerun from the first code cell.

### Saving the figures from Colab

The main notebook saves its three PNG figures to the session's working folder, `/content`. Download them from the **Files** panel (right-click → **Download**) before the session ends. Copies from our run are already in `results/figures/`.

## 6. Running locally in Jupyter

We also ran both notebooks from start to finish in a fresh local environment, with no Colab. They completed with no errors, and the saved outputs in this repository come from that run. It used Python 3.12 with NumPy 2.5.5, pandas 3.1.1, SciPy 1.18.1, scikit-learn 1.9.1, Matplotlib 3.11.2 and nbconvert 7.17.2. Any recent Python 3 should work.

1. **Get the code.**
   ```bash
   git clone https://github.com/00Cameron/parkinsons-gait-updrs-prediction.git
   cd parkinsons-gait-updrs-prediction
   ```
   (Or click **Code → Download ZIP** on GitHub and unzip that, which unzips the code, not the data.)

2. **Create an environment and install the packages.**
   ```bash
   python3 -m venv venv
   source venv/bin/activate          # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
   If you use Anaconda, `conda create -n engg680 python=3.12`, then `conda activate engg680` and `pip install -r requirements.txt`.

3. **Put the data next to the notebooks.** Download the two zips (section 3) into the **repository folder**, the same folder as both `.ipynb` files. Don't unzip them, and check the names. From a terminal in the repository folder:
   ```bash
   curl -L -o "Clinical Data.zip"       "https://zenodo.org/api/records/21060991/files/Clinical%20Data.zip/content"
   curl -L -o "Aggregated DMO Data.zip" "https://zenodo.org/api/records/21060991/files/Aggregated%20DMO%20Data.zip/content"
   ```
   (`curl` is included with macOS, Linux and Windows 10/11. In Windows PowerShell, type `curl.exe` instead of `curl`.)

   Your folder should now look like this:
   ```
   parkinsons-gait-updrs-prediction/
   ├── updrs_change_prediction.ipynb
   ├── exploratory_analyses.ipynb
   ├── Clinical Data.zip
   ├── Aggregated DMO Data.zip
   └── ...
   ```

4. **Run them.**
   ```bash
   jupyter notebook
   ```
   Open either notebook, then choose **Run → Run All Cells** (in JupyterLab) or **Kernel → Restart & Run All** (in classic Notebook). VS Code's notebook editor works too: pick the `venv` interpreter as the kernel.

   To run both without opening a browser (this overwrites the saved outputs with your own run):
   ```bash
   jupyter nbconvert --to notebook --execute --inplace updrs_change_prediction.ipynb
   jupyter nbconvert --to notebook --execute --inplace exploratory_analyses.ipynb
   ```

**Note:** the first code cell contains `from google.colab import files`. This line only runs if the two zips are **missing**. Locally, if you see `ModuleNotFoundError: No module named 'google.colab'`, the notebook couldn't find the data: check the filenames and that the zips are in the same folder as the notebook.

## 7. What the notebooks do

Run the cells in order. Each numbered section matches a heading in the notebook. Tables are shown as pandas tables.

### `updrs_change_prediction.ipynb`: main analysis

1. **Setup and data loading:** imports, fixed seed (`SEED = 42`), the worsening threshold (`THRESHOLD = 5` points), and reading the zips.
2. **Build the matched dataset:** keeps PD participants only, takes valid T1 and T3 MDS-UPDRS III scores (0–132) and merges them with the T1 gait data by `participantid`. Of the 532 PD participants with baseline gait data, **422** have valid scores at both visits.
3. **Features, models and train/test split:** the four gait features (`ws_1030_avg_w`, `cadence_all_avg_w`, `strlen_1030_avg_w`, `strdur_all_avg_w`), an 80/20 participant-level split (**337 train / 85 test**), the outcome distribution in each subset, and the baseline-vs-change correlation on the training set.
4. **Repeated cross-validation:** 5-fold CV repeated 5 times (25 folds) on the training set. All models and both baselines use identical folds.
5. **Paired comparison:** the Nadeau–Bengio corrected resampled t-test on the per-fold MAE differences.
6. **Held-out test evaluation:** each model is refit on the full training set. Test MAE, RMSE and R² are reported. Bootstrap 95% CIs (5,000 resamples) are given for the effect of adding gait and for the advantage over the median baseline. The point estimates are the observed test-set differences. This section also makes Figure 1 and Figure 2, a four-panel plot of actual vs predicted change for every model (Ridge and Random Forest, each with clinical-only and clinical + gait inputs), with a table of the spread of each model's predictions.
7. **Supplementary binary analysis:** worsening of ≥ 5 points, with confusion matrices (Figure S1), accuracy, sensitivity, specificity, balanced accuracy and AUC (with bootstrap CI).

### `exploratory_analyses.ipynb`: supplementary checks

These analyses were **not used for model or feature selection**.

1. **Setup, data loading and matched dataset:** identical to the main notebook.
2. **Features, models, train/test split and CV helpers:** identical split (seed 42), so the training participants match.
3. **Gait features vs. change and collinearity:** Spearman correlations of all baseline gait features with the change (training set only), correlations among the four selected features, and variance inflation factors.
4. **Medication state at the two visits:** T1-vs-T3 crosstabs for `medica1l`, `clinst1l` and `levdop1l`, and the change in time since the last dose.
5. **Exclusions and attrition:** why participants were excluded (participant flow), and a comparison of included vs excluded participants at baseline (Mann–Whitney tests).
6. **Noise-feature control:** replaces the four gait features with four random-noise columns, to test whether the Random Forest improvement is specific to gait.
7. **Sensitivity analysis:** repeats the cross-validation on training participants whose `medica1l` status was the same at T1 and T3.

## 8. Expected outputs

**Main notebook** (`results/tables/`, `results/figures/`):

| Report item | File | Section |
|---|---|---|
| **Table 1:** CV MAE by model and baseline | `Table1_CV_MAE.csv` | 4 |
| **Table 2:** paired gait vs clinical-only comparison | `Table2_Paired_comparison.csv` | 5 |
| **Table 3:** test MAE / RMSE / R² | `Table3_Test_performance.csv` | 6 |
| Table 3 advantage over the median baseline (95% CI) | `Test_advantage_vs_median.csv` | 6 |
| Test effect of adding gait (95% CI) | `Test_gait_effect_CI.csv` | 6 |
| **Figure 1:** MAE by model, CV and test | `Figure1_MAE_comparison.png` | 6 |
| **Figure 2:** actual vs predicted change, all four models (2 × 2 panels) | `Actual_vs_Predicted.png`, `Actual_vs_predicted_summary.csv` | 6 |
| **Table S1:** binary classification at ≥ 5 points | `TableS1_Binary_classification.csv` | 7 |
| **Figure S1:** confusion matrices | `Binary_Confusion_Matrices.png` | 7 |
| Supporting tables | `Change_distribution.csv`, `Missing_values.csv`, `Train_vs_test_change.csv`, `Predictions_above_threshold.csv` | 2, 3, 6 |

**Exploratory notebook** (table files start with `S_`):

| Item | File | Section |
|---|---|---|
| Gait-feature correlations with change (chart + top 10 + the four selected) | `Supplementary_gait_correlations.png`, `S_Top_gait_correlations.csv`, `S_Selected_gait_correlations.csv` | 3 |
| Correlations among the selected gait features; VIF | `S_Gait_intercorrelations.csv`, `S_VIF.csv` | 3 |
| Medication crosstabs and number of changed statuses | `S_Crosstab_medica1l.csv`, `S_Crosstab_clinst1l.csv`, `S_Crosstab_levdop1l.csv`, `S_Medication_changes.csv` | 4 |
| Participant flow (exclusions) | `S_Participant_flow.csv` | 5 |
| Included vs excluded at baseline | `S_Included_vs_excluded.csv`, `S_MannWhitney_attrition.csv` | 5 |
| Noise-feature control | `S_Noise_control.csv` | 6 |
| Stable-medication sensitivity analysis | `S_Stable_med_CV.csv`, `S_Stable_med_paired.csv` | 7 |

### Headline values from our run

These used a fixed seed. Other library versions may differ slightly, so use them to check a reproduction.

**Regression (MDS-UPDRS III points):**

| Model | CV MAE (SD) | Test MAE | Test RMSE | Test R² | Test advantage over median baseline (95% CI) |
|---|---:|---:|---:|---:|---|
| Ridge – Clinical only | 8.72 (0.57) | 8.99 | 11.33 | 0.100 | 0.632 (−0.002 to 1.260) |
| Ridge – Clinical + Gait | 8.69 (0.55) | 9.45 | 11.66 | 0.045 | 0.169 (−0.633 to 0.967) |
| Random Forest – Clinical only | 9.00 (0.50) | 8.98 | 11.50 | 0.071 | 0.646 (−0.270 to 1.589) |
| Random Forest – Clinical + Gait | 8.69 (0.59) | 9.01 | 11.25 | 0.112 | 0.612 (−0.187 to 1.470) |
| No-change baseline | 9.17 (0.69) | 10.14 | 12.65 | −0.123 | — |
| Median-change baseline | 8.99 (0.67) | 9.62 | 12.13 | −0.034 | — |

* **Paired CV comparison** (positive = gait helped): Ridge +0.032 MAE (p = 0.83); Random Forest +0.310 (p = 0.15).
* **Test-set effect of adding gait:** Ridge −0.46 (95% CI −0.97 to +0.04); Random Forest −0.03 (95% CI −0.72 to +0.70).
* All four intervals for the advantage over the median baseline include zero. For Ridge clinical-only it only just does.

**Binary analysis (≥ 5 points; 43 of 85 test participants positive; always predicting worsening gives 50.6% accuracy):**

| Model | Accuracy | Sensitivity | Specificity | Balanced acc. | AUC (95% CI) |
|---|---:|---:|---:|---:|---|
| Ridge – Clinical only | 56.5% | 30.2% | 83.3% | 56.8% | 0.61 (0.49–0.73) |
| Ridge – Clinical + Gait | 45.9% | 18.6% | 73.8% | 46.2% | 0.57 (0.44–0.69) |
| Random Forest – Clinical only | 55.3% | 51.2% | 59.5% | 55.3% | 0.56 (0.44–0.69) |
| Random Forest – Clinical + Gait | 49.4% | 20.9% | 78.6% | 49.8% | 0.60 (0.48–0.72) |

**Exploratory checks:**

* **Exclusions:** 110 of 532 excluded. 108 had no valid T3 score, 3 had no valid T1 score, and 1 was missing both. Excluded participants had similar baseline UPDRS (p = 0.97) but slower walking speed (p = 0.014) and shorter stride length (p < 0.001).
* **Collinearity:** walking speed and stride length correlate at ρ = 0.86 (VIF about 34 and 32), and cadence has a VIF of 9.
* **Noise control:** random-noise columns improved Random Forest CV MAE by +0.048 (p = 0.76), against +0.310 for gait.
* **Stable medication** (318 of 337 training participants): Ridge +0.082 (p = 0.56), Random Forest +0.287 (p = 0.24).

**Conclusion:** adding the four gait features did not significantly improve prediction of the 12-month change in MDS-UPDRS III. Predictions were compressed toward the mean for every model (predicted SD 3.19 to 4.85 vs actual SD 11.93), and no model reliably identified clinically meaningful worsening.

![Figure 1: MAE comparison](results/figures/Figure1_MAE_comparison.png)

## 9. Reproducibility notes

* A fixed seed (`SEED = 42`) controls the train/test split, the CV folds, the Random Forest, the bootstrap and the noise columns. Rerunning with the same data and package versions gives the same numbers.
* The split is at the participant level (one row per participant, checked by an assertion in the code). All models and baselines share identical CV folds.
* The exploratory notebook repeats the same preparation and split, so its training participants are identical to the main notebook's.
* The gait-feature correlations use only the training participants, so the test set is never examined before evaluation.

## 10. Responsible use and limitations

* The dataset authors de-identified the data. We made no attempt to link records to outside data, and we do not redistribute the raw data.
* The test set is small (85 participants), so the confidence intervals are wide. By chance, the test set also worsened more than the training set (mean change 4.19 vs 2.29).
* MDS-UPDRS III was not always measured in the same medication state at T1 and T3, which adds noise to the change score.
* Excluded participants walked more slowly at baseline, so the analysed sample may be biased toward better walkers.
* The four gait features overlap heavily, so they carry less independent information than their number suggests.
* The 5-point threshold is based on the published minimal clinically important worsening; the binary results still need validation in an independent cohort.
* This is research code only, **not validated for clinical use.**

## 11. Citation and license

If you use this work, please cite the dataset and follow its CC BY-NC-ND 4.0 terms:

* Mobilise-D Consortium (C. Becker *et al.*), "Mobilise-D Clinical Validation Study (CVS) dataset," Zenodo, 2026. doi:[10.5281/zenodo.21060991](https://doi.org/10.5281/zenodo.21060991)

Other references used in the methods:

* C. G. Goetz *et al.*, "Movement Disorder Society-sponsored revision of the Unified Parkinson's Disease Rating Scale (MDS-UPDRS): Scale presentation and clinimetric testing results," *Movement Disorders*, 23(15), 2129–2170, 2008.
* C. Mazzà *et al.*, "Technical validation of real-world monitoring of gait: a multicentric observational study," *BMJ Open*, 11(12), e050785, 2021.
* F. Pedregosa *et al.*, "Scikit-learn: Machine learning in Python," *JMLR*, 12, 2825–2830, 2011.
* C. Nadeau and Y. Bengio, "Inference for the generalization error," *Machine Learning*, 52(3), 239–281, 2003.
* K. Horváth *et al.*, "Minimal clinically important difference on the Motor Examination part of MDS-UPDRS," *Parkinsonism & Related Disorders*, 21(12), 1421–1426, 2015. doi:[10.1016/j.parkreldis.2015.10.006](https://doi.org/10.1016/j.parkreldis.2015.10.006)
