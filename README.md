# FewPhotonWaveguide

Numerical studies of **few-photon pulsed waveguide QED**: a single two-level system (TLS) coupled to a 1D waveguide and driven by a Gaussian single-photon pulse. The same problem is solved with the **scattering matrix** and with **matrix product states (MPS)**, for both chiral and symmetric coupling.

Research project with Dr. Hadiseh Alaeian (Purdue). Starting point: S. Arranz Regidor, Kozma & S. Hughes, *Quantum dynamics of few-photon pulsed waveguide QED with a single artificial atom*, Phys. Rev. Research **8**, 033260 (2026).

## Physical setup

- TLS at $x = 0$, decay rate $\gamma = \gamma_R + \gamma_L$, detuning $\Delta$ (default $\Delta = 0$).
- Two coupling geometries:
  - **Chiral**: $\gamma_R = \gamma,\ \gamma_L = 0$ (emission only to the right).
  - **Symmetric**: $\gamma_R = \gamma_L = \gamma/2$ (transmission + reflection).
- Input pulse (same parameters as the paper, $\hbar = v_p = 1$):

$$
f(\omega) = \frac{\sqrt{\sigma}}{\pi^{1/4}}\, e^{-\sigma^2\omega^2/2}\, e^{i\omega t_c}, \qquad \sigma = 1/\gamma,\quad t_c = 3/\gamma .
$$

- Main observable: the first-order two-time correlation function $G^{(1)}_{\mu\mu'}(t, t+\tau)$.

## Repository layout

```
├── FewPhotonScattering/
│   └── FewPhotonScattering.ipynb
├── FewPhotonMPS/
│   └── FewPhotonMPS.ipynb
├── GaussianWavepacket/
│   ├── Chiral/
│   │   └── GaussianWavePacket_Chiral.ipynb
│   └── Symmetric/
│       └── GaussianWavePacket_Symetric.ipynb
└── LICENSE
```

| Notebook | Content |
|---|---|
| `FewPhotonScattering/FewPhotonScattering.ipynb` | $G^{(1)}_{\mu\mu'}(t,t+\tau) = \varphi^{*}_\mu(t)\,\varphi_{\mu'}(t+\tau)$ computed from the single-photon S-matrix $\chi^\mu(\omega)$, chiral and symmetric cases. |
| `FewPhotonMPS/FewPhotonMPS.ipynb` | Same $G^{(1)}$ with time-bin MPS: initial one-photon MPS, per-bin propagator $U(t_{k+1},t_k)$ applied with SVD sweeps, norm check, $G^{(1)}$ map. Chiral and symmetric (two-channel, local dimension 4) versions. Defaults: $\Delta t = 0.05/\gamma$, $T = 8/\gamma$. |
| `GaussianWavepacket/Chiral/GaussianWavePacket_Chiral.ipynb` | S-matrix acting on the Gaussian pulse, chiral coupling: input/output spectra, time-domain output, decomposition into incoming + TLS-generated field, and the field along the waveguide $\phi(x,t)$. |
| `GaussianWavepacket/Symmetric/GaussianWavePacket_Symetric.ipynb` | Same for symmetric coupling with $t_{sym}$ and $r_{sym}$ (Eqs. 25–27 of the paper): transmitted spectrum with a hole at resonance, reflected spectrum peaked there, and the field on both sides of the TLS. |

## Requirements

Python 3 with:

```bash
pip install numpy scipy matplotlib jupyter
```

## Usage

```bash
git clone https://github.com/Mmachadogarro/FewPhotonWaveguide.git
cd FewPhotonWaveguide
jupyter notebook
```

Run each notebook from inside its own folder. The two `GaussianWavepacket` notebooks end by exporting $\phi(x,t)$ as complex CSV files to the working directory (`phi_{incoming,tls,total}_tx.csv` and `input_output_tx.csv`; the symmetric files carry a `symmetric_` prefix). Each is a 1000 × 1000 array, **rows = time, columns = position**, on $t, x \in [-5, 15]$, about 54 MB. Load with:

```python
phi = np.loadtxt("phi_total_tx.csv", dtype=complex)
```

These files are generated, not tracked.

## Conventions

- Units: $\hbar = v_p = 1$; times in $1/\gamma$.
- Right-moving fields depend on $t - x$, left-moving on $t + x$; causality enters through $\Theta(\pm x)$.
- Total field along the waveguide (symmetric case):

$$
\phi_{total}(x,t)=\phi_{in}(t-x)+\Theta(x)\,\phi_{TLS}(t-x)+\Theta(-x)\,\phi_{TLS}(t+x).
$$

## References

- S. Arranz Regidor, Kozma, S. Hughes, *Quantum dynamics of few-photon pulsed waveguide QED with a single artificial atom*, Phys. Rev. Research **8**, 033260 (2026).
- S. Fan, Ş. E. Kocabaş, J.-T. Shen, *Input-output formalism for few-photon transport in one-dimensional nanophotonic waveguides coupled to a qubit*, Phys. Rev. A **82**, 063821 (2010).
- U. Schollwöck, *The density-matrix renormalization group in the age of matrix product states*, Ann. Phys. **326**, 96 (2011).

## License

MIT — see [`LICENSE`](LICENSE).
