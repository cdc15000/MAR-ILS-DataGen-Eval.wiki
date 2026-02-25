# MAR ILS Dataset Generator: Project Home

Welcome to the official repository for the **Metal Artifact Reduction (MAR) Interlaboratory Study (ILS)**. This project provides the reference implementation for generating the standardized digital datasets required for compliance with **ASTM Work Item WKXXXXX**.

## 🎯 Project Mission
Our goal is to transition the measurement of MAR performance from subjective, "untested" visual metrics to an objective, deterministic **diagnostic task preservation** framework. By utilizing a **Channelized Hotelling Observer (CHO)**, we provide a reproducible index ($\Delta AUC$) that isolates the impact of algorithm performance on lesion detectability.

---

## 📚 Technical Documentation
Explore the technical foundation and procedural requirements of the standard:

* **[Theoretical Foundation](Mathematical-Foundation-of-the-MAR-ILS-Test-Method)**: Detailed derivation of the SKE/BKE detection task and CHO implementation.
* **[Phantom Design](Phantom-Design)**: Documentation of the canonical cylindrical geometry and SKE replacement intensity values.
* **[Standard Operating Procedure (SOP)](Standard-Operating-Procedure)**: Guide for participating laboratories on checksum verification and replicate processing.

---

## ⚖️ Strategic Rationale
Existing standards can lack precision and bias statements due to the high cost of clinical scanner time and physical phantom logistics. This digital framework removes such barriers by providing:

1. **Accessibility**: No physical shipping; laboratories only require a standard computational platform.
2. **Determinism**: Replaces manual "artifact width" measurements with a 64-bit precision model observer.
3. **Regulatory Readiness**: Explicitly designed to support normative reference in **IEC 60601-2-44 Ed. 4** and satisfy **ISO 5725** trueness requirements.

---
*For technical inquiries or Task Group participation, please open an **Issue** or contact the Technical Contact specified in the Work Item.*
