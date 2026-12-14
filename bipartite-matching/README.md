# E · Constructive bipartite matching in NC

> **Verification status.** The proposed constructive proof is unverified.

[Bipartite matching from the lowest set bit](matching-by-parity-self-contained.tex) · [PDF](matching-by-parity-self-contained.pdf)

**The algorithm outputs the edges of a maximum-cardinality matching in any bipartite graph in deterministic $\mathrm{NC}^3$.** It also constructs a minimum-cost perfect matching in $K_{n,n}$ for polynomially bounded integer costs.

Our **elementary, self-contained proof** fits in just three pages, including the parallel implementation. It uses only integer arithmetic, elementary linear algebra, parity, monotonicity and basic graph theory. It requires **no coding theory**. Page 4 gives a worked example and discusses prior work.

## Theorem · Minimum-cost perfect matching

Fix an integer $a\ge 0$. Given $n\ge 1$ and a cost matrix $C\in\mathbb{Z}^{n\times n}$ with $\vert C_{ij}\vert\le n^a$, a deterministic algorithm outputs a permutation $\pi$ of $\lbrace 1,\ldots,n\rbrace$ satisfying

```math
\sum_{i=1}^n C_{i,\pi(i)}
=\min_{\sigma\in S_n}\sum_{i=1}^n C_{i,\sigma(i)}.
```

The pairs $(i,\pi(i))$ form the required perfect matching. The algorithm uses logspace-uniform, bounded-fan-in Boolean circuits of polynomial size and depth $O(\log^3(2n))$.

## Corollary · Maximum-cardinality matching

Given a bipartite graph $G=(L\cup R,E)$ with $n=\max\lbrace \vert L\vert,\vert R\vert\rbrace\ge 1$, the same bounds suffice to output a matching $M\subseteq E$ of maximum cardinality.

**Reduction.** Pad the smaller side with isolated vertices. Assign cost zero to original edges and one to all other pairs. Every matching extends to a permutation. A permutation of cost $k$ uses exactly $n-k$ original edges, so retaining those edges from an optimal permutation gives the desired $M$.

## How the proof constructs the matching

The algorithm computes a nonzero integer kernel vector of a matrix built from the costs. In each row, parity forces at least two nonzero terms to tie for the fewest trailing zeros. Monotonicity controls how these ties move across rows and yields a collection of edge copies with bounded degrees. Pairing incident copies and alternating along paths and even cycles reduces the degrees until exactly one edge remains at each vertex.

**Earlier proof.** Abhranil Chatterjee, Sumanta Ghosh, Rohit Gurjar, Roshan Raj and Thomas Thierauf also solved the search problem in [*Bipartite Matching is in NC* (ECCC TR26-100, 2026)](https://eccc.weizmann.ac.il/report/2026/100/). Their [Theorem 4.7 and Corollary 4.8](https://eccc.weizmann.ac.il/report/2026/100/download/#page=17) construct a matching by reducing the search to computations of optimal matching weights. Our proof recovers the edges directly from the kernel vector.

[Repository overview](../README.md)
