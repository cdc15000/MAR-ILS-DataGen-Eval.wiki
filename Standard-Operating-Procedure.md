# Standard Operating Procedure (SOP) — v7.0.0

This procedure must be followed strictly for results to be compliant with **ASTM WKXXXXX Rev 05** and to support the precision-and-bias statement.

## 1. Environment Setup

```bash
git clone https://github.com/cdc15000/MAR-ILS-Dataset-Generator.git
cd MAR-ILS-Dataset-Generator
python3.10 -m venv mar-ils
source mar-ils/bin/activate
pip install -r requirements.txt
pip install numba   # optional, ~24× speedup
```

Required: Python 3.10, pinned `numpy==2.2.6`, `scipy==1.15.3`, `pydicom==3.0.1`, `h5py==3.15.1`, plus the rest of `requirements.txt`.

## 2. Dataset Acquisition & Verification

Download the canonical v7.0.0-dicom2026b dataset archive. Before processing, every laboratory **must** verify integrity.

* **SHA-256 check:** hash every file and compare against `checksums_sha256.txt`.
* **CP-2575 check:** verify `(0018,9391)` is present on a sample of DICOM slices:
  ```python
  import pydicom
  ds = pydicom.dcmread('noMAR_recon/LP/realization_001/slice_0129.dcm')
  assert ds[0x00189390].value[0][0x00189391].value == "NO"
  ```

## 3. Laboratory MAR Processing Protocol

Process the HDF5 sinograms (`sinograms/LP/*.h5`, `sinograms/LA/*.h5`) using the system's MAR pipeline, then reconstruct DICOMs.

* **Condition A (noMAR):** pre-reconstructed by the reference generator in `noMAR_recon/`. **Do not** re-reconstruct.
* **Condition B (MAR):** apply the MAR algorithm under test to the provided sinograms, then FBP-reconstruct to DICOM. Save to:
  ```
  mar_recon/
      LP/  realization_001/slice_0129.dcm ... realization_040/slice_0129.dcm
      LA/  realization_001/slice_0129.dcm ... realization_040/slice_0129.dcm
  ```
* **Minimum deliverable:** `slice_0129.dcm` from each realization. Full volumes are optional but encouraged.
* **CP-2575:** every MAR-reconstructed DICOM must carry `(0018,9391) = "YES"`. If your reconstructor does not write the tag natively, inject it before submission (see `mar_ils_core/dicom_utils.py::add_mar_macro()`).

## 4. CHO Analysis

Run the reference CHO analysis:

```bash
python run_cho_analysis_v7_0.py \
    --dataset-dir ./astm_reference_dataset \
    --mar-output-dir ./mar_recon \
    --internal-noise-sigma 15
```

The reference script:

1. Loads **only** `slice_0129.dcm` from each realization (3D integration shall not be performed).
2. Projects each 121×121 ROI onto 10 Laguerre-Gauss channels.
3. Fits the Hotelling template with Tikhonov regularization on LA covariance.
4. Computes LOO hold-out AUC with 1000-resample bootstrap CI.
5. Writes `cho_results.json`.

## 5. Reference-Implementation Validation

Before reporting results from a non-reference CHO implementation, validate it by running self-test mode and confirming ΔAUC = 0 within tolerance:

```bash
python run_cho_analysis_v7_0.py --dataset-dir ./astm_reference_dataset --self-test
```

Your implementation's AUC_noMAR must match **0.8294 ± 0.005** on the canonical dataset at σ = 15.

## 6. Reporting

Complete the **[Submission Template](MAR-ILS-Results-Submission-Template)** and open a GitHub Issue tagged `results` on the main repository. Include:

* `cho_results.json`
* Environment provenance (OS, Python, library versions)
* MAR algorithm name/version
* Any deviations from this SOP

---

*Failure to use 64-bit floating-point precision during CHO computation invalidates the test result. Failure to carry the DICOM 2026b CP-2575 MAR Macro on submitted reconstructions is a non-compliance finding under IEC 60601-2-44 Ed. 4.*
