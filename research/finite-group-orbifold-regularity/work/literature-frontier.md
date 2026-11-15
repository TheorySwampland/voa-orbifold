# Literature frontier

Research date: 2026-11-15. Scope: primary-source update beyond the supplied 2026-10-08 baseline, without a full independent proof audit.

## Finding

Andrew Riesen’s [*Associated Varieties of Finite-Group Orbifolds*, arXiv:2611.03611v1](https://arxiv.org/abs/2611.03611v1), submitted 2026-11-02, explicitly states the universal strong-rationality result as Theorem 1.4. Its hypotheses match the task. This replaces the supplied open-status baseline with a recent claimed affirmative resolution, subject to review.

The [author source](reference/arxiv-2611.03611v1/source/avo_arxiv_version_v2.tex) gives the dependency chain:

| Location | Result used |
| --- | --- |
| Theorem 1.1 | The comparison of orbifold and ambient Poisson algebras has nilpotent kernel. |
| Theorem 1.2 | Strong finite generation passes to the orbifold. |
| Corollary 7.1 | Together these imply finite-dimensionality of the orbifold’s Poisson algebra when the ambient one is finite-dimensional. |
| Theorem 1.4; §7.2 | McRae’s conditional result then gives strong rationality. |

The first two results assume a simple, strongly finitely generated, connected nonnegatively graded complex vertex algebra and a finite grading-preserving action. A strongly rational VOA satisfies these hypotheses. No solvability, unitarity, or anomaly condition is introduced. The proof’s central new ingredient is a uniform derivative bound in a relative quotient (Proposition 4.1).

## Provenance

The [arXiv record](https://arxiv.org/abs/2611.03611v1) has one version, submitted 2026-11-02 18:47:14 UTC; it lists 24 pages and no journal reference. The source was downloaded successfully. Its internal filename includes `v2`, but the download identifier is version 1; see the [checksum record](reference/arxiv-2611.03611v1/README.md).

The [Hexagon record](https://hexagonmath.org/2610.00636v3) lists an initial deposit on October 29, a second version on October 30, and current version 3 on November 2. The earlier version’s provenance said some technical details were still being reviewed. The current record instead labels author understanding as covering all parts. Neither that label nor arXiv hosting establishes independent mathematical verification. Version 3 is the relevant Hexagon state; the initial search snippet’s older title and earlier caveat should not be substituted for it.

Targeted searches for the arXiv identifier with correction, error, withdrawal, and publication terms located no primary correction or withdrawal notice. This is limited search evidence, not proof that no such concern exists.

## Adjacent direction

[Yuhan Gu and Jiancai Sun, *C₂-Cofiniteness of Permutation Orbifolds I: Relative C₁ Descent*, arXiv:2611.06201v1](https://arxiv.org/abs/2611.06201v1), submitted 2026-11-04, offers a different mechanism. Its abstract gives a relative cofiniteness criterion and reduces permutation actions to a Virasoro relation depending on central charge and tensor degree. It announces an unrestricted-central-charge family of nonsolvable permutation examples. This is useful backup exploration, but the abstract does not assert the universal result and its full proof was not inspected in this pass.

## Search record

Primary-source searches used `VOA finite group orbifold conjecture C2 cofiniteness 2026 proof`, `orbifold C2-cofiniteness finite 2026`, `orbifold conjecture vertex algebra 2025 2026`, and the Riesen title and identifier. Only the primary arXiv and author-contributed Hexagon records above support the conclusions. No inaccessible source is being treated as read.

The task’s proposition is directly covered by the new theorem statement. The remaining review obligation is mathematical scrutiny of its new argument, especially Proposition 4.1; this literature pass establishes applicability and provenance, not an independent reproof.
