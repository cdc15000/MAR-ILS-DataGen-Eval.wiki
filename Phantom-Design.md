# Phantom Design — Canonical Test Configuration (v7.0.0 Fan-Beam)

The MAR-ILS Dataset Generator produces a standardized synthetic CT "test unit" designed to isolate MAR-algorithm performance under controlled conditions. All geometry is fixed so that interlaboratory variability reflects only the algorithm under test.

## 1. Volume & Acquisition Geometry

| Parameter | Value |
|---|---|
| Volume | 512 × 512 × 256 voxels, 0.5 mm isotropic |
| Geometry | **Fan-beam** (equi-angular detector) |
| SID (source → isocentre) | **570 mm** |
| SDD (source → detector) | **1040 mm** |
| Projections | **720 angles × 512 detectors**, full 360° |
| Energy | 60 keV monochromatic |
| Voxel size | 0.5 mm (0.05 cm) |

## 2. Phantom Components

All objects are analytic; no voxelization artifacts propagate into the sinogram.

| Component | Specification |
|---|---|
| Body | Ellipse, semi-axes 85 × 60 mm (170 × 120 voxels), μ = 0.2059 cm⁻¹ (40 HU soft tissue) |
| Metal rod | Centered at (256, 256), 10-voxel radius (5 mm radius), μ = 2.408 cm⁻¹ → 3000 HU hard-set |
| Lesion | **Circular disc, slice 128 only**, 5-voxel radius (2.5 mm), center (281, 256) |
| Lesion contrast | **12.0 HU** above tissue, encoded in sinogram domain via μ_lesion = μ_tissue × (1 + 0.012) |

Background HU = 40.0, Metal HU = 3000.0, Air MU = 0.000196 cm⁻¹.

## 3. Why a Single-Slice Disc, Not a Cylinder

Earlier research framework versions (v5.3, v6.0) used a full-extent cylindrical lesion for 3D CHO. v7.0.0 intentionally abandons that design:

### A. Strict SKE Integrity in the Slice That Matters
The lesion exists in exactly one slice (128). No superior/inferior partial volume, no interpolation across slice boundaries, no residual signal bleeding into off-task slices. The CHO template and the SKE signal are identical in dimensionality (2D × 2D).

### B. Sinogram-Domain Contrast, Not Pixel Replacement
The lesion signal is encoded through the forward projection (natural reconstruction), **not** by hard-setting pixel values post-FBP. This ensures:
* Partial-volume effects at the lesion boundary are realistic and consistent across MAR algorithms.
* Metal-trace interpolation errors perturb the reconstructed lesion in the same way they would perturb a real clinical lesion.
* Only one post-FBP override remains: the metal mask is hard-set to 3000 HU (§A1.3(d,f)).

### C. Statistical Power with Bounded Covariance
With the CHO restricted to a single 121×121 ROI, N = 40 realizations per class is sufficient for a stable 10-channel Hotelling covariance estimate. Volumetric integration would require an order of magnitude more realizations to reach equivalent stability.

## 4. Noise Model

```
I_meas = Poisson(I₀ · exp(−∫μ dl) + S) + N(0, σ_e²)
```

| Parameter | Value |
|---|---|
| Calibrated I₀ | 310,853 (targets σ = 30 HU in soft tissue) |
| Scatter fraction S | 0.05 × I₀ |
| Electronic σ_e | 5.0 counts |
| Internal CHO noise σ (normative) | 15 |

I₀ is determined once via a 3-FBP analytic calibration (noise-free full phantom, noise-free body-only, 5 Monte-Carlo draws at reference I₀_ref = 10⁵), then analytically scaled.

## 5. Output Dataset Structure

```
<output_dir>/
    sinograms/
        LP/  realization_001.h5 ... realization_040.h5   ← lab deliverable (HDF5)
        LA/  realization_001.h5 ... realization_040.h5
    noMAR_recon/
        LP/  realization_001/ ... realization_040/        ← 256 DICOMs each
        LA/  realization_001/ ... realization_040/
    checksums_sha256.txt
    generator_provenance.json
    MAR_ILS_Lab_Instructions.pdf
```

Each HDF5 sinogram contains `line_integrals` (float32, shape 256 × 720 × 512) plus fan-beam geometry and noise metadata as attributes.

## 6. DICOM 2026b Compliance (CP-2575)

Every DICOM slice written by the reference generator and by any lab-submitted MAR reconstruction **must** carry the Metal Artifact Reduction Macro (PS3.3 C.8.15.3.15):

* `(0018,9390)` Metal Artifact Reduction Sequence (SQ, 1 item) → `(0018,9391)` Metal Artifact Reduction Applied (CS) = `"YES"` or `"NO"`.

Reference generator: written via `mar_ils_core/dicom_utils.py::add_mar_macro()`. Legacy datasets can be retrofitted with `patch_2026b_metadata.py` (idempotent, regenerates checksums).

---

*For the mathematical formulation of how this geometry drives observer performance, see the **[Technical Foundation](Technical-Foundation)**.*
