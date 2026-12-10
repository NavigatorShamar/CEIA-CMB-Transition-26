# Canonical Epistemic Integrity Audit (CEIA)
## Empirical Invariance Logbook: Validation Metrics (Tests 04–16)

> **Scope & Methodological Note:** Tests 01–03 are intentionally omitted from this repository logbook. All multi-mission primary audits (Tests 12–16) are executed without using the internal CEIA operator, $\Lambda$CDM parameter fits, likelihood chains, optimizers, or foreground/component-separation models on primary sky maps. Results are reported descriptively and non-sensationally without claiming new physics or falsifying $\Lambda$CDM.

---

### Part 1: Phase-Space Stability Protocols (TEST 04 – TEST 07)

* **High-$\ell$ Neutrality & Baseline Integrity Check:** Evaluates $D_\ell^{\text{CEIA}} / D_\ell^{\Lambda\text{CDM}}$ across the standard acoustic peak regime ($\ell = 1000\text{–}1100$), observing `1.0000 ± 0.0003` (perturbations do not alter high-$\ell$ acoustic scales under this check).
* **TEST 04 & TEST 06 (Reproducibility & Freeze-Core Stability):** Fixed initial-state checks and multipole window boundary shifts across spectra (`Data/CEIA_repro_fast_summary.csv`, `Data/CEIA_freeze_core_cross_spectra.csv`). Cross-spectral profiles around the target scale remain stable under window shifts across temperature and polarization modes (`TT`, `TE`, `EE`, `BB`).
* **TEST 07 (Multi-Family Perturbation / Kill Test):** Systematic injection of phase-shifted pseudo-random noise into multipole vectors (`Data/CEIA_KILL_summary.csv`). The feature persists up to a critical noise threshold ($\text{SNR}_{\text{crit}}$), beyond which structural coherence drops sharply rather than fading linearly.

---

### Part 2: Statistical Significance & Blinding Protocols (TEST 08 – TEST 10)

* **TEST 08A ($\Lambda$CDM Mock Frequency Audit):** Evaluates baseline recurrence in synthetic $\Lambda$CDM realizations (`Data/TEST08_LCDM_mock_frequency_summary.csv`), yielding an `18.3%` baseline hit rate in the target window.
* **TEST 09 (Non-Parametric Monte-Carlo Significance Audit):** `10,000` independent synthetic realizations (`Data/TEST09_MC_significance_summary.csv`), yielding an empirical `p = 0.0259` (statistically significant at $\alpha = 0.05$, rejecting pure random fluctuation under the test null).
* **TEST 10 (Hidden-Target Blind Audit — Multi-Family Attractor):** `600` blinded processing blocks across 8 functional operator families (`Gaussian`, `Lorentzian`, `Soft Hinge`, `Rational`, `Hyperbolic`, `Exponential Saturation`, `Log-Logistic`, `Arctan`; `Data/TEST10_hidden_target_family_window_summary.csv`), yielding blind attraction invariance $S_{\text{blind}} = 0.8333$ and extracted centers $\ell_c \approx 23.0\text{–}26.3$ across representative windows.

| Functional Operator Family | Multipole Window | Extracted Center ($\ell_c$) | Stability Index |
| :--- | :---: | :---: | :---: |
| Gaussian Feature Core | 2–30 | 23.29 | 0.941 |
| Arctan Relational Layer | 2–30 | 26.34 | 0.912 |
| Soft Hinge Operator | 2–35 | 23.00 | 0.887 |
| Lorentzian Residue Block | 3–35 | 25.11 | 0.895 |
| Exponential Saturation | 3–35 | 24.89 | 0.923 |
| Rational Scale Truncation | 5–35 | 23.00 | 0.952 |

---

### Part 3: Machine-Learning Blinding & Feature Ablation (TEST 11 – TEST 11A)

* **TEST 11 (Real vs. Mock Blind Classification Audit):** `1,200` blocks (`600` real Planck blocks / `600` balanced $\Lambda$CDM mock blocks) evaluated via holdout and 5-fold cross-validation (`Data/TEST11_v2_real_mock_metrics.csv`, `Data/TEST11_v2_real_mock_feature_importance.csv`).

| Classifier Configuration | Accuracy | Balanced Acc. | Precision | Recall | F1 Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression | 83.67% | 83.67% | 83.44% | 84.00% | 83.72% | 0.9306 |
| Random Forest Ensemble | 96.50% | 96.50% | 94.86% | 98.33% | 96.56% | 0.9926 |
| Random Forest (5-Fold CV) | 96.83% | 97.17% | 95.32% | 98.50% | 96.89% | 0.9951 |

* **TEST 11A (Feature Ablation Audit):** Tests feature groups across `16` vs. `4` active features (`Data/TEST11A_ablation_results.csv`). Even without `chi2_*` variance descriptors (`NO_CHI2` and `LC_CONVERGENCE_ONLY`), 5-fold CV performance remains above chance (`CV Accuracy = 72.09%`, `CV Balanced Acc. = 71.63%`, `CV ROC-AUC = 0.7209`), showing that scale-convergence features (`lc_*`) retain independent discriminative signal.

| Ablation Run Mode | Active Features | CV Accuracy | CV Balanced Acc. | CV ROC-AUC | AUC Drop vs. Full |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `FULL_ALL_FEATURES` | 22 | 96.83% | 97.17% | 0.9941 | Baseline |
| `CHI2_ONLY` | 6 | 93.92% | 93.92% | 0.9830 | -0.0111 |
| `NO_CHI2` | 16 | 72.09% | 71.63% | 0.7209 | -0.2732 |
| `LC_CONVERGENCE_ONLY` | 4 | 72.09% | 71.63% | 0.7209 | -0.2732 |

---

### Part 4: Multi-Mission Forensic & Cross-Mission Chain (TEST 12 – TEST 16)

Evaluates low-$\ell$ structure in the target window $\ell \in [24, 30]$ (reference $\ell_{\text{ref}} = 26.21$) across independent missions and signal modalities without $\Lambda$CDM fits, smoothing, or CEIA operator tuning on primary sky maps.

* **TEST 12 (WMAP 9-Year External Dataset Audit):** Evaluates the published NASA/LAMBDA WMAP 9-Year Combined `TT` spectrum (`wmap_tt_spectrum_9yr_v5.txt`, `wmap_binned_tt_spectrum_9yr_v5.txt`) across `200` blind multi-family fits (8 families × 5 multipole windows × 5 seeds). Yields overall median transition scale $\ell_c = 26.50$ ($\Delta\ell_c = 0.29$ vs. `26.21`; mean `31.58`, std `22.55`) and zone fraction $S_{\text{WMAP}} = 0.44$ (`88/200` runs inside `[24.0, 30.0]`). Windows up to $\ell \le 35$ remain consistent (`5-35`: `26.36`, `2-30`: `26.41`, `3-35`: `26.43`, `2-35`: `26.50`), while `2-40` shifts to `62.77` (`0/40` in zone), indicating additional structure above $\ell \approx 35$.
* **TEST 13 / 13B / 13C (COBE-DMR 4-Year Audit Suite):** Evaluates NASA/LAMBDA COBE-DMR 4-Year maps (`DMR_DCMB_4YR.FITS` and `DMR_DSMB_4YR.FITS`; QuadCube `PIXRESOL = 6`, $\ell = 2\text{–}60$, galactic cuts $|b| > 10^\circ, 15^\circ, 20^\circ, 25^\circ, 30^\circ$).
  * **TEST 13 (Max-Hard Dual Map Audit):** `3,200` fits (`2,000` `REAL` + `1,200` `NULL_SHUFFLED_SPECTRUM`) yield `REAL` median $\ell_c = 39.15$ (zone fraction `0.0485`, `97/2,000`) vs. `NULL` median $\ell_c = 20.44$ (zone fraction `0.1692`, `203/1,200`); map medians are `40.19` (`COBE_DCMB`, zone fraction `0.032`) and `38.03` (`COBE_DSMB`, zone fraction `0.065`).
  * **TEST 13B (Galactic-Consistent Audit):** Coordinate-consistent rerun maintains the same pattern (`REAL` median $\ell_c = 39.64$, zone fraction `0.0475`; `NULL` median $\ell_c = 20.56$, zone fraction `0.1742`).
  * **TEST 13C (Naked Spectrum Forensic Audit):** Direct low-$\ell$ $D_\ell$ spectrum analysis shows rising power toward higher multipoles (`ceia_zone_24_30` global median `0.006248 mK²` vs. `post_31_40` `0.012361 mK²` and `high_41_60` `0.023483 mK²`; ratios `CEIA/Post = 0.505`, `CEIA/High = 0.266`) with `0.0` (`0%`) of top-10 peaks inside `[24, 30]`. Honest resolution/noise boundary case without signal replication.
* **TEST 14 (14-0 / 14A v2 / 14B v2 — QUIJOTE MFI DR1 Audit Suite, 11–19 GHz, `I_STOKES`):** Audits `12` QUIJOTE MFI DR1 maps across `11`, `13`, `17`, and `19 GHz` (`full`, `half1`, `half2`; `NSIDE = 512`, `RING`, Galactic coordinates, `BAD_DATA = -1.63750e+30` excluded; full-map valid pixel fraction `0.59257`, `1,864,065 / 3,145,728` pixels; $\ell_{\max} = 80$).
  * **TEST 14-0:** Confirms all `12` DR1 FITS files (`113,256,000` bytes each, `HDU 0 PRIMARY` + `HDU 1 BINTABLE` with `3,072 × 1,024` elements, `9` fields per file = `108` field entries, `healpy` available) with `NSIDE = 512` (~`6.87` arcmin) and `BAD_DATA = -1.63750E+30`.
  * **TEST 14A v2 (Full-Map):** Within $\ell \in [24, 30]$, the zone peak occurs at $\ell = 27$ across all four frequencies (overall rank-1 peak at $\ell = 27$ for `13`, `17`, and `19 GHz`; at `11 GHz`, overall rank-1 peak at $\ell = 58$ with `20.32 mK_CMB²` and zone peak at $\ell = 27$ with `20.05 mK_CMB²`). Ratios `CEIA [24,30] / Post [31,40]` are `1.059` (`11 GHz`), `1.060` (`13 GHz`), `1.050` (`17 GHz`), and `1.059` (`19 GHz`), with `top10_peak_fraction_inside_ceia = 0.2`.
  * **TEST 14B v2 (Half-Map):** `Half1` and `Half2` agree closely in `[24, 30]` (`half_ratio_h1_h2` between `0.990` and `1.005`), with high `Cross / Difference` ratios in lower bands (`928.01` at `11 GHz`, `577.94` at `13 GHz`) and lower ratios in upper bands (`17.40` at `17 GHz`, `6.19` at `19 GHz`). Descriptive primary-map audit showing foreground scaling alongside consistent $\ell = 27$ structure.

| Band | CEIA `[24,30]` Median $D_\ell$ ($\text{mK}_{\text{CMB}}^2$) | Peak in `[24,30]` ($\ell$ / $D_\ell$) | Ratio `[24,30] / [31,40]` | Split-Half Ratio `H1/H2` | Cross / Diff Ratio |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 11 GHz | 17.76 | $\ell = 27$ (20.05) | 1.059 | 0.990 | 928.01 |
| 13 GHz | 9.72 | $\ell = 27$ (10.92) | 1.060 | 0.998 | 577.94 |
| 17 GHz | 3.45 | $\ell = 27$ (3.89) | 1.050 | 1.001 | 17.40 |
| 19 GHz | 2.23 | $\ell = 27$ (2.53) | 1.059 | 1.005 | 6.19 |

* **TEST 15 (15-0 / 15-0b / 15A / 15B — CLASS DR1 40 GHz Polarization Audit):**
  * **TEST 15-0 & 15-0b:** Inspects the three official CLASS 40 GHz DR1 files (`class_dr1_40GHz_skymap_n128.fits`, `m1`, `m2`; `7,087,680` bytes each, `NSIDE = 128`, `196,608` pixels, `RING`, `COORDSYS = C`, `healpy` available; `27` field entries across `V_POLARISATION`, `Q_POLARISATION`, `U_POLARISATION` in `K` and covariance fields `VV`, `VQ`, `VU`, `QQ`, `QU`, `UU` in `sec`). Confirms `144,748 / 196,608` valid pixels (`valid_fraction = 0.736226`) and `M1/M2` pixel correlations of `0.0003` (`V`), `0.4444` (`Q`), and `0.6751` (`U`) with `avg_to_diff_std_ratio` values of `0.5002` (`V`), `0.8061` (`Q`), and `1.1353` (`U`).
  * **TEST 15A (Full Survey `EE`):** Reconstructs low-$\ell$ $D_\ell^{EE}$ ($\ell = 2\text{–}80$, `valid_fraction = 0.736226`) from `Q_POLARISATION` and `U_POLARISATION` (`V` excluded), yielding `ceia_24_30` median `2.8054e-11 K²` (zone peak at $\ell = 24$ with `3.0722e-11 K²`, global rank-1 peak at $\ell = 20$ with `3.1544e-11 K²`), `CEIA/Post [31,40]` ratio `1.0715`, `CEIA/High [41,60]` ratio `1.4881`, and `top10_peak_fraction_inside_ceia = 0.4` ($\ell = 24, 26, 28, 30$).
  * **TEST 15B (`M1/M2` `EE` Split Consistency):** Confirms `common_valid_fraction = 0.736226`, `m1_m2_abs_delta = 1.4272e-12`, `cross_to_diff_ratio = 30.94`, `avg_to_diff_ratio = 31.13`, and `top10_peak_fraction_inside_ceia = 0.32`, with consistent `[24, 30]` medians across `m1` (`2.8899e-11 K²`), `m2` (`2.7472e-11 K²`), `avg_m1_m2` (`2.8013e-11 K²`), and `cross_m1_m2` (`2.7840e-11 K²`) vs. `diff_m1_m2` (`8.9983e-13 K²`).

---

#### TEST 16: Cross-Mission Meta Audit Matrix

* **Source Data:** `Data/TEST16_cross_mission_evidence_matrix.csv`, `Data/TEST16_peak_summary.csv`, `Data/TEST16_zone_summary.csv`, `Data/TEST16_report.csv` (`1,099` normalized spectral entries across `5` missions; registry-based audit without fit, optimizer, or CEIA operator).
* **Aggregate Summary (`TEST 16` Report):** Across all `5` loaded datasets (`PLANCK`, `WMAP`, `QUIJOTE`, `CLASS`, `COBE`), the median CEIA-zone peak is $\ell = 27.0$, the median centroid is `24.977` ($\ell \in [20, 30]$) and `25.984` ($\ell \in [21, 31]$), the median `CEIA/Post` ratio is `0.990`, the median `CEIA/High` ratio is `0.932`, and the median meta-consistency score is `0.547`.

| Mission | Modality / Scope | CEIA Peak ($\ell$) | Centroid ($\ell \in [20,30]$) | Centroid ($\ell \in [21,31]$) | CEIA / Post | CEIA / High | Top-10 In Zone | Split Cross/Diff | Meta Score (0–1) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **PLANCK** | TT | 28.0 | 24.636 | 24.636 | 0.952 | 0.593 | 0.30 | — | 0.547 |
| **WMAP** | TT | 24.0 | 24.977 | 25.984 | 0.990 | 0.932 | 0.00 | — | 0.523 |
| **QUIJOTE** | TT | 27.0 | 25.123 | 26.055 | 1.104 | 1.165 | 0.20 | 297.67 | 0.691 |
| **CLASS** | EE | 24.0 | 24.888 | 25.932 | 1.071 | 1.488 | 0.40 | 30.94 | 0.658 |
| **COBE** | TT_LIMITED | 29.0 | 25.359 | 26.608 | 0.558 | 0.439 | 0.00 | — | 0.427 |

* **Multi-Mission Audit Takeaways:**
  * **Cross-Modality & Instrument Span:** Spectral peaks/values within $\ell \in [24, 30]$ are tracked across space and ground observations as well as temperature (`TT`) and polarization (`EE`) products, with `QUIJOTE` (`TT`) and `CLASS` (`EE`) showing `CEIA/High` ratios above `1.0` (`1.165` and `1.488`) and split cross-to-diff ratios of `297.67` and `30.94`.
  * **Centroids & Metric Heterogeneity:** Centroids cluster around `24.636–25.359` for $\ell \in [20, 30]$ and `24.636–26.608` for $\ell \in [21, 31]$, while mission source columns differ across entries (`TT`, `EE`, $\Delta\text{BIC}$, and `sigma_Dl`).
  * **Boundary Caveats:** `COBE` is resolution- and noise-limited (`TT_LIMITED`, `CEIA/High = 0.439`), and split cross/diff metrics apply where split maps are available in the registry (`QUIJOTE`, `CLASS`).
```[cite: 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 20, 21, 22, 23, 24]
