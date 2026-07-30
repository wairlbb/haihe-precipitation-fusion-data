# Minimal Dataset

## Article

Dynamically Weighted Fusion of Daily Multi-Source Precipitation Products over the Haihe River Basin Using a Physically Constrained Two-Stage Framework

## Purpose and scope

This repository contains non-restricted, derived aggregate data supporting the principal numerical results, figures, and independent-test comparisons in the article. It does not contain raw rain-gauge observations, raw gridded-product records, station-day prediction records, or trained model objects.

Rain-gauge observations are supplied by the China Meteorological Administration (CMA) and remain subject to its data-use policy; they are therefore not redistributed here. The original gridded precipitation products are available from their providers as cited in the article.

The final gridded fusion products (`ENS_Reg.nc` and `ENS_RegCla.nc`) and analysis scripts are available from the first author, Shuyang Xia, upon reasonable request. Each NetCDF product exceeds GitHub's regular 100 MB per-file limit and is therefore not included in this repository.

## Contents

| File | Content and manuscript support |
|---|---|
| `independent_test_metrics.csv` | Independent 2019-2023 performance metrics for DCPW, baseline weighting schemes, and ablations; supports Section 3.2 and Supplementary Table S1. |
| `ablation_continuous_error_bootstrap.csv` | Grouped paired-bootstrap MAE and RMSE comparisons for ablations; supports Supplementary Table S2. |
| `ablation_event_skill.csv` | Independent-test KGE, CSI, and HSS for DCPW and the two ablations; supports Supplementary Tables S3 and S5. |
| `grouped_bootstrap_baseline_comparisons.csv` | Station- and year-grouped paired-bootstrap comparisons of DCPW with ENS_Reg, EWA, and IEW; supports Supplementary Table S4. |
| `full_record_product_accuracy.csv` | Full-record pooled MAE and RMSE by product (n = 2,004,598); supports Figure 4 and Section 3.3. |
| `full_record_overall_kge.csv` | Full-record KGE and 95% confidence intervals by product; supports Figure 5a. |
| `conditional_optimal_product.csv` | Product selected as optimal in each valid season-intensity-terrain scenario; supports Figure 3. |
| `dynamic_weight_overall_means.csv` | Full-record mean DCPW weights by candidate; supports Figure 8. |
| `gtch_relative_uncertainty_summary.csv` | Set-specific relative GTCH summary statistics and minimum-uncertainty candidate shares; supports Figure 7. |

## Definitions and interpretation

- DCPW: Dynamic Classification Probability Weighting; the final fused product is ENS_RegCla.
- ENS_Reg: physically constrained regression-derived candidate.
- MaxPrec: a static maximum-precipitation envelope derived from the full historical record and used as a physical-plausibility and intensity-reference feature.
- EWA, IEW, NVW: equal-weight averaging, inverse-error weighting, and neighbourhood-variance weighting, respectively.
- Original products: ERA5-Land, GPM IMERG Final (GPM_3IMERGDF), GSMaP-Gauge, MSWEP V2, and PDIR-Now.
- CSI and HSS use the 0.1 mm/day event threshold.
- Bootstrap effects are positive when they favour DCPW, as specified in each file.
- GTCH results are relative-consistency diagnostics within each compared candidate set. The pre-fusion and post-fusion sets differ, so their minimum-statistic values must not be interpreted as a direct absolute uncertainty reduction.
