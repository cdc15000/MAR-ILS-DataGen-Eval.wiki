# Standard Operating Procedure (SOP)

This procedure must be followed strictly to ensure the results are compliant with **ASTM WKXXXXX** and support the precision and bias statement.

## 1. Initial Dataset Verification
Before processing, every laboratory must verify the integrity of the canonical dataset.
* **Checksum Check**: Run a SHA-256 hash check on the downloaded ZIP file and individual DICOMs.
* **Match Confirmation**: The hash must match the reference checksum provided in the **v3.0 Release** notes.

## 2. Image Processing Protocol
Process the standardized volumetric dataset using the imaging system's clinical MAR pipeline.
* **Condition A (noMAR)**: Apply standard reconstruction with MAR disabled.
* **Condition B (MAR)**: Apply identical reconstruction with MAR enabled.
* **Parameter Locking**: All parameters (kernel, slice thickness, FOV) **must** remain identical between both conditions.



## 3. CHO Analysis and Results
Execute the model observer analysis on the reconstructed volumes.
* **ROI Extraction**: Extract the 121×121×256 voxel region of interest centered at the coordinates specified in the metadata.
* **$\Delta AUC$ Calculation**: Compute the scalar difference between the two conditions.
* **Report Submission**: Document the MAR algorithm version and computational environment (OS, libraries) used for the analysis.

---
*Failure to use 64-bit floating-point precision during CHO computation invalidates the test result.*