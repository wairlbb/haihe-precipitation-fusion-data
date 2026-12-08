# Minimal Dataset

## Article

Dynamically Weighted Fusion of Daily Multi-Source Precipitation Products over the Haihe River Basin Using a Physically Constrained Two-Stage Framework

Published article: https://doi.org/10.3390/rs18213631

## Purpose and scope

This repository contains non-restricted, derived aggregate data supporting the principal numerical results, figures, and 2019–2023 temporal-evaluation comparisons in the article. It does not contain raw rain-gauge observations, raw gridded-product records, station-day prediction records, or trained model objects.

Rain-gauge observations are supplied by the China Meteorological Administration (CMA) and remain subject to its data-use policy; they are therefore not redistributed here. The original gridded precipitation products are available from their providers as cited in the article.

The final gridded fusion products (`ENS_Reg.nc` and `ENS_RegCla.nc`) and analysis scripts are available from the first author, Shuyang Xia, upon reasonable request. Each NetCDF product exceeds GitHub's regular 100 MB per-file limit and is therefore not included in this repository.

## Contents

| File | Content and manuscript support |
|---|---|
| `independent_test_metrics.csv` | Aggregate 2019–2023 temporal-holdout metrics for the five original products, DCPW, ENS_Reg, fixed-weight baselines, and ablations (n = 357,134); supports main-text Table 4 and Supplementary Tables S1 and S3. |
| `ablation_continuous_error_bootstrap.csv` | Grouped paired-bootstrap MAE and RMSE comparisons for ablations; supports Supplementary Table S2. |
| `ablation_event_skill.csv` | Grouped paired-bootstrap CSI and HSS effects for the two ablations on the temporal holdout; supports Supplementary Table S5. |
| `grouped_bootstrap_baseline_comparisons.csv` | Station- and year-grouped paired-bootstrap comparisons of DCPW with ENS_Reg, EWA, and IEW; supports Supplementary Table S4. |
| `KGE_components_2019_2023.csv` | Pearson correlation, bias ratio, variability ratio, and KGE by observed rainfall class for the 2019–2023 temporal holdout; supports Supplementary Section S7 and Table S6. |
| `classification_feature_importance.csv` | Gain-based feature importance from the fitted classification model; supports Supplementary Figure S1. |
| `full_record_product_accuracy.csv` | Full-record pooled MAE and RMSE by product (n = 2,004,598); supports Figure 4 and Section 3.3. |
| `full_record_overall_kge.csv` | Full-record KGE and 95% confidence intervals by product; supports Figure 5a. |
| `conditional_optimal_product.csv` | Product selected as optimal in each valid season-intensity-terrain scenario; supports Figure 3. |
| `dynamic_weight_overall_means.csv` | Full-record mean DCPW weights by candidate; supports Figure 8. |
| `gtch_relative_uncertainty_summary.csv` | Assumption-limited, within-set GTCH relative-consistency summary statistics and minimum-statistic candidate shares; supports Figure 7. |

| `maxprec_historical_cutoff_sensitivity.csv` | Original 1961–2022 and refitted 1961–2018 MaxPrec configurations on the same 357,134 temporal-evaluation records; transcribed from Supplementary Table S7. |

## Definitions and interpretation

- DCPW: Dynamic Classification Probability Weighting; the final fused product is ENS_RegCla.
- ENS_Reg: physically constrained regression-derived candidate.
- MaxPrec: an externally constructed, grid-cell-specific, fixed climatological plausibility envelope. It was derived as the per-grid-cell maximum from the 0.1° daily CHM_PRE Version 4 record (1961–2022), remains fixed across dates, and functions as an input reference and output constraint rather than date-specific precipitation information.
- EWA, IEW, NVW: equal-weight averaging, inverse-error weighting, and neighbourhood error-variance weighting, respectively.
- Original products: ERA5-Land, GPM IMERG Final (GPM_3IMERGDF), GSMaP-Gauge, MSWEP V2, and PDIR-Now.
- CSI and HSS use the 0.1 mm/day event threshold.
- Bootstrap effects are positive when they favor DCPW, as specified in each file.
- GTCH results are relative-consistency diagnostics within each compared candidate set. The pre-fusion and post-fusion sets differ, so their minimum-statistic values must not be interpreted as a direct absolute uncertainty reduction.

## Data notes

- `independent_test_metrics.csv` follows the published main-text Table 4 and Supplementary Tables S1 and S3. Blank R-squared cells indicate values not reported in those tables; no values have been inferred. DCPW_main_model denotes ENS_RegCla.
- The historical-cutoff sensitivity table preserves the six-decimal precision of Supplementary Table S7; the original-period metrics in main-text Table 4 are rounded to three decimals. The 1961–2018 workflow was refitted with the selected hyperparameters retained, without repeating hyperparameter optimization.
- The 2026-12-08 publication-alignment update corrects five continuous-error entries, completes the main-text Table 4 metrics, and adds Supplementary Table S7. Values are transcribed from the published article and supplement, not recomputed from station-day records.
- In `KGE_components_2019_2023.csv`, `r` is the Pearson correlation, `beta` is the mean bias ratio, and `gamma` is the coefficient-of-variation ratio. Rainfall classes are defined from observed precipitation.
