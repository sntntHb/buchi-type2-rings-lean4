# Type 2 Rings and Intersections for Büchi's Problem (Pasten–Pheidas–Vidaux 2010) in Lean 4

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR_%234833-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4833)
[![Verify Lean 4](https://github.com/sntntHb/buchi-type2-rings-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/buchi-type2-rings-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25076051.svg)](https://doi.org/10.5281/zenodo.25076051)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) complete resolution of **two open problems** from Hector Pasten, Thanases Pheidas, and Xavier Vidaux, *A survey on Büchi's problem: new presentations and open problems* (*Zapiski Nauchnykh Seminarov POMI* 377, 2010, pp. 111–140; *J. Math. Sci.* 171(6), pp. 765–781; `FORM-20276`):

1. **Section 13, Problem 6 (`BuchiType2.section_13_problem_6`):** Constructs a characteristic $0$ commutative unital ring of **Type 2** (where $\mathbf B^2(R)$ has a negative answer, yet no infinite non-trivial Büchi sequence exists):

$$
R = \prod_{p \ge 3\text{ prime}} \mathbb Z/p^2\mathbb Z.
$$

   For every odd prime $p$, every $p$-term (hence every infinite) Büchi sequence in $\mathbb Z/p^2\mathbb Z$ is trivial, whereas $x_n = n + p(2n)^{-1} \bmod p^2$ ($1 \le n \le p - 1$) satisfies $x_n^2 \equiv n^2 + p \pmod{p^2}$ and yields non-trivial $M$-term Büchi sequences for every $M \ge 2$ via Euclid's theorem on infinitely many odd primes.

2. **Open Problem 5.1 (2) (`BuchiType2.open_problem_5_1_part_2`):** Proves affirmatively that there exist characteristic $0$ rings $A, B$ of **Type 1** (admitting infinite non-trivial Büchi sequences) whose intersection $A \cap B$ is of **Type 2**, realized inside

$$
C = R \times (\mathbb Z/4\mathbb Z) \times (\mathbb Z/2\mathbb Z) \times (\mathbb Z/2\mathbb Z)
$$

   by $A = \{(r, z, u, z \bmod 2)\}$ and $B = \{(r, z, z \bmod 2, v)\}$, with $A \cap B \cong R \times (\mathbb Z/4\mathbb Z)$.

## Files

- [`BuchiType2.lean`](BuchiType2.lean) — 1,692-line standalone pure Lean 4 (`Init`-only) formalization (both main theorems audited to `[propext, Classical.choice, Quot.sound]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier checking exhaustive triviality in $\mathbb Z/p^2\mathbb Z$ ($p \in \{3,5,7,11\}$), explicit $(p-1)$-term non-trivial sequences for all 14 odd primes $3 \le p \le 47$, exhaustive triviality in $\mathbb Z/4\mathbb Z$, and subring closure/witnesses.
- [`REPORT.md`](REPORT.md) — full literature audit through Dec 2026, proofs, and axiom audit.

## Verification

```bash
lean BuchiType2.lean
python3 verify_all.py
```
