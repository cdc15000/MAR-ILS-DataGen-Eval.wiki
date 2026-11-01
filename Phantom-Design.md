# Phantom Design (v9)

The phantom follows Table II and Fig. 1 of Vaishnav et al. (2020). Where the paper is silent or inconsistent, the choice made is stated below.

## Geometry (cm, phantom center at the origin)

| Element | Center | Radius | Material |
|---|---|---|---|
| Skull | (0, 0) | 12 | Bone (outer ring) |
| Brain | (0, 0) | 10 | Water |
| Inset | (0, 0) | 5.9 | 1.05 × water, plus lumps; rotates |
| Teeth (12) | (7 cos(nπ/11), 9 sin(nπ/11)) | 0.7 | Bone |
| Fillings (6) | in teeth n = 1, 2, 3, 8, 9, 10 | 0.2 | Iron |
| Cochlear implants | (±11, 0) | 0.6 | Iron, fixed |
| Deep-brain implants | (±1, −5.1) | 0.3 | Iron, rotate with the inset |
| Signal | (0, 0) | 0.5 | Amplitude × mean background under the disk |

**Lumpy background:** 20 Gaussian lumps inside the inset, drawn once from a fixed seed (one physical inset). The printed width and amplitude laws are kept; the amplitude scale (s = 0.0588) is calibrated (below), because at the printed scale most of the inset would have negative attenuation.

**Randomness per image:** the inset (with its lumps and the two deep-brain implants) rotates to a random angle, and every image has its own photon and electronic noise.

**Signal:** a disk that replaces the inset and lumps. Its amplitude is relative to the mean background under the disk, as the paper defines it.

## Acquisition and reconstruction

| Parameter | Value | Source |
|---|---|---|
| Geometry | Fan beam, SID 541 mm, SDD 949 mm, 888 channels at 1 mm, 984 views over 360° | Mehranian et al. 2013 (cited by Vaishnav) |
| Spectrum | 120 kV, tungsten, 10° anode, 2.5 mm Al, SpekPy 2.0.13 | Mehranian et al. 2013 |
| Attenuation | NIST data for water, cortical bone, iron | Vaishnav |
| Dose | I₀ = 1 × 10⁶ counts per detector bin per view | Vaishnav's "1e6 a.u.", confirmed by calibration |
| Scatter | Constant, 10⁻⁴ of the unattenuated flux, not corrected | De Man et al. 1999 |
| Electronic noise | Gaussian, variance 160 counts² | La Rivière 2005 |
| Projections | Analytic (disk chords, Gaussian line integrals) | Vaishnav |
| Reconstruction | Fan-beam FBP, Ram-Lak, 512 × 512 over 30 cm | Vaishnav (field of view from Fig. 1) |

## Calibration

The lump scale and the dose mapping were fitted, by a pre-registered procedure, to the paper's published FBP detectability values (three signal amplitudes at dose 10⁶ and three doses at amplitude 1.03). Result: lump scale 0.0588, and the paper's dose units equal counts per detector bin.

## Why this phantom

Earlier versions used a uniform torso with one centered rod. A flat background lets interpolation-based MAR look nearly perfect, and the task becomes too easy at large training sizes. The Vaishnav phantom adds a textured, rotating background and several metal objects of different sizes, as in the paper that defines the framework.
