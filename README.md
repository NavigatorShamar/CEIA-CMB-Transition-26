# Canonical Epistemic Integrity Audit (CEIA)
## Empirical Invariance Protocol: Low-ℓ CMB Structure & Transition Scale (ℓ ≈ 26)

## Executive Summary
This repository documents the validation protocols, forensic diagnostics, and statistical checks of the Canonical Epistemic Integrity Audit (CEIA) examining a recurring feature near ℓ ≈ 26 (target zone ℓ ∈ [24, 30]) in Cosmic Microwave Background (CMB) datasets.

Evaluated across legacy Planck spectra (TT/TE/EE/BB) as well as multi-mission audits—spanning Planck, WMAP, COBE-DMR, QUIJOTE, and CLASS—the protocol tests whether this feature persists across independent data products, windows, and splits without model fitting or smoothing on primary sky maps. Results are reported descriptively as empirical audit findings without claiming new physics or falsifying ΛCDM.

> **Scope Note:** Tests 01–03 are intentionally omitted from the public repository logbook.

## Visual Proof & Lab Diagnostics
Generated on a standalone local lab setup without ΛCDM parameter fits, model smoothing, or CEIA operator tuning on primary sky maps:
- **Figure 1 – Stability & Freeze-Core Diagnostics (TEST 04–07):** Window-shift behavior, high-ℓ baseline checks, and perturbation thresholds.
- **Figure 2 – Real vs. Mock Classification & Ablation (TEST 11 / TEST 11A):** Cross-validated separation between real Planck blocks and ΛCDM mock sets, including feature-ablation behavior.
- **Figure 3 – Cross-Mission Meta Audit (TEST 16):** Multi-mission summary across Planck, WMAP, QUIJOTE, CLASS, and COBE-DMR (resolution- and noise-limited).

## Validation Pipeline Status

### Part I: Stability, Statistical & Blind Audits (TEST 04 – TEST 11A)

| Stage | Focus | Scope / Metric | Status |
| :--- | :--- | :--- | :--- |
| **TEST 04 & 06** | Reproducibility & Freeze-Core | Window boundary shifts & cross-spectra (TT/TE/EE/BB) | DOCUMENTED |
| **TEST 07** | Multi-Family Kill Test | Phase-shifted noise & critical SNR threshold | DOCUMENTED |
| **TEST 08A** | ΛCDM Mock Frequency | Baseline hit rate on synthetic ΛCDM realizations | DOCUMENTED |
| **TEST 09** | Monte-Carlo Significance | Non-parametric p-value across 10,000 runs | DOCUMENTED |
| **TEST 10** | Hidden-Target Blind Audit | Blind recovery across 8 operator families (600 blocks) | DOCUMENTED |
| **TEST 11** | Real vs. Mock Classification | Blind discrimination (1,200 blocks, 5-fold CV) | DOCUMENTED |
| **TEST 11A** | Feature Ablation Audit | Stability under `chi2_*` removal and `lc_*` checks | DOCUMENTED |

### Part II: Multi-Mission Forensic & Cross-Mission Chain (TEST 12 – TEST 16)

| Stage | Mission / Scope | Modality / Architecture | Key Audit Focus | Status |
| :--- | :--- | :--- | :--- | :--- |
| **TEST 12** | WMAP (9-Year) | Space / TT | External multi-family audit on published 9-year TT spectrum | DOCUMENTED |
| **TEST 13 (13B/13C)** | COBE-DMR (4-Year) | Space / TT_LIMITED | Max-Hard, galactic-consistent & naked spectrum boundary check | DOCUMENTED |
| **TEST 14 (14-0/14A/14B)** | QUIJOTE (MFI DR1) | Ground (Tenerife) / TT (11–19 GHz) | FITS inspection, full-map `I_STOKES` reconstruction & half1/half2 splits | DOCUMENTED |
| **TEST 15 (15-0/15-0b/15A/15B)** | CLASS (DR1, 40 GHz) | Ground (Atacama) / EE (Q/U polarization) | FITS/map checks, `EE` reconstruction & M1/M2 split consistency | DOCUMENTED |
| **TEST 16** | Cross-Mission Meta Audit | Planck, WMAP, QUIJOTE, CLASS, COBE | Multi-mission peak, centroid, zone ratio, coverage & split summary | DOCUMENTED |

*(Detailed numerical tables, p-values, feature importances, and per-mission summaries are recorded in `VALIDATION_METRICS.md`.)*

## Audit Scope & Methodological Notes
1. **Scale Recurrence vs. Baseline Expectations:** Recurring structure near ℓ ≈ 26 across several independent datasets—alongside a low baseline hit rate in synthetic ΛCDM mocks (TEST 08A) and `p = 0.0259` in Monte-Carlo checks (TEST 09)—motivates careful inspection of large-angle scale behavior rather than assuming pure chance immediately.
2. **Instrument & Modality Differences:** Datasets differ in resolution, sky coverage, foreground/noise levels, and observables (`TT`, `EE`, and derived audit columns), so each mission is evaluated within its own observational limits.
3. **Explicit Boundary Cases:** COBE-DMR (`TT_LIMITED`) acts as a resolution- and noise-limited boundary case without signal replication, while ground-based primary maps (QUIJOTE, CLASS) are audited without component separation or foreground modeling.
4. **Descriptive Interpretation:** Audit metrics characterize empirical consistency across test configurations and splits; they do not by themselves establish new physics or invalidate ΛCDM.

## Repository Structure
- `Data/` — Aggregated audit tables and summaries (`CEIA_KILL_summary.csv`, `TEST10_hidden_target_family_window_summary.csv`, `TEST 11 / 11A` tables, `TEST 15` / `TEST 16` summaries).
- `Assets/` — Diagnostic dashboards and multi-mission overview figures.
- `VALIDATION_METRICS.md` — Numerical results, statistical protocols, and cross-mission audit tables.
- `ARCHITECTURE.md` — High-level interface and audit structure documentation.

## Verification & IP Notice
Proprietary core operators and internal runtime implementations remain closed-source. Forensic logs, summary tables, and audit scripts for public datasets are provided for transparency and independent verification. To report an issue or inquire about benchmark data, open an issue or contact the project lead directly.

© 2026 Resonanzraum-Initiative. All rights reserved.
