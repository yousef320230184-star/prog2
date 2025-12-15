# UNSW-NB15 — Intrusion Detection Preprocessing & Modeling

This repository contains data preprocessing, visualization, and model development for experiments using the UNSW-NB15 dataset. The project focuses on building and evaluating autoencoder-based models for anomaly/intrusion detection.

**Contents**
- `1_preprocessing.ipynb` — data cleaning, feature selection and saved cleaned dataset.
- `2_visualization.ipynb` — exploratory data analysis and visualizations.
- `3_model_development.ipynb` — model architectures, training loops, and evaluation.
- `cleaned_data.csv` — processed dataset produced by the preprocessing notebook.
- `best_autoencoder_model.h5`, `cnn_lstm_autoencoder_final.h5` — trained model artifacts.
- `UNSW_NB15_*` and `NUSW-NB15_features.csv` — original dataset CSVs and feature lists.
- `requirements.txt` — Python dependencies required to run the notebooks.
- `LICENSE` — repository license.
- `logs/` — TensorBoard logs created during training.

**Setup**

1. Create and activate a Python virtual environment (recommended):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Start Jupyter Lab or Notebook and open the notebooks:

```powershell
jupyter lab
```

**Usage**
- Run `1_preprocessing.ipynb` to reproduce `cleaned_data.csv` and preprocessing artifacts.
- Run `2_visualization.ipynb` to explore the processed data and plots.
- Run `3_model_development.ipynb` to train or evaluate models. Training can generate model files in the repo root and logs in `logs/`.

**Notes**
- Large dataset files and trained model artifacts are generally ignored by `.gitignore`. If you want to commit any specific data or model file, update `.gitignore` accordingly.
- The repository contains example trained models (`*.h5`). If these files are large, consider hosting them in an external release or dataset storage and add download instructions here.

**Reproducibility**
- Ensure the `requirements.txt` environment is used to avoid dependency drift.
- Use the same random seeds and dataset splits from the notebooks when comparing results.

**License**
See the `LICENSE` file for licensing terms.

If you'd like, I can also create a short `CONTRIBUTING.md` or add example commands to run training non-interactively.  