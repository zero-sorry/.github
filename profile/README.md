# zero-sorry

Independent mathematical research by **David Robinson**. Proofs and reproducible computations, with selected results formalized in Lean.

[ORCID](https://orcid.org/0009-0007-5405-8960) · [zerosorry.org](https://zerosorry.org) · [@zerosorryorg](https://x.com/zerosorryorg) · `zerosorry@proton.me`

To report a counterexample, related work, or a reproduction problem, open an issue in the paper's repository. Please include the version, relevant claim, and a small example or the command you ran.

---

## Verification

Each paper states how every result was checked:

- **Machine-checked:** formalized in Lean 4 (standard axioms only, no `sorry`) and replayed with `leanchecker`.
- **Computational:** finite cases checked by independent implementations (for example C++17 and Python) or exact rational arithmetic.
- **Written proof:** conventional mathematical argument, with conditional steps and open problems labeled alongside the results.

Each repository includes verification scripts, `SHA256SUMS`, `CITATION.cff`, and an AI-assistance disclosure.

## Released Papers

| Paper | Verification | Main Result | Links |
|---|---|---|---|
| [**One clock instead of many**](https://github.com/zero-sorry/one-clock) | `LEAN 4 · 0 SORRY CORE + EXACT Q` | For finitely many non-explosive sequences of mutually independent exponential waiting times, with an infinite last wait on finite sequences, a random merge keeps every rate and reproduces the joint law of the completed steps at the sum of the observation times. | [PDF](https://zerosorry.org/papers/one-clock.pdf) · [Paper](https://github.com/zero-sorry/one-clock/blob/main/PAPER.md) · [DOI](https://doi.org/10.5281/zenodo.25817689) · [Repo](https://github.com/zero-sorry/one-clock) |
| [**Convex-Hull Dual Frame for Laplacian Eigenvalue Sums**](https://github.com/zero-sorry/directed-grone-merris) | `LEAN 4 · 0 SORRY + DUAL VERIFIED` | One-line Grone-Merris-Bai, three-line Brouwer's Laplacian inequality without split graphs, and weighted, signed, directed extensions for all n and k via a convex-hull dual frame; 0-sorry Lean 4 core + exact C++17/Python suite. | [PDF](https://zerosorry.org/papers/directed-grone-merris.pdf) · [Note PDF](https://zerosorry.org/papers/directed-grone-merris-note.pdf) · [Paper](https://github.com/zero-sorry/directed-grone-merris/blob/main/PAPER.md) · [DOI](https://doi.org/10.5281/zenodo.25376963) · [Repo](https://github.com/zero-sorry/directed-grone-merris) |
| [**Mixed-Width Minimally Unsatisfiable Formulas (Three Switches)**](https://github.com/zero-sorry/three-switches) | `LEAN 4 · 0 SORRY + DUAL VERIFIED` | First-crossing thresholds (k* = 10), fixed-budget slope 2 & stabilization, and dense interpolation; core bounds/constructions in Lean 4 v4.37.0 (510 decls, 0 sorry), k=7..9 dual C++/Python + independent SAT, arXiv-ready LaTeX source. | [PDF](https://zerosorry.org/papers/three-switches.pdf) · [Paper](https://github.com/zero-sorry/three-switches/blob/main/PAPER.md) · [DOI](https://doi.org/10.5281/zenodo.25362834) · [Repo](https://github.com/zero-sorry/three-switches) |

---

*License:* Manuscripts are released under **CC BY 4.0**; Lean 4 formalizations and verification code are released under the **MIT License**.
