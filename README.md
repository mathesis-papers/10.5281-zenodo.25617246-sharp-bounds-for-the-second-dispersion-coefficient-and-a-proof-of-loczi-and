# Sharp bounds for the second dispersion coefficient and a proof of Lóczi and Ketcheson's conjecture

**Authors:** Haobo Ma, Wenlin Zhang

We prove Lóczi and Ketcheson's Conjecture 11.14 (arXiv:2612.25594v1, §11.4, p. 41) for positive periodic media with bounded coefficients and reciprocals by comparing monotone arcs of a potential with pairs of parabolas. The second acoustic dispersion coefficient is at most two fifths of the square of the first, with equality exactly when the impedance is constant almost everywhere. We find the sharp multiplier when the normalized string density lies almost everywhere between prescribed bounds d and M with 0 < d < 1 < M < ∞. At each impedance contrast greater than one, two layers of equal travel time maximize the ratio of the second coefficient to the square of the first.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25617247](https://doi.org/10.5281/zenodo.25617247)
- Concept DOI: [https://doi.org/10.5281/zenodo.25617246](https://doi.org/10.5281/zenodo.25617246)
- License: CC-BY-4.0
- Version: 3
- Mathesis record: [loczi-ketcheson-2026-periodic-dispersion-coefficient](https://mathesis-omega-research.apps.chrono-ai.fun/papers/loczi-ketcheson-2026-periodic-dispersion-coefficient?version=3)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Sharp bounds for the second dispersion coefficient and a proof of Lóczi and Ketcheson's conjecture. Mathesis, version 3. https://doi.org/10.5281/zenodo.25617247

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/a2bb2420d8bbe4f766598a2038ace2fb5753ac3d/D5/S3/Analysis/LocziPeriodicDispersion.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/a2bb2420d8bbe4f766598a2038ace2fb5753ac3d/D5/S3/Analysis/LocziPeriodicDispersion.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/a2bb2420d8bbe4f766598a2038ace2fb5753ac3d/D5/S3/Analysis/LocziPeriodicDispersion.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
