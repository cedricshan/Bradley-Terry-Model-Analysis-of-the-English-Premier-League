# Bradley-Terry Model Analysis of the English Premier League

Estimating team strengths and home advantage using the Bradley-Terry paired comparison framework, applied to 21 seasons of EPL data (2005/06–2025/26).

## Key Findings

- **Home advantage** is highly significant (p < 0.001): the home team's odds of winning are multiplied by **θ ≈ 1.64**.
- Home advantage has **declined over time** (r = −0.64, p = 0.002), with a collapse during the 2020/21 COVID season (α ≈ −0.10).
- The **Big Six** (Liverpool, Man City, Chelsea, Man United, Arsenal, Tottenham) rank highest in estimated strength.
- The **Davidson extension** for draws yields consistent estimates, confirming robustness.

## Project Structure

```
├── report.tex                          # LaTeX source for the academic report
├── EPL_BradleyTerry_Report.pdf         # Compiled 5-page report
├── EPL_BradleyTerry_Analysis.ipynb     # Jupyter notebook with full analysis
├── analysis_results.json               # Numerical results from the analysis
├── data/
│   ├── raw/                            # 21 season CSV files from football-data.co.uk
│   └── processed/
│       └── epl_merged.csv              # Merged dataset (7,860 matches)
└── figures/                            # Figures used in the report (PDF)
```

## Methods

- **Bradley-Terry model** with home advantage, formulated as logistic regression
- **Davidson model** extending BT to handle draws
- **Time-varying home advantage** (season-specific intercepts)
- **Team-specific home advantage** heterogeneity
- Statistical inference via **Wald test** and **Likelihood Ratio Test**

## Data Source

[football-data.co.uk](https://www.football-data.co.uk/englandm.php) — English Premier League historical match data.

## References

- Bradley, R.A. and Terry, M.E. (1952). *Biometrika*, 39(3/4), 324–345.
- Davidson, R.R. (1970). *JASA*, 65(329), 317–328.
