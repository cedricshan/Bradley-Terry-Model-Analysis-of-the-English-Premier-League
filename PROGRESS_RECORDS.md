# Progress Records

## Data Source
- **Source**: https://www.football-data.co.uk/englandm.php
- **Dataset**: English Premier League historical data (E0 files)

## Changes

### 2026-03-10
- **Rewrote report as 5-page academic paper** (`report.tex` → `EPL_BradleyTerry_Report.pdf`)
  - LaTeX typeset with proper math derivations (BT model, MLE, score equations, Fisher information, Davidson extension)
  - Standard academic structure: Introduction, Methods, Results, Conclusion, Appendix
  - Added models: time-varying home advantage (season-specific α), team-specific home advantage
  - Key finding: home advantage declining over time (r = −0.64, p = 0.002); COVID season α ≈ −0.10
  - LRT for time-varying HA: Λ = 51.3 (p < 0.001); team-specific HA: Λ = 55.8 (p = 0.040)
  - Model comparison via AIC across 5 specifications

### 2026-03-04
- **Bradley-Terry Model Analysis** (`EPL_BradleyTerry_Analysis.ipynb`)
  - Merged 21 seasons (2005/06–2025/26) of EPL data into `data/processed/epl_merged.csv` (7,860 matches, 44 teams)
  - Estimated team strength parameters via BT model (logistic regression formulation) and Davidson model (with draws)
  - Estimated home advantage: θ ≈ 1.636 (both models), meaning home odds multiplied by ~1.64×
  - Conducted Wald test and Likelihood Ratio Test — home advantage is highly significant (p < 0.001)
  - Generated ~10-page report with EDA, model results, statistical tests, and 9 figures

### 2026-02-19
- **Fixed date format errors** in files E0 (11) through E0 (20)
  - Corrected 3,800 date records from incorrect format (e.g., `2016/8/14`) to proper `DD/MM/YYYY` format (e.g., `16/08/2014`)
  - Conversion rule: year last 2 digits → day position, day → year position with "20" prefix, month zero-padded
