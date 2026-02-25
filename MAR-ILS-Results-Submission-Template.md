## 1. Laboratory & System Identification

| Field | Value |
|---|---|
| **Organization** | *e.g., University/Manufacturer Name* |
| **Technical Contact** | *Name/Email* |
| **Imaging Modality** | *e.g., CT / Cone-Beam CT* |
| **System Make/Model** | |
| **MAR Algorithm Name/Version** | |

---

## 2. Image Processing Parameters

> ⚠️ All parameters listed below **MUST** be identical for both MAR-enabled and MAR-disabled conditions.

| Parameter | Value |
|---|---|
| **Reconstruction Kernel** | *e.g., Standard/Soft* |
| **Slice Thickness** | *e.g., 0.5 mm* |
| **Matrix Size** | *e.g., 512 × 512* |
| **Display Window/Level** | |
| **Other Post-Processing** | *None/Specify* |

---

## 3. Computational Environment

| Field | Value |
|---|---|
| **Operating System** | *e.g., Ubuntu 22.04 / Windows 11* |
| **CHO Implementation** | *Reference Python Script / Custom C++* |
| **Numerical Libraries** | *e.g., NumPy 1.26, SciPy 1.11* |
| **Floating Point Precision** | *e.g., 64-bit* |

---

## 4. Test Results (ΔAUC)

| Metric | Value |
|---|---|
| **Dataset Version** | *e.g., v3.0.1* |
| **Number of Replicates** | *e.g., 20* |
| **Mean AUC (noMAR)** | *0.XXX* |
| **Mean AUC (MAR)** | *0.XXX* |
| **Mean ΔAUC** | *0.XXX* |
| **Standard Deviation** | *0.XXX* |
| **95% Confidence Interval** | *[Lower, Upper]* |
| **Reported Estimation Bias** | |

---

## 5. Compliance Confirmation

- [ ] **Checksum Verified:** Dataset SHA-256 matches reference.
- [ ] **Reference Validation:** Local CHO implementation matched reference dataset within **±0.001 AUC**.
- [ ] **ROI Integrity:** 121×121×256 ROI centered per `metadata.csv`.
- [ ] **Deviation Disclosure:** *None / List any deviations here*