**Diagnostic Task Preservation**

## Overview

This test method quantifies the change in **diagnostic task performance preservation** ($\Delta AUC$) using a model observer. Following the principles of **Medical Image Perception**, we recognize that image quality is defined by the preservation of conspicuity during a specific detection task.

## 1. The Detection Task

The test is formulated as a **Signal-Known-Exactly (SKE)** and **Background-Known-Exactly (BKE)** binary detection task.

* **Null Hypothesis ($H_0$):** The lesion is absent (Background + Noise + Artifacts).
* **Alternative Hypothesis ($H_1$):** The lesion is present (Signal + Background + Noise + Artifacts).

## 2. Channelization (Dimensionality Reduction)

A raw 3D Region of Interest (ROI) contains $N = 121^2 \times 256$ voxels, which is too large for stable covariance estimation. We reduce the dimensionality using $M=10$ **Laguerre-Gauss (LG) channels**.

The $j$-th channel output $v_j$ is the inner product of the image vector $g$ and the channel template $u_j$:

$$v_j = u_j^T g$$

The vector $v$ (length 10) represents the features the observer uses to make a decision.

## 3. The Hotelling Observer Metric

The observer computes a scalar decision variable $\lambda$ for each realization. The optimal linear template $w$ is calculated using the inverse of the intra-class covariance matrix $S$:

$$w = S^{-1} \langle \Delta v \rangle$$

Where:

*  $\langle \Delta v \rangle$ is the mean difference between the lesion-present and lesion-absent channel outputs.
*  $S = \frac{1}{2}(S_0 + S_1)$ is the average covariance of the channel outputs.

The decision variable for an image is then:

$$\lambda = w^T v$$

## 4. Performance Metric: $\Delta AUC$ 

We use the **Mann-Whitney U-statistic** to estimate the Area Under the Curve (AUC) from the decision variables of the $H_0$ and $H_1$ sets. The final reported value for the ILS is the improvement metric:

$$\Delta AUC = AUC_{MAR} - AUC_{noMAR}$$

---

# Rationale: Why this Framework?

### 1. Metrological Stability (Phase 1)
To support an **ASTM ILS**, repeatability is prioritized over clinical realism. The analytic phantom and cylindrical geometry ensure a stationary signal-to-noise ratio across the volume, which is essential for stable CHO covariance estimation.

### 2. Defending "Untested" Status
This standard directly addresses IEC National Committee feedback on the MAR Type Test. It provides **objective evidence** of conspicuous information recovery, removing the subjectivity inherent in physical artifact width measurements.

### 3. Bias and Trueness (ISO 5725)
The reference implementation includes automated **resubstitution and hold-out resampling** to quantify estimation bias, ensuring the results meet the highest standards of metrological trueness.
