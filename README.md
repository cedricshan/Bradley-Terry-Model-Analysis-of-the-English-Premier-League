# Bradley-Terry Model Analysis of the English Premier League

**Estimating Team Strengths and Home Advantage Using Maximum Likelihood Estimation**

**Author:** Yuan Shan | **Date:** March 2026

---

## Abstract

We apply the Bradley-Terry paired comparison framework to **7,860** English Premier League matches spanning **21 seasons** (2005/06 - 2025/26) to estimate relative team strengths and quantify home advantage. The base model is reformulated as logistic regression, enabling standard maximum likelihood inference. We extend the analysis via the Davidson model to incorporate draws, and further introduce season-specific and team-specific home advantage parameters. Both Wald and likelihood ratio tests confirm that home advantage is **highly significant** (*p* < 0.001), with the home team's odds of winning estimated to be approximately **1.64 times** those of an equivalent away fixture. A notable decline in home advantage is observed during the 2020/21 COVID-19 season, when matches were played without spectators.

## Key Findings

| Finding | Detail |
|:--------|:-------|
| **Home advantage** | Highly significant (*p* < 10⁻¹⁵); home odds multiplied by θ ≈ 1.64 |
| **Declining trend** | Home advantage decreasing over time (*r* = −0.64, *p* = 0.002) |
| **COVID-19 effect** | 2020/21 season: α ≈ −0.10, home advantage effectively eliminated |
| **Top teams** | Big Six dominate: Liverpool, Man City, Chelsea, Man United, Arsenal, Tottenham |
| **Model robustness** | BT and Davidson estimates correlate at *r* = 0.990 |

## Exploratory Analysis

<p align="center">
  <img src="figures/fig2_home.png" width="48%" />
  <img src="figures/fig1_eda.png" width="48%" />
</p>

**Left:** Home win rate by season (with notable COVID-19 dip in 2020/21) and goal difference distribution (mean = +0.34). **Right:** Match outcome trends across 21 seasons and scoreline heatmap showing 1-0 as the most common result (10.6%).

## Models & Results

### Bradley-Terry Model

The BT model assigns each team a strength parameter λ and estimates home advantage θ via logistic regression:

> log[P(Home Win) / P(Away Win)] = α + β_home − β_away

- **Home advantage:** α̂ = 0.492 (SE = 0.030), θ̂ = exp(α̂) = **1.636**, 95% CI: [1.543, 1.735]
- **Interpretation:** When two equally-matched teams play, the home team wins with probability **62.1%**

### Davidson Extension (with Draws)

The Davidson model handles all three outcomes (H/D/A) using 7,860 matches:

- **Home advantage:** α̂ = 0.493 (SE = 0.029), θ̂ = **1.637** — consistent with BT
- **Draw parameter:** ν̂ = 0.740
- **Equal-strength prediction:** P(H) = 45.7%, P(D) = 26.4%, P(A) = 27.9%

### Statistical Tests for Home Advantage

| Model | Test | Statistic | *p*-value | Decision |
|:------|:-----|:----------|:----------|:---------|
| BT (logistic) | Wald | *z* = 16.44 | < 10⁻¹⁵ | Reject H₀ |
| BT (logistic) | LRT | Λ = 281.3 | < 10⁻¹⁵ | Reject H₀ |
| Davidson | Wald | *z* = 16.92 | < 10⁻¹⁵ | Reject H₀ |
| Davidson | LRT | Λ = 296.6 | < 10⁻¹⁵ | Reject H₀ |

## Time-Varying Home Advantage & Team Strengths

<p align="center">
  <img src="figures/fig3_tv_strengths.png" width="48%" />
  <img src="figures/fig4_comparison.png" width="48%" />
</p>

**Left:** (a) Season-specific home advantage estimates with 95% CI — note the COVID-19 collapse in 2020/21 and overall declining trend. (b) Top 15 teams ranked by Davidson model strength. **Right:** (a) Near-perfect correlation (*r* = 0.990) between BT and Davidson strength estimates. (b) AIC comparison across model specifications.

### Model Comparison

| Model | Parameters | Log-likelihood | AIC |
|:------|:----------:|:--------------:|:---:|
| BT, no home advantage | 43 | −3,523 | 7,131 |
| BT, constant α | 44 | −3,382 | 6,852 |
| BT, time-varying α_t | 63 | −3,356 | **6,841** |
| BT, team-specific α_k | 83 | −3,354 | 6,874 |
| Davidson, constant α | 45 | −7,703 | 15,495 |

## Project Structure

```
├── report.tex                          # LaTeX source (5-page academic paper)
├── EPL_BradleyTerry_Report.pdf         # Compiled report
├── EPL_BradleyTerry_Analysis.ipynb     # Jupyter notebook with full analysis
├── analysis_results.json               # Numerical results
├── data/
│   ├── raw/                            # 21 season CSV files (football-data.co.uk)
│   └── processed/
│       └── epl_merged.csv              # Merged dataset (7,860 matches)
├── figures/                            # Figures (PDF + PNG)
└── .gitignore
```

## Data Source

[football-data.co.uk](https://www.football-data.co.uk/englandm.php) — English Premier League historical match data (Seasons 2005/06 through 2025/26).

## References

- Bradley, R.A. and Terry, M.E. (1952). Rank analysis of incomplete block designs: I. The method of paired comparisons. *Biometrika*, 39(3/4), 324-345.
- Davidson, R.R. (1970). On extending the Bradley-Terry model to accommodate ties in paired comparison experiments. *JASA*, 65(329), 317-328.
- Bryson, A. et al. (2021). Causal effects of an absent crowd on performances and refereeing decisions during Covid-19. *Economics Letters*, 198, 109664.
- Cattelan, M., Varin, C., and Firth, D. (2013). Dynamic Bradley-Terry modelling of sports tournaments. *JRSS-C*, 62(1), 135-150.
- Pollard, R. (2008). Home advantage in football: A current review of an unsolved puzzle. *The Open Sports Sciences Journal*, 1(1), 12-14.
