# Compliance Checklist: v7.0.0-dicom2026b

This checklist must be completed before any ΔAUC result is reported under **ASTM WKXXXXX Rev 05**. All items must be verified.

> **ILS participants:** This page gives the technical procedure for running the test method. In the ASTM WKXXXXX interlaboratory study, the ILS protocol governs how the dataset is distributed, the coded realization identifiers that replace the `LP` and `LA` folders shown here, and how results are submitted. Where the two differ, follow the protocol and the coordinator's instructions.

---

## 1. Dataset Integrity

- [ ] **Checksum verification:** SHA-256 of every file in the local dataset matches `checksums_sha256.txt`.
- [ ] **Canonical version:** dataset matches **v7.0.0-dicom2026b** (fan-beam, 720 angles, 512 detectors, 40 LP + 40 LA).
- [ ] **Unmodified sinograms:** no noise has been added; HDF5 `line_integrals` are bit-identical to the reference.
- [ ] **DICOM 2026b CP-2575 present:** `(0018,9390)` Metal Artifact Reduction Sequence carries `(0018,9391)="NO"` on every reference `noMAR_recon/` slice.

---

## 2. MAR Processing Pipeline

- [ ] **Identical parameters:** reconstruction parameters (kernel, FOV, matrix, slice thickness) are identical between the MAR and noMAR series.
- [ ] **MAR-only delta:** the sole difference between the two series is the MAR algorithm activation.
- [ ] **CP-2575 on MAR output:** every submitted `mar_recon/` DICOM carries `(0018,9391)="YES"`.
- [ ] **Reference LI-MAR control:** the reference LI-MAR has been run and scored in the same environment and reproduces ΔAUC = −0.230.
- [ ] **Slice 128 present:** at minimum, `slice_0129.dcm` exists for every realization in both LP and LA.

---

## 3. CHO Analysis Requirements

- [ ] **2D single-slice observer:** only `slice_0129.dcm` is evaluated; 3D integration shall not be performed (§A1.5.3).
- [ ] **ROI alignment:** 121×121 ROI centered at (x = 281, y = 256) per `mar_ils_core/constants.py`.
- [ ] **Channel specification:** 10 Laguerre-Gauss channels with width parameter **a = 7.5 voxels**.
- [ ] **Numerical precision:** all CHO computations performed in **64-bit floating point**.
- [ ] **Internal noise σ = 15:** normative default; deviations must be justified and reported.
- [ ] **Reference validation:** local CHO implementation produces `AUC_noMAR = 0.8294 ± 0.005` on the canonical dataset (self-test `ΔAUC = 0` within tolerance).

---

## 4. Reporting & Statistics

- [ ] **Measurand:** ΔAUC = AUC_MAR − AUC_noMAR.
- [ ] **Resampling:** LOO hold-out + 1000-resample bootstrap CI reported for both AUC and paired ΔAUC.
- [ ] **Bias disclosure:** 50/50 resubstitution/hold-out estimation bias documented.
- [ ] **System documentation:** MAR algorithm version, Python and library versions, OS.
- [ ] **Equivalence tolerance:** AUC differences ≤ ±0.005 are considered equivalent per §8.4 Rev 05.

---

> **Results that do not satisfy all checklist items are considered non-compliant with WKXXXXX Rev 05.**
