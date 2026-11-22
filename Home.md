# MAR ILS Dataset Generation and Evaluation

This wiki documents the reference implementation behind a proposed ASTM test method for **Metal Artifact Reduction (MAR)** in CT (**ASTM WK101378, Rev 06 draft**; the ASTM designation is assigned on approval), and the interlaboratory study (ILS) planned under ASTM E691. The method measures how a MAR algorithm changes the detectability of a low-contrast lesion near metal, using a channelized Hotelling observer (CHO). It relates to **IEC 60601-2-44 Ed. 4 §203.6.7.101** and records MAR status with **DICOM CP-2575**.

---

## Current Design (v9, October 2026)

| Attribute | Value |
|---|---|
| Framework | [Vaishnav et al., *Medical Physics* 47(8), 2020](https://doi.org/10.1002/mp.14231) (FDA researchers) |
| Phantom | Numerical head phantom with iron implants and a rotatable lumpy inset ([Phantom Design (v9)](Phantom-Design-%28v9%29)) |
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
| Spread of ΔAUC∞ across independent datasets | SD 0.004 to 0.008 (five datasets); 0.0087 to 0.0119 in the later 30-dataset repeatability study |

An attempt to reproduce the published detectability curves of Vaishnav et al. numerically matched the qualitative behavior but not the size of the MAR benefit; it is recorded rather than tuned away.

## Interlaboratory Study

The study, registered with the ASTM Interlaboratory Study Program as ILS 2165 and run under ASTM E691, measures the precision of the method itself. Every laboratory runs the same supplied improving control, reference reconstruction and observer on three replicate datasets that no other laboratory receives, plus a shared null-check dataset; the three signal levels are the E691 materials. Variation from one dataset to another is part of the repeatability by design.

The plan is for the standard to go to its first ballot with a temporary single-operator repeatability statement, from 30 independent datasets (standard deviation of ΔAUC∞ 0.0087 to 0.0119 at the three levels), with the full study after approval. A three-laboratory pilot, March to April 2027, verifies the procedure and software; its results are not used in the precision estimates. Task group F04.15.24 oversees the work.

---

The earlier v7.0.0 design (torso ellipse, iron rod, 40 + 40 realizations, AUC_noMAR = 0.8294) is superseded. Its reference LI-MAR result (ΔAUC = −0.230) came from defects in the v7 generator and is withdrawn.

---

## Pages

* **[Technical Foundation](Technical-Foundation):** the detection task, the observer, AUC∞, validation, and why the method is task-based.
* **[Phantom Design (v9)](Phantom-Design-%28v9%29):** the Vaishnav phantom, acquisition physics and calibration.
* **[README](https://github.com/cdc15000/MAR-ILS-DataGen-Eval#readme):** setup and commands.

---

## Contact

For task group participation, open a GitHub **Issue** or email the task group chair.

**Christopher D. Cocchiaraley**  
Executor, Estate of Veronica M. Cocchiaraley  
Chair, ASTM Task Group F04.15.24 (CT-MAR Test Method)  
Consumer Member, IEC TC 62 / SC 62B WG 30 (Computed Tomography)  
Consumer Advocate, IEC USNC TAG SC 62B  
Consumer Member, DICOM WG-21  
cc15000@gmail.com

ORCID: [0009-0006-4995-566X](https://orcid.org/0009-0006-4995-566X)
