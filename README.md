# OEIS A386829, FORMULA 5, revisions 11–12 (2 November 2026): Mathar's recurrence and an algebraic family

**Authors:** Haobo Ma, Wenlin Zhang

We prove the recurrence and D-finiteness conjectured by R. J. Mathar in OEIS A386829, FORMULA 5, revision 11 (2 November 2026), approved as revision 12. Its generating function is (7/sqrt(1-20z)-3)/(4+18z). A two-weight algebraic family proves the displayed recurrence conjectures in A386830 for n>=2 and A386831 for n>=4, and the exponential, reversion and hypergeometric identities in related entries. Coverage distinguishes written proofs, exact polynomial identities, finite coefficient checks and the pinned Lean declaration.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24407268](https://doi.org/10.5281/zenodo.24407268)
- Concept DOI: [https://doi.org/10.5281/zenodo.24407267](https://doi.org/10.5281/zenodo.24407267)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [mathar-a386829-recurrence-dfinite](https://mathesis-omega-research.apps.chrono-ai.fun/papers/mathar-a386829-recurrence-dfinite?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). OEIS A386829, FORMULA 5, revisions 11–12 (2 November 2026): Mathar's recurrence and an algebraic family. Mathesis, version 2. https://doi.org/10.5281/zenodo.24407268

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/074df09ddbbef1843ddb383577bfaa827f753e36/D5/S3/ArithSums/MatharA386829.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/074df09ddbbef1843ddb383577bfaa827f753e36/D5/S3/ArithSums/MatharA386829.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/074df09ddbbef1843ddb383577bfaa827f753e36/D5/S3/ArithSums/MatharA386829.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/074df09ddbbef1843ddb383577bfaa827f753e36/D5/S3/ArithSums/MatharA386829.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
