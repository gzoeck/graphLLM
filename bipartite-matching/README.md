# F.02 · Deterministic parallel bipartite matching

[Bipartite matching from the lowest set bit](matching-by-parity-self-contained.tex) · [Proof, pp. 1–3](matching-by-parity-self-contained.pdf)

**A self-contained, three-page proof that bipartite matching is in deterministic $\mathrm{NC}^3$.** Sections 1–5 include the parallel linear algebra and the construction of the matching itself. The fourth and final page gives a worked example and historical context.

## Theorem · Minimum-cost perfect matching

For every fixed integer $a\ge0$, there is a deterministic algorithm that, given $n\ge1$ and an integer cost matrix $C\in\mathbb Z^{n\times n}$ with $|C_{ij}|\le n^a$, outputs a permutation

$$
\pi\in\underset{\sigma\in S_n}{\operatorname{arg\,min}}
\sum_{i=1}^n C_{i,\sigma(i)}.
$$

Here $S_n$ denotes the permutations of $\{1,\ldots,n\}$. The algorithm has polynomial work and $O(\log^3(2n))$ bit depth. Its bounded-fan-in Boolean circuits are logspace-uniform.

## Corollary · Maximum-cardinality matching

For any bipartite graph $G=(L\cup R,E)$ with $n=\max\{|L|,|R|\}\ge1$, a maximum-cardinality matching can be found in deterministic $\mathrm{NC}^3$.

**Reduction.** Pad the smaller side with isolated vertices. Assign cost zero to edges of $G$ and one to all other pairs. Every matching extends to a permutation, and a permutation of cost $k$ uses exactly $n-k$ original edges.

[Repository overview](../README.md)
