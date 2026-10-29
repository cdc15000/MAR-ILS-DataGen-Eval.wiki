# MAR ILS Dataset Generator: Project Home

This wiki documents the reference implementation behind a proposed ASTM test method for **Metal Artifact Reduction (MAR)** in CT (**ASTM WKXXXXX, Rev 06 draft**, to become ASTM FXXXX), and the interlaboratory study (ILS) planned under ASTM E691. The method measures how a MAR algorithm changes the detectability of a low-contrast lesion near metal, using a channelized Hotelling observer (CHO). It relates to **IEC 60601-2-44 Ed. 4 §203.6.7.101** and records MAR status with **DICOM CP-2575**.

---

## Current Design (v9, October 2026)

| Attribute | Value |
|---|---|
| Framework | Vaishnav et al., *Medical Physics* 47(8), 2020 (FDA) |
| Phantom | Numerical head phantom with iron implants and a rotatable lumpy inset ([Phantom Design](Phantom-Design)) |
| Data | 2D, 512 × 512 pixels over 30 cm |
| Acquisition | Fan beam, SID 541 mm, SDD 949 mm, 888 channels, 984 views, 120 kV polychromatic |
| Observer | CHO, 10 dense difference-of-Gaussians channels, pooled covariance, no internal noise |
| Figure of merit | ΔAUC∞: AUC extrapolated to unlimited training images (antler plot), MAR minus noMAR |
| Images | 1000 training + 1000 test per class |
| Test levels | Signal amplitude 1.020, 1.025, 1.030 at dose 1 × 10⁶ (the E691 materials) |
| Controls | Vaishnav's two sinogram-inpainting methods: one improves detectability, one degrades it at dose 4 × 10⁶ |

## Validation (pre-registered, five independent replicate datasets)

| Check | Result |
|---|---|
| Identical images give ΔAUC∞ = 0 | Pass (0.000) |
| Lesion removed gives the observer's chance value (0.533) | Pass (0.534) |
| Progressively harsher MAR lowers ΔAUC∞ | Pass (+0.24 → +0.19 → −0.12 → −0.13) |
| Improving control above zero at each level | Pass (+0.215, +0.238, +0.254) |
| Degrading control below zero | Pass (−0.061) |
| Spread of ΔAUC∞ across independent datasets | SD 0.004 to 0.008 |

An attempt to reproduce the published detectability curves of Vaishnav et al. numerically matched the qualitative behaviour but not the size of the MAR benefit; it is recorded rather than tuned away.

The earlier v7.0.0 design (torso ellipse, iron rod, 40 + 40 realizations, AUC_noMAR = 0.8294) is superseded. Its reference LI-MAR result (ΔAUC = −0.230) came from defects in the v7 generator and is withdrawn.

---

## Pages

* **[Technical Foundation](Technical-Foundation):** the detection task, the observer, AUC∞, validation, and why the method is task-based.
* **[Phantom Design](Phantom-Design):** the Vaishnav phantom, acquisition physics and calibration.
* **[README](https://github.com/cdc15000/MAR-ILS-Dataset-Generator#readme):** setup and commands.

---

## Regulatory Framework (Layered Approach)

| Layer | Document | Role |
|---|---|---|
| 1 | IEC 60601-2-44 Ed. 4 §203.6.7.101 | MAR method available (.1), user information (.2), DICOM recording (.3) |
| 2 | ASTM FXXXX (currently WKXXXXX), proposed for reference in §203.6.7.101.1 by a post-publication Amendment | Type test: measures ΔAUC∞ |
| 3 | FDA guidance | Acceptance thresholds |

---

*For task group participation, open a GitHub **Issue** or contact the Technical Contact in the README.*
