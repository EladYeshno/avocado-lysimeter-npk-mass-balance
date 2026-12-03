# Nutrient uptake of young 'Hass' avocado trees from planting to bearing: lysimeter N–P–K mass balance, 2019–2026

Data for the article *Transpiration sets the scale and fruiting sets the shape of nutrient demand: a seven-year N–P–K mass balance of avocado from planting to bearing* (Frontiers in Plant Science, Research Topic "Nutrient Management by Mass Balance"; submitted).

Version 1.0.0, built 03 December 2026.

## Experiment

- **Site:** Gilat Research Center, Agricultural Research Organization (ARO) – Volcani Institute, northern Negev, Israel (31°20′ N, 34°39′ E), semi-arid Mediterranean climate.
- **Trees:** 50 'Hass' avocado trees on VC66 rootstock, planted in September 2018 in 1,000 L perlite-filled drainage lysimeters (1.55 m high, 1.0 m diameter), spaced 4 × 5.5 m (22 m² per tree).
- **Treatments:** 10 fertigation treatments × 5 trees (blocks 1–5). Concentrations in mg L⁻¹ of the irrigation water:

| Treatment | N | P | K |
|---|---|---|---|
| N10, N20, N80, N120 | 10, 20, 80, 120 | 5 | 50 |
| N40P5K50 (reference) | 40 | 5 | 50 |
| P1, P10 | 40 | 1, 10 | 50 |
| K10, K100 | 40 | 5 | 10, 100 |
| Micro++ | 40 | 5 | 50, plus elevated micronutrients |

  The Micro++ trees are pooled with the reference in all files (`treatment` = N40P5K50, 10 trees); `treatment_original` keeps the applied label.
- **Time:** growing years run March–February. Age 1 = March 2019–February 2020 … age 7 = March 2025–February 2026. Stages: non-bearing (ages 1–3), transition (age 4), bearing (ages 5–7). Water and mass-balance files cover ages 1–7 (to February 2026). Chemistry, LAI and stem files also include growing year 8 (March–November 2026), which is not used in the budgets.

## Files

| File | Rows | Content |
|---|---|---|
| `data/trees.csv` | 50 | The 50 trees: block and fertigation treatment. |
| `data/water_daily.csv` | 122,956 | Daily irrigation, drainage and transpiration per tree, with the source of each value (ages 1–7). |
| `data/water_monthly_tree.csv` | 4,059 | Monthly water totals per tree. |
| `data/et0_daily.csv` | 2,816 | Daily FAO-56 reference evapotranspiration for the site (Open-Meteo), also per tree (× 22 m²). |
| `data/chemistry_irrigation.csv` | 832 | Irrigation-water nutrient concentrations per sampling date and treatment (after quality control). |
| `data/chemistry_drainage.csv` | 3,011 | Drainage nutrient concentrations per sampling date and tree (after quality control). Rows with excluded = TRUE were not used. |
| `data/mass_balance_monthly_tree.csv` | 4,059 | Monthly water and N, P, K mass balance per tree. |
| `data/mass_balance_monthly_treatment.csv` | 621 | Monthly mass balance averaged per treatment (valid months only). |
| `data/mass_balance_events.csv` | 1,887 | Mass balance of each drainage-sampling event with a drainage volume measured on the same day. |
| `data/mass_balance_annual_tree.csv` | 347 | Annual (growing-year) water and N, P, K totals per tree. |
| `data/lai.csv` | 2,050 | All leaf area index readings (all trees, 2019–2026). |
| `data/stem.csv` | 950 | All stem perimeter readings with the stem cross-sectional area (2019–2026). |
| `validation/water_interpolation_validation.csv` | 200 | Test of the drainage interpolation on the daily record (Aug 2024–Nov 2025): errors per tree and scenario. |
| `validation/water_interpolation_validation_monthly.csv` | 1,000 | Monthly measured vs reconstructed transpiration in the interpolation test. |
| `validation/kc_model_validation.csv` | 2,071 | Leave-one-year-out test of the ET0 crop-coefficient model: measured vs predicted monthly ET, drainage and uptake. |
| `results/table1_reference_budgets.csv` | 7 | Table 1: annual water and N, P, K budgets of the reference trees by age. |
| `results/table2_proportional_concentration.csv` | 21 | Table 2: proportional concentration F by nutrient, season and stage, with slopes and interaction P values. |
| `results/uptake_curve_fits.csv` | 21 | Full output of the uptake-curve fits behind Table 2 and the supplementary uptake curves. |
| `results/mixed_model_interaction.csv` | 12 | Mixed models U/ET ~ Ci × stage (random intercept per tree). |
| `results/budgets_all_treatments.csv` | 63 | Supplementary table: annual budgets of every treatment and age. |
| `results/fig2_et_points.csv` | 28,509 | Fig. 2: every tree-day transpiration value plotted. |
| `results/fig5_stage_budgets.csv` | 6 | Fig. 5: mean annual uptake and uptake to ET ratio, non-bearing vs bearing stage. |
| `results/fig6_uptake_efficiency.csv` | 88 | Fig. 6: uptake efficiency U/S (%) per nutrient, season, stage and treatment. |
| `results/fig6_proportional_concentration.csv` | 24 | Fig. 6 markers: leaching fraction, the 1 − LF level and the supply at which U/S crosses it. |
| `results/fig8_forecast.csv` | 21 | Fig. 8: forecast vs measured annual uptake of the reference trees per age. |

`data_dictionary.csv` describes every column of every file. All files are UTF-8 CSV with a header row; empty cells are missing values.

## Definitions

| Symbol | Meaning |
|---|---|
| I, D | Irrigation and drainage volume (L per tree) |
| ET = I − D | Transpiration (evaporation from the perlite surface assumed negligible) |
| Ci, Cd | Nutrient concentration of irrigation and drainage (mg L⁻¹) |
| S = I × Ci | Nutrient supplied |
| L = D × Cd | Nutrient leached |
| U = S − L | Nutrient uptake (includes nutrient retained in roots and root-zone biomass) |
| U/ET | Uptake to ET ratio (mg nutrient per litre transpired) |
| U/S | Uptake efficiency |
| R = Cd/Ci | Drainage-to-irrigation concentration ratio |
| LF = D/I | Leaching fraction |
| F | Proportional concentration: the supply at which drainage concentration equals irrigation concentration |

## Processing notes

- **Irrigation** is per treatment (identical for the trees of a treatment) until August 2024 and per tree afterwards. Its source is given in `I_source`.
- **Drainage** was measured per tree as the 24-h volume on sampling days (2019–2024) and daily by an automated weighing system from August 2024 to November 2025 and in January–February 2026. Between sampling days, D = I × LF with LF interpolated linearly, never across gaps of more than 75 days (`D_source`). Tested on the daily record, this reproduced monthly transpiration within a median of 5–7% (`validation/`).
- **Modelled water, 5 December 2022 – 29 February 2024:** because of technical problems, no drainage was recorded between December 2022 and July 2023, and the drainage recorded in the rest of growing year 2023/24 was implausible for several trees. Transpiration in this period was modelled as ET = Kc × ET0 × 22 m², with Kc per tree and calendar month taken from the nearest valid years, and drainage as I − ET (`D_source = model_Kc`). The leave-one-year-out error was 11% for annual and 24% for monthly ET, and 6%, 5% and 16% for annual N, P and K uptake (`validation/kc_model_validation.csv`). Modelled months are used for N and P budgets but not for K.
- **ET0** is the FAO-56 Penman–Monteith reference evapotranspiration from Open-Meteo (Zippenfenig, 2023) for 31.32° N, 34.65° E (`data/et0_daily.csv`).
- **Chemistry:** 832 irrigation and 3,008 drainage analyses passed quality control; 2,809 drainage analyses remain after the exclusion below. Two laboratories (`lab`). Quality control removed blank-like irrigation samples and values outside 0.35–2.5 times the nominal concentration. Laboratory analyses were interrupted for technical reasons between August 2023 and July 2024 (single samplings in December 2023 and January and March 2024). Monthly concentrations are monthly means; up to two missing months are filled by linear interpolation (`Ci_source`, `Cd_source`).
- **Excluded samples:** all drainage samples from 2025-06-25 to 2025-08-24 (4 sampling dates, 199 samples) are flagged `excluded = TRUE` and were not used. On these dates, drainage concentrations rose together in most treatments for all three nutrients while irrigation concentrations did not change. As a result there are no bearing-stage summer events.
- **Events** (`mass_balance_events.csv`): one row per drainage chemistry sample with a drainage volume measured on the same day.
- **Annual budgets** need at least 6 valid months. Annual transpiration of years with missing water months is scaled by the seasonal share of complete years (`water_scaled`).

## How to cite

Please cite the article and this data set (see `CITATION.cff`). DOIs will be added on publication.

## Licence

Data are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0), see `LICENSE`. ET0 values are from Open-Meteo.com (CC BY 4.0).

## Contact

Corresponding author: Ran Erel, Gilat Research Center, Agricultural Research Organization – Volcani Institute, Israel.
