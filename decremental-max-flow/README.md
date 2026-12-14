# F.04 · Decremental maximum-flow value

[Smoothing across a decremental hierarchy](level-smoothing.tex) · [PDF](level-smoothing.pdf) · Sections 1–5

Let $G_0$ be a connected undirected graph with $m$ unit-capacity edges. Let $G_i$ be the graph after the first $i$ online deletions, and assume each $G_i$ remains connected. Parallel edges are allowed. Use the word-size dyadic input model of Section 1 and $m^{-O(1)}\le\varepsilon\le1$.

## Theorem · One fixed demand

Fix $b\in\mathbb R^V$ with $\sum_v b_v=0$. Let $B_i$ be an oriented incidence matrix mapping flows on $G_i$ to net vertex outflow. After each update, a randomized algorithm certifies one of the following statements.

1. There exists $f$ with $B_i f=b$ and $\|f\|_\infty\le1+\varepsilon$.
2. There exists a set $S\subseteq V$ with $\sum_{v\in S}b_v>|\delta_{G_i}(S)|$, and the algorithm returns such a set.

The test stops at its first violated cut. With high probability all answers are valid and the total running time is $\widetilde O(m/\varepsilon^2)$.

## Corollary · One fixed source and sink

For distinct fixed vertices $s,t$, let $F_i$ denote the maximum $s$–$t$ flow value in $G_i$. With high probability the algorithm maintains estimates satisfying

$$
\frac{F_i}{1+\varepsilon}\le \widehat F_i\le F_i
\qquad\text{for every }i
$$

in $\widetilde O(m/\varepsilon^3)$ total time over the deletion sequence. This bound covers maintenance of the values. Explicit flow extraction after every deletion is outside its scope.

[Repository overview](../README.md)
