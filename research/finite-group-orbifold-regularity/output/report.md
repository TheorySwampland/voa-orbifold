# Strong rationality of finite group orbifolds

## Result

**Affirmative by a newly available preprint theorem; the result remains subject to independent review.** Andrew Riesen's *Associated Varieties of Finite-Group Orbifolds*, [arXiv:2611.03611v1](https://arxiv.org/abs/2611.03611v1), submitted November 2, 2026, states the precise proposition of Physics Atlas #32 as Theorem 1.4. It applies to every strongly rational complex VOA and every finite group of VOA automorphisms. The input's October 8, 2026 open-status assessment predates this paper.

This exploration uses Riesen's theorem as a literature result. It does not claim an independently discovered proof or a completed independent verification of the preprint. This matches the entry's direction to prioritize exploration and leave full review to a separately assigned task.

## Deduction

Put \(W=V^G\), \(R_V=V/C_2(V)\), and \(A=R_W\). Strong rationality gives simplicity, CFT type, and finite-dimensional \(R_V\). A finite homogeneous set of lifts of a basis of \(R_V\) strongly generates \(V\): induction on conformal weight reduces every remaining vector to a sum of \((-2)\)-products of lower-weight vectors. A factor equal to the vacuum contributes either zero or a derivative of a lower-weight vector.

The hypotheses for Riesen's Theorems 1.1 and 1.2 are therefore satisfied. A conformal-vector-preserving automorphism commutes with \(L(0)\), so the finite group preserves the required connected nonnegative integer grading. Those theorems supply two facts:

* \(W\) is strongly finitely generated, hence \(A\) is a finitely generated commutative algebra.
* The natural surjection \(p:A\twoheadrightarrow(R_V)^G\) has a nilpotent kernel \(I\).

Here is the elementary algebra step making the finiteness conclusion explicit. Choose positive-weight homogeneous algebra generators \(x_1,\ldots,x_s\) for \(A\). The graded algebra \((R_V)^G\) is finite dimensional, so each \(p(x_i)\) is nilpotent. Choose \(n_i\geq1\) with \(x_i^{n_i}\in I\), and choose \(e\geq1\) with \(I^e=0\). Then \(x_i^{en_i}=0\). Consequently the monomials

\[
x_1^{a_1}\cdots x_s^{a_s},\qquad 0\leq a_i<en_i,
\]

span \(A\), giving \(\dim A\leq\prod_i en_i<\infty\). Thus \(W\) is \(C_2\)-cofinite. Both finite generation and kernel nilpotence are used; a finite-dimensional quotient alone would not suffice.

Now [McRae, Corollary 4.23](https://arxiv.org/abs/1910.13226v2) applies to the original strongly rational \(V\), finite \(G\), and the established \(C_2\)-cofiniteness of \(W\). It yields that \(W\) is strongly rational. Its definition of rationality explicitly covers all \(\mathbb N\)-gradable weak modules, not just ordinary modules. Together with \(C_2\)-cofiniteness this also gives regularity in the convention of Gannon–Riesen §2.2.

## Scope

The deduction covers the original universal quantifiers, including arbitrary nonsolvable groups and nonunitary strongly rational VOAs. It needs no positivity assumption on nonvacuum module weights and no anomaly cancellation. Its conclusion is the stated fixed-point chiral algebra property; it does not assert a holomorphic extension or a completed nonchiral gauging.

The dependency specific to the new work is Riesen's finite-generation and nilpotent-kernel theorem. The key proof input there is Proposition 4.1, a uniform bound on derivatives in a relative \(C_2\)-quotient. The [Poisson route note](../work/poisson-route.md) records the mechanism and the point at which a future independent review should begin. No independent full proof audit was undertaken.

## Source and continuation

Research date: November 15, 2026. The [version-pinned source and provenance](../work/reference/arxiv-2611.03611v1/README.md) preserve the newly located reference separately from the original input. The author's internal TeX filename contains `v2`; the retrieved arXiv version is **v1**. The [literature note](../work/literature-frontier.md) records the submission history and status.

The [category route](../work/category-route.md) and [group route](../work/group-route.md) retain useful alternative reductions. They are no longer missing steps in the deduction above. The source problem should receive a dated status update identifying the November theorem and its preprint status; the original input remains a historical snapshot.

If Owner commissions a separate review, inspect the uniform derivative bound and its use in finite generation and comparison-kernel nilpotence first. Pending that review, the strongest supported conclusion is an affirmative resolution by the cited preprint, with its exact hypotheses matched to the problem.
