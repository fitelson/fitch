# Verification artifacts for "Fitch's Paradox: An Axiomatic Approach"

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20253633.svg)](https://doi.org/10.5281/zenodo.20253633)

Prover9 / Mace4 input files that verify each of the 19 theorems of the paper
*Fitch's Paradox: An Axiomatic Approach* by Shawn Standefer and Branden Fitelson.

## Citation

If you use these artifacts, please cite the archive:

> Standefer, S. & Fitelson, B. (2026). *Verification artifacts for "Fitch's Paradox: An Axiomatic Approach"* (Version 1.0.1) \[Software\]. Zenodo. https://doi.org/10.5281/zenodo.20253633

BibTeX:

```bibtex
@software{standefer_fitelson_fitch_2026,
  author    = {Standefer, Shawn and Fitelson, Branden},
  title     = {Verification artifacts for ``Fitch's Paradox: An Axiomatic Approach''},
  year      = {2026},
  version   = {1.0.1},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.20253633},
  url       = {https://doi.org/10.5281/zenodo.20253633}
}
```

## Contents

- `theorem_NN_verify.in` — one input file per theorem. The number `NN` matches
  the theorem number in the paper. Positive results (proofs of derivability)
  are verified with **Prover9** in hint-guided binary-resolution mode, replaying
  proofs originally found by Vampire. Negative results (countermodels showing
  non-derivability) are verified with **Mace4** by hard-coding the matrix from
  the paper and asserting the negated conjecture.
- `LADR-2009-11A/` — full source of the final official release of William
  McCune's LADR distribution, which provides the `prover9` and `mace4`
  executables used to run the input files.

## Theorem / file map

| File | Theorem | Tool | Kind |
|------|---------|------|------|
| `theorem_01_verify.in` | Theorem 1  | Mace4   | Countermodel: **RM** + (N1)–(N8) + (K1)–(K10) does not prove (FP1) `A → KA` |
| `theorem_02_verify.in` | Theorem 2  | Mace4   | Countermodel: **R** + (R6) + (N1)–(N8) + (K1)–(K10) does not prove (FP1) |
| `theorem_03_verify.in` | Theorem 3  | Mace4   | Countermodel: **B** + (R1),(R2),(R4)–(R6) + (N1)–(N8) + (K1)–(K10) does not prove (FP1) |
| `theorem_04_verify.in` | Theorem 4  | Prover9 | Proof: **RM3** + (N1)–(N8) + (K1)–(K10) proves (FP1) |
| `theorem_05_verify.in` | Theorem 5  | Prover9 | Proof: any logic with (F1)–(F10) proves (FP2) `¬A ∨ KA` |
| `theorem_06_verify.in` | Theorem 6  | Mace4   | Countermodel: **RM** + (K1)–(K8),(K10) + (N2)–(N8) does not prove (FP2) |
| `theorem_07_verify.in` | Theorem 7  | Prover9 | Proof: **B** + (N2)–(N8) + (K1)–(K10) proves (FP2) |
| `theorem_08_verify.in` | Theorem 8  | Mace4   | Countermodel: **RW** + `A→(B→A)` + (N1)–(N8) + (K1)–(K8),(K10) does not prove (FP2) |
| `theorem_08b_verify.in`| Theorem 8b | Mace4   | Countermodel for the same logic showing it also does not prove (FP1), (FP3), or (FP4) |
| `theorem_9_verify.in`  | Theorem 9  | Prover9 | Proof: **RM3** + congruentiality rule for K + (K1)–(K5),(K7),(K9),(K10) + (N1)–(N8) + `A→⊤` + `⊥→A` proves (FP2) |
| `theorem_10_verify.in` | Theorem 10 | Prover9 | Proof: any logic containing the Łₙ-style axioms of Table 5 proves (FP1) |
| `theorem_11_verify.in` | Theorem 11 | Prover9 | Proof: same setting extended to also prove (FP2) |
| `theorem_12_verify.in` | Theorem 12 | Mace4   | Countermodel: **Łₙ** + (N1)–(N8) + (K1)–(K4),(K6)–(K8),(K10) does not prove (FP1) |
| `theorem_13_verify.in` | Theorem 13 | Mace4   | Countermodel: **Łₙ** + (N1)–(N8) + (K1)–(K2),(K4)–(K8),(K10) does not prove (FP1) |
| `theorem_14_verify.in` | Theorem 14 | Prover9 | Proof: in extensions of **Łₙ** with (K1), absence of (FP1) implies absence of (FP2) |
| `theorem_15_verify.in` | Theorem 15 | Mace4   | Countermodel: **HYPE** + (N1)–(N8) + (K1)–(K8),(K10) does not prove (FP1)–(FP4) |
| `theorem_16_verify.in` | Theorem 16 | Mace4   | Countermodel: positive **B** + (Int1)–(Int3),(Int5) + (N1)–(N8) + (K1)–(K2),(K4)–(K8),(K10) does not prove (FP4) |
| `theorem_17_verify.in` | Theorem 17 | Mace4   | Countermodel: **B** + (Int2)–(Int5) + (N1)–(N8) + (K1)–(K10) + `□¬K(A∧¬KA)` does not prove (FP4) |
| `theorem_18_verify.in` | Theorem 18 | Mace4   | Countermodel: **B** + (Int4)–(Int5) + (N1)–(N8) + (K1)–(K10) + `A→(B→B)` + `□¬K(A∧¬KA)` does not prove (FP4) |

(FP1) = `A → KA`, (FP2) = `¬A ∨ KA`, (FP3) = `A → ¬¬KA`, (FP4) = `¬KA → ¬A`.

## TPTP-style function-symbol notation

Used throughout the `.in` files. Implication and disjunction are primitive;
the K operator is a function symbol on formulas.

| Connective | Symbol |
|------------|--------|
| `A → B`    | `i(A, B)` |
| `A ∨ B`    | `o(A, B)` |
| `A ∧ B`    | `a(A, B)` |
| `¬A`       | `n(A)` |
| `□A`       | `b(A)` |
| `KA`       | `k(A)` |

The predicate `thm(X)` asserts that `X` is a theorem. Object-level
quantification does not appear; rules and axioms are universally quantified
over schematic variables at the meta-level.

## Building the tools

```sh
cd LADR-2009-11A
make all
```

This produces `bin/prover9`, `bin/mace4`, and related binaries.

## Running a verification

```sh
# Positive results (proofs)
prover9 < theorem_05_verify.in

# Negative results (countermodels)
mace4 < theorem_01_verify.in
```

Each file exits successfully when the tool confirms the expected status (a
proof found, or a model found). Positive-result files include the Vampire
proof as Prover9 hints; the run is fast and deterministic.

## Software used

- **Prover9** and **Mace4**, by William McCune, from the LADR-2009-11A
  distribution (included).
- Proofs in the positive cases were originally found by **Vampire** and
  translated to Prover9 hint format. Vampire itself is not included; only
  the translated Prover9 input is needed to replay the proofs.

## License

GNU General Public License v2 (matching the bundled LADR distribution).
See `LICENSE` for the full text.
