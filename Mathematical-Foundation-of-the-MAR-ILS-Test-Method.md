## Overview

The goal of this test method is to quantify the change in lesion detectability ($\Delta AUC$) when a Metal Artifact Reduction (MAR) algorithm is applied. To achieve an objective, deterministic result, we employ a **Channelized Hotelling Observer (CHO)**. Unlike human observers, the CHO provides a stable, reproducible metric that is not subject to intra-observer variability.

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

### 1. Stability over Realism (Phase 1 Strategy)

While clinical images are complex, an **ASTM Interlaboratory Study (ILS)** requires a "measurement system" that is repeatable. By using an analytic phantom and the CHO, we remove "human-in-the-loop" variability. If two labs run the same algorithm on this dataset, they **must** get the same $\Delta AUC$ within the precision limits of 64-bit floating-point math.

### 2. Defending against "Untested" Critiques

This framework directly answers the objections raised by the **National Committees (GB2, CN5)**.

* **Objective Evidence:** The CHO provides a numerical score for detectability, not a subjective opinion.
* **Bias Mitigation:** The script’s dual-resampling (Hold-Out and Resubstitution) provides a documented measure of estimation bias, fulfilling the requirements of **ISO 5725**.

### 3. Modality-Agnostic Validity

By abstracting the input to "intensity values" in a 3D vector space, the framework is equally valid for **CT** and **MRI**. This allows **ASTM Committee F04.15** to host the standard as a general "Material Test Method" for any tomographic system, satisfying the jurisdictional requirements of the **FDA** and **Chair Terry Woods**.

### 4. Direct Link to Regulatory Compliance

This specific implementation supports the compliance clause in **IEC 60601-2-44 Ed. 4**. By providing a "Type Test" that is laboratory-validated through the ASTM process, manufacturers have a clear, reproducible pathway to prove that their MAR implementation actually improves clinical performance without introducing "hallucinations."
