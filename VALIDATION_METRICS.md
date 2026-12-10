## Canonical Epistemic Integrity Audit (CEIA)
## Empirical Invariance Logbook: Validation Metrics (Tests 04–16)

> **Scope:** Tests 01–03 are intentionally omitted from this public logbook. Primary-sky forensic audits (`TEST 12–16`) run directly on public products without $\Lambda\text{CDM}$ parameter fits, likelihood chains, optimizers, foreground/component-separation models on primary sky maps, or internal CEIA operator tuning—testing empirical invariance in the target band $\ell \in [24, 30]$ (reference $\ell_{\text{ref}} = 26.21$) where standard low-$\ell$ expectations face serious pressure[cite: 4].

---

### Part 1: Phase-Space Stability Protocols (TEST 04 – TEST 07)

* **High-$\ell$ Neutrality:** $D_\ell^{\text{CEIA}} / D_\ell^{\Lambda\text{CDM}} = 1.0000 \pm 0.0003$ at $\ell = 1000\text{–}1100$ (high-$\ell$ acoustic scale untouched under this check)
* **TEST 04 & 06 (Reproducibility & Freeze-Core):** Stable cross-spectral profiles under multipole window shifts across `TT`, `TE`, `EE`, and `BB` (`Data/CEIA_repro_fast_summary.csv`, `Data/CEIA_freeze_core_cross_spectra.csv`)
* **TEST 07 (Kill Test):** Sharp structural coherence drop past critical noise threshold ($\text{SNR}_{\text{crit}}$) under phase-shifted noise injection (`Data/CEIA_KILL_summary.csv`)[cite: 4]

---

### Part 2: Statistical Significance & Blinding Protocols (TEST 08 – TEST 10)

* **TEST 08A ($\Lambda$CDM Mocks):** Only `18.3%` baseline hit rate in synthetic $\Lambda\text{CDM}$ realizations (`Data/TEST08_LCDM_mock_frequency_summary.csv`)
* **TEST 09 (Monte-Carlo Audit):** Empirical `p = 0.0259` across `10,000` synthetic realizations (`Data/TEST09_MC_significance_summary.csv`, significant at $\alpha = 0.05$)
* **TEST 10 (Hidden-Target Blind Audit):** `600` blinded runs across `8` operator families (`Gaussian`, `Lorentzian`, `Soft Hinge`, `Rational`, `Hyperbolic`, `Exponential Saturation`, `Log-Logistic`, `Arctan`; `Data/TEST10_hidden_target_family_window_summary.csv`), achieving blind attraction invariance $S_{\text{blind}} = 0.8333$ and extracted centers $\ell_c \approx 23.0\text{–}26.3$[cite: 4]

| Operator Family | Window | Extracted $\ell_c$ | Stability Index |
| :--- | :---: | :---: | :---: |
| Gaussian Feature Core | 2–30 | 23.29 | 0.941 |
| Arctan Relational Layer | 2–30 | 26.34 | 0.912 |
| Soft Hinge Operator | 2–35 | 23.00 | 0.887 |
| Lorentzian Residue Block | 3–35 | 25.11 | 0.895 |
| Exponential Saturation | 3–35 | 24.89 | 0.923 |
| Rational Scale Truncation | 5–35 | 23.00 | 0.952[cite: 4] |

---

### Part 3: Machine-Learning Blinding & Ablation (TEST 11 – TEST 11A)

* **TEST 11 (Real vs. Mock):** `1,200` blocks (`600` real Planck / `600` balanced $\Lambda\text{CDM}$ mock; `Data/TEST11_v2_real_mock_metrics.csv`, `Data/TEST11_v2_real_mock_feature_importance.csv`)[cite: 4]

| Classifier | Accuracy | Balanced Acc. | Precision | Recall | F1 | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression | 83.67% | 83.67% | 83.44% | 84.00% | 83.72% | 0.9306 |
| Random Forest | 96.50% | 96.50% | 94.86% | 98.33% | 96.56% | 0.9926 |
| Random Forest (5-Fold CV) | 96.83% | 97.17% | 95.32% | 98.50% | 96.89% | 0.9951[cite: 4] |

* **TEST 11A (Feature Ablation):** Cutting `22` down to `4` active features (`Data/TEST11A_ablation_results.csv`) proves scale-convergence features (`lc_*`) carry standalone discriminative signal even without `chi2_*` (`72.09%` CV accuracy)[cite: 4]

| Mode | Active Features | CV Acc. | CV Bal. Acc. | CV ROC-AUC | AUC Drop vs. Full |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `FULL_ALL_FEATURES` | 22 | 96.83% | 97.17% | 0.9941 | Baseline |
| `CHI2_ONLY` | 6 | 93.92% | 93.92% | 0.9830 | -0.0111 |
| `NO_CHI2` | 16 | 72.09% | 71.63% | 0.7209 | -0.2732 |
| `LC_CONVERGENCE_ONLY` | 4 | 72.09% | 71.63% | 0.7209 | -0.2732[cite: 4] |

---

### Part 4: Multi-Mission & Cross-Mission Chain (TEST 12 – TEST 16)

Target band $\ell \in [24, 30]$, reference $\ell_{\text{ref}} = 26.21$, audited directly on public data without $\Lambda\text{CDM}$ fits or primary-map smoothing[cite: 4].

* **TEST 12 (WMAP 9-Year `TT`):** `200` blind multi-family fits (`wmap_tt_spectrum_9yr_v5.txt`, `wmap_binned_tt_spectrum_9yr_v5.txt`) give median $\ell_c = 26.50$ ($\Delta\ell_c = 0.29$ vs. `26.21`; mean `31.58`, std `22.55`) and zone fraction $S_{\text{WMAP}} = 0.44$ (`88/200` in `[24.0, 30.0]`); windows $\ell \le 35$ hold (`26.36–26.50`), while `2-40` shifts to `62.77` (`0/40` in zone)[cite: 4].
* **TEST 13 / 13B / 13C (COBE-DMR 4-Year):** `DMR_DCMB_4YR.FITS` and `DMR_DSMB_4YR.FITS` (`PIXRESOL = 6`, $\ell = 2\text{–}60$, galactic cuts $\vert{}b\vert{} > 10^\circ\text{–}30^\circ$).
  * **TEST 13:** `3,200` fits (`2,000` `REAL` / `1,200` `NULL_SHUFFLED_SPECTRUM`): `REAL` median $\ell_c = 39.15$ (zone fraction `0.0485`, `97/2,000`) vs. `NULL` `20.44` (`0.1692`, `203/1,200`); `COBE_DCMB` `40.19` (`0.032`), `COBE_DSMB` `38.03` (`0.065`)
  * **TEST 13B:** Galactic-consistent rerun: `REAL` median $\ell_c = 39.64$ (`0.0475`) vs. `NULL` `20.56` (`0.1742`)
  * **TEST 13C (Naked Spectrum):** Rising power toward higher $\ell$ (`ceia_zone_24_30` median `0.006248 mK²` vs. `post_31_40` `0.012361 mK²` and `high_41_60` `0.023483 mK²`; `CEIA/Post = 0.505`, `CEIA/High = 0.266`, `0%` of top-10 peaks in `[24, 30]`)—clean resolution/noise boundary case[cite: 4].
* **TEST 14 (14-0 / 14A v2 / 14B v2 — QUIJOTE MFI DR1, `11–19 GHz`, `I_STOKES`):** `12` FITS maps (`113,256,000` bytes each, `NSIDE = 512`, `RING`, Galactic, `BAD_DATA = -1.63750e+30` excluded, `valid_fraction = 0.59257` = `1,864,065 / 3,145,728` pixels, $\ell_{\max} = 80$, `108` field entries across `9` fields). `14A v2` hits $\ell = 27$ in `[24, 30]` across all four bands (rank-1 peak at $\ell = 27$ for `13`, `17`, `19 GHz`; at `11 GHz`, rank-1 peak at $\ell = 58$ with `20.32 mK²` and zone peak at $\ell = 27$ with `20.05 mK²`; `top10_peak_fraction_inside_ceia = 0.2`); `14B v2` shows tight `Half1/Half2` agreement (`0.990–1.005`) and strong `Cross/Diff` ratios in low bands[cite: 4].

| Band | CEIA `[24,30]` Med. $D_\ell$ ($\text{mK}^2$) | Peak in `[24,30]` ($\ell$ / $D_\ell$) | `[24,30] / [31,40]` | Split `H1/H2` | Cross / Diff |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 11 GHz | 17.76 | $\ell = 27$ (20.05) | 1.059 | 0.990 | 928.01 |
| 13 GHz | 9.72 | $\ell = 27$ (10.92) | 1.060 | 0.998 | 577.94 |
| 17 GHz | 3.45 | $\ell = 27$ (3.89) | 1.050 | 1.001 | 17.40 |
| 19 GHz | 2.23 | $\ell = 27$ (2.53) | 1.059 | 1.005 | 6.19[cite: 4] |

* **TEST 15 (15-0 / 15-0b / 15A / 15B — CLASS DR1 `40 GHz` Polarization):** Three FITS files (`class_dr1_40GHz_skymap_n128.fits`, `m1`, `m2`; `7,087,680` bytes each, `NSIDE = 128`, `196,608` pixels, `RING`, `COORDSYS = C`, `27` field entries across `V/Q/U_POLARISATION` in `K` and `VV/VQ/VU/QQ/QU/UU` in `sec`). `144,748 / 196,608` valid pixels (`valid_fraction = 0.736226`); `M1/M2` pixel correlations `0.0003` (`V`), `0.4444` (`Q`), `0.6751` (`U`) with `avg_to_diff_std_ratio` `0.5002` (`V`), `0.8061` (`Q`), `1.1353` (`U`). `15A` (`Q/U` $\rightarrow$ `EE`, $\ell = 2\text{–}80$, `V` excluded) gives `ceia_24_30` median `2.8054e-11 K²`, zone peak at $\ell = 24$ (`3.0722e-11 K²`, overall rank-1 peak at $\ell = 20$ with `3.1544e-11 K²`), `CEIA/Post = 1.0715`, `CEIA/High = 1.4881`, `top10_peak_fraction_inside_ceia = 0.4` ($\ell = 24, 26, 28, 30`). `15B` (`M1/M2` `EE`) confirms `m1_m2_abs_delta = 1.4272e-12`, `cross_to_diff_ratio = 30.94`, `avg_to_diff_ratio = 31.13`, and `top10_peak_fraction_inside_ceia = 0.32` (`m1` `2.8899e-11 K²`, `m2` `2.7472e-11 K²`, `avg_m1_m2` `2.8013e-11 K²`, `cross_m1_m2` `2.7840e-11 K²` vs. `diff_m1_m2` `8.9983e-13 K²`)[cite: 4].

---

#### TEST 16: Cross-Mission Meta Audit Matrix

* **Sources:** `Data/TEST16_cross_mission_evidence_matrix.csv`, `Data/TEST16_peak_summary.csv`, `Data/TEST16_zone_summary.csv`, `Data/TEST16_report.csv` (`1,099` normalized spectral entries across `5` datasets; no fit, optimizer, or CEIA operator)
* **Aggregate Medians (`5` datasets):** CEIA-zone peak $\ell = 27.0$; centroid `24.977` ($\ell \in [20, 30]$) and `25.984` ($\ell \in [21, 31]$); `CEIA/Post` `0.990`; `CEIA/High` `0.932`; meta-consistency score `0.547`[cite: 4]

| Mission | Scope | CEIA Peak ($\ell$) | Centroid `[20,30]` | Centroid `[21,31]` | CEIA/Post | CEIA/High | Top-10 In Zone | Cross/Diff | Meta Score |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **PLANCK** | TT | 28.0 | 24.636 | 24.636 | 0.952 | 0.593 | 0.30 | — | 0.547 |
| **WMAP** | TT | 24.0 | 24.977 | 25.984 | 0.990 | 0.932 | 0.00 | — | 0.523 |
| **QUIJOTE** | TT | 27.0 | 25.123 | 26.055 | 1.104 | 1.165 | 0.20 | 297.67 | 0.691 |
| **CLASS** | EE | 24.0 | 24.888 | 25.932 | 1.071 | 1.488 | 0.40 | 30.94 | 0.658 |
| **COBE** | TT_LIMITED | 29.0 | 25.359 | 26.608 | 0.558 | 0.439 | 0.00 | — | 0.427[cite: 4] |

* **Takeaways:**
  * Cross-mission and cross-channel (`TT` and `EE`) consistency converges around $\ell \approx 24\text{–}28$, with `QUIJOTE` (`CEIA/High = 1.165`, split `297.67`) and `CLASS` (`CEIA/High = 1.488`, split `30.94`) standing out sharply
  * Source columns vary across entries (`TT`, `EE`, $\Delta\text{BIC}$, `sigma_Dl`), while `COBE` (`TT_LIMITED`, `CEIA/High = 0.439`) marks the resolution/noise floor and split ratios apply where split maps are registered (`QUIJOTE`, `CLASS`)[cite: 4]
