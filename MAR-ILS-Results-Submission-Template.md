# MAR ILS Results Submission Template: v7.0.0-dicom2026b

Outside the ILS, this form records a ΔAUC result together with `cho_results.json` and any deviation notes. If you choose to share the result, submit the completed form as a GitHub Issue on the main repository.

> **ILS participants:** This page describes general use of the method. Laboratories taking part in the ASTM WKXXXXX interlaboratory study follow the ILS protocol and the instructions issued by the study coordinator instead, and report on the ILS return form. The ILS dataset is distributed under coded identifiers, and results are submitted to the coordinator under an ASTM laboratory code, not posted publicly.

## 1. Laboratory & System Identification

| Field | Value |
|---|---|
| **Organization** | *e.g., University / Manufacturer* |
| **Technical contact** | *Name / Email* |
| **Imaging modality** | CT / CBCT |
| **Scanner make / model** | |
| **MAR algorithm name / version** | |

---

## 2. Reconstruction Parameters

> All parameters must be identical for the MAR and noMAR conditions. The noMAR series is the reference generator's output; only the MAR series is re-reconstructed.

| Parameter | Value |
|---|---|
| **Reconstruction kernel** | *e.g., Ram-Lak (reference) / Standard / Soft* |
| **Slice thickness** | 0.5 mm (canonical) |
| **Matrix size** | 512 × 512 (canonical) |
| **Display window / level** | *e.g., C=40 W=400* |
| **Post-processing** | None / specify |

---

## 3. Computational Environment

| Field | Value |
|---|---|
| **OS** | *e.g., Ubuntu 22.04 / macOS 14* |
| **Python version** | 3.11 or newer (reference) |
| **CHO implementation** | Reference `run_cho_analysis_v7_0.py` / custom |
| **NumPy / SciPy** | *e.g., 2.2.6 / 1.16.3* |
| **pydicom / h5py** | *e.g., 3.0.1 / 3.15.1* |
| **Floating-point precision** | 64-bit |

---

## 4. Test Results (ΔAUC)

| Metric | Value |
|---|---|
| **Dataset version** | v7.0.0-dicom2026b |
| **Realizations** | 40 LP + 40 LA (screening: 20 + 20) |
| **Internal noise σ** | 15 (normative) |
| **AUC (noMAR)**, target 0.8294 ± 0.005 | *0.XXXX* |
| **AUC (MAR)** | *0.XXXX* |
| **ΔAUC** | *+0.XXXX* |
| **ΔAUC 95% CI (paired bootstrap, 1000 resamples)** | *[lower, upper]* |
| **LOO hold-out AUC (noMAR)** | *0.XXXX* |
| **LOO hold-out AUC (MAR)** | *0.XXXX* |
| **Wilcoxon signed-rank p-value** | *0.XXX* |
| **Estimation bias (50/50 split)** | *0.XXXX* |

---

## 5. Compliance Confirmation

- [ ] **Checksum verified:** dataset SHA-256 matches `checksums_sha256.txt`.
- [ ] **CP-2575 present** on every submitted `mar_recon/` DICOM (`(0018,9391)="YES"`).
- [ ] **Reference validation:** local CHO matches reference `AUC_noMAR = 0.8294 ± 0.005`.
- [ ] **ROI integrity:** 121×121 at (281, 256), slice 128 only.
- [ ] **2D observer:** 3D integration was not used.
- [ ] **Deviation disclosure:** *None / list here*.

---

## 6. Interpretation Guidance

Per FDA guidance framework (layer 3 of the regulatory stack):

| ΔAUC CI contains | Interpretation |
|---|---|
| Only values > 0 | **Superiority:** MAR significantly improves detectability |
| 0 but is bounded by non-degradation threshold | **Non-inferiority:** MAR preserves detectability |
| Values below non-degradation threshold | **Inferiority:** MAR degrades detectability |

*See `docs_and_references/FDA_guidance_framework.md` in the main repository for the draft acceptance-threshold text.*
