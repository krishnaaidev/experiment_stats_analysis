# Experiment Statistics with Visualization (Google Colab)

This repository contains a **Google Colab notebook** that performs statistical analysis (mean, median, mode, independent t‑test, p‑value) and generates **visualizations** (histograms, boxplots, Q‑Q plot, mean with error bars) on an experiment dataset.

## Files

- `Experiment_Stats_Visualization.ipynb` – main notebook (open directly in Colab)
- `stats_report.md` – extracted summary report
- `requirements.txt` – Python dependencies (for local runs)
- `.gitignore` – standard Python ignores

## Run Locally (optional)

```bash
pip install -r requirements.txt
jupyter notebook Experiment_Stats_Visualization.ipynb

## Results

Descriptive statistics (mean, median, mode) printed and saved in report.
T‑test shows whether the treatment group differs significantly from control (p < 0.05).
All visualizations are displayed inline.

## Data

The notebook generates synthetic data (normal distributions with different means). Replace the control and treatment arrays with your own CSV upload in Colab.

## License

### 2.2 `requirements.txt`
numpy==1.24.3
scipy==1.10.1
matplotlib==3.7.1


### 2.3 `.gitignore`
.ipynb_checkpoints/
pycache/
*.pyc
.DS_Store
*.log


---

## 3. Step‑by‑Step: Push to GitHub

1. **Download the Colab notebook**  
   In Colab: `File → Download → Download .ipynb`  
   Save as `Experiment_Stats_Visualization.ipynb`.

2. **Create a new repository on GitHub** (e.g., `experiment_stats_analysis`). Do **not** add a README or .gitignore yet.

3. **Prepare local folder**  
   ```bash
   mkdir experiment_stats_analysis
   cd experiment_stats_analysis