# One-loop RGEs of the SMEFT to dimension eight

Mathematica notebooks with one-loop results for the renormalization of the Standard Model effective field theory (SMEFT) to dimension eight: the divergences in the Green's basis, the on-shell relations that map them to the physical basis, and the resulting renormalization group equations (RGEs). Evaluating a notebook defines the lists and expressions described in its text cells. The operators are defined in `basis.fr`; changes are listed in `CHANGES.md`.

## Contents

**Two-fermion operators, linear in the dimension-8 coefficients** (contributions of the bosonic, two-fermion and four-fermion operators of dimension eight; three generations, full dependence on g1, g2, gs, λ and the Yukawa matrices):

- `divergencies-two-fermionic-dim8linear.nb`: divergences of the dimension-8 coefficients of the Green's basis (`alldivs` from the bosonic and two-fermion operators, `alldivs4f` from the four-fermion operators), and the divergences with insertions of the Higgs mass term (`alldivsDim6`, `alldivsDim6Redundant`, `alldivsDim6BosonicPhysical`, `alldivsDim4`, `alldivsKinetic`).
- `redundancies-two-fermionic-dim8linear.nb`: on-shell relations of the Green's basis (`redundancies`, `redundanciesDim6`, `redundanciesDim4`, `redundanciesGreen6`), and an example that rebuilds `allrges4f` from them.
- `RGEs-two-fermionic-dim8linear.nb`: RGEs of the dimension-8 two-fermion operators (`allrges`, `allrges4f`; the complete RGE is their sum), and the contributions proportional to μ² to the dimension-6 two-fermion operators (`allrgesdim6`, `allrges4fdim6`) and proportional to μ⁴ to the Yukawa matrices (`allrgesdim4`, `allrges4fdim4`).

**Two-fermion operators, quadratic in the dimension-6 coefficients** (two-fermion operators of dimension 8, dimension-6 two-fermion operators proportional to μ², and Yukawa couplings):

- `divergencies-two-fermionic-dim6squared.nb` (`alldivs`), `redundancies-two-fermionic-dim6squared.nb` (`redundancies`) and `RGEs-two-fermionic-dim6squared.nb` (`rges`, which gives μ dC/dμ without the factor 16π² of the other RGE notebooks).

**Bosonic operators:**

- `RGEs-bosonic-dim8.nb`: RGEs linear in the dimension-8 coefficients (`RGE` + coefficient name, e.g. `RGEaH8`; `RGEλ` and `RGEμ2` for λ and μ²).
- `RGEs-bosonic-dim6squared.nb`: RGEs quadratic in the dimension-6 coefficients (arXiv:2106.05291), under the same names; the complete RGE is the sum of the two.
- `RGE-bosonic-dim5-dim7.nb`: contributions of the lepton-number-violating operators of dimensions 5 and 7 to λ and to the bosonic operators of dimensions 6 and 8 (divergences and RGEs).

## Conventions

- L_SM ⊃ μ²|φ|² − λ|φ|⁴ − (Y_E l̄φe + Y_D q̄φd + Y_U q̄φ̃u + h.c.), D_μ = ∂_μ − i g A_μ, and ε^{0123} = +1 with X̃_{μν} = ½ ε_{μνρσ} X^{ρσ} (opposite to ε_{0123} = +1 of arXiv:2005.00059).
- `a..` are the coefficients of the physical operators (dimension 6: Warsaw basis, `a` + Warsaw label, e.g. `aeH` = C_eH; dimension 8), `r..` those of the redundant dimension-8 operators, `cR..` those of the redundant operators of the dimension-6 Green's basis of arXiv:2003.12525, and `..bar` those of the conjugate operators. `aYe`, `aYd`, `aYu` are the coefficients of l̄φe, q̄φd, q̄φ̃u, i.e. −Y_E, −Y_D, −Y_U.
- All operators are defined in `basis.fr`, except the renormalizable terms (`aH4`, `aY..`, `cK..`, `cMH`; see `divergencies-two-fermionic-dim8linear.nb`) and the lepton-number-violating operators (`aLH5`, …; see `RGE-bosonic-dim5-dim7.nb`).
- Divergences: the coefficient of the 1/ε pole (D = 4 − 2ε) of the one-loop divergence, including the loop factor 1/(16π²). The RGE is 16π² μ dC/dμ = −32π² times this value; for a physical coefficient, the on-shell relations add the divergences of the redundant coefficients.
- RGEs: 16π² μ dC/dμ, except `rges` (see above).
- Each notebook states its conventions in its first text cells.

## Plain-text versions

The folder `results_txt/` contains, for every notebook, a plain-text file with the same name and the same results, in Mathematica InputForm: plain ASCII, one list entry per line, and the text of the notebook as comments. In Mathematica, `Get` of a txt file defines the same variables as evaluating the notebook. The txt files are convenient for the large two-fermion notebooks, which can be slow to open.
