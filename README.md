# Rectangular Catalan Operator Conjectures (Questions 3, 4, and 9 for $n = 3$) in Lean 4 (`arXiv:1603.04476`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4807](https://img.shields.io/badge/unsolved--science-PR_%234807-brightgreen)](https://github.com/Okidoki9903/unsolved-science/pull/4807)
[![Verify Lean 4](https://github.com/sntntHb/rectangular-catalan-n3-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/rectangular-catalan-n3-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25076095.svg)](https://doi.org/10.5281/zenodo.25076095)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) first-principles resolution of **three still-open conjectures** from François Bergeron, *Open Questions for Operators Related to Rectangular Catalan Combinatorics* (`arXiv:1603.04476`, *Journal of Combinatorics* 8(4), 2017, pp. 673–703; `FORM-21767`) for the entire infinite rectangular family $n = 3$, all $m \geq 1$ (including all non-coprime $m = 3k$ and both $e_{m,3}$ and $(-qt)^{1-\gcd(m,3)} h_{m,3}$).

## Main Results

On the degree-3 symmetric function ring $\Lambda_3$ over $\mathbb{Z}[q,t]$, the integral Bergeron–Garsia operator $\nabla_3$ preserves the 2-dimensional subspace $\mathrm{span}\{S_3, \tilde H_{111}\}$, where $S_3 := s_{21} + t s_{111}$, with nonnegative upper-triangular action

$$
\nabla_3(\tilde{H}_{111}) = t^3 \tilde{H}_{111}, \qquad \nabla_3(S_3) = qt\, S_3 + t\, \tilde{H}_{111}.
$$

Because both generators are simultaneously Schur-positive in $\mathbb{N}[q,t]$ and $e$-positive in $\mathbb{N}[q,r]$ after the binomial substitution $t = 1 + r$, this yields exact closed forms for all $k \geq 0$ and resolves all six inequalities of Questions 3, 4, and 9 for $n = 3$:

1. **Question 3 (Eq. 3.1 & 3.4 — `question3_eq31_n3`, `question3_eq34_n3`):** For all $m \geq 2$, $q^{\alpha(m,3)} e_{m-1,3} \preceq_s e_{m,3}$ and $q^{\beta(m,3)} e_{m-1,3} \preceq_s (-qt)^{1-d} h_{m,3}$.
2. **Question 4 (Eq. 3.2 & 3.5 — `question4_eq32_n3`, `question4_eq35_n3`):** For all $m \geq 1$, $q^{\alpha'(m,3)} \overline{e_{m,2}} \preceq_s \overline{e_{m,3}}$ and $q^{\beta'(m,3)} \overline{e_{m,2}} \preceq_s (-qt)^{1-d} \overline{h_{m,3}}$.
3. **Question 9 (Eq. 4.10 & 4.11 — `question9_eq410_n3`, `question9_eq411_n3`):** For all $m \geq 2$, $q^{\alpha(m,3)} e_{m-1,3}(q,1+r) \leq_e e_{m,3}(q,1+r)$ and $q^{\beta(m,3)} e_{m-1,3}(q,1+r) \leq_e (-q(1+r))^{1-d} h_{m,3}(q,1+r)$.
4. **First-Principles Operator Verification (`nabla3_H3_3`, `nabla3_H3_21`, `nabla3_H3_111`, `nabla3_h3`, `nabla3Pow_S3`):** Direct matrix verification of all modified Macdonald eigenvectors, $\nabla_3(h_3) = (qt)^2 e_{2,3}$, and the exact $k$-fold power formula.

## Files

- [`RectangularCatalanN3.lean`](RectangularCatalanN3.lean) — 2,116-line standalone pure Lean 4 (`Init`-only) formalization (all main theorems audited to `[propext, Classical.choice, Quot.sound]` / `[propext, Quot.sound]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier independently computing $Q_{m,3}(1)$ from the Elliptic Hall Algebra operator $\mathbf{D}_0$ and checking all identities and inequalities for $m = 1 \dots 30$.
- [`REPORT.md`](REPORT.md) — full literature audit (through Dec 2026), proof overview, and remaining open directions for $n \geq 4$.

## Verification

```bash
lean RectangularCatalanN3.lean
python3 verify_all.py
```
