# J.2 · Exact parallel BFS and signed-integer SSSP

Contributed by [Wuwei Yuan](https://ywwywwyww.github.io/).

> **Verification status.** The claims in this manuscript are unverified.

[Theorem 1.1](main.pdf#page=2) · [PDF](main.pdf) · [TeX source](main.tex) · [Bibliography](references.bib) · [Algorithm outline, page 5](main.pdf#page=5)

## Exact single-source shortest paths

Let $G$ be a directed graph with $n$ vertices, $m$ edges and a source $s$. Edge weights are integers with $\vert w(e)\vert\le n^\kappa$ for fixed $\kappa\ge 1$. The proposed algorithm computes **exact distances at every graph density**, including on sparse graphs with negative edges. Unit weights give the breadth-first search (BFS) levels and a BFS tree.

```math
\text{Work}=(m+n)2^{O(\sqrt{\log n})},\qquad
\text{Depth}=O(n^{1/2-1/215}).
```

The output and work bound hold on every run. The depth bound holds with probability at least $1-n^{-c}$ for any fixed $c>0$, after adjusting the constants. The algorithm runs on a randomized concurrent-read, exclusive-write (CREW) PRAM with $\Theta(\log(2n))$-bit words.

The saving of $1/215$ uses [Sato’s six-interval bound, Theorem 2](https://hexagonmath.org/pdf/2612.00688v1#page=2). The [five-interval proof in Appendix A](main.pdf#page=38) gives **$O(n^{1/2-1/233})$ depth** with the same work bound.

## What the algorithm returns

| Vertex $v$ | Distance from $s$ |
| --- | --- |
| No directed path from $s$ reaches $v$ | $+\infty$ |
| A negative cycle is reachable from $s$ and can reach $v$ | $-\infty$ |
| All other vertices | The exact finite shortest-path distance |

The algorithm also returns a shortest-path tree on the finite-distance vertices, if any, and a reachable negative cycle if one exists. A negative cycle in a component unreachable from $s$ leaves all source distances unchanged.

## From approximate shortcuts to exact distances

1. **Positive weights.** [Theorem 1.2](main.pdf#page=2) constructs a directed hopset. Each added edge represents an original walk of the same weight. The shortcuts let a bounded search approximate distances using fewer edges.
2. **Nonnegative weights.** [Section 10](main.pdf#page=28) uses repeated approximate searches to recover exact integer distances. Breaking ties by hop count prevents cycles among the chosen parent edges, even when some edges have weight zero. The algorithm checks the edge inequalities and verifies that the tree paths attain the reported distances.
3. **Signed weights.** [Sections 11–13](main.pdf#page=31) test reachable strongly connected components for negative cycles. The algorithm verifies a cycle before marking its descendants $-\infty$. It reweights the remaining graph to recover finite distances. [Appendix D](main.pdf#page=45) gives a deterministic fallback that preserves the work bound.

## Prior work

**BFS and nonnegative weights.** [Cao and Fineman, Theorem 1.2](https://doi.org/10.1137/1.9781611977554.ch166) and [Rozhoň et al., Theorem 1.1](https://arxiv.org/pdf/2210.16351#page=3) give exact shortest paths in near-linear work and $n^{1/2+o(1)}$ depth for polynomially bounded nonnegative integer weights.

**Signed weights.** [Fischer et al., Theorems 1.1–1.2](https://arxiv.org/pdf/2410.20959#page=3) give $\widetilde{O}(m)$ work and $n^{1/2+o(1)}$ depth via a reduction to nonnegative weights. Their [output specification](https://arxiv.org/pdf/2410.20959#page=4) allows a shortest-path tree or a negative cycle anywhere in the graph. J.2 reports every source distance even when a reachable negative cycle exists.

**Denser graphs.** For nonnegative integer weights, [Ashvinkumar et al., Theorem 3](https://arxiv.org/pdf/2605.03892#page=6) give $(n^3/m)^{1/4}n^{o(1)}$ depth with $\widetilde{O}(m)$ work. [Hoppenworth, Li, Mahabadi and Tarnawski, Theorem 4](https://arxiv.org/pdf/2611.05061#page=4) improve the depth to $(n^\omega/m)^{1/(2\omega-2)}n^{o(1)}$, where $\omega$ is the matrix multiplication exponent. Both bounds give $n^{1/2+o(1)}$ depth when $m=\Theta(n)$ and can be faster on dense graphs. J.2 uses [Hoppenworth et al., Lemma 37](https://arxiv.org/pdf/2611.05061#page=41) to reduce exact nonnegative SSSP to approximate positive-weight queries.

[J · Overview](../README.md) · [J.1 · Parallel directed reachability](../reachability/README.md) · [Graph algorithms overview](../../README.md)
