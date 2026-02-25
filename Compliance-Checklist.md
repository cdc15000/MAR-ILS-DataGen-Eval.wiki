# Compliance Checklist

This checklist is provided to ensure that all test results submitted for the **MAR Interlaboratory Study (ILS)** are generated under identical, controlled conditions. All items must be verified before the final **Mean ΔAUC** is reported.

---

## 1. Dataset Integrity

- [ ] **Checksum Verification:** The SHA-256 hash of the local dataset matches the reference hash in the `checksums_sha256.txt` file.
- [ ] **Unmodified Volumes:** No noise has been added, and no voxel values have been altered within the provided digital volumes.
- [ ] **Canonical Configuration:** The dataset version matches the current **v3.0.1** release (Cylindrical Lesion geometry).

---

## 2. Image Processing Pipeline

- [ ] **Parameter Locking:** All reconstruction parameters (Kernel, FOV, Matrix Size) are identical between the MAR-enabled and MAR-disabled series.
- [ ] **MAR-Only Delta:** The only difference between the two datasets is the activation of the system's MAR algorithm.
- [ ] **Display Consistency:** DICOM Window/Level settings match the presets (**C=40, W=400** and **C=80, W=160**) for visual verification.

---

## 3. CHO Analysis Requirements

- [ ] **ROI Alignment:** The 121×121×256 voxel Region of Interest is centered precisely at the coordinates specified in the `metadata.csv`.
- [ ] **Channel Accuracy:** 10 Laguerre-Gauss channels are used with a width parameter matching the **5 mm** lesion diameter.
- [ ] **Numerical Precision:** All CHO computations are performed using a minimum of **64-bit floating-point** arithmetic.
- [ ] **Reference Validation:** The local CHO implementation produces a result within **±0.001 AUC** of the provided reference validation set.

---

## 4. Reporting & Statistics

- [ ] **Measurand Calculation:** ΔAUC is calculated as $AUC_{MAR} - AUC_{noMAR}$.
- [ ] **Bias Reporting:** Estimation bias from the resubstitution/hold-out resampling is documented.
- [ ] **System Documentation:** The report includes the MAR algorithm version and specific computational libraries (e.g., NumPy/SciPy versions) used.

---

> ⚠️ **Results that do not satisfy all checklist items are considered non-compliant and cannot be included in the Precision and Bias statement for WKXXXXX.**