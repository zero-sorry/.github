# zero-sorry

Independent mathematical research by **David Robinson**. Proofs and reproducible computations, with selected results formalized in Lean.

[ORCID](https://orcid.org/0009-0007-5405-8960) · [zerosorry.org](https://zerosorry.org) · [@zerosorryorg](https://x.com/zerosorryorg) · `zerosorry@proton.me`

To report a counterexample, related work, or a reproduction problem, open an issue in the paper's repository. Please include the version, relevant claim, and a small example or the command you ran.

---

## Our Verification Standard

Every paper released under **`zero-sorry`** carries an explicit, fail-closed verification boundary up front:

1. **Exact Claim-to-Artifact Separation:** Every theorem is classified explicitly as **Machine-Checked (Lean 4, standard axioms only, `0 sorry`, fresh `leanchecker` replay)**, **Dual-Verified Computational (independent C++17 / Python or exact rational $\mathbb{Q}$-arithmetic)**, **Written Analytic**, or **Open Problem**.
2. **Zero Silent Gaps:** Conditional helpers and unformalized analytic steps are labeled explicitly alongside what *is* formalized.
3. **One-Command Independent Reproduction:** Every repository ships self-contained verification scripts, pinned `SHA256SUMS`, `CITATION.cff`, and honest AI-assistance & attribution disclosures.

## Released Papers

| Paper | Verification Tier | Main Result | Links |
|---|---|---|---|
| [**Convex-Hull Dual Frame for Laplacian Eigenvalue Sums**](https://github.com/zero-sorry/directed-grone-merris) | `LEAN 4 · 0 SORRY + DUAL VERIFIED` | One-line Grone-Merris-Bai, three-line Brouwer's Laplacian inequality without split graphs, and weighted, signed, directed extensions for all n and k via a convex-hull dual frame; 0-sorry Lean 4 core + exact C++17/Python suite. | [Paper](https://github.com/zero-sorry/directed-grone-merris/blob/main/PAPER.md) · [Verify](https://github.com/zero-sorry/directed-grone-merris/blob/main/README.md) |
| [**Mixed-Width Minimally Unsatisfiable Formulas (Three Switches)**](https://github.com/zero-sorry/three-switches) | `LEAN 4 · 0 SORRY + DUAL VERIFIED` | First-crossing thresholds (k* = 10), fixed-budget slope 2 & stabilization, and dense interpolation; core bounds/constructions in Lean 4 v4.37.0 (510 decls, 0 sorry), k=7..9 dual C++/Python + independent SAT, arXiv-ready LaTeX source. | [Paper](https://github.com/zero-sorry/three-switches/blob/main/PAPER.md) · [Verify](https://github.com/zero-sorry/three-switches/blob/main/README.md) |

---

*License:* Manuscripts are released under **CC BY 4.0**; Lean 4 formalizations and verification code are released under the **MIT License**.
