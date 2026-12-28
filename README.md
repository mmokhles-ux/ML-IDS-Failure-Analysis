# Explainable Failure Analysis and Threshold-Based Mitigation in ML-Based Intrusion Detection Systems

## Overview

This repository contains the experimental implementation of a failure analysis and threshold-based mitigation approach for machine learning-based intrusion detection systems (ML-IDS).

The study investigates whether recurring false-negative (FN) and false-positive (FP) errors form identifiable clusters and whether SHAP-based explanations can help characterise these failure patterns. It further evaluates whether cluster-guided threshold adjustments can reduce misclassifications without retraining the models or relabelling samples.

The experiments use the CIC-IDS2017 dataset and evaluate two machine learning classifiers: LightGBM and XGBoost.

## Research Objectives

The study aims to:

- Identify and characterise recurring FN and FP patterns in ML-IDS.
- Investigate whether SHAP-based explanations can reveal recurring misclassification patterns.
- Group similar misclassification errors through failure-mode clustering.
- Evaluate cluster-guided threshold adjustments as a potential mitigation strategy.
- Compare the proposed approach with baseline thresholding strategies.

## Experimental Workflow

The experimental implementation covers the following stages:

1. **Dataset preparation:** Data loading, quality assessment, preprocessing and feature selection.
2. **Model training:** Training LightGBM and XGBoost classifiers.
3. **Failure identification:** Extracting and analysing false-negative and false-positive predictions.
4. **Failure-mode clustering:** Applying clustering to traffic-feature and SHAP-based representations of misclassified samples.
5. **Explainability analysis:** Examining feature contributions and recurring error patterns using SHAP.
6. **Threshold-based mitigation:** Evaluating cluster-guided threshold adjustments against baseline strategies.
7. **Performance evaluation:** Comparing detection performance using standard classification metrics.

## Repository Contents

- `main_experiment.ipynb` — Main experimental notebook containing the implementation of the proposed approach.

Additional result files and documentation may be added as the project develops.

## Dataset

The experiments use the **CIC-IDS2017** dataset developed by the Canadian Institute for Cybersecurity.

The dataset is not included in this repository. It can be obtained from the official source:

https://www.unb.ca/cic/datasets/ids-2017.html

Users must download the dataset and configure the appropriate file path in the notebook before running the experiments.

## Requirements

The implementation uses Python and the following major libraries:

- NumPy
- Pandas
- Scikit-learn
- LightGBM
- XGBoost
- SHAP
- Matplotlib
- Seaborn
- Optuna

The required packages can be installed in Google Colab or a compatible Python environment.

## Running the Experiment

The notebook is designed to run in Google Colab.

1. Clone or download this repository.
2. Open `main_experiment.ipynb` in Google Colab.
3. Install the required Python packages.
4. Download the CIC-IDS2017 dataset.
5. Configure the dataset path in the notebook.
6. Execute the notebook cells in sequence.

For reproducibility, use the experimental configuration and random seeds specified in the notebook. Ensure that development-mode settings are disabled when reproducing the full experiment.

## Reproducibility

This repository provides the implementation of the data preparation, model training, failure-mode clustering, SHAP-based analysis and threshold-based mitigation procedures.

The notebook is intended to support independent examination and reproduction of the experimental workflow. Actual results may vary depending on the software environment and experimental configuration.

## Citation

If you use this code in your research, please cite the associated research article. Full citation details will be added following publication.

## License

The licensing terms for reuse and redistribution will be specified in this repository.
