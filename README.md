# Explainable machine learning for electric vehicle EPA range prediction: compact feature design, ablation analysis, and out-of-group validation

[![Publication](https://img.shields.io/badge/Springer%20Nature-Published%20Research-176b87)](https://doi.org/10.1007/s41060-026-01216-4) ![HTML](https://img.shields.io/badge/HTML-Interactive%20Demonstration-087F8C) ![XAI](https://img.shields.io/badge/Machine%20Learning-Explainable%20AI-5965ae)

## Research overview

This interactive research demonstration accompanies the published study in *International Journal of Data Science and Analytics*. It explores specification-based EV EPA range prediction, compact feature selection, explainability, and transferability across unseen vehicle groups through the study's published findings.

<p align="center">
  <a href="https://mzeeshan7474.github.io/explainable-ev-range-prediction/">
    <img src="assets/simulation-preview.svg" alt="EV Range Intelligence Lab dashboard preview" width="100%">
  </a>
</p>
<p align="center">
  <a href="https://mzeeshan7474.github.io/explainable-ev-range-prediction/">
    <img src="https://img.shields.io/badge/%E2%96%B6%20Open%20the%20full%20interactive%20HTML%20simulation-087F8C?style=for-the-badge" alt="Open the full interactive HTML simulation">
  </a>
</p>

## Interactive simulation

- **Compact feature laboratory:** Replay the one-to-five-feature experiments and compare cross-validation and held-out errors.
- **Interactive EV cutaway:** Select vehicle components and explore published leave-one-feature-out ablation results.
- **Partial dependence:** Inspect reported endpoint summaries for battery capacity, top speed and number of cells.
- **Generalization stress test:** Compare published errors under unseen body-style, brand and market holdouts.
- **Research methodology:** Explore the split-first, leakage-aware experimental workflow and retained benchmark configurations.

The standalone HTML runs in the browser without a server or API key. It is an interactive reconstruction of published aggregate results, not live trained-model inference, new SHAP computation or operational driving-range prediction.

## Methodology

The study uses a dataset of 319 EV configurations spanning approximately 2008–2022, with EPA labels available for 227 configurations in the reported inventory. It adopts an 80/20 split-first workflow, training-only screening using Pearson and Spearman correlations and mutual information, and repeated fivefold cross-validation with five repeats. Eight regression algorithms were benchmarked. Extra Trees with the top10_numeric feature set was selected as the final explained champion using the prespecified cross-validation criterion.

## Published research results

### Compact feature ladder

| Number of predictors | CV RMSE (km) | Held-out RMSE (km) |
|---:|---:|---:|
| 1 | 47.2 | 22.1 |
| 2 | 46.4 | 26.7 |
| 3 | 45.2 | 23.5 |
| 4 | 41.2 | 17.2 |
| 5 | 41.9 | 18.4 |

Approximate values from Figure 4. The four-feature configuration is the best held-out compact ladder model, distinct from the CV-selected ten-feature champion.

### Retained benchmark

| Feature set | Held-out RMSE (km) |
|---|---:|
| Top 5 numeric | 18.43 |
| Top 7 numeric | 19.07 |
| No battery top 5 | 27.32 |

The top-five Extra Trees configuration achieved MAE of 13.68 km and R² of 0.978 (Table 4).

### Feature ablation and out-of-group validation

| Removed predictor | Approximate increase in test RMSE (km) |
|---|---:|
| Battery capacity | 6.7 |
| Number of cells | 3.6 |
| Top speed | 2.4 |
| Curb weight | 1.0 |
| Width | 0.4 |

| Unseen group | Approximate mean RMSE (km) |
|---|---:|
| Body style | 54 |
| Brand | 61 |
| Market | 77 |

Figures 8 and 9 report results for the final ten-feature champion. The group-holdout errors are not matched-model comparisons with the four-feature compact random-split result. Feature relationships are predictive associations, not causal effects.

## Repository contents

| File | Purpose |
|---|---|
| `index.html` | Interactive EV Range Intelligence Lab |
| `assets/simulation-preview.svg` | Dashboard preview graphic |
| `published_results.csv` | Selected published numerical results |
| `CITATION.cff` | Article citation metadata |

Open `index.html` locally or use the GitHub Pages simulation link.

## Cite this article

Younas, M.Z. Explainable machine learning for electric vehicle EPA range prediction: compact feature design, ablation analysis, and out-of-group validation. *Int J Data Sci Anal* **22**, 229 (2026).

**Paper link (DOI):** [https://doi.org/10.1007/s41060-026-01216-4](https://doi.org/10.1007/s41060-026-01216-4)

The original article is open access under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This dashboard adapts selected published aggregate results into interactive visualizations.
