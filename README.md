# Participant-Independent Evaluation of Speech-Task Transfer and Two-Task Training for Parkinson's Disease Classification

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24579966.svg)](https://doi.org/10.5281/zenodo.24579966)
[![Code license: MIT](https://img.shields.io/badge/code-MIT-blue.svg)](LICENSE)
[![Results license: CC BY 4.0](https://img.shields.io/badge/results-CC%20BY%204.0-lightgrey.svg)](LICENSE-CC-BY-4.0.md)

Code and aggregate results for a study of **participant-independent Parkinson's
disease (PD) classification from speech**, using the public
[MDVR-KCL](https://doi.org/10.5281/zenodo.2867216) dataset.

The study asks two questions:

1. **Speech-task transfer:** does a classifier trained on one speech task
   (read text or spontaneous dialogue) still work on the other task?
2. **Two-task training:** does training on both tasks together help?

This repository mirrors version **1.0.0** of the archived Zenodo record
[10.5281/zenodo.24579966](https://doi.org/10.5281/zenodo.24579966). Please cite
the DOI (see [Citation](#citation)).

## Study design

| Item | Setting |
|---|---|
| Dataset | MDVR-KCL, 36 participants with both ReadText and SpontaneousDialogue recordings (one ReadText-only participant excluded from the paired analysis) |
| Validation | 5 repeats × 5-fold **participant-independent** cross-validation (`StratifiedGroupKFold`, no participant in both train and test) |
| Features | MFCC and eGeMAPS |
| Classifiers | Logistic regression and RBF-SVM, hyper-parameters tuned in a nested, group-aware inner loop |
| Metrics | Balanced accuracy (primary), accuracy, sensitivity, specificity, MCC, ROC-AUC |
| Statistics | Corrected repeated-CV paired t-tests with Holm adjustment |

Experiments:

| ID | Train → Test |
|---|---|
| E1 | ReadText → ReadText |
| E2 | Dialogue → Dialogue |
| E3 | ReadText → Dialogue |
| E4 | Dialogue → ReadText |
| E5 | ReadText + Dialogue → each task separately, and a participant-level mean score |

## Main results (balanced accuracy, mean over 25 folds)

| Experiment | MFCC + LR | MFCC + SVM | eGeMAPS + LR | eGeMAPS + SVM |
|---|---|---|---|---|
| E1 ReadText → ReadText | 0.616 | 0.646 | 0.777 | **0.800** |
| E2 Dialogue → Dialogue | 0.632 | 0.576 | **0.702** | 0.653 |
| E3 ReadText → Dialogue | 0.622 | 0.684 | **0.710** | 0.690 |
| E4 Dialogue → ReadText | 0.624 | 0.630 | **0.752** | 0.682 |
| E5 two-task, participant mean | 0.666 | 0.713 | **0.769** | 0.723 |

Source: [`aggregate_results/mdvr_kcl_baseline_summary.csv`](aggregate_results/mdvr_kcl_baseline_summary.csv)
and [`aggregate_results/mdvr_kcl_E5_summary.csv`](aggregate_results/mdvr_kcl_E5_summary.csv).

eGeMAPS features beat MFCC in every setting. **No paired comparison was
statistically significant after Holm adjustment** (160 tests; smallest Holm
p = 0.455), see [`statistical_recheck/`](statistical_recheck/).

## Repository layout

```
.
├── aggregate_results/      Repeat-level metrics, summaries, paired comparisons,
│                           software environment (FINAL_SOFTWARE_ENVIRONMENT.json)
├── statistical_recheck/    Final corrected repeated-CV tests with Holm adjustment
├── source_code/            Python source exported from the analysis notebook
│   ├── ALL_TRAINING_AND_SPLIT_CELLS.txt   Feature tables, participant-grouped splits,
│   │                                      E1–E4 training/evaluation, statistics
│   ├── E5_Cell156_FULL_SOURCE.txt         E5 two-task nested group-aware training
│   └── LEAKAGE_AUDIT_SOURCE_CELLS.txt     Checks that no participant leaks across folds
├── licenses/               License texts exactly as shipped in the Zenodo package
├── release_metadata/       Zenodo package README/CITATION, SHA256SUMS, preflight audit
├── CITATION.cff
├── LICENSE                 MIT (source code)
├── LICENSE-CC-BY-4.0.md    CC BY 4.0 (results and documentation)
└── requirements.txt
```

All files in `aggregate_results/`, `statistical_recheck/`, `source_code/` and
`licenses/` are byte-identical to the Zenodo package. You can check this with:

```bash
grep -vE " (README.md|CITATION.cff)$" release_metadata/SHA256SUMS.txt | sha256sum -c
```

## How to use

### Explore the results (no data needed)

```bash
pip install pandas
python -c "import pandas as pd; print(pd.read_csv('aggregate_results/mdvr_kcl_E5_summary.csv'))"
```

### Re-run the analysis

The source files are **exports of Google Colab notebook cells** (Python code
saved as `.txt`, with a `CELL INDEX` header per cell). They are not a
packaged command-line tool. To reproduce the pipeline:

1. Install the recorded environment: `pip install -r requirements.txt`
   (Python 3.13; the original run used Google Colab, CPU only).
2. Download MDVR-KCL from <https://doi.org/10.5281/zenodo.2867216>.
3. Build the recording table and extract features (`mdvr_kcl_mfcc_features.csv`
   with librosa, `mdvr_kcl_egemaps_features.csv` with openSMILE eGeMAPS) as
   in `ALL_TRAINING_AND_SPLIT_CELLS.txt`.
4. Set the `BASE` path in each cell (local paths were redacted as
   `[LOCAL_DRIVE_PATH_REDACTED]`) to your working folder.
5. Run the cells in order of their `CELL INDEX`: splits and E1–E4 from
   `ALL_TRAINING_AND_SPLIT_CELLS.txt`, then E5 from `E5_Cell156_FULL_SOURCE.txt`,
   then the checks in `LEAKAGE_AUDIT_SOURCE_CELLS.txt`.

Results may differ slightly from the published tables because of library
versions and random seeds.

## Data protection

This repository contains **source code and aggregate results only**. It does
not include raw audio, participant-level predictions, participant splits,
clinical metadata or participant-level feature tables. Get the audio from the
original MDVR-KCL record and follow its terms of use.

## Limitations

The statistical re-check recomputes comparisons from saved fold-level metrics.
It is not an independent re-run of the raw-audio pipeline, and it is not
external validation. The sample is small (36 participants), and balanced accuracy varies
considerably between folds (standard deviation up to about 0.2).

## Citation

If you use this code or these results, please cite:

> Alhawiti, K. M. (2026). *Participant-Independent Evaluation of Speech-Task
> Transfer and Two-Task Training for Parkinson's Disease Classification: Code
> and Aggregate Results* (Version 1.0.0) [Software]. Zenodo.
> https://doi.org/10.5281/zenodo.24579966

```bibtex
@software{alhawiti_2026_24579966,
  author    = {Alhawiti, Khaled M.},
  title     = {Participant-Independent Evaluation of Speech-Task Transfer and
               Two-Task Training for Parkinson's Disease Classification:
               Code and Aggregate Results},
  year      = {2026},
  publisher = {Zenodo},
  version   = {1.0.0},
  doi       = {10.5281/zenodo.24579966},
  url       = {https://doi.org/10.5281/zenodo.24579966}
}
```

Please also cite the MDVR-KCL dataset:

> Jaeger, H., Trivedi, D., & Stadtschnitzer, M. (2019). *Mobile Device Voice
> Recordings at King's College London (MDVR-KCL) from both early and advanced
> Parkinson's disease patients and healthy controls*. Zenodo.
> https://doi.org/10.5281/zenodo.2867216

GitHub also shows a "Cite this repository" button generated from
[`CITATION.cff`](CITATION.cff).

## License

- Source code: [MIT](LICENSE)
- Aggregate results, tables and documentation: [CC BY 4.0](LICENSE-CC-BY-4.0.md)

## Author

Khaled M. Alhawiti, University of Tabuk ·
ORCID [0009-0005-4529-1301](https://orcid.org/0009-0005-4529-1301)
