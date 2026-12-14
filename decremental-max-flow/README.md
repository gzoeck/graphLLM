# H · Decremental maximum-flow value

> **Verification status.** The claims in this manuscript are unverified.

[Smoothing across a decremental hierarchy](level-smoothing.tex) · [PDF](level-smoothing.pdf) · Sections 1–5

Let $G_0$ be a connected undirected graph with $m$ unit-capacity edges. Let $G_i$ be the graph after the first $i$ online deletions, and assume each $G_i$ remains connected. Parallel edges are allowed. Use the word-size dyadic input model of Section 1 and $m^{-O(1)}\le\varepsilon\le1$.

## Theorem · One fixed demand

Fix $b\in\mathbb{R}^V$ with $\sum_v b_v=0$. Let $B_i$ be an oriented incidence matrix mapping flows on $G_i$ to net vertex outflow. After each update, a randomized algorithm certifies one of the following statements.

1. There exists $f$ with $B_i f=b$ and $\Vert f\Vert_\infty\le1+\varepsilon$.
2. There exists a set $S\subseteq V$ with $\sum_{v\in S}b_v > \vert\delta_{G_i}(S)\vert$, and the algorithm returns such a set.

The test stops at its first violated cut. With high probability all answers are valid and the total running time is $\widetilde{O}(m/\varepsilon^2)$.

## Corollary · One fixed source and sink

For distinct fixed vertices $s,t$, let $F_i$ denote the maximum $s$–$t$ flow value in $G_i$. With high probability the algorithm maintains estimates satisfying

```math
\frac{F_i}{1+\varepsilon}\le \widehat{F}_i\le F_i
\qquad\text{for every }i
```

in $\widetilde{O}(m/\varepsilon^3)$ total time over the deletion sequence. This bound covers maintenance of the values. Explicit flow extraction after every deletion is outside its scope.

## Previous total update time

For a fixed pair, [Theorem 1.6 of van den Brand et al.](https://arxiv.org/pdf/2407.10830#page=6) implies a $(1+\varepsilon)$ value estimate in $m^{1+o(1)}/\varepsilon$ total time, even for directed graphs with polynomially bounded integral capacities. Set all costs to zero and test feasibility at integer flow thresholds $k_0=1$ and $k_{j+1}=\lfloor(1+\varepsilon)k_j\rfloor+1$. If $k_j\le F_i < k_{j+1}$, integrality gives $F_i\le(1+\varepsilon)k_j$. Return zero if the first threshold fails. There are $O(\varepsilon^{-1}\log m)$ thresholds, each maintained in $m^{1+o(1)}$ total time.

On connected undirected unit-capacity graphs, the bound here replaces the subpolynomial overhead in $m$ by polylogarithmic factors. The dependence on $1/\varepsilon$ increases from linear to cubic.

[Repository overview](../README.md)
