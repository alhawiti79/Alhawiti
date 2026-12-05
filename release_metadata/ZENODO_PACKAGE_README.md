# MDVR-KCL Parkinson's Disease Classification

## Study
Participant-independent evaluation of speech-task transfer and two-task
training for Parkinson's disease classification using acoustic features.

## Dataset
The analysis uses the publicly available MDVR-KCL dataset:
https://doi.org/10.5281/zenodo.2867216

The paired analysis includes 36 participants with both ReadText and
SpontaneousDialogue recordings. One ReadText-only participant was not
included in the paired analysis.

## Evaluation design
- Five repeats of five-fold participant-independent cross-validation.
- E1–E4: within-task and cross-task evaluation.
- E5: combined two-task training, with task-specific and participant-mean
  evaluations.
- Acoustic feature sets: MFCC and eGeMAPS.
- Classifiers: logistic regression and RBF-SVM.

## Statistical analysis
Corrected repeated-cross-validation comparisons and Holm adjustment are
provided in the statistical re-check folder. No comparison was statistically
significant after Holm adjustment in the reported re-check.

## Contents
- aggregate_results/: aggregate repeat-level and summary results.
- statistical_recheck/: final corrected statistical re-check outputs.
- source_code/: source exports that passed the automated preflight checks.
- licenses/: software and aggregate-results license texts.

## Data protection
This release package is intended to contain source code and aggregate results
only. It does not intentionally include raw audio, participant-level
predictions, participant splits, clinical metadata, or participant-level
feature tables. Please inspect the package contents before public release.

## Reproducibility limitations
The statistical re-check recomputes comparisons from saved fold-level
metrics. It is not an independent re-execution of the raw-audio pipeline
and does not constitute external validation.

## Citation
Alhawiti, K. M. (2026). Participant-Independent Evaluation of Speech-Task
Transfer and Two-Task Training for Parkinson's Disease Classification
Using Acoustic Features. Zenodo record DOI to be added after publication.

## Licenses
- Source code: MIT License.
- Aggregate statistical tables and documentation: CC BY 4.0.
