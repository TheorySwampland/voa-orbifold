# Group reduction and transfer

Date: 2026-11-15. This note records deductions from the input baseline and one newly located reference. It does not assert a new proof of the universal orbifold conjecture. During this route, the main research thread located Riesen's [arXiv:2611.03611v1](https://arxiv.org/abs/2611.03611v1), whose Theorem 1.4 reportedly addresses the full target; its applicability is handled by the main synthesis. Accordingly, the missing steps below describe the earlier approaches, not a current open-status verdict.

## Normal subgroup reduction

Let \(P(G)\) mean that every action of the finite group \(G\) on every strongly rational VOA has strongly rational fixed points. Allowing actions with kernel does not change the universal target, since one may replace a group by its image.

If \(N\triangleleft G\), and both \(P(N)\) and \(P(G/N)\) hold, then \(P(G)\) holds. Indeed, \(W=V^N\) is strongly rational by \(P(N)\), the quotient acts on \(W\), and

\[
(V^N)^{G/N}=V^G.
\]

Thus proving the assertion for every finite nonabelian simple group, together with the known cyclic prime-order case, would prove it for every finite group by induction on group order. Conversely, a counterexample with globally minimal group order would have a nonabelian simple group: a proper nontrivial normal subgroup contradicts the preceding argument, and a simple abelian group is cyclic of prime order and covered by the baseline.

This is a reduction across all strongly rational VOAs. It does not reduce arbitrary actions of a simple group to one benchmark action. In particular, the rank-one icosahedral example alone cannot settle all \(A_5\) actions. It also does not imply that the group in a minimal counterexample must have all proper subgroups solvable.

## Subgroup transfer

There is a useful direction in which \(C_2\)-cofiniteness transfers. Suppose \(V\) is simple of CFT type, \(G\) is finite, \(H\leq G\), and \(A=V^G\) is \(C_2\)-cofinite. Then \(B=V^H\) is \(C_2\)-cofinite.

The quantum Galois decomposition, recorded in [McRae's supplied source](../input/arxiv-1910.13226v2/source/main.tex) at equation `SW-duality`, gives

\[
V=\bigoplus_{\lambda\in\widehat G}M_\lambda\otimes V_\lambda,
\qquad
B=\bigoplus_{\lambda\in\widehat G}M_\lambda^H\otimes V_\lambda,
\]

where each \(V_\lambda\) is a simple \(A\)-module. There are finitely many summands, each with finite multiplicity. Module \(C_2\)-cofiniteness for finitely generated modules over a nonnegatively graded \(C_2\)-cofinite VOA is stated and proved in [Carnahan–Miyamoto's supplied source](../input/arxiv-1603.05645v4/source/main.tex), Lemma `lem:modules-are-c2`. Consequently \(B/C_2^A(B)\) is finite dimensional. Since

\[
C_2^A(B)=\operatorname{span}\{a_{(-2)}b:a\in A,b\in B\}\subseteq C_2(B),
\]

the required quotient of \(B\) is finite dimensional too.

The direction matters: knowing \(V^H\) for a solvable subgroup \(H\) does not establish \(V^G\). It goes from fixed points of a larger group to fixed points of a smaller group on the same VOA.

## Intersection defect

For subgroups \(H,K\leq\operatorname{Aut}(V)\), one always has

\[
V^{\langle H,K\rangle}=V^H\cap V^K.
\]

Here is an exact formulation of what a group-generation argument must control. Let \(A,B\subseteq V\) be conformal subVOAs and \(C=A\cap B\). The linear map

\[
C/C_2(C)\longrightarrow A/C_2(A)\oplus B/C_2(B),
\qquad [c]\longmapsto([c],[c]),
\]

is well defined, with kernel

\[
D(A,B)=\frac{C_2(A)\cap C_2(B)}{C_2(A\cap B)}.
\]

The numerator already lies in \(C\). If \(A\) and \(B\) are \(C_2\)-cofinite, the target is finite dimensional, so \(C\) is \(C_2\)-cofinite **if and only if** \(D(A,B)\) is finite dimensional. In that case

\[
\dim R_C\leq\dim D(A,B)+\dim R_A+\dim R_B.
\]

This is a direct linear-algebra deduction, not an assumed intersection theorem. Cyclic generation supplies the two finite target quotients but does not bound this defect. Normal subgroup induction avoids the intersection question because it realizes the next algebra as fixed points of an actual quotient action.

## New relative criterion

Gu–Sun's [arXiv:2611.06201v1](https://arxiv.org/html/2611.06201v1), submitted 4 November 2026, is later than the input's October baseline. Theorem 1.1.1 states that, for \(C_2\)-cofinite \(V\) of CFT type and finite \(G\), setting \(U=V^G\), the condition

\[
\dim V/C_1^U(V)<\infty,
\qquad
C_1^U(V)=\operatorname{span}\{u_{(-1)}v:u\in U_{>0},v\in V\},
\]

implies \(C_2\)-cofiniteness of \(U\). The definition does not add \(L(-1)V\). Corollary 1.1.3 covers permutation subgroups in tensor degrees at most five, without restricting the central charge. These statements were read from the primary source; their proofs and exact calculation were not independently reviewed.

For the present simple-VOA setting, the converse relative condition follows from the preceding quantum Galois decomposition and module \(C_2\)-cofiniteness: \(V\) is a finite sum of simple \(U\)-modules, and \(C_2^U(V)\subseteq C_1^U(V)\) by \(u_{(-2)}v=(L(-1)u)_{(-1)}v\), with the vacuum contribution zero. Thus the criterion supplies an equivalent finiteness target, not automatic finiteness from group theory.

## Discarded shortcut

An embedding of a finite group in a symmetric group does not identify its arbitrary VOA action with a permutation action on a tensor power. Even the insertion sum \(\eta(v)=\sum_i v^{(i)}\) is not a VOA homomorphism: \(\eta(\mathbf1)=n\mathbf1\). Rescaling to preserve the vacuum does not repair the Virasoro products. For \(c\neq0\), the total conformal vector has central charge \(nc\), whereas a conformal embedding of the original VOA would preserve \(c\). The permutation result therefore needs a separate transfer construction before it can address arbitrary actions.

The older apparent full resolution [arXiv:1812.00570](https://arxiv.org/abs/1812.00570) was explicitly withdrawn in 2019 because of a serious gap. It is not used here.
