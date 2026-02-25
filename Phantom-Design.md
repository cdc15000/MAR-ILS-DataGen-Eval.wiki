# Phantom Design: Canonical Test Configuration

The MAR-ILS Dataset Generator creates a standardized "test unit" designed to isolate the performance of Metal Artifact Reduction (MAR) algorithms under controlled conditions. The geometry is fixed to ensure that interlaboratory variability is attributable only to the algorithm being tested.

## 1. Geometric Specification

The phantom utilizes a simplified anthropomorphic geometry to maintain mathematical tractability:

- **Body Phantom:** An elliptical soft-tissue background ($40 \\pm 30$ HU) representing a standard patient cross-section.
- **Metal Configuration:** A 10 mm diameter cylindrical rod (3000 HU) centered at image coordinates (256, 256).
- **Lesion Specification:** A 5 mm diameter cylindrical rod ($120$ HU) centered at (276, 256).

## 2. Rationale: Why a Cylinder?

While clinical lesions are typically spherical, this standard specifies a cylindrical lesion rod for two critical metrological reasons:

### A. Elimination of Partial Volume Bias

Spherical objects in tomographic imaging suffer from "partial volume effects" at their superior and inferior boundaries.

- **SKE Integrity:** By using a cylinder that spans the full 256-slice extent, we provide a binary "Ground Truth" that is identical in every axial slice.
- **Template Matching:** This ensures the Channelized Hotelling Observer (CHO) templates are perfectly matched to the signal, preventing the Area Under the Curve (AUC) from being degraded by geometric sampling errors.

### B. Statistical Power & Stability

The CHO requires a stable estimate of the background covariance matrix.

- **Uniform SNR:** A cylinder provides a uniform signal-to-noise ratio throughout the volume, allowing the observer to integrate information across the entire $z$-axis without encountering "empty" slices.
- **Reduced Realizations:** This design allows us to achieve high statistical confidence with only 20 independent realizations, lowering the "resource barrier" for participating laboratories.

## 3. Signal Characterization (SKE)

The lesion signal is defined using a replacement voxel intensity strategy.

- **Homogeneity:** Lesion pixels are set to a fixed value (e.g., 120 HU) rather than being added to the noisy background.
- **Internal Noise Removal:** This eliminates internal noise within the signal, fulfilling the Signal-Known-Exactly (SKE) requirements of the model observer and ensuring that any change in detectability is purely a function of the external artifacts and the MAR algorithm's restorative power.

---

*For further mathematical details on how these geometries influence observer performance, see the **[Technical Foundation](Technical-Foundation:-Diagnostic-Task-Preservation)** page.*