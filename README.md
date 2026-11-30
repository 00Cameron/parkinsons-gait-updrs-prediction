# Can wearable gait data improve predictions of longitudinal motor change in Parkinson's disease?

**Team:** Sophia Trombetta, Krina Liaridis, Isabel Cameron, Sherri Tabinski | **Course:** ENGG 680 Final Project, F26

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/00Cameron/parkinsons-gait-updrs-prediction/blob/main/parkinsons_gait_updrs_prediction.ipynb)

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

## 2. Dataset

**Mobilise-D Clinical Validation Study (CVS) dataset.** The dataset has repeated clinical assessments and digital mobility outcomes (DMOs) for people with PD and other conditions. The DMOs come from a single wearable sensor worn on the lower back. Assessments were made at visits T1 to T5.

* **Source and version:** Zenodo record 21060991, published 30 June 2026. https://zenodo.org/records/21060991
* **DOI:** [10.5281/zenodo.21060991](https://doi.org/10.5281/zenodo.21060991)
* **Citation:** C. Becker *et al.* (Mobilise-D Consortium), "Mobilise-D Clinical Validation Study (CVS) dataset," Zenodo, 2026.
* **License:** [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). Because of this license, **the raw data are not in this repository.** Download them from Zenodo yourself, following the steps in section 3.
* **Access:** public. No account or login is needed.
* **One independent case = one participant.** The analysis uses one row per participant, so the train/test split is at the participant level.

## 3. How to access the data

The notebook needs **only two files** from the Zenodo record:

| File (exact name) | Size | What it contains | Direct download |
|---|---|---|---|
| `Clinical Data.zip` | 5.2 MB | One CSV per clinical instrument across visits T1–T5. The notebook uses the cohort/site file (to find PD participants) and the MDS-UPDRS file (`T1-T5-study-instances-mds.csv`). | https://zenodo.org/records/21060991/files/Clinical%20Data.zip?download=1 |
| `Aggregated DMO Data.zip` | 4.7 MB | One nested zip per visit (`T1 Aggregated DMO Data.zip` … `T5 …`). The notebook reads the T1 weekly aggregates from inside it. | https://zenodo.org/records/21060991/files/Aggregated%20DMO%20Data.zip?download=1 |

The record's other files are **not needed**: `Walking Bout DMO Data.zip` (about 956 MB), `Main datasets for analysis.zip`, `Flowcharts.zip` and `ChangeLog.txt`. `Data Dictionary.zip` is helpful for looking up variable names such as `ws_1030_avg_w`, but the notebook doesn't need it.

### Important: filenames and unzipping

1. **Do not unzip either file.** The notebook reads both zips directly, including the T1 zip nested inside `Aggregated DMO Data.zip`.
2. **The filenames must match exactly, including the spaces:** `Clinical Data.zip` and `Aggregated DMO Data.zip`. The notebook looks for these names and stops with `FileNotFoundError` or `KeyError` if they differ.
3. **Watch out for automatic renaming.** Some tools change the names when they save the files:

   | You might see | Caused by | Rename it to |
   |---|---|---|
   | `Clinical_20Data.zip`, `Aggregated_20DMO_20Data.zip` | Google Drive downloads (the space was URL-encoded as `%20` and then mangled) | `Clinical Data.zip`, `Aggregated DMO Data.zip` |
   | `Clinical%20Data.zip` | some browsers or `wget` without `-O` | `Clinical Data.zip` |
   | `Clinical Data (1).zip` | downloading or uploading a second copy | `Clinical Data.zip` (delete the old copy first) |

   How to rename:
   * **Windows:** right-click the file → **Rename**. Or in Command Prompt: `ren "Clinical_20Data.zip" "Clinical Data.zip"`
   * **macOS:** click the file in Finder and press **Return**. Or in Terminal: `mv Clinical_20Data.zip "Clinical Data.zip"`
   * **Linux:** `mv Clinical_20Data.zip "Clinical Data.zip"`
   * **Google Colab:** see Option C in section 5.

## 4. Repository map

```
.
├── README.md                                  # this file
├── requirements.txt                           # packages for running locally in Jupyter
├── parkinsons_gait_updrs_prediction.ipynb     # the full analysis (saved with outputs from our run)
└── figures/                                   # PNG figures produced by the notebook
    ├── Figure1_MAE_comparison.png
    ├── Actual_vs_Predicted_RF.png
    └── Binary_Confusion_Matrices_Clear.png
```

The data zips are listed in `.gitignore` so they can't be committed by accident.

## 5. Running in Google Colab (how the project was developed)

We developed and ran the project in **Google Colab** on a free **CPU** runtime. No GPU is needed. Colab already has every package the notebook uses (NumPy, pandas, SciPy, scikit-learn and Matplotlib), so there is nothing to install.

**Open the notebook.** Click the **Open in Colab** badge at the top of this page. You can also go to [colab.research.google.com](https://colab.research.google.com) → **File → Open notebook → GitHub**, paste `00Cameron/parkinsons-gait-updrs-prediction`, and choose `parkinsons_gait_updrs_prediction.ipynb`. To keep your own editable copy, use **File → Save a copy in Drive**.

Then get the two data zips into the Colab session using **one** of the three options below.

### Option A: Upload when prompted (the default)

1. Download the two zips to your computer (section 3) and check their names.
2. In Colab, choose **Runtime → Run all**.
3. The first code cell checks whether the zips are present. If they aren't, a **Choose Files** button appears under that cell. Select **both** files at once (hold Ctrl or Cmd), then wait until the upload reaches 100%.
4. The rest of the notebook then runs automatically.

### Option B: Download straight from Zenodo inside Colab (fastest, avoids renaming)

Add a new code cell **above** the first code cell, with this content, and run it before **Run all**:

```python
!wget -q -O "Clinical Data.zip"       "https://zenodo.org/records/21060991/files/Clinical%20Data.zip?download=1"
!wget -q -O "Aggregated DMO Data.zip" "https://zenodo.org/records/21060991/files/Aggregated%20DMO%20Data.zip?download=1"
!ls -l *.zip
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

The notebook saves its PNG figures to the session's working folder, `/content`. Download them from the **Files** panel (right-click → **Download**) before the session ends.

## 6. Running locally in Jupyter

We also ran the notebook from start to finish in a fresh local environment, with no Colab. It completed with no errors, and every printed result matched our Colab outputs. That run used Python 3.12 with NumPy 2.5.5, pandas 3.1.1, SciPy 1.18.1, scikit-learn 1.9.1, Matplotlib 3.11.2 and nbconvert 7.17.2. Any recent Python 3 should work.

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

3. **Put the data next to the notebook.** Download the two zips (section 3) into the **same folder as `parkinsons_gait_updrs_prediction.ipynb`**. Don't unzip them, and check the names. From a terminal in the repository folder:
   ```bash
   curl -L -o "Clinical Data.zip"       "https://zenodo.org/records/21060991/files/Clinical%20Data.zip?download=1"
   curl -L -o "Aggregated DMO Data.zip" "https://zenodo.org/records/21060991/files/Aggregated%20DMO%20Data.zip?download=1"
   ```
   (`curl` is included with macOS, Linux and Windows 10/11. In Windows PowerShell, type `curl.exe` instead of `curl`.)

   Your folder should now look like this:
   ```
   parkinsons-gait-updrs-prediction/
   ├── parkinsons_gait_updrs_prediction.ipynb
   ├── Clinical Data.zip
   ├── Aggregated DMO Data.zip
   └── ...
   ```

4. **Run it.**
   ```bash
   jupyter notebook parkinsons_gait_updrs_prediction.ipynb
   ```
   Then choose **Run → Run All Cells** (in JupyterLab) or **Kernel → Restart & Run All** (in classic Notebook). VS Code's notebook editor works too: pick the `venv` interpreter as the kernel.

   To run it without opening a browser:
   ```bash
   jupyter nbconvert --to notebook --execute parkinsons_gait_updrs_prediction.ipynb --output executed.ipynb
   ```

**Note:** the first code cell contains `from google.colab import files`. This line only runs if the two zips are **missing**. Locally, if you see `ModuleNotFoundError: No module named 'google.colab'`, the notebook couldn't find the data: check the filenames and that the zips are in the same folder as the notebook.

## 7. What the notebook does

Run the cells in order. Each numbered section matches a heading in the notebook.

1. **Setup and data loading:** imports, fixed seed (`SEED = 42`), the worsening threshold (`THRESHOLD = 10` points), and reading the zips.
2. **Build the matched dataset:** keeps PD participants only, takes valid T1 and T3 MDS-UPDRS III scores (scores below 0 are treated as missing) and merges them with the T1 gait data by `participantid`. Of the 532 PD participants with baseline gait data, **422** have valid scores at both visits.
3. **Features, models and train/test split:** the four gait features (`ws_1030_avg_w`, `cadence_all_avg_w`, `strlen_1030_avg_w`, `strdur_all_avg_w`) and an 80/20 participant-level split (**337 train / 85 test**).
4. **Repeated cross-validation:** 5-fold CV repeated 5 times (25 folds) on the training set. All models and both baselines use identical folds.
5. **Paired comparison:** the Nadeau–Bengio corrected resampled t-test on the per-fold MAE differences.
6. **Held-out test evaluation:** each model is refit on the full training set. Test MAE, RMSE and R² are reported, with 5,000-sample bootstrap 95% CIs. This section also makes Figure 1 and the actual-vs-predicted plot.
7. **Supplementary binary analysis (exploratory):** worsening of ≥ 10 points, with confusion matrices, sensitivity, specificity and AUC (with bootstrap CI).
8. **Exploratory analyses:** (a) correlations between all baseline gait features and the change, computed on the training set only; (b) how often medication state differed between the T1 and T3 visits.

## 8. Expected outputs

| Report item | File / output | Generated in |
|---|---|---|
| **Primary result: CV MAE and the paired gait-vs-clinical comparison** | printed tables | sections 4–5 |
| **Held-out test MAE / RMSE / R² and bootstrap CIs** | printed tables | section 6 |
| Figure 1: MAE by model (CV and test) with both baselines | `Figure1_MAE_comparison.png` | section 6 |
| Actual vs predicted change (Random Forest, clinical only) | `Actual_vs_Predicted_RF.png` | section 6 |
| Confusion matrices for ≥ 10-point worsening | `Binary_Confusion_Matrices_Clear.png` | section 7 |
| Gait-feature correlations bar chart | shown in the notebook only (not saved to a file) | section 8a |
| Medication-state crosstabs | printed tables | section 8b |

**Headline values from our run.** These used a fixed seed. Other library versions may differ slightly, so use them to check a reproduction.

| Model | CV MAE (SD) | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|---:|
| Ridge – Clinical only | 8.72 (0.56) | 8.99 | 11.33 | 0.100 |
| Ridge – Clinical + Gait | 8.69 (0.54) | 9.45 | 11.66 | 0.045 |
| Random Forest – Clinical only | 9.00 (0.49) | 8.98 | 11.50 | 0.071 |
| Random Forest – Clinical + Gait | 8.69 (0.58) | 9.01 | 11.25 | 0.112 |
| No-change baseline | 9.17 (0.67) | 10.14 | 12.65 | −0.123 |
| Median-change baseline | 8.99 (0.65) | 9.62 | 12.13 | −0.034 |

* **Paired CV comparison** (positive = gait helped): Ridge +0.03 MAE (p = 0.83); Random Forest +0.31 MAE (p = 0.15).
* **Test-set effect of adding gait:** Ridge −0.46 (95% CI −0.97 to +0.04); Random Forest −0.04 (95% CI −0.72 to +0.70).
* **Conclusion:** adding the four gait features did not significantly improve prediction. All models beat the no-change baseline by only a small margin, and the predictions were compressed toward the mean (predicted SD 4.85 vs actual SD 11.93).

![Figure 1: MAE comparison](figures/Figure1_MAE_comparison.png)

## 9. Reproducibility notes

* A fixed seed (`SEED = 42`) controls the train/test split, the CV folds, the Random Forest and the bootstrap. Rerunning with the same data and package versions gives the same numbers.
* The split is at the participant level (one row per participant, checked by an assertion in the code). All models and baselines share identical CV folds.
* The exploratory gait-feature correlations (section 8a) use only the training participants, so the test set is never examined before evaluation.

## 10. Responsible use and limitations

* The dataset authors de-identified the data. We made no attempt to link records to outside data, and we do not redistribute the raw data.
* The test set is small (85 participants, of whom 25 had substantial worsening), so the confidence intervals are wide.
* MDS-UPDRS III was not always measured in the same medication state at T1 and T3 (see section 8b), which adds noise to the change score.
* The 10-point threshold is an exploratory cut-off, not a validated clinical definition.
* This is research code only, **not validated for clinical use.**

## 11. Citation and license

If you use this work, please cite the dataset and follow its CC BY-NC-ND 4.0 terms:

* Mobilise-D Consortium (C. Becker *et al.*), "Mobilise-D Clinical Validation Study (CVS) dataset," Zenodo, 2026. doi:[10.5281/zenodo.21060991](https://doi.org/10.5281/zenodo.21060991)

Other references used in the methods:

* C. G. Goetz *et al.*, "Movement Disorder Society-sponsored revision of the Unified Parkinson's Disease Rating Scale (MDS-UPDRS): Scale presentation and clinimetric testing results," *Movement Disorders*, 23(15), 2129–2170, 2008.
* C. Mazzà *et al.*, "Technical validation of real-world monitoring of gait: a multicentric observational study," *BMJ Open*, 11(12), e050785, 2021.
* F. Pedregosa *et al.*, "Scikit-learn: Machine learning in Python," *JMLR*, 12, 2825–2830, 2011.
* C. Nadeau and Y. Bengio, "Inference for the generalization error," *Machine Learning*, 52(3), 239–281, 2003.
