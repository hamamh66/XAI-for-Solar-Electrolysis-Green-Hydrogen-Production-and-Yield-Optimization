# Interpretable AI for Solar-Electrolysis Green Hydrogen Production and Yield Optimization

A reproducible, physics-informed and explainable machine learning framework for forecasting and optimizing green hydrogen production from solar-powered electrolysis under environmental variability.

---

## Overview

This repository provides a complete experimental pipeline to:

- Acquire **public solar and meteorological data** (NASA POWER API)
- Estimate **photovoltaic (PV) electrical energy**
- Model **electrolyzer input and hydrogen yield**
- Train and evaluate **machine learning models**
- Perform **Explainable AI analysis** (SHAP & LIME)
- Conduct **scenario / counterfactual exploration**
- Automatically generate **publication-ready figures and LaTeX tables**

The goal is to deliver a transparent and reproducible decision-support framework for sustainable hydrogen infrastructure planning.

---

## Key Features

- **Public Data Only** – No proprietary datasets required  
- **Physics-Informed Pipeline** – PV → Electrolyzer → H₂ Yield  
- **Interpretable AI** – SHAP global explanations, LIME local explanations  
- **Scenario Analysis** – Counterfactual and sensitivity exploration  
- **Reproducibility** – Saved CSVs, figures, LaTeX tables, and environment logs  
- **Journal-Ready Outputs** – Metrics tables and figures for direct inclusion in papers

---

## Repository Structure

```
.
├── notebooks/
│   └── Green_Hydrogen_Solar_Electrolysis.ipynb
├── data/
│   └── (auto-generated CSV files)
├── figures/
│   └── (auto-generated PNG figures)
├── latex/
│   └── metrics_table.tex
├── outputs/
│   └── (run-time artifacts)
└── README.md
```

*Note: Most folders are populated automatically when running the notebook.*

---

## Methodology Summary

1. **Data Acquisition**  
   NASA POWER API provides daily irradiance, temperature, humidity, and wind speed.

2. **Feature Engineering**  
   - PV energy estimation from irradiance  
   - Electrolyzer efficiency proxy  
   - Hydrogen yield calculation (kWh → kg H₂)

3. **Modeling**  
   - Baseline (Mean Predictor)  
   - Random Forest Regressor

4. **Evaluation Metrics**  
   - R² (Coefficient of Determination)  
   - MAE (Mean Absolute Error)  
   - RMSE (Root Mean Squared Error)

5. **Explainability**  
   - SHAP for global feature importance  
   - LIME for local instance explanations

6. **Scenario / Counterfactual Analysis**  
   Exploration of feasible environmental and operational improvements.

---

## Installation

Recommended environment: **Google Colab** or Python 3.9+

```bash
pip install numpy pandas matplotlib scikit-learn shap lime dice-ml requests
```

---

## Usage

1. Open the notebook in **Google Colab**.
2. Mount **Google Drive** (first cell).
3. Run all cells sequentially.
4. Outputs are saved automatically:
   - CSV datasets
   - Figures
   - Metrics table (`metrics_table.tex`)
   - Results summary text
   - Environment log

---

## Outputs

- **metrics.csv** – Numerical evaluation results  
- **metrics_table.tex** – Auto-generated LaTeX table  
- **fig_actual_vs_pred_scatter.png**  
- **fig_residual_distribution.png**  
- **fig_timeseries_test.png**  
- **fig_shap_summary.png**  
- **lime_explanation_sample.txt**  
- **results_summary.txt**

---

## Reproducibility

- Public data source  
- Deterministic random seeds  
- Environment logging  
- Automatic artifact export  
- No hidden preprocessing

---

## Citation

If you use this repository in academic work, please cite the associated publication (to be added upon acceptance).

---

## License

This project is released under the **MIT License** (or your preferred open-source license).

---

## Disclaimer

This framework provides **data-driven and physics-informed estimates** for hydrogen yield optimization. It is intended for research and planning support, not as a replacement for detailed electrochemical or industrial system design studies.
