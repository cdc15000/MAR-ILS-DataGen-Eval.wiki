## Overview

This page derives three standard results that the test method's observer relies on. They are textbook results (Barrett and Myers 2004; Abbey and Barrett 2001) and are used in Vaishnav et al. (*Medical Physics* 47(8), 2020). Each one is also checked numerically in the test suite: see `TestObserverTheory` in `tests/test_v9.py`.

The derivations concern the observer's mathematics only. They do not test the experimental findings about MAR in Vaishnav et al. or in this project. Those come from simulation, the validation runs on [Technical Foundation](Technical-Foundation), and the interlaboratory study.

## Setup and notation

* **v:** the vector of p channel outputs for one image (p = 10 D-DOG channels).
* **μ₀, μ₁:** the mean of v without and with the lesion; **Δμ = μ₁ − μ₀**.
* **Σ:** the covariance of v. The method uses the pooled covariance of the two classes, Σ = ½(Σ₀ + Σ₁), which is symmetric and positive definite.
* **Linear observer:** the test statistic is t = wᵀv for a template w. Its mean difference is wᵀΔμ and its pooled variance is wᵀΣw.
* **SNR of a template:** SNR(w) = wᵀΔμ / √(wᵀΣw).

In the code (`mar_ils_core/cho_v9.py`) the same quantity is computed from the test statistics as SNR² = (t̄₁ − t̄₀)² / (½(σ²₀ + σ²₁)).

## 1. The Hotelling template maximizes the SNR

**Claim.** For every template w, SNR(w)² ≤ ΔμᵀΣ⁻¹Δμ. Equality holds exactly when w is a positive multiple of the Hotelling template w\* = Σ⁻¹Δμ.

**Derivation.** Write Σ = LLᵀ, the Cholesky factorization, with L invertible. Set a = Lᵀw and b = L⁻¹Δμ. Then

* wᵀΔμ = wᵀL L⁻¹Δμ = aᵀb, and
* wᵀΣw = wᵀLLᵀw = aᵀa.

By the Cauchy-Schwarz inequality, (aᵀb)² ≤ (aᵀa)(bᵀb). Dividing by aᵀa gives SNR(w)² ≤ bᵀb = ΔμᵀΣ⁻¹Δμ. Equality holds exactly when a is a positive multiple of b, that is, Lᵀw = cL⁻¹Δμ with c > 0, which is w = cΣ⁻¹Δμ. ∎

Multiplying w by a positive constant does not change the SNR, so only the direction of the template matters.

**Numerical check.** `test_hotelling_template_maximizes_snr`: with a correlated covariance and a known SNR of 1.1, the Hotelling template reaches 1.1 and none of 201 other templates exceeds it.

## 2. Channel scaling and mixing do not change the observer

**Claim.** Replace the channels by any invertible combination of them, so that the outputs become u = Aᵀv for an invertible p × p matrix A. The Hotelling observer on u has the same SNR, and so the same AUC, as on v.

**Derivation.** The mean difference of u is AᵀΔμ and its covariance is AᵀΣA. The Hotelling SNR² on u is therefore

(AᵀΔμ)ᵀ (AᵀΣA)⁻¹ (AᵀΔμ) = Δμᵀ A A⁻¹ Σ⁻¹ A⁻ᵀ Aᵀ Δμ = ΔμᵀΣ⁻¹Δμ,

the same as on v. ∎

Two consequences for the method:

* **No channel normalization is needed.** Rescaling a channel is the special case of a diagonal A, which is why `mar_ils_core/ddog.py` applies none. Only the set of image patterns the channels can represent matters.
* **The channelized observer cannot beat the full-image Hotelling observer.** In image space the channelized template is a template of the form Uw, where U holds the channels. By result 1 applied to the image pixels, no template, channelized or not, exceeds the full-image Hotelling SNR. Channels reduce the dimension so that the covariance can be estimated from 1000 images per class.

**Numerical check.** `test_channel_mixing_leaves_auc_unchanged`: mixing the 8 outputs with a random invertible matrix leaves the resubstitution AUC unchanged to 10⁻⁹.

## 3. AUC = Φ(SNR/√2)

**Claim.** If the test statistic t is Gaussian under each hypothesis, with means t̄₀ and t̄₁ and variances σ²₀ and σ²₁, then

AUC = Φ(SNR/√2), with SNR = (t̄₁ − t̄₀) / √(½(σ²₀ + σ²₁)),

where Φ is the standard normal cumulative distribution function.

**Derivation.** The AUC equals the probability that the statistic of a random lesion-present image exceeds that of an independent random lesion-absent image (Hanley and McNeil 1982). Let t₁ and t₀ be such a pair and D = t₁ − t₀. Because t₁ and t₀ are independent and Gaussian, D is Gaussian with mean t̄₁ − t̄₀ and variance σ²₀ + σ²₁. So

AUC = P(D > 0) = Φ((t̄₁ − t̄₀) / √(σ²₀ + σ²₁)) = Φ(SNR / √2),

since √(σ²₀ + σ²₁) = √2 · √(½(σ²₀ + σ²₁)). ∎

The result does not need equal variances, provided the SNR uses the pooled variance as the method does. When the channel outputs v are Gaussian, t = wᵀv is exactly Gaussian. Channel outputs are weighted sums over many pixels, so in practice they are close to Gaussian and the formula is a close approximation.

**Numerical check.** `test_auc_equals_phi_snr_over_root2`: for Gaussian data with a correlated covariance and a true SNR of 1.1, the rank-based (Mann-Whitney) AUC of the Hotelling statistic over 20,000 images per class, and the scorer's hold-out AUC, both match Φ(1.1/√2) = 0.782 within 0.01.

## What this page does not cover

* **AUC∞ by antler-plot extrapolation.** This is an estimator, not an identity. Its accuracy was checked on synthetic data with known AUC ([Technical Foundation](Technical-Foundation), section 3), including its chance value of 0.533.
* **Design choices.** The D-DOG parameters, the test levels and the controls follow Vaishnav et al. and the project's pre-registered decisions.
* **Findings about MAR.** Whether a given MAR method improves or degrades detectability is an experimental result.

## References

* Abbey CK, Barrett HH. Human- and model-observer performance in ramp-spectrum noise: effects of regularization and object variability. *J Opt Soc Am A* 18(3):473-488, 2001. [doi:10.1364/josaa.18.000473](https://doi.org/10.1364/josaa.18.000473)
* Barrett HH, Myers KJ. *Foundations of Image Science.* Wiley, 2004.
* Hanley JA, McNeil BJ. The meaning and use of the area under a receiver operating characteristic (ROC) curve. *Radiology* 143(1):29-36, 1982. [doi:10.1148/radiology.143.1.7063747](https://doi.org/10.1148/radiology.143.1.7063747)
* Vaishnav JY, Ghammraoui B, Leifer M, Zeng R, Jiang L, Myers KJ. CT metal artifact reduction algorithms: toward a framework for objective performance assessment. *Med Phys* 47(8):3344-3355, 2020. [doi:10.1002/mp.14231](https://doi.org/10.1002/mp.14231)
