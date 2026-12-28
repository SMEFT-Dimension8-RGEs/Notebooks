# Complete one-loop RGEs up to order 1/Λ⁴, and electroweak precision observables

`RGE_all.m` contains the one-loop RGEs of all coefficients of the SMEFT up to dimension eight and of the Standard Model parameters, with all contributions up to order 1/Λ⁴, for three generations and with the full dependence on g1, g2, gs, λ, μ² and the Yukawa matrices. To our knowledge, this is the first complete set of one-loop RGEs of the SMEFT at order 1/Λ⁴, given in a single basis and confirmed by two independent calculations. Operators that violate lepton or baryon number are included; the θ terms and the vacuum energy are not. The results will be described in a paper in preparation.

Parts of these RGEs were known before; see, e.g., arXiv:2205.03301, arXiv:2612.11160 and, for the four-fermion operators, arXiv:2408.15378 and arXiv:2512.21724, and references therein.

## Files

- `RGE_all.m`: all RGEs in one plain-text file (17 MB, Mathematica InputForm), as rules coefficient → 16π² μ dC/dμ. `rgesAll` gives the complete right-hand sides for 818 coefficients: 728 of dimension 8 (89 bosonic, 274 two-fermion, 365 four-fermion), 18 of dimension 7, 63 of dimension 6, 1 of dimension 5, and the 8 Standard Model parameters. The other lists give the individual orders in 1/Λ and, for the orders 1/Λ² and 1/Λ⁴, separate the contributions of tree-level-generated, loop-generated and lepton-number-violating operators; they are described at the beginning of the file.
- `RGE_all.txt`: the same content as a txt file (plain ASCII, one entry per line). `Get["RGE_all.txt"]` defines the same lists.
- `EWPO.txt`: electroweak precision observables at tree level, to order 1/Λ⁴, in terms of the same coefficients: the widths of the W boson (total, hadronic and leptonic) and of the Z boson, σ_had, the ratios R_f, the asymmetries A_f and A_FB, and α. The input parameters are G_F, m_W and m_Z, written as `vF` = (√2 G_F)^(−1/2), `cW` = m_W/m_Z and `mZ`. Each observable is the sum of the Standard Model value, the terms of order 1/Λ², the products of two dimension-6 coefficients, and the terms linear in the dimension-8 coefficients.

At order 1/Λ⁴, the RGEs contain the terms linear in the dimension-8 coefficients, products of two dimension-6 coefficients, products of a dimension-5 and a dimension-7 coefficient, products of two dimension-5 coefficients and one of dimension 6, and products of four dimension-5 coefficients. At this order, the dimension-6 coefficients run proportionally to μ², and the Standard Model parameters proportionally to μ⁴ (μ² itself to μ⁶).

## Usage

```mathematica
Get["RGE_all.m"]                                    (* takes a few seconds *)
al4D21[1, 1, 2, 2] /. rgesAll                       (* complete right-hand side *)
aHe[1, 1] /. rgesOrder4                             (* order 1/Λ^4 only *)

Get["EWPO.txt"]                                     (* defines GammaW, GammaZ, Ae, Rb, .. *)
```

## Conventions

- The operators are defined in `../basis.fr`; the conventions are those of `../README.md`. In particular, `..bar[a, b]` is the complex conjugate of `..[a, b]`, and the coefficients include their powers of 1/Λ. `\[Mu]2` denotes μ², and `\[Delta]` the Kronecker delta.
- The flavour indices of a coefficient follow the fermions of the operator from left to right. In the RGEs, `f1`, `f2`, .. are the indices of the running coefficient, and `p1`, `p2`, .. are summed over three generations; closed flavour loops are already counted with three generations.
- The operators of dimension 7 are in the flavour-symmetric basis of arXiv:2306.03008 and arXiv:2310.11055. This choice also enters the RGEs of `al2H4D1`, `al2H4D2`, `al4H22` and `alqd2H21`.
- The running of the Yukawa matrices is defined up to unphysical flavour rotations.

### Flavour symmetries

The RGEs assume the following symmetries of the coefficients, and numerical input must respect them. The other flavour components are redundant. Coefficients that are not listed have no such symmetry.

| dimension | coefficients | symmetry |
|---|---|---|
| 5 | `aLH5` | [p,r] = [r,p] |
| 6 | `all`, `aqq1`, `aqq3`, `auu`, `add` | [p,r,s,t] = [s,t,p,r] |
| 6 | `aee` | [p,r,s,t] = [s,t,p,r] = [p,t,s,r] |
| 7 | `aLH`, `aLDH1`, `aLDH2` | [p,r] = [r,p] |
| 7 | `aLHB` | [p,r] = −[r,p] |
| 7 | `aduLLD`, `aLQddD` | [p,r,s,t] = [p,r,t,s] |
| 7 | `aedddD` | symmetric in r, s, t |
| 7 | `aeQddH` | [p,r,s,t] = −[p,r,t,s] |
| 7 | `aLdddH` | [p,r,s,t] = −[p,t,s,r] and [p,r,s,t] + [p,s,t,r] + [p,t,r,s] = 0 |
| 7 | `aeLLLH` | 2[p,r,s,t] + 2[p,t,s,r] = [p,r,t,s] + [p,s,r,t] + [p,s,t,r] + [p,t,r,s] |
| 8 | `al4D21`, `al4D22`, `ae4D21`, `aq4D21`–`aq4D24`, `au4D21`, `au4D22`, `ad4D21`, `ad4D22`, `al4W2`, `aq4W3`, `aq4W4`, `al4H21`, `aq4H21`, `aq4H23`, `au4H21`, `ad4H21`, `al2e2H23`, `aq2u2H25`, `aq2u2H26`, `aq2d2H25`, `aq2d2H26` | [p,r,s,t] = [s,t,p,r] |
| 8 | `al4B1`, `al4B2`, `ae4B1`, `aq4B1`–`aq4B4`, `au4B1`, `au4B2`, `ad4B1`, `ad4B2`, `aq4H24` | [p,r,s,t] = −[s,t,p,r] |
| 8 | `ae4H21` | [p,r,s,t] = [s,t,p,r] = [p,t,s,r] |
| 8 | `aeq2uB1`, `aeq2uW1`, `aeu2dB2` | [p,r,s,t] = [r,p,s,t] |
| 8 | `aeq2uB2`, `aeq2uW2`, `aeu2dD22` | [p,r,s,t] = −[r,p,s,t] |
| 8 | `alqu2H21`, `alqd2H21`, `aeq2dH21` | [p,r,s,t] = −[p,r,t,s] |
| 8 | `alu2dHD2`, `alud2HD2`, `aequ2HD2` | [p,r,s,t] = [s,r,p,t] |
| 8 | `ale3HD2` | [p,r,s,t] = −[p,t,s,r] |
| 8 | `al4H22` | [p,r,s,t] + [s,t,p,r] = [p,t,s,r] + [s,r,p,t] |
| 8 | `alq3H21` | [p,r,s,t] + [p,s,r,t] = [s,p,r,t] + [s,r,p,t] |
| 8 | `alq3W1` | 3[p,r,s,t] − 3[r,p,s,t] = [p,s,r,t] − [r,s,p,t] + [s,p,r,t] − [s,r,p,t] |

## License

© 2026 Supratim Das Bakshi, Mikael Chala, Zhe Ren and Rafael Sánchez López. The files in this folder are licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0, see `LICENSE`): they may be used, shared and adapted, provided that the authors are credited.
