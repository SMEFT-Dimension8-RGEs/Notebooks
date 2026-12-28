# One-loop RGEs of the SMEFT to dimension eight

Mathematica notebooks with one-loop results for the renormalization of the Standard Model effective field theory (SMEFT) to dimension eight: the divergences in the Green's basis, the on-shell relations that map them to the physical basis, and the resulting renormalization group equations (RGEs). Evaluating a notebook defines the lists and expressions described in its text cells. The operators are defined in `basis.fr`; changes are listed in `CHANGES.md`.

## Contents

**Complete RGEs and electroweak precision observables** (folder `RGEs-complete/`, with its own `README.md` and `LICENSE`):

- `RGE_all.m`, with the same content also as `RGE_all.txt`: all one-loop RGEs up to order 1/Λ⁴ in one plain-text file, for the bosonic, two-fermion and four-fermion operators of dimension 8, the operators of dimensions 5, 6 and 7 and the Standard Model parameters. To our knowledge, this is the first complete set. The notebooks below contain parts of these RGEs, together with the divergences and the on-shell relations.
- `EWPO.txt`: electroweak precision observables at tree level, to order 1/Λ⁴.

**Two-fermion operators, linear in the dimension-8 coefficients** (contributions of the bosonic, two-fermion and four-fermion operators of dimension eight; three generations, full dependence on g1, g2, gs, λ and the Yukawa matrices):

- `divergences-two-fermionic-dim8linear.nb`: divergences of the dimension-8 coefficients of the Green's basis (`alldivs` from the bosonic and two-fermion operators, `alldivs4f` from the four-fermion operators), and the divergences with insertions of the Higgs mass term (`alldivsdim6`, `alldivsdim6redundant`, `alldivsdim6bosonicphysical`, `alldivsdim4`, `alldivskinetic`).
- `redundancies-two-fermionic-dim8linear.nb`: on-shell relations of the Green's basis (`redundancies`, `redundanciesdim6`, `redundanciesdim4`, `redundanciesgreen6`), and an example that rebuilds `allrges4f` from them.
- `RGEs-two-fermionic-dim8linear.nb`: RGEs of the dimension-8 two-fermion operators (`allrges`, `allrges4f`; the complete RGE is their sum), and the contributions proportional to μ² to the dimension-6 two-fermion operators (`allrgesdim6`, `allrges4fdim6`) and proportional to μ⁴ to the Yukawa matrices (`allrgesdim4`, `allrges4fdim4`).

**Two-fermion operators, quadratic in the dimension-6 coefficients** (two-fermion operators of dimension 8 and dimension-6 two-fermion operators proportional to μ²; the Yukawa couplings receive no such contribution at one loop):

- `divergences-two-fermionic-dim6squared.nb` (`alldivs`, which also contains the lower-order terms of the same divergences and the divergence `cKH` of the Higgs kinetic term, needed for the field renormalization), `redundancies-two-fermionic-dim6squared.nb` (`redundancies`) and `RGEs-two-fermionic-dim6squared.nb` (`allrges`, only the terms quadratic in the dimension-6 coefficients).

**Bosonic operators:**

- `RGEs-bosonic-dim8.nb`: RGEs linear in the dimension-8 coefficients (`RGE` + coefficient name, e.g. `RGEaH8`; `RGEλ` and `RGEμ2` for λ and μ²).
- `RGEs-bosonic-dim6squared.nb`: RGEs quadratic in the dimension-6 coefficients (arXiv:2106.05291), under the same names; the complete RGE is the sum of the two.
- `RGEs-bosonic-dim5-dim7.nb`: contributions of the lepton-number-violating operators of dimensions 5 and 7 to λ and to the bosonic operators of dimensions 6 and 8 (divergences and RGEs).

The three bosonic notebooks define the same 59 RGEs; those that vanish are set to 0.

## Conventions

- L_SM ⊃ μ²|φ|² − λ|φ|⁴ − (Y_E l̄φe + Y_D q̄φd + Y_U q̄φ̃u + h.c.), D_μ = ∂_μ − i g A_μ, and ε^{0123} = +1 with X̃_{μν} = ½ ε_{μνρσ} X^{ρσ} (opposite to ε_{0123} = +1 of arXiv:2005.00059). The renormalizable couplings are written λ, `YE`, `YD`, `YU` in all notebooks; `YEbar` etc. are the complex-conjugate Yukawa matrices.
- `a..` are the coefficients of the physical operators (dimensions 5 and 7: the lepton-number-violating operators, e.g. `aLH5` of the Weinberg operator; dimension 6: Warsaw basis, `a` + Warsaw label, e.g. `aeH` = C_eH; dimension 8), and `r..` those of the redundant dimension-8 operators and of the redundant operators of the dimension-6 Green's basis of arXiv:2003.12525. All coefficients include their powers of 1/Λ.
- `..bar` is the coefficient of the conjugate operator, for the operators that enter as O + h.c.; the conjugates of the other coefficients are written with permuted flavour indices (e.g. `aHl1[f2, f1]` for the conjugate of `aHl1[f1, f2]`).
- All operators are defined in `basis.fr`, except the divergent kinetic and mass terms (`cK..`, `cMH`; see `divergences-two-fermionic-dim8linear.nb`).
- Divergences: the coefficient of the 1/ε pole (D = 4 − 2ε) of the one-loop divergence, including the loop factor 1/(16π²). The RGE is 16π² μ dC/dμ = −32π² times this value; for a physical coefficient, the on-shell relations add the divergences of the redundant coefficients.
- RGEs: 16π² μ dC/dμ.
- Each notebook states its conventions in its first text cells.

## Plain-text versions

The folder `results_txt/` contains, for every notebook, a plain-text file with the same name and the same results, in Mathematica InputForm: plain ASCII, one list entry per line, and the text of the notebook as comments. In Mathematica, `Get` of a txt file defines the same variables as evaluating the notebook. The txt files are convenient for the large two-fermion notebooks, which can be slow to open.
