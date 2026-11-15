# Categorical route

Research date: 2026-11-15. This note records the applicability of the categorical rationality theorem and two useful alternative formulations. It does not independently audit the new general orbifold proof.

## Current conclusion

The October input baseline has been overtaken by Andrew Riesen's November 2 preprint, [*Associated Varieties of Finite-Group Orbifolds*, arXiv:2611.03611v1](https://arxiv.org/abs/2611.03611v1). Its Theorem 1.4 states exactly the proposition in the research problem: every finite-group fixed-point VOA of a strongly rational VOA is strongly rational. Its Theorems 1.1 and 1.2 supply the formerly missing input: nilpotence of the comparison kernel and finite strong generation of the orbifold. The conclusion below relies on this new preprint; its proof remains subject to independent review.

## McRae's applicability

Put $U=V^G$. The supplied source [McRae, arXiv:1910.13226v2](../input/arxiv-1910.13226v2/source/main.tex), subsection “Application to orbifold rationality,” states the relevant result as Corollary 4.23, with source label `cor:OrbRat`:

\[
V\text{ strongly rational},\quad G\text{ finite},\quad U\text{ is }C_2\text{-cofinite}
\quad\Longrightarrow\quad
U\text{ strongly rational}.
\]

The definition used immediately before the theorem matches the problem's five conditions. Its rationality convention covers $\mathbb N$-gradable weak modules, whose homogeneous pieces need not be finite-dimensional. Thus the corollary is stronger than a claim merely about ordinary modules; there is no convention mismatch at the final step.

The structural hypotheses also match without additions:

* $U$ has CFT type because its grading and vacuum are inherited from $V$.
* Simplicity of $U$ follows from the finite-group fixed-point simplicity theorem used in McRae's proof.
* The normalized nondegenerate invariant form on $V$ restricts to a nonzero invariant form on $U$. Its radical is an ideal, so simplicity makes the restriction nondegenerate. Hence $U$ is self-contragredient.
* No solvability, unitarity, or triviality of an orbifold anomaly occurs among the corollary's assumptions.

The categorical mechanism is explicit. Once $U$ is $C_2$-cofinite and of CFT type, its grading-restricted generalized module category has the requisite HLZ vertex tensor structure. McRae's preceding semisimplicity theorem then applies. Induction $M\mapsto V\boxtimes_U M$ lands in direct sums of twisted $V$-modules; the twisted categories are semisimple because each individual automorphism generates a cyclic group, whose fixed points are already strongly rational. The Reynolds retraction $V\to U$ descends splittings from induced modules back to $U$-modules. Finally, the $C_2$-cofinite hypothesis permits passage from this grading-restricted semisimplicity to the stated weak-module rationality convention.

The new general $C_2$-cofiniteness theorem therefore closes the categorical argument at its actual entrance hypothesis. It does not require constructing an orbifold fusion category while presupposing its desired finiteness.

## Earlier obstruction

Before the new descent theorem, having finitely many well-understood twisted sectors was insufficient by itself. McRae's equivariantization theorem starts with an abelian category of $U$-modules that contains $V$ and already admits the necessary vertex tensor structure. It then identifies that category with the equivariantization of its induced twisted-module category. Starting with a small category of known sectors does not prove that every $U$-module lies in it, or that all weak modules have the needed grading restrictions. These are coverage and existence questions, not failures of Maschke's theorem.

An analytic conformal-net argument would likewise require additional hypotheses and a bridge back to algebraic $C_2$-cofiniteness. The problem permits nonunitary VOAs, so a unitary-net construction cannot by itself cover its quantifier. The algebraic descent result avoids this mismatch.

## Relative $C_1$ side route

The independently located [Gu–Sun preprint, arXiv:2611.06201v1](https://arxiv.org/html/2611.06201v1), submitted November 4, gives a useful alternative criterion. Theorem 1.1.1 assumes $V$ is a $C_2$-cofinite CFT-type VOA and $G$ is finite; then

\[
\dim V/C_1^U(V)<\infty
\quad\Longrightarrow\quad U\text{ is }C_2\text{-cofinite},
\qquad
C_1^U(V)=\operatorname{span}\{u_{-1}v:u\in U_{>0},\ v\in V\}.
\]

The definition explicitly does **not** add $L(-1)V$. Its Corollary 1.1.3 treats permutation actions of every subgroup of $S_j$, $j\leq5$, on $V^{\otimes j}$ for simple self-contragredient $C_2$-cofinite CFT-type $V$. This supplies a distinct constructive route and nonsolvable benchmark, although the present general resolution can proceed directly through Riesen and McRae.

## Why categorical cocompletion alone was insufficient

[Huang, arXiv:2509.20737v1](https://arxiv.org/html/2509.20737v1), constructs a vertex tensor structure on the $C_1$-cofinite grading-restricted generalized module category without requiring closure under contragredients. The category need not be known to be abelian. [McRae–Negron, arXiv:2606.07987v1, Theorem 6.10](https://arxiv.org/html/2606.07987v1), extend this structure to the category of generalized modules that are unions of $C_1$-cofinite submodules, without assuming the original category is abelian. These results provide tensor constructions, but membership of the extension $V$ still requires an argument.

The following elementary observation makes that requirement precise in the finite-group setting.

**Lemma.** Let $V$ be simple and $G$ finite, and set $U=V^G$. Then $V$ belongs to the category of unions of $C_1$-cofinite $U$-submodules if and only if $V$ itself is $C_1$-cofinite as a $U$-module.

**Proof.** Quantum Galois decomposition, as recalled in the supplied McRae source immediately before its main VOA theorem, gives

\[
V\cong\bigoplus_{\chi\in\operatorname{Irr}(G)} M_\chi\otimes V_\chi,
\]

where $M_\chi$ is finite-dimensional and $V_\chi$ is an irreducible $U$-module. The sum is finite, so choosing a nonzero generating vector in each irreducible copy shows that $V$ is finitely generated over $U$. If $V$ is a union of $C_1$-cofinite submodules, finitely many such submodules contain a finite generating set. Their sum is $C_1$-cofinite: it is a quotient of their finite direct sum, and the $C_1$-quotient functor sends a surjection to a surjection. That sum is all of $V$. The converse is immediate. $\square$

Thus enlargement by such unions does not weaken the relative $C_1$-cofiniteness requirement for this particular extension. This explains why the new tensor-category existence results alone did not automatically finish the old orbifold argument. The lemma is a direct derivation recorded here, not a claim of novelty.

## Scope of the result

Accepting the new preprint, the research proposition follows with its original universal quantifiers and without a change of hypotheses. The categorical conclusion is strong rationality of the fixed-point chiral VOA. No assertion about an anomaly-free holomorphic extension or a completed nonchiral orbifold CFT is required or obtained here.
