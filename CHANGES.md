# Changes

## 2026-11-30: four-fermion contributions and a common basis file

### New notebooks
Results of *Renormalization of the SMEFT to dimension eight: Fermionic interactions III* (in preparation), for lepton- and baryon-number-conserving interactions, three generations, with full dependence on g1, g2, gs, λ and the Yukawa matrices:

- **`RGEs-four-fermionic-dim8linear.nb`:** contributions of the dimension-eight four-fermion operators (classes 18–21 of arXiv:2005.00059) to the one-loop RGEs of
  - the dimension-eight two-fermion operators (`allrges4f`, the same 386 coefficients as `allrges` of `RGEs-two-fermionic-dim8linear.nb`, so that the two lists can be added key by key);
  - the dimension-six two-fermion operators (μ² terms);
  - the Yukawa matrices (μ⁴ terms).

  The notebook also contains the μ² and μ⁴ contributions of the dimension-eight bosonic and two-fermion operators to the dimension-six two-fermion operators and to λ, μ² and the Yukawa matrices.
- **`divergencies-four-fermionic-dim8linear.nb`:** the underlying one-loop divergences in the Green's basis, in the format of `divergencies-two-fermionic-dim8linear.nb`.
- **`redundancies-four-fermionic-dim8linear.nb`:** the on-shell relations used, in the format of `redundancies-two-fermionic-dim8linear.nb`, with an example that rebuilds `allrges4f` from the divergences.

They follow the conventions listed below (complex-conjugate `bar`, `gs`, free indices `f1`, `f2`, summed indices `p1`, `p2`, …, SimTeEx canonical form).

### `basis.fr` replaces `basis_2fermions.fr`
- **Content:** `basis.fr` contains
  - the dimension-six Warsaw operators;
  - the dimension-eight bosonic and two-fermion operators of `basis_2fermions.fr`, physical and Green's basis, with the same definitions;
  - the dimension-eight four-fermion operators of classes 18–21.
- **Hermitian conjugates:** operators that enter as O + h.c. are marked `(* + h.c. *)`.
- **Redundant operators:** `Oe4B2` and `Olq3G4` are kept commented out, with the reason.
- **Format:** only operator definitions, without FeynRules model conveniences.
- **Names:** nine operators and their coefficients carry the names used in `RGEs-two-fermionic-dim8linear.nb` and its companions: `OleH5` → `OleH51` (coefficient `aleH5` → `aleH51`), and likewise `qdH5` → `qdH51`, `quH5` → `quH51`, `leBH3` → `leBH31`, `qdBH3` → `qdBH31`, `quBH3` → `quBH31`, `qdGH3` → `qdGH31`, `quGH3` → `quGH31`, `udH4D` → `udH4D1`.

  The same renaming was applied where the old names were used: in `RGEs-bosonic-dim8.nb` (`aleH5bar` → `aleH51bar`, …) and in the three dimension-six-squared notebooks (`alphaleH5` → `alphaleH51`, `cudH4D` → `cudH4D1`, …).

### Checks
- **Values:** the renamed notebooks equal the previous versions entry by entry (three generations, numerically).
- **New notebooks:**
  - all their terms pass the flavour-index checks below;
  - the example in `redundancies-four-fermionic-dim8linear.nb` reproduces `allrges4f`;
  - the contributions of the bosonic and two-fermion operators to λ equal `RGEλ` of `RGEs-bosonic-dim8.nb`.

## 2026-11-30: corrections, unified notation and canonical form

This update changes seven notebooks; `basis_2fermions.fr`, `redundancies-two-fermionic-dim8linear.nb` and `RGEs-bosonic-dim6squared.nb` are unchanged. Input cells that only display or test results are kept as they were. Because all expressions were rewritten in a common index convention and in canonical form (see below), the line-by-line diff is not informative; the changes are listed here.

### Conventions now used in all files

- **Conjugates.** The suffix `bar` denotes the element-wise complex conjugate, with the same index order: `YEbar[i,j] = (YE[i,j])^*`, and likewise for `YU`, `YD`; `a..bar[i,j] = (a..[i,j])^*` is the coefficient of the conjugate operator. The suffix `HC`, used before in `RGEs-bosonic-dim8.nb` and `RGE-bosonic-dim5-dim7.nb`, was renamed `bar`.
- **Couplings.** The strong coupling is `gs` everywhere (some entries had `g3`), and the coefficient of the dimension-six operator (φ†φ)³ is `WCH` everywhere (three relations had `WCH6`).
- **Flavour indices.** `f1`, `f2` are free, in the order of the arguments of the key (e.g. `aleH51[f1_, f2_]`); `p1`, `p2`, … are summed. RGEs of coefficients without flavour indices (e.g. `RGEλ`) contain only summed indices. Previously the files used several labels (`fl99`, `fl97`, `fl1`, `j1`, `Gen7`, `$123`, `r1`, …).
- **Canonical form.** Every term is in the canonical form of SimTeEx, `CanonicalForm[term, {}]` with `$TrueCanonicalForm = True` and `$CanonicalListOfIndices = {p1, p2, …}`, applied term by term without index symmetries. Terms that are equal up to the names of summed indices therefore appear once.

### Corrections

#### `divergencies-two-fermionic-dim8linear.nb`
- **Ybar convention:** 168 four- and five-Yukawa terms in 10 entries (`rH63`, `rH44`, `rH46`, `rH48`, `rH410`, `rH411`, `rH412`, `rBH4D23`, `rWH4D26`, `rWH4D27`) had Ybar in the index order of the Hermitian conjugate; they now use the complex-conjugate order. For example, in `rH63`, `ad2H2D31[r1,r2] YD[r4,r3] YD[r5,r1] YDbar[r2,r4] YDbar[r3,r5]` became `ad2H2D31[r1,r2] YD[r4,r3] YD[r5,r1] YDbar[r4,r2] YDbar[r5,r3]` (previous labels).
- **Strong coupling:** `g3` → `gs` in 4 entries (`rG2H2D27`, `rG2H2D28`, `rG2H2D211`, `rG2H2D212`).

#### `RGEs-two-fermionic-dim8linear.nb`
- **Ybar convention:** 918 terms in 33 entries, which follow from the corrected divergences through `redundancies-two-fermionic-dim8linear.nb`:
  - lepton entries: `aleH3D21`, `aleH3D22`, `aleH3D25`, `aleH51` and their `bar` entries, plus `ae2H4D1`, `al2H4D1`, `al2H4D2`, `al2H4D4`;
  - quark entries: `aquH3D21`, `aquH3D22`, `aquH3D25`, `aquH51`, `aqdH3D21`, `aqdH3D22`, `aqdH3D25`, `aqdH51` and their `bar` entries, plus `au2H4D1`, `ad2H4D1`, `aq2H4D1`, `aq2H4D2`, `aq2H4D4`.
- **Pure-gauge redundant coefficients removed:** `rB2D4`, `rW2D4`, `rW3D21`–`rW3D24`, `rG3D21`, `rG3D23`, `rW2BD21`–`rW2BD24` and `rG2BD21`–`rG2BD24` appeared unevaluated in 110 entries; they have no entry in the divergence file. Their divergences vanish for the operators considered:
  - every bosonic operator among the sources has at least four Higgs fields;
  - every two-fermion operator among the sources also contains Higgs fields;
  - a one-loop diagram with one insertion closes only two legs of the operator, so it cannot produce an operator made only of gauge fields.

  They are therefore set to zero.
- **Strong coupling:** `g3` → `gs` in 12 entries (`au2GH2D1`–`4`, `ad2GH2D1`–`4`, `aq2GH2D5`–`8`), where it appeared in products with `gs` (`g3 gs`, `g3^2 gs`).

#### `RGEs-bosonic-dim8.nb`
- **Ybar convention:** 473 terms in 26 RGEs had the conjugate Yukawa matrix in the Hermitian-conjugate index order, e.g. `YD[f2,f1] YDHC[f1,f2]` became `YD[f2,f1] YDbar[f2,f1]`.
- **Typo:** `YU[f2,f1] YUHC[f1,f1]` was replaced by `YU[f2,f1] YUbar[f2,f1]`, i.e. Tr(Y_u Y_u^†), as in the corresponding YD and YE terms. This affects 22 RGEs: `RGEah8`, `RGEah61`, `RGEah62`, `RGEah41`, `RGEah42`, `RGEah43`, `RGEaw2h41`–`RGEaw2h44`, `RGEawbh41`, `RGEawbh42`, `RGEab2h41`, `RGEab2h42`, `RGEag2h41`, `RGEag2h42`, `RGEawh4d21`–`RGEawh4d24`, `RGEabh4d21`, `RGEabh4d22`.
- **RGEλ:** the μ⁴ terms that come from the field redefinitions removing the redundant operators O^(4,8,10,11)_{φ⁴D⁴} (`rH44`, `rH48`, `rH410`, `rH411`) had the wrong sign. Of these 41 terms, 34 appear on their own and change sign; the other 7 combine with one-loop 1PI terms of the same monomial. `RGEμ2` is unchanged.
- **Notation:** `HC` → `bar` for the Yukawa matrices and the 38 two-fermion coefficients (`aleH3D21HC` → `aleH3D21bar`, …); `g3` → `gs`.

#### `RGE-bosonic-dim5-dim7.nb`
- **Notation only:** `HC` → `bar` (`YEHC`, `aLH5HC`, `aLH7HC`, `aLHD1HC`, `aLHD2HC`, `aLHDeHC`, `aLHWHC`). All terms were already in the complex-conjugate index order.
- **Canonical form:** the RGE assignments (`γλ = …`, `γaH = …`, …) are in canonical form. In the lists of divergences, each value is grouped by the source of its terms; every group is in canonical form and preceded by a comment with the source and the suppression, e.g. `(*d5d7: 1/Λ^4*)`, `(*d5d5d6: 1/Λ^4*)`, `(*d5^4: 1/Λ^4*)`, `(*d5d5: 1/Λ^2*)`. Two of the four lists could not be parsed as input before; all four are now valid input.

#### `redundancies-two-fermionic-dim6squared.nb`
- **`WCHud` index order:** 19 terms in `cudH4D` and `cquH3D21`–`cquH3D24` had `WCHud` (or `WCHudbar`) with its two flavour indices swapped, which contracted the u index of C_Hud with a d index. For example, `alphaRdHD2[f1,j1] WCHudbar[j1,f2]` became `alphaRdHD2[f1,j1] WCHudbar[f2,j1]` (previous labels).
- **Notation:** `WCH6` → `WCH` in 9 terms of `cleH5`, `cqdH5` and `cquH5`.

#### `RGEs-two-fermionic-dim6squared.nb`
- **`WCHud` index order:** the same correction in 21 terms of `alphaudH4D` and `alphaquH3D21`–`alphaquH3D24`, which follow from the relations above.
- **Index labels:** 23 terms of `alphauH` had `fl199`, `fl197` instead of the free indices `fl99`, `fl97`.
- **Canonical form:** many terms differed only in the names of summed indices; they now combine, and some pairs cancel (8566 → 4460 terms, with the same values).
- **Display option:** the notebook option `Magnification` was dropped.

#### `divergencies-two-fermionic-dim6squared.nb`
- **Index labels:** `alphauH` (23 terms) and `alphauHbar` (all 42 terms) had `fl199`, `fl197` instead of the free indices `fl99`, `fl97`, so these terms did not depend on the arguments of the key.
- **Duplicate key removed:** `alphaRHDp` appeared twice in `alldivs`. The second entry was the first one without its μ²·C₆² terms, `-(16 WCHbox^2 - 8 WCHbox WCHD - 2 WCHD^2) μ^2/(32 π^2 ϵ)`. With `expr /. alldivs` only the first entry is used, so results obtained in that way are unaffected; any use that keeps the last entry (e.g. an `Association`) lost these terms. The second entry was removed (889 → 888 entries).
- **Key:** `alphaquH3D21bar[f2_, f1_]` is now written `alphaquH3D21bar[f1_, f2_]`, with the same meaning.

### Checks

All checks are in three generations and numerical, with random complex Yukawa matrices and coefficients, unless stated otherwise.

- **Flavour indices:** every term of the seven notebooks passes two checks.
  - *Index types:* each index, joined through Kronecker deltas, connects slots of a single field type (l, e, q, u, d); the slot types of the coefficients are taken from the operator definitions in `basis_2fermions.fr`.
  - *Occurrence:* each free index appears once in a term and each summed index twice.
- **Dimension-eight linear:** all 386 entries of `RGEs-two-fermionic-dim8linear.nb` satisfy RGE = −32π² [div + (relations of `redundancies-two-fermionic-dim8linear.nb`)(div)], at the flavour points (1,2), (3,1), (2,2).
- **Dimension-six squared:** all 159 entries of `RGEs-two-fermionic-dim6squared.nb` satisfy RGE = −2 [div + (relations)(div)] (div = coefficient of 1/ϵ) to second order in the dimension-six coefficients.
- **RGEλ:** the corrected `RGEλ` agrees with an independent computation of the λ running from the bosonic and two-fermion sources, which uses the same divergences but an independent implementation of the reduction of the redundant operators.
- **Higgs-sector dimension-six-squared divergences:** the one-loop four-Higgs divergences at second order in C_H□ and C_HD were recomputed independently (FeynRules, FeynArts, FeynCalc) and matched off shell onto the Green's-basis φ⁴D⁴ and φ⁴D² operators. `alphaRH44`, `alphaRH46`, `alphaRH48`, `alphaRH410`, `alphaRH411`, `alphaRH412` agree with the divergence file, `alphaRH45`, `alphaRH47`, `alphaRH49`, `alphaRH413` vanish, and the μ²·C₆² part of `alphaRHDp` agrees with the (first) entry of the file.
- **Rewriting:** every entry of the rewritten notebooks equals the previous expression (all entries of the dimension-six-squared files, a sample of the others); the number of entries is unchanged except for the removed duplicate.
