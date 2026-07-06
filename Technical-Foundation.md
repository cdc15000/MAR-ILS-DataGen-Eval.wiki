# Technical Foundation

## Overview

This test method quantifies the change in **diagnostic-task preservation** (ΔAUC) caused by a Metal Artifact Reduction (MAR) algorithm, using a 2D Channelized Hotelling Observer (CHO). The framework follows the task-based signal-detection approach of Vaishnav et al. (Medical Physics, 47(8), 2020), specialized to a single axial slice to bound covariance-estimation variance.

## 1. The Detection Task

The test is a **Signal-Known-Exactly (SKE)** / **Background-Known-Exactly (BKE)** binary detection task.

* **Null hypothesis (H₀):** lesion absent — background + noise + metal artifacts.
* **Alternative hypothesis (H₁):** lesion present — signal + background + noise + metal artifacts.

Each realization is independent and reconstructed from a distinct noise seed.

## 2. Why 2D, Single-Slice

v7.0.0 is strictly a **2D, single-slice** observer: only `slice_0129.dcm` (LESION_SLICE_INDEX = 128, 1-indexed) is evaluated from each realization. **3D integration shall not be performed (§A1.5.3)** because:

* The lesion is a circular disc confined to slice 128, so the SKE signal is zero on every other slice — integrating them adds noise without signal.
* Per-slice covariance estimation with N = 40 realizations is more stable than volumetric covariance across 256 × N samples.
* Single-slice 2D matches the dimensionality of the Laguerre-Gauss channel templates, eliminating partial-volume bias.

## 3. Channelization (Dimensionality Reduction)

A raw 121 × 121 ROI contains 14,641 pixels — too large for stable covariance estimation at N = 40. The ROI is projected onto **M = 10 Laguerre-Gauss (LG) channels**.

The j-th channel output vⱼ is the inner product of the image vector g with the channel template uⱼ:

$$v_j = u_j^\top g$$

The feature vector v ∈ ℝ¹⁰ is what the observer uses for decisions. Channel width parameter **a = 7.5 voxels** (= 1.5 × lesion radius of 5 voxels).

## 4. The Hotelling Template

The template w is computed from the inverse regularized covariance, using **LA (lesion-absent) covariance only**:

$$w = (K_{LA} + \lambda I)^{-1}\, \langle \Delta v \rangle$$

* ⟨Δv⟩ = mean difference between H₁ and H₀ channel outputs.
* Tikhonov regularization: λ = 0.01 × trace(K_LA) / M.
* The decision statistic is λ = wᵀv.

## 5. Performance Metric: AUC and ΔAUC

AUC is estimated from the decision statistics of the H₀ and H₁ sets using the **Mann-Whitney U-statistic** with **leave-one-out (LOO) hold-out**. A 1000-resample bootstrap provides the 95% CI on each AUC and a paired bootstrap CI on the reported improvement metric:

$$\Delta AUC = AUC_{MAR} - AUC_{noMAR}$$

### Locked Baseline (2026-04-07)

* `BASELINE_AUC_noMAR = 0.8294`, 95% CI [0.7612, 0.9025] at N = 40, internal noise σ = 15.
* AUC equivalence tolerance: **±0.005**.

---

## Rationale

### Metrological Stability
To support an ASTM ILS, repeatability is prioritized over clinical realism. A fan-beam analytic phantom with a centered iron rod and a deterministic lesion location provides a stationary detection task suitable for stable CHO covariance estimation.

### Defending "Untested" Status
This standard addresses IEC National Committee feedback on the MAR Type Test. The CHO provides objective evidence of conspicuity recovery, replacing the subjectivity of artifact-width measurements.

### Bias and Trueness (ISO 5725)
The reference implementation includes LOO hold-out AUC, Wilcoxon signed-rank diagnostics, 50/50 estimation bias, noise sensitivity sweep, and sigmoid AUC fit. The combination satisfies ISO 5725 trueness requirements.

### Fan-Beam Realism
Unlike the historical parallel-beam v5.3.0 / v6.0.0 research framework, v7.0.0 uses fan-beam geometry (SID = 570 mm, SDD = 1040 mm) matching clinical CT scanner geometry, improving the regulatory relevance of the measured ΔAUC.
