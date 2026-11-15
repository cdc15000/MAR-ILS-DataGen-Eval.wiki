# Technical Foundation

## Overview

The test method quantifies how a Metal Artifact Reduction (MAR) algorithm changes the detectability of a low-contrast lesion, using a channelized Hotelling observer (CHO). It follows the framework of Vaishnav et al. (Medical Physics, 47(8), 2020): the same phantom, task, observer and figure of merit.

## 1. The detection task

A signal-known-exactly, background-known-statistically binary task.

* **H₀:** lesion absent: textured background, metal artifacts, noise.
* **H₁:** lesion present: a 10 mm disk at the phantom center, plus the same.

Each image is independent: its own inset angle and its own noise.

## 2. The observer

The 121 × 121 pixel region at the phantom center is reduced to **10 dense difference-of-Gaussians channels** (Abbey and Barrett 2001; σ₀ = 0.005 per pixel, α = 1.4, Q = 1.67). The Hotelling template is w = Σ⁻¹Δμ with Σ the pooled covariance of the two classes. No internal noise or regularization term is added (the σ = 15 term of earlier versions is removed). AUC = Φ(SNR/√2) from the test statistics t = wᵀv.

## 3. AUC∞: removing the dependence on training size

A CHO trained on a finite number of images underestimates AUC on new images (hold-out) and overestimates it on its own training images (resubstitution). Following Vaishnav et al., both are computed for training sizes from 25 to 1000, fitted against 1/N, and extrapolated to 1/N = 0; AUC∞ is the mean of the two intercepts. The method reports **ΔAUC∞ = AUC∞(MAR) − AUC∞(noMAR)**.

Earlier versions reported hold-out AUC at a fixed N. A study in October 2026 showed that this value depends on N (for a degrading method the bias at N = 80 was −0.05 against N = 1000), which the antler-plot extrapolation removes.

**Error and confidence interval:** the error ε of AUC∞ combines a bias term (half the gap between the two intercepts) and a variance term (the standard error of AUC∞ over 50 random draws of training images). For ΔAUC∞ the MAR and no-MAR series share the same draws, so ε is computed from the paired differences. The 95 % confidence interval used in the control checks is ΔAUC∞ ± 1.96 ε; because ε includes the bias term, the interval is approximate and conservative.

**Estimator accuracy:** on synthetic data with known AUC, AUC∞ is within ±0.005 of the truth from AUC 0.55 to 0.95. At chance it reads 0.533, not 0.5, because the resubstitution arm does not shrink linearly in 1/N near chance; the null check uses that value. The test levels keep the noMAR AUC at or above 0.60.

## 4. Validation by known answers

All checks were pre-registered and run on five independent replicate datasets of 1000 + 1000 images per class:

* Identical images give ΔAUC∞ = 0 exactly.
* With the lesion removed, AUC∞ = 0.534 against the expected 0.533.
* Increasingly aggressive sinogram-threshold inpainting lowers ΔAUC∞ step by step (+0.237, +0.193, −0.125, −0.127).
* The image-segmentation inpainting control improves detectability at all three levels (+0.215, +0.238, +0.254); the sinogram-threshold control degrades it at dose 4 × 10⁶ (−0.061).
* The conclusions hold with Abbey and Barrett's internal-noise model as well.
* Spread across independent datasets: SD 0.004 to 0.008. A later pre-specified repeatability study on 30 independent datasets gave 0.0087 to 0.0119 at the three levels; that value is the basis of the temporary precision statement.

A metal-free reconstruction (oracle) reaches AUC 1.000 at this dose, so the task is limited almost entirely by metal artifacts; the oracle is reported for information only.

## 5. Why a task-based metric

Vaishnav et al. review the alternatives (§1.B) and find each insufficient as evidence of MAR performance: human rating scales are hard to standardize and need not reflect task performance; pixel fidelity against a metal-free reference has no direct relationship to task performance; and streak or noise metrics measure artifact severity, not diagnostic utility. Smoothing, for example, lowers image noise while blurring lesion edges.

These failure modes matter for MAR in particular. Interpolation-based MAR can make an image look cleaner while removing information near the metal, so a noise or HU metric could score a harmful change as an improvement. ΔAUC∞ measures the effect on lesion detection directly and can be negative. The validation above shows both signs: one control raises detectability, the other lowers it.

The draft standard allows CT-number accuracy, noise and streak metrics to be reported for information alongside ΔAUC∞; the task-based result remains the measurand. Fundamental CT image-quality metrics are covered by IEC 61223-3-5.

*Reference:* Vaishnav, J.Y., Ghammraoui, B., Leifer, M., Zeng, R., Jiang, L., and Myers, K.J. "CT metal artifact reduction algorithms: Toward a framework for objective performance assessment." *Medical Physics* 47(8):3344–3355 (2020). [DOI](https://doi.org/10.1002/mp.14231)

## 6. Scope

The test applies a MAR algorithm to a standardized input: one generic geometry, spectrum and detector model, in 2D. A product's MAR may be built for its own geometry and raw data; laboratories document how the data were brought into their pipeline. 3D methods and physical-phantom testing are candidates for later editions.
