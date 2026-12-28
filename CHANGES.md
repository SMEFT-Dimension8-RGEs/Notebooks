# Changes

## 2026-12-28: complete RGEs, electroweak precision observables

**New folder `RGEs-complete/`** (license: CC BY 4.0). `RGE_all.m` contains all one-loop RGEs of the SMEFT up to order 1/Λ⁴ in one file; `RGE_all.txt` has the same content. New with respect to the notebooks are the RGEs of the four-fermion operators, the contributions of the loop-generated operators, and those of the operators of dimensions 5 and 7 to the coefficients of the operators with fermions. The contributions that are also in the notebooks have the same values. `EWPO.txt` contains electroweak precision observables at tree level, to order 1/Λ⁴, in terms of the same coefficients.

**Notebooks moved.** The notebooks are now in the folder `notebooks/`, and their plain-text versions (previously in `results_txt/`) in `notebooks/txt/`. The files themselves are unchanged. `README.md` now starts with a table of the contents.

## 2026-12-23: corrected RGEs

All one-loop RGEs at order 1/Λ⁴ have been calculated again, in two independent calculations that agree with each other. The errors found in the notebooks are corrected, also in `results_txt/`. **The RGEs change**; the contributions of the four-fermion operators were correct.

- **Two-fermion operators, linear in the dimension-8 coefficients** (arXiv:2606.19202, arXiv:2612.11160). For the right-handed quark operators ψ²φ²D³ (`ad2H2D3..`, `au2H2D3..`, `audH2D3..` and the redundant ones), the divergences lacked the terms with two Yukawa matrices from other operators. The divergences of `rH410`, `rH411`, `rBH4D23`, `rWH4D25`–`rWH4D27`, `rW2H2D212`, `rW2H2D219`, `rWBH2D217`, `audBH2D1` and `aleW2H3bar` had wrong or missing terms. `allrges` changes accordingly, and so do `adH`, `auH` and `aHud` in `allrgesdim6`.
- **Two-fermion operators, quadratic in the dimension-6 coefficients** (arXiv:2409.15408). The field renormalization of the Higgs doublet proportional to μ² was missing: the RGE of a dimension-6 coefficient C with n Higgs fields contains n μ² (C_HD − 2 C_Hbox) C. It is now included in `allrges`, and the divergence `cKH` of the Higgs kinetic term is added to `alldivs`. Also corrected are the divergences of `aquWH31`, `aquWH32`, `rBH4D23`, `rWH4D26`, `rWH4D27`, `rGq`, `rGu` and `rGd`, and the terms with `rWDH`, `rBl`, `rBe`, `rBq`, `rBu`, `rBd`, `rWl`, `rWq`, `ruHD1`–`ruHD4`, `rl2WH2D15` and `rq2WH2D15` in the on-shell relations.
- **Bosonic operators** (arXiv:2106.05291, arXiv:2205.03301). The terms proportional to μ² in the RGEs of the dimension-6 coefficients are corrected (for the class X²φ², the overall sign), and so are some contributions of the two-fermion operators to the dimension-8 coefficients. Terms of order 1/Λ² in `RGEaH`, `RGEaHbox` and `RGEaHD` of `RGEs-bosonic-dim8.nb` are removed.
- **Operators of dimensions 5 and 7** (arXiv:2301.07151). The products of one dimension-6 and two dimension-5 coefficients were incomplete, and the terms with `aLeHD` in `RGEaH61` and `RGEaH62` and those with `aLDH2` in `RGEaHbox` and `RGEλ` had wrong factors or signs.

## 2026-12-20: Hermitian ψ²D⁵ redundant operators

**`basis.fr`.** The five redundant operators `Ol2D51`, `Oe2D51`, `Oq2D51`, `Ou2D51` and `Od2D51` are now written in a Hermitian form, i ψ̄ γ^μ D_ρ D_ρ D_μ D_ν D_ν ψ, as in ABC4EFT. Before, D_μ acted first on ψ, i ψ̄ γ^μ D_ρ D_ρ D_ν D_ν D_μ ψ, which is not Hermitian; the two forms differ by terms with a field strength, of type ψ²XD³.

**`redundancies-two-fermionic-dim8linear.nb`.** The `r..2D51` terms of the relations are those of the new form (265 entries of `redundancies`, 13 of `redundanciesdim6`; reduction with ABC4EFT); the other terms are unchanged. The divergences of `r..2D51` are zero, so the divergences and the RGEs are not affected.

## 2026-12-19: dimension-6 redundant coefficients `r..`

**Renamed.** The coefficients of the redundant operators of the dimension-6 Green's basis of arXiv:2003.12525 are now named like the other redundant coefficients, `r` + the label of the operator: `cR..` → `r..` (e.g. `cRHDp` → `rHDp`, `cR2W` → `r2W`, `cReHD1bar` → `reHD1bar`), in `basis.fr`, in the divergence and redundancy notebooks and in `RGEs-bosonic-dim5-dim7.nb` (and their txt versions). The operator names and all values are unchanged.

## 2026-12-15: lepton-number-violating operators in `basis.fr`

**`basis.fr`.** The lepton-number-violating operators of dimensions 5 and 7 are now defined in `basis.fr`: the Weinberg operator `OLH5` and the 18 physical dimension-7 operators of arXiv:2307.10380 (Table 12), with the lists `Dim5Basis` and `Dim7Basis`. `OLHW` is defined as in arXiv:2104.08248 (Table 3), without the factor i of arXiv:2307.10380.

**Renamed.** In `RGEs-bosonic-dim5-dim7.nb`, the coefficients take the names of the operators of `basis.fr`: `aLH7` → `aLH`, `aLHD1` → `aLDH1`, `aLHD2` → `aLDH2` and `aLHDe` → `aLeHD`, and likewise for `..bar`; `aLH5` and `aLHW` keep their names. The values are unchanged, except for `aLeHD`: `OLeHD` of `basis.fr`, ε_ij ε_mn (L^i C γ^μ e) H^j H^m iD_μ H^n, is i times the operator whose coefficient `aLHDe` was, so `aLHDe` = i `aLeHD`, and the terms with `aLeHD` in `aH61`, `aH62`, `RGEaH61` and `RGEaH62` change accordingly.

## 2026-12-14: one notation in `basis.fr`; `OHWTB`, `Oq4H24`; four-fermion operators

**`basis.fr`.** All operators are written in one notation. Fermion bilinears are Dot chains in the order of the fields, `LLbar[..]. Ga[..]. LL[..]`, and `anti[CC[QL]][..]. LL[..]` for the charge-conjugate bilinears; the flavour indices of a coefficient follow its fermions from left to right. Some operators sum SU(2) indices explicitly, `Sum[ExpandIndices[..], ..]`, because FeynRules does not sum them correctly. The operators are the same as before, except for the renamings and the four-fermion operators below. In `Oduq`, `Oqqu`, `Oqqq` and `Oduu`, the products (`*`) of the previous version let Mathematica reorder the fermions, so that FeynRules gave wrong Feynman rules for these operators; the Dot chains fix this (they do not enter the results). The file now ends with lists of all operators (`WarsawBasis`, `Dim6Greensbasisr`, the dimension-8 lists per class, `..basisp..` physical and `..basisr..` redundant, and `Dim8Basis4f`), with `HC[O]` for the conjugate of an operator marked `(* + h.c. *)`.

**Renamed.** `OHWBT` is renamed `OHWTB`, with `aHWBT` → `aHWTB` and `RGEaHWBT` → `RGEaHWTB` (in `RGEs-bosonic-dim8.nb`, `RGEs-bosonic-dim6squared.nb` and `RGEs-bosonic-dim5-dim7.nb`). `Oq4H25` is renamed `Oq4H24`, with `aq4H25` → `aq4H24` (in `divergences-two-fermionic-dim8linear.nb` and `RGEs-two-fermionic-dim8linear.nb`); it is Q^(5)_{q^4H^2} of arXiv:2005.00059, whose list of this type has no Q^(4). The values are unchanged.

**Four-fermion operators.** With general flavour coefficients, Q^(2)_lq3H2, Q^(2)_lq3G, Q^(1)_lq3W and Q^(1)_lq3B of arXiv:2005.00059 are combinations of the other operators of their types, like Q^(2)_e4B and Q^(4)_lq3G, which were already left out. They are removed; `basis.fr` gives their definitions and these relations as comments. The remaining operators of these types are renumbered: `Olq3H22` (previously `Olq3H23`), `Olq3G2` (previously `Olq3G3`), `Olq3W1` and `Olq3W2` (previously `Olq3W2` and `Olq3W3`), and `Olq3B1` (previously `Olq3B2`). These ΔB = 1 operators do not enter the results of the notebooks.

## 2026-12-11: file names, renormalizable couplings, dimension-6-squared RGEs, vanishing RGEs

**File names.** `divergencies-two-fermionic-dim6squared.nb` and `divergencies-two-fermionic-dim8linear.nb` are renamed `divergences-two-fermionic-dim6squared.nb` and `divergences-two-fermionic-dim8linear.nb`, and `RGE-bosonic-dim5-dim7.nb` is renamed `RGEs-bosonic-dim5-dim7.nb` (likewise in `results_txt/`).

**Renormalizable couplings.** All notebooks now write λ, `YE`, `YD`, `YU`.
- In `divergences-two-fermionic-dim6squared.nb`, the entries `aYe`, `aYd`, `aYu` (and their `..bar`) are renamed `YE`, `YD`, `YU`. Their values are unchanged: they were already those of YE, YD, YU, and the statement of 2026-12-04 that they are −YE, −YD, −YU was wrong.
- In `alldivsdim4` (`divergences-two-fermionic-dim8linear.nb`) and in `redundanciesdim4` and `redundanciesgreen6` (`redundancies-two-fermionic-dim8linear.nb`), the entries `aH4`, `aYe`, … were those of −λ, −YE, …; they are now those of λ, YE, …, with the opposite sign.

**`RGEs-two-fermionic-dim6squared.nb`.** `rges` is renamed `allrges` and gives 16π² μ dC/dμ, like the other RGE notebooks (its values are multiplied by 16π²). It now contains only the terms quadratic in the dimension-6 coefficients. The entries of the dimension-6 operators also contained terms independent of μ and linear in the dimension-6 coefficients, which are only the direct part of the dimension-6 RGEs; they are removed. The entries of the Yukawa couplings contained only such lower-order terms and are removed: at one loop, the Yukawa couplings receive no contribution quadratic in the dimension-6 coefficients. The entries of the conjugate coefficients (`..bar`) are added, as in the other notebooks, and so are the corresponding relations in `redundancies-two-fermionic-dim6squared.nb`.

**Vanishing RGEs.** `RGEs-bosonic-dim6squared.nb` and `RGEs-bosonic-dim5-dim7.nb` now define all 59 RGEs of `RGEs-bosonic-dim8.nb`; those that vanish are set to 0.

**List names** are now in lower case: `alldivsdim6`, `alldivsdim6redundant`, `alldivsdim6bosonicphysical`, `alldivsdim4`, `alldivskinetic`, `redundanciesdim6`, `redundanciesdim4` and `redundanciesgreen6` (previously `alldivsDim6`, …).

## 2026-12-10: divergences without the factor 1/ε; plain-text versions; `RGEλ`

**Divergences.** The values of `alldivs` (in `divergences-two-fermionic-dim6squared.nb` and `divergences-two-fermionic-dim8linear.nb`) and of the lists of divergences in `RGEs-bosonic-dim5-dim7.nb` no longer contain the factor 1/ε. Like all other lists of divergences (`alldivs4f`, `alldivsdim6`, …), they give the coefficient of the 1/ε pole, as the text of the notebooks states, so the RGE is 16π² μ dC/dμ = −32π² times the value; the examples are adapted. Code that multiplied `alldivs` by ε must drop that factor. In `RGEs-bosonic-dim5-dim7.nb`, the divergence of `aHD` no longer contains the bare term `aHD`, which was not a divergence.

**Plain-text versions.** The new folder `results_txt/` contains, for every notebook, a plain-text file with the same name and the same results, in Mathematica InputForm with one list entry per line and the text of the notebook as comments. `Get` of a txt file defines the same variables as evaluating the notebook. The large two-fermion notebooks can be very slow to open (Mathematica 13.3 may hang); the txt files give the same results without opening them. In `results_txt/RGEs-bosonic-dim5-dim7.txt`, the lists of divergences that the notebook only displays are called `lnvdivsdim6`, `lnvdivsh4`, `lnvdivsh6` and `lnvdivsh8`.

**Corrections.** In `RGEs-bosonic-dim5-dim7.nb`, the RGE of λ is now called `RGEλ`, as stated in the entry of 2026-12-04; the notebook still defined it as `γλ`. In the text of the notebooks, garbled λ and μ are corrected. A new `README.md` describes the contents of the repository.

## 2026-12-08: normalization of `rWBH2D217`

`rWBH2D217` is now the coefficient of (φ†σ^Iφ)(D^ρD_μW^{Iμν})B̃_{νρ}, with the Pauli matrices σ^I, as in `basis.fr` and arXiv:2112.12724; the previous values referred to the same operator with σ^I/2. Its divergence in `divergencies-two-fermionic-dim8linear.nb` is therefore halved, and its coefficient in the relations of `redundancies-two-fermionic-dim8linear.nb` (`aB2H42`, `aBH4D22`, `aWBH42`, `al2BH2D2`, `aq2BH2D2`) is doubled. **The RGEs are unchanged**, since they depend only on the product of the two.

## 2026-12-04: four-fermion contributions and a common basis file

Results of *Renormalization of the SMEFT to dimension eight: Fermionic interactions III* (in preparation) were added to the three two-fermion dimension-eight-linear notebooks. They cover the lepton- and baryon-number-conserving four-fermion operators (classes 18–21 of arXiv:2005.00059), in three generations, with full dependence on g1, g2, gs, λ and the Yukawa matrices; ΔB = 1 operators cannot mix into two-fermion operators. In one generation, all new results in the physical basis agree with an independent computation with a different code. The existing lists keep their values.

All notebooks now start with text cells that state their conventions and describe their contents. Note that `rges` of `RGEs-two-fermionic-dim6squared.nb` gives μ dC/dμ, without the factor 16π² used in the other RGE notebooks.

### `RGEs-two-fermionic-dim8linear.nb`
- **`allrges4f` (new):** contributions of the four-fermion operators to the RGEs of the dimension-eight two-fermion operators. It has the same 386 keys as `allrges`, vanishing entries included, so that the complete RGE is the sum of the two lists, key by key.
- **`allrgesdim6`, `allrges4fdim6` (new):** contributions proportional to μ² to the dimension-six two-fermion Warsaw operators, from the bosonic and two-fermion operators and from the four-fermion operators, respectively.
- **`allrgesdim4`, `allrges4fdim4` (new):** contributions proportional to μ⁴ to the Yukawa matrices, from the same two groups of operators.
- The contributions to λ and μ² remain in `RGEs-bosonic-dim8.nb` (`RGEλ`, `RGEμ2`); the four-fermion operators do not contribute to λ.
- `Oe4B2` is redundant, `Oe4B2[p,r,s,t] = i Oe4B1[p,t,s,r]` (ε^{0123} = +1), and is not included.

### `divergencies-two-fermionic-dim8linear.nb`
- **`alldivs4f` (new):** the one-loop divergences of the dimension-eight two-fermion coefficients of the Green's basis (physical and redundant) generated by the four-fermion operators, in the format of `alldivs`.
- **Higgs-mass insertions (new):** the divergences with insertions of the Higgs mass term of the bosonic and two-fermion operators, computed off shell in the dimension-six Green's basis of arXiv:2003.12525: `alldivsDim6` (Warsaw two-fermion coefficients), `alldivsDim6Redundant` (redundant coefficients `cR..`), `alldivsDim6BosonicPhysical`, `alldivsDim4` (`aH4` and the Yukawa matrices) and `alldivsKinetic` (divergent kinetic and mass terms, which enter through field renormalization).

### `redundancies-two-fermionic-dim8linear.nb`
- **`redundanciesDim6`, `redundanciesDim4` (new):** the terms of the dimension-eight on-shell relations proportional to μ² and μ⁴, which shift the dimension-six two-fermion coefficients, `aH4` and the Yukawa matrices.
- **`redundanciesGreen6` (new):** the on-shell relations of the dimension-six Green's basis of arXiv:2003.12525 for the two-fermion Warsaw coefficients, `aH4` and the Yukawa matrices.
- **Example (new):** a cell that rebuilds `allrges4f` from `alldivs4f` and these relations.

### Common names in all notebooks
All coefficients now follow the naming of `basis.fr`: `a` + label for the physical coefficients of dimension six (Warsaw) and eight, `r` + label for the redundant dimension-eight coefficients, `cR` + label for the redundant coefficients of the dimension-six Green's basis of arXiv:2003.12525, and the suffix `bar` for the coefficients of conjugate operators. The values are unchanged. The old names map as follows:
- **Dimension-six-squared notebooks:**
  - `WC..` → `a..` (e.g. `WCeH` → `aeH`, `WCHbox` → `aHbox`); `alpha..` → `a..`, and the keys `c..` of `redundancies` → `a..`;
  - `alphaR..` → `r..` (dimension eight) or `cR..` (dimension six, e.g. `alphaRHDp` → `cRHDp`);
  - `alphaYE`, `alphaYU`, `alphaYD` → `aYe`, `aYu`, `aYd`, the coefficients of l̄φe, q̄φ̃u, q̄φd in the Lagrangian, i.e. −YE, −YU, −YD, as in the dimension-eight-linear notebooks;
  - `alldivs` no longer lists the `bar` entries of Hermitian operators (e.g. `alphaHl1bar`), which were the complex conjugates of the corresponding entries;
  - some terms of conjugate entries had `alequ3bar` where `WClequ3bar` was meant; with the new names they are correct.
- **`RGE-bosonic-dim5-dim7.nb`:** `A..` → `a..` (`AHBox` → `aHbox`); `R..` → `r..` (dimension eight) or `cR..` (dimension six: `RHDp`, `RHDpp`, `RDH`, `RBDH`, `RWDH`); `γaH..` → `RGEaH..`, `γλ` → `RGEλ`.
- **`RGEs-bosonic-dim8.nb`:** the RGE names follow the coefficient names (e.g. `RGEah8` → `RGEaH8`, `RGEaw2h41` → `RGEaW2H41`); `ae2H4D`, `ad2H4D`, `au2H4D` → `ae2H4D1`, `ad2H4D1`, `au2H4D1`; `audH2D3` → `audH2D31` (and `bar`); `aHBox` → `aHbox`.
- **`RGEs-bosonic-dim6squared.nb`:** rewritten from the notation of arXiv:2106.05291 in that of the other notebooks, in index form and with the same values: c_φ → `aH`, c_φD → `aHD`, c_φDD (c_φ□ in the paper) → `aHbox`, c_φl^(1) → `aHl1`, …, c_eφ → `aeH`, …, y^l → `YE`, …, and the dimension-eight `c..` → `a..`. The RGEs are `RGEλ`, `RGEaH`, `RGEaHD`, …, and the coefficients include their powers of 1/Λ.

### `basis.fr` replaces `basis_2fermions.fr`
`basis.fr` has one section for dimension six, with the Warsaw basis and the redundant operators of the Green's basis of arXiv:2003.12525, and one for dimension eight, with the bosonic and two-fermion operators (physical and redundant) and the four-fermion operators of classes 18–21. Operators that enter as O + h.c. are marked `(* + h.c. *)`. The two-fermion operators are those of `basis_2fermions.fr`, except that an index typo in `OquWH32` is corrected (the notebooks were computed with the correct operator) and nine operators carry the names used in the notebooks: `OleH5` → `OleH51` (coefficient `aleH5` → `aleH51`), and likewise `qdH5` → `qdH51`, `quH5` → `quH51`, `leBH3` → `leBH31`, `qdBH3` → `qdBH31`, `quBH3` → `quBH31`, `qdGH3` → `qdGH31`, `quGH3` → `quGH31`, `udH4D` → `udH4D1`. The same renaming was applied in `RGEs-bosonic-dim8.nb` and in the dimension-six-squared notebooks.

## 2026-11-30: corrections and unified notation

### Conventions now used in all files
- **Conjugates:** the suffix `bar` denotes the element-wise complex conjugate, with the same index order: `YEbar[i,j] = (YE[i,j])^*`, and likewise for `YU`, `YD`; `a..bar[i,j] = (a..[i,j])^*` is the coefficient of the conjugate operator. The suffix `HC`, used before in `RGEs-bosonic-dim8.nb` and `RGE-bosonic-dim5-dim7.nb`, was renamed `bar`.
- **Couplings:** the strong coupling is `gs` everywhere (some entries had `g3`), and the coefficient of the dimension-six operator (φ†φ)³ is `WCH` everywhere (three relations had `WCH6`).
- **Flavour indices:** `f1`, `f2` are free, in the order of the arguments of the key (e.g. `aleH51[f1_, f2_]`); `p1`, `p2`, … are summed.

### Corrections
- **`divergencies-two-fermionic-dim8linear.nb`:** in 10 entries (`rH63`, `rH44`, `rH46`, `rH48`, `rH410`, `rH411`, `rH412`, `rBH4D23`, `rWH4D26`, `rWH4D27`), the four- and five-Yukawa terms had `Ybar` in the index order of the Hermitian conjugate; they now use the complex-conjugate order.
- **`RGEs-two-fermionic-dim8linear.nb`:**
  - the same `Ybar` correction, through the relations, in 33 entries: `aleH3D21`, `aleH3D22`, `aleH3D25`, `aleH51`, `aquH3D21`, `aquH3D22`, `aquH3D25`, `aquH51`, `aqdH3D21`, `aqdH3D22`, `aqdH3D25`, `aqdH51` and their `bar` entries, and `ae2H4D1`, `al2H4D1`, `al2H4D2`, `al2H4D4`, `au2H4D1`, `ad2H4D1`, `aq2H4D1`, `aq2H4D2`, `aq2H4D4`;
  - the pure-gauge redundant coefficients `rB2D4`, `rW2D4`, `rW3D21`–`rW3D24`, `rG3D21`, `rG3D23`, `rW2BD21`–`rW2BD24` and `rG2BD21`–`rG2BD24` appeared unevaluated in 110 entries. They are now set to zero: their divergences vanish, since every operator considered has at least three fields other than gauge fields, and a one-loop diagram with one insertion closes only two.
- **`RGEs-bosonic-dim8.nb`:**
  - 26 RGEs had the conjugate Yukawa matrices in the index order of the Hermitian conjugate; they now use the complex-conjugate order;
  - a typo in Tr(Y_u Y_u^†) (`YUHC[f1,f1]` instead of `YUHC[f1,f2]`) affected 22 RGEs (classes φ⁸, φ⁶D², φ⁴D⁴, X²φ⁴ and Xφ⁴D²);
  - in `RGEλ`, the μ⁴ terms from the field redefinitions that remove O^(4,8,10,11)_{φ⁴D⁴} (`rH44`, `rH48`, `rH410`, `rH411`) had the wrong sign; the corrected `RGEλ` was confirmed with an independent implementation of this reduction. `RGEμ2` is unchanged.
- **`RGE-bosonic-dim5-dim7.nb`:** two of the four lists of divergences could not be read as input; now all four can.
- **Dimension-six-squared notebooks:**
  - some terms of `cudH4D` and `cquH3D21`–`cquH3D24` (`redundancies-two-fermionic-dim6squared.nb`) had `WCHud` (or `WCHudbar`) with its two flavour indices swapped, which contracted the u index of C_Hud with a d index; the same holds for the corresponding RGEs `alphaudH4D` and `alphaquH3D21`–`alphaquH3D24` (`RGEs-two-fermionic-dim6squared.nb`);
  - some terms of `alphauH` (divergence and RGE notebooks) and all terms of `alphauHbar` (divergence notebook) had `fl199`, `fl197` instead of the free indices `fl99`, `fl97`, so they did not depend on the arguments of the key;
  - `alphaRHDp` appeared twice in `alldivs` of `divergencies-two-fermionic-dim6squared.nb`; the second entry, which lacked the μ²·C₆² terms, was removed. Results obtained with `/. alldivs` used the first entry and are unaffected.
