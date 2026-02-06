# Robust Hybrid Intrusion Detection System (IDS)

This project implements a hybrid IDS that combines supervised classification and anomaly detection, then evaluates robustness under adversarial perturbations. It includes configurable preprocessing, model selection, calibration, ablation studies, and detailed evaluation outputs (AUC, confusion matrices, ROC curves).

## Dataset

Recommended dataset: UNSW-NB15. Place the CSV files in the data directory with these names:

- data/UNSW_NB15_training-set.csv
- data/UNSW_NB15_testing-set.csv

The default config expects a `label` column as the target and will drop the `id` column if present. Update config.yaml if your dataset uses different column names.

## Quick Start

1. Install dependencies.
2. Update config.yaml if needed.
3. Run the pipeline:

```
python -m src.main --config config.yaml
```

Artifacts and metrics are saved to the artifacts directory.

## Outputs

- artifacts/reports/metrics.json: full metrics (clean, adversarial, ablation)
- artifacts/models/hybrid_detector.joblib: trained detector

## Project Structure

- src/main.py: Orchestrates training, evaluation, and adversarial testing
- src/train.py: Training and thresholding logic
- src/evaluate.py: Clean and adversarial evaluation
- src/models.py: Hybrid detector and model definitions
- src/adversarial.py: Adversarial perturbations
- src/experiments.py: Ablation studies
- config.yaml: Configuration settings
- report.md: Full project report
# ids-proj
