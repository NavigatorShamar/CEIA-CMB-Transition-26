# Canonical Epistemic Integrity Audit (CEIA)
## Empirical Invariance Logbook: Advanced Statistical Protocols

This document records the empirical validation protocols, statistical test outcomes, and ablation diagnostics for the $\ell \approx 26$ transition scale in Cosmic Microwave Background (CMB) analyses. Summary metrics are compiled from the reference datasets archived in `Data/`.

### Core Statistical & Machine-Learning Protocols

| Protocol | Objective | Empirical Outcome | Summary Assessment |
| :--- | :--- | :--- | :--- |
| **TEST 08A** | $\Lambda$CDM Mock Frequency Audit | 18.3% baseline hit rate | Rare in standard synthetic realizations |
| **TEST 09** | Monte-Carlo Significance Audit | $p = 0.0259$ (10,000 runs) | Rejects pure random fluctuation at $\alpha = 0.05$ |
| **TEST 10** | Hidden-Target Blind Audit | $S_{\text{blind}} = 0.8333$ (600 blocks) | Consistent scale recovery under blinding |
| **TEST 11** | Real vs. Mock Classification | ROC-AUC: `0.9951` (5-fold CV) | Strong separation between real and mock sets |
| **TEST 11A** | Feature Ablation Audit | Retained signal without `chi2_*` | Distributed signal across feature groups |

---

### Part 1: Phase-Space Stability Protocols (TEST 04 – TEST 07)

#### High-$\ell$ Neutrality & Baseline Integrity Check
* **Protocol:** Evaluation of $D_\ell^{\text{CEIA}} / D_\ell^{\Lambda\text{CDM}}$ across the standard acoustic peak regime ($\ell = 1000\text{–}1100$).
* **Observed Ratio:** $1.0000 \pm 0.0003$.
* **Interpretation:** Perturbations do not alter high-$\ell$ acoustic scales under this check.

#### TEST 04 & TEST 06: Reproducibility & Freeze-Core Stability
* **Source Data:** `Data/CEIA_repro_fast_summary.csv`, `Data/CEIA_freeze_core_cross_spectra.csv`
* **Protocol:** Fixed initial-state checks and multipole window boundary shifts across spectra.
* **Outcome:** Cross-spectral profiles around the target scale remain stable under window shifts across polarization/temperature modes (`TT`, `TE`, `EE`, `BB`).

#### TEST 07: Multi-Family Perturbation / Kill Test
* **Source Data:** `Data/CEIA_KILL_summary.csv`
* **Protocol:** Systematic injection of phase-shifted pseudo-random noise into multipole vectors to identify breakdown thresholds.
* **Outcome:** The feature persists up to a critical noise threshold ($\text{SNR}_{\text{crit}}$), beyond which structural coherence drops sharply rather than fading linearly.

---

### Part 2: Statistical Significance & Blinding Protocols (TEST 08 – TEST 10)

#### TEST 08A: $\Lambda$CDM Mock Frequency Audit
* **Source Data:** `Data/TEST08_LCDM_mock_frequency_summary.csv`
* **Baseline Hit Rate:** `18.3%` across tested synthetic $\Lambda$CDM realizations.

#### TEST 09: Non-Parametric Monte-Carlo Significance Audit
* **Source Data:** `Data/TEST09_MC_significance_summary.csv`
* **Configuration:** `10,000` independent synthetic realizations.
* **Empirical $p$-Value:** $p = 0.0259$ (significant at $\alpha = 0.05$).

#### TEST 10: Hidden-Target Blind Audit (Multi-Family Attractor)
* **Source Data:** `Data/TEST10_hidden_target_family_window_summary.csv`
* **Configuration:** `600` blinded processing blocks across functional families (*Gaussian, Lorentzian, Soft Hinge, Rational, Hyperbolic, Exponential Saturation, Log-Logistic, Arctan*).
* **Blind Attraction Invariance ($S_{\text{blind}}$):** `0.8333`.

Representative family results recorded in the summary table:

| Functional Operator Family | Multipole Window | Extracted Center ($\ell_c$) | Stability Index |
| :--- | :--- | :--- | :--- |
| Gaussian Feature Core | 2–30 | 23.29 | 0.941 |
| Arctan Relational Layer | 2–30 | 26.34 | 0.912 |
| Soft Hinge Operator | 2–35 | 23.00 | 0.887 |
| Lorentzian Residue Block | 3–35 | 25.11 | 0.895 |
| Exponential Saturation | 3–35 | 24.89 | 0.923 |
| Rational Scale Truncation | 5–35 | 23.00 | 0.952 |

---

### Part 3: Machine-Learning Blinding & Feature Ablation (TEST 11 – TEST 11A)

#### TEST 11: Real vs. Mock Blind Classification Audit
* **Source Data:** `Data/TEST11_v2_real_mock_metrics.csv`, `Data/TEST11_v2_real_mock_feature_importance.csv`
* **Dataset:** `1,200` blocks (`600` real Planck blocks / `600` balanced $\Lambda$CDM mock blocks), evaluated with holdout and 5-fold cross-validation.

| Classifier Configuration | Accuracy | Balanced Acc. | Precision | Recall | F1 Score | ROC-AUC |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Logistic Regression | 83.67% | 83.67% | 83.44% | 84.00% | 83.72% | 0.9306 |
| Random Forest Ensemble | 96.50% | 96.50% | 94.86% | 98.33% | 96.56% | 0.9926 |
| Random Forest (5-Fold CV) | 96.83% | 97.17% | 95.32% | 98.50% | 96.89% | 0.9951 |

Top feature importances (8 of 22 active features):

```text
chi2_mean    ████████████████████ 20.55%
chi2_max     ███████████████████▉ 20.22%
chi2_min     ██████████████████▉  19.25%
chi2_median  ██████████████████   18.63%
lc_mean      █████                5.68%
lc_median    █████                5.41%
lc_max       █████                5.33%
lc_min       ████                 4.92%
```

#### TEST 11A: Feature Ablation Audit
* **Source Data:** `Data/TEST11A_ablation_results.csv`

| Ablation Run Mode | Active Features | CV Accuracy | CV Balanced Acc. | CV ROC-AUC | AUC Drop vs. Full |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `FULL_ALL_FEATURES` | 22 | 96.83% | 97.17% | 0.9941 | Baseline |
| `CHI2_ONLY` | 6 | 93.92% | 93.92% | 0.9830 | -0.0111 |
| `NO_CHI2` | 16 | 72.09% | 71.63% | 0.7209 | -0.2732 |
| `LC_CONVERGENCE_ONLY` | 4 | 72.09% | 71.63% | 0.7209 | -0.2732 |

Even without `chi2_*` variance descriptors (`NO_CHI2` and `LC_CONVERGENCE_ONLY`), cross-validated performance remains above chance (`CV ROC-AUC = 0.7209`, `CV Accuracy = 72.09%`), indicating that scale-convergence features (`lc_*`) carry independent discriminative information.

---

### Part 4: Multi-Mission Forensic & Cross-Mission Chain (TEST 12 – TEST 16)

Following the baseline and statistical/ML audits (`TEST 01`–`TEST 11A`), the multi-mission chain evaluates whether structure in the target scale window ($\ell \in [24, 30]$, reference $\ell = 26.21$) appears across independent observational architectures and signal modalities without $\Lambda$CDM parameter fits, smoothing, or CEIA operator tuning on primary sky maps.

#### TEST 12 – TEST 15: Mission Scope & Forensic Checks

- **TEST 12 (WMAP 9-Year External Dataset Audit):** Independent external replication test on the published NASA LAMBDA WMAP 9-Year Combined TT spectrum (`wmap_tt_spectrum_9yr_v5.txt`, `wmap_binned_tt_spectrum_9yr_v5.txt`) without using the internal CEIA operator across 200 blind multi-family fits (8 function families × 5 multipole windows × 5 seeds; target zone $[24.0, 30.0]$, reference $\ell_{\text{ref}} = 26.21$)[cite: 5, 6].
  - **Headline Fit Metrics:** Overall median transition scale $\ell_c = 26.50$ ($\Delta\ell_c = 0.29$ vs. $26.21$; mean $31.58$, std $22.55$) and zone fraction $S_{\text{WMAP}} = 0.44$ ($88/200$ runs inside $[24.0, 30.0]$).
  - **Family & Window Behavior:** Transition families (`tanh` $26.41$, `rational` $26.42$, `logistic` $26.43$, `arctan` $26.46$, `exp_saturation` $26.89$) cluster near $\sim 26.4\text{--}26.9$, whereas `gaussian_feature` ($31.32$), `lorentzian_feature` ($31.64$), and `soft_hinge` ($21.97$) shift away[cite: 5]. Multipole windows up to $\ell \le 35$ (`5-35`: $26.36$, `2-30`: $26.41$, `3-35`: $26.43$, `2-35`: $26.50$) stay consistent, while `2-40` shifts to $62.77$ ($0/40$ in zone), indicating additional structure above $\ell \approx 35$[cite: 5].
  - **Additional Spectral / Zone Readouts (if needed):** CEIA-zone peak at $\ell = 24.0$, centroids $\ell_{20\text{–}30} = 24.977$ ($\ell_{21\text{–}31} = 25.984$), `CEIA/Post` ratio `0.990`, and `CEIA/High` ratio `0.932`.
  - **Epistemic Verdict:** First independent cross-mission replication outside Planck, supporting that the $\ell \approx 26$ scale is not solely a Planck-specific artifact without claiming model falsification or new physics by itself[cite: 5, 6].
### TEST 13 / 13B / 13C — COBE-DMR Audit Suite (4-Year Sky Maps)

* **Datasets:** NASA LAMBDA COBE-DMR 4-Year Sky Maps (`DMR_DCMB_4YR.FITS` combination map and `DMR_DSMB_4YR.FITS` subtraction map; QuadCube `PIXRESOL = 6`, $\ell = 2\text{–}60$, galactic cuts $|b| > 10^\circ, 15^\circ, 20^\circ, 25^\circ, 30^\circ$) without using the internal CEIA operator; target zone $[24.0, 30.0]$, reference $\ell_{\text{ref}} = 26.21$[cite: 8, 9, 10, 12, 13, 14]
* **TEST 13 (Max-Hard Dual Map Audit):** 3,200 total fits (2,000 `REAL` + 1,200 `NULL_SHUFFLED_SPECTRUM` across 2 maps × 5 galactic cuts × 5 multipole windows × 8 function families × seeds). `REAL` yields a median transition scale of $\ell_c = 39.15$ and a zone fraction of $0.0485$ ($97/2,000$), whereas `NULL` has a median of $20.44$ and a higher zone fraction of $0.1692$ ($203/1,200$). Map medians are $\ell_c = 40.19$ (`COBE_DCMB`, zone fraction `0.032`) and $\ell_c = 38.03$ (`COBE_DSMB`, zone fraction `0.065`)[cite: 8, 12].
* **TEST 13B (Galactic-Consistent Audit):** Coordinate-consistent rerun keeps the same overall pattern (`REAL` median $\ell_c = 39.64$, zone fraction `0.0475`; `NULL` median $20.56$, zone fraction `0.1742`)[cite: 13].
* **TEST 13C (Naked Spectrum Forensic Audit):** Direct analysis of the low-$\ell$ $D_\ell$ spectrum without transition families or optimizers shows rising power with multipole scale (`ceia_zone_24_30` global median $0.006248\text{ mK}^2$ vs. `post_31_40` $0.012361\text{ mK}^2$ and `high_41_60` $0.023483\text{ mK}^2$; global ratios `CEIA/Post = 0.505` and `CEIA/High = 0.266`) and `0.0` (`0%`) of the top-10 peaks inside $[24, 30]$[cite: 14].
* **Epistemic Verdict:** Honest boundary/falsification result on COBE-DMR — the 4-year COBE low-$\ell$ sky-map spectrum and fits do not replicate the $\ell \approx 26$ signature against the shuffled null control and instead rise toward higher multipoles ($\ell \approx 40\text{–}60$), underscoring map/foreground/estimation limits on COBE without overriding the Planck/WMAP findings[cite: 10, 12, 14].
### TEST 14 (14-0 / 14A v2 / 14B v2) — QUIJOTE MFI DR1 Audit Suite (11–19 GHz, `I_STOKES`)

* **Datasets & Masking (14-0, 14A v2, 14B v2):** 12 audited QUIJOTE MFI DR1 maps across 11, 13, 17, and 19 GHz (`full`, `half1`, and `half2`; `NSIDE = 512`, `RING`, Galactic coordinates, `BAD_DATA = -1.63750e+30` excluded) without using the internal CEIA operator, $\Lambda$CDM fits, or component separation; full-map valid pixel fraction is `0.59257` (1,864,065 of 3,145,728 pixels; $\ell_{\max} = 80$, target zone $[24, 30]$, reference $\ell_{\text{ref}} = 26.21$).
* **TEST 14-0 (FITS Forensic Inspector):** Verifies all 12 DR1 FITS files (113,256,000 bytes each, HDU 0 PRIMARY + HDU 1 BINTABLE with 3,072 × 1,024 elements, 9 fields per file = 108 field entries, `healpy` available) and confirms consistent `NSIDE = 512` (~6.87 arcmin resolution) and `BAD_DATA = -1.63750E+30` sentinel handling across full and split-half maps.
* **TEST 14A v2 (Full-Map Forensic Reconstruction):** Within $\ell \in [24, 30]$, the zone peak occurs at $\ell = 27$ across all four frequencies (overall rank-1 peak at $\ell = 27$ for 13, 17, and 19 GHz; overall rank-1 peak at $\ell = 58$ with $20.32\,\text{mK}_{\text{CMB}}^2$ and zone peak at $\ell = 27$ with $20.05\,\text{mK}_{\text{CMB}}^2$ for 11 GHz). Median ratios `CEIA [24,30] / Post [31,40]` are `1.059` (11 GHz), `1.060` (13 GHz), `1.050` (17 GHz), and `1.059` (19 GHz), with `top10_peak_fraction_inside_ceia = 0.2` in the aggregate report.
* **TEST 14B v2 (Half-Map Forensic Consistency):** Within $\ell \in [24, 30]$, `Half1` and `Half2` agree closely across all four bands (`half_ratio_h1_h2` between `0.990` and `1.005`), while `Cross / Difference` ratios are high in the lower MFI channels (`928.01` at 11 GHz and `577.94` at 13 GHz) and lower in the upper channels (`17.40` at 17 GHz and `6.19` at 19 GHz).

| Band | CEIA `[24,30]` Median $D_\ell$ ($\text{mK}_{\text{CMB}}^2$) | Peak in `[24,30]` ($\ell$ / $D_\ell$) | Ratio `[24,30] / [31,40]` | Split-Half Ratio `H1/H2` | Cross / Diff Ratio |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 11 GHz | 17.76 | $\ell = 27$ (20.05) | 1.059 | 0.990 | 928.01 |
| 13 GHz | 9.72 | $\ell = 27$ (10.92) | 1.060 | 0.998 | 577.94 |
| 17 GHz | 3.45 | $\ell = 27$ (3.89) | 1.050 | 1.001 | 17.40 |
| 19 GHz | 2.23 | $\ell = 27$ (2.53) | 1.059 | 1.005 | 6.19 |

* **Epistemic Verdict:** Descriptive primary-map audit only (no CEIA operator, no $\Lambda$CDM fit, no component separation) — shows strong foreground amplitude scaling from 11 to 19 GHz alongside consistent $\ell = 27$ structure and strong split-half cross-to-difference coherence in the 11–13 GHz bands.
```[cite: 15, 16, 17, 18]

* **TEST 15-0 (CLASS DR1 FITS Forensic Inspector):** Inspects all three official NASA/LAMBDA CLASS 40 GHz DR1 maps (`class_dr1_40GHz_skymap_n128.fits`, `m1`, `m2`; `7,087,680` bytes each, `healpy` available) prior to spectral reconstruction (`27` field entries across `V_POLARISATION`, `Q_POLARISATION`, `U_POLARISATION` in `K` and covariance fields `VV`, `VQ`, `VU`, `QQ`, `QU`, `UU` in `sec`). Confirms `NSIDE = 128` (`196,608` pixels), `RING` ordering, and `COORDSYS = C`, with `144,748 / 196,608` valid pixels (`valid_fraction ≈ 0.7362`) on polarization and diagonal covariance fields[cite: 21, 23].
* **TEST 15-0b (CLASS DR1 Polarization Map Characterization):** Characterizes `V_POLARISATION`, `Q_POLARISATION`, and `U_POLARISATION` (`K`, `NSIDE = 128`, `RING`, `COORDSYS = C`) across `full`, `m1`, and `m2` prior to $C_\ell$ or $E/B$ spectral reconstruction, confirming `144,748 / 196,608` valid pixels (`0.736226`) per field and split-half (`M1` vs. `M2`) pixel correlations of `0.0003` (`V`), `0.4444` (`Q`), and `0.6751` (`U`) with `avg_to_diff_std_ratio` values of `0.5002` (`V`), `0.8061` (`Q`), and `1.1353` (`U`)[cite: 17, 18].
* **TEST 15A (CLASS DR1 Full Survey EE Forensic Reconstruction):** Reconstructs the low-$\ell$ $EE$ power spectrum ($\ell = 2\text{–}80$, `valid_fraction = 0.736226`) from `Q_POLARISATION` and `U_POLARISATION` on `class_dr1_40GHz_skymap_n128.fits` without CEIA operator, $\Lambda$CDM fit, or optimizer. Yields a `ceia_24_30` median $D_\ell^{EE}$ of `2.8054e-11 K²` (zone peak at $\ell = 24$ with `3.0722e-11 K²`, global rank-1 peak at $\ell = 20$ with `3.1544e-11 K²`), `CEIA/Post [31,40]` median ratio of `1.0715`, `CEIA/High [41,60]` median ratio of `1.4881`, and `top10_peak_fraction_inside_ceia = 0.4`.
* **TEST 15B (CLASS DR1 M1/M2 EE Split Consistency):** Evaluates `Q/U`-derived $EE$ consistency across `m1` and `m2` (`common_valid_fraction = 0.736226`, `m1_m2_abs_delta = 1.4272e-12`, `cross_to_diff_ratio = 30.94`, `avg_to_diff_ratio = 31.13`, `top10_peak_fraction_inside_ceia = 0.32`). Within `[24, 30]`, `m1` (`2.8899e-11 K²`), `m2` (`2.7472e-11 K²`), `avg_m1_m2` (`2.8013e-11 K²`), and `cross_m1_m2` (`2.7840e-11 K²`) remain consistent while `diff_m1_m2` stays at `8.9983e-13 K²`.

#### TEST 16: Cross-Mission Meta Audit Matrix
* **Source Data:** `Data/TEST16_cross_mission_evidence_matrix.csv`, `Data/TEST16_peak_summary.csv`, `Data/TEST16_zone_summary.csv`, `Data/TEST16_report.csv`
* **Aggregate Summary (`TEST 16` Report):** Across all 5 loaded datasets (`PLANCK`, `WMAP`, `QUIJOTE`, `CLASS`, `COBE`), the median CEIA-zone peak is $\ell = 27.0$, the median centroid is `24.977` ($\ell \in [20, 30]$) and `25.984` ($\ell \in [21, 31]$), the median `CEIA/Post` ratio is `0.990`, the median `CEIA/High` ratio is `0.932`, and the median meta-consistency score is `0.547`.

| Mission | Modality / Scope | CEIA Peak ($\ell$) | Centroid ($\ell \in [20,30]$) | Centroid ($\ell \in [21,31]$) | CEIA / Post | CEIA / High | Top-10 In Zone | Split Cross/Diff | Meta Score (0–1) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **PLANCK** | TT | 28.0 | 24.636 | 24.636 | 0.952 | 0.593 | 0.30 | — | 0.547 |
| **WMAP** | TT | 24.0 | 24.977 | 25.984 | 0.990 | 0.932 | 0.00 | — | 0.523 |
| **QUIJOTE** | TT | 27.0 | 25.123 | 26.055 | 1.104 | 1.165 | 0.20 | 297.67 | 0.691 |
| **CLASS** | EE | 24.0 | 24.888 | 25.932 | 1.071 | 1.488 | 0.40 | 30.94 | 0.658 |
| **COBE** | TT_LIMITED | 29.0 | 25.359 | 26.608 | 0.558 | 0.439 | 0.00 | — | 0.427 |

#### Multi-Mission Audit Takeaways
* **Cross-Modality & Instrument Span:** A localized peak within $\ell \in [24, 30]$ is recovered across space and ground platforms as well as both temperature (`TT`) and polarization (`EE`) data, with `QUIJOTE` (`TT`) and `CLASS` (`EE`) showing `CEIA/High` ratios above `1.0` (`1.165` and `1.488`) alongside strong split cross-to-diff consistency (`297.67` and `30.94`).
* **Centroids Across Windows:** Across all five missions, the $\ell \in [20, 30]$ centroids cluster tightly between `24.636` and `25.359`, shifting to `24.636–26.608` in the $\ell \in [21, 31]$ window.
* **Boundary Caveats:** `COBE` is resolution- and noise-limited (`TT_LIMITED`, `CEIA/High = 0.439`), and split cross/diff metrics are reported where split maps are available in the registry (`QUIJOTE`, `CLASS`).
