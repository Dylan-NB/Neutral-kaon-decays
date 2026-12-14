# Neutral Kaon Decays

Feynman diagram calculations for two rare decays of the neutral kaon, studied at the quark level:

| Process | Order | Folder |
|---|---|---|
| $\bar{s} + d \to \gamma + \gamma$ | One loop | [`two-photons/`](two-photons) |
| $\bar{s} + d \to \ell^+ + \ell^-$, via two photons | Two loops | [`two-leptons/`](two-leptons) |

The diagrams and amplitudes are generated with **FeynArts** and **FeynCalc** in Mathematica. The numerical integration is done in Python with **vegas**.

## Decay into two photons

The calculation is split into three notebooks, meant to be read in order:

1. **[Feynman diagrams](two-photons/01_feynman_diagrams.nb)** (Mathematica): generates and draws the one-loop diagrams.
2. **[Trace coefficients](two-photons/02_trace_coefficients.nb)** (Mathematica): computes the 21 coefficients $C_{ij}$ of the squared amplitude.
3. **[Branching ratio and cross section](two-photons/03_branching_ratio_and_cross_section.ipynb)** (Python): integrates over the Feynman parameters and the scattering angle.

### Formulation

The external quarks are treated as massless and the process is described in the centre-of-mass frame. The squared amplitude is written in terms of six Dirac structures,

$$|\mathcal{M}|^2 \propto \sum_{i=1}^{6} C_{ii}\,|f_i|^2 + 2\sum_{i \lt j} C_{ij}\,\mathrm{Re}\left(f_i f_j^{\ast}\right)$$

where the $f_i$ are powers of $1/D$ and $D$ is the denominator that results from the Feynman parametrisation, dominated by the $W$ boson mass. The notebook then evaluates

$$\Gamma(E) = \frac{1}{32\pi E}\int |\mathcal{M}|^2 \sin\theta\,d\theta, \qquad \sigma(E) = \frac{1}{32\pi E^2}\int |\mathcal{M}|^2 \sin\theta\,d\theta, \qquad \mathrm{BR}(E) = \frac{\Gamma(E)\,\tau_{K_L}}{\hbar}$$

with $E = E_{\mathrm{cm}}$.

### Results

Values computed between 20 and 700 MeV, together with a power-law fit:

| Branching ratio | Cross section |
|---|---|
| ![Branching ratio](figures/branching_ratio.png) | ![Cross section](figures/cross_section.png) |

| Quantity | Value at $E_{\mathrm{cm}} = 500$ MeV | Fit |
|---|---|---|
| $\Gamma$ | $4.51 \times 10^{-13}$ GeV | |
| $\sigma$ | $3.37 \times 10^{-13}$ mb | $\sigma \propto E^{3.57}$ |
| $\mathrm{BR}$ | $3.41 \times 10^{4}$ | $\mathrm{BR} \propto E^{4.56}$ |

> **Work in progress.** The calculated branching ratio is still far above the experimental value, $\mathrm{BR}(K_L \to \gamma\gamma) = 5.47 \times 10^{-4}$, and exceeds 1 over most of the energy range, so it should not be read as a physical prediction. Corrections to the theoretical calculation are being worked on, such as including the chirality projectors $P_L$ and $P_R$.

## Decay into two leptons

**[Two-loop amplitude](two-leptons/two_loop_amplitude.nb)** (Mathematica) generates the two-loop diagrams for the decay into an electron–positron pair and obtains the probability amplitude of one of them.

This code was written for a final semester project on the neutral kaon decay into two leptons via two photons. The diagram of interest is the two-loop diagram number 37, which is drawn in the notebook.

A reduction of its amplitude was attempted with [FIRE6](https://gitlab.com/feynmanintegrals/fire), following the `doublebox.nb` example of that repository. The reduction worked, but with dynamic divergences.

## Repository structure

```
.
├── figures/
│   ├── branching_ratio.png
│   └── cross_section.png
├── two-leptons/
│   └── two_loop_amplitude.nb
├── two-photons/
│   ├── 01_feynman_diagrams.nb
│   ├── 02_trace_coefficients.nb
│   └── 03_branching_ratio_and_cross_section.ipynb
└── README.md
```

## Requirements

- **Mathematica** with [FeynCalc](https://feyncalc.github.io/) and [FeynArts](https://feynarts.de/). Downloading the `.nb` files and opening them in Mathematica is recommended for a better view of the code and its results.
- **Python 3** with NumPy 2.0 or later:

```bash
pip install "numpy>=2.0" matplotlib vegas jupyter
```

## Author

Dylan Navarro Badilla
