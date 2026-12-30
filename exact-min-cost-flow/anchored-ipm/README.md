# A.1 · Exact directed minimum-cost flow at every graph density

> **Verification status.** The results claimed for the anchored IPM are unverified.

**The proposed algorithm achieves $\widetilde{O}(\sqrt{n})$ depth at every graph density with $\widetilde{O}(n+m)$ work.** It combines a novel anchored interior-point method (IPM) for sparse graphs with an existing solver for dense graphs.

[Damping and local barriers for parallel minimum-cost flow](Vertex_Depth_Anchored_Flow.pdf) · [TeX source](Vertex_Depth_Anchored_Flow.tex) · Main theorem on page 1, Sections 28.1 and 29

## Theorem claimed in the manuscript

Let $G=(V,E)$ be a directed graph with $n$ vertices and $m$ arcs. Let $0\le\ell_e\le u_e$ be the lower and upper bounds on arc $e$, let $c_e$ be its cost and let $b\in\mathbb{Z}^V$ prescribe net outflow. Assume that all bounds, costs and balances are polynomially bounded integers. Write $B$ for the vertex-by-arc incidence matrix, positive at the tail.

With high probability, a randomized arithmetic PRAM algorithm returns an integral minimizer of

```math
\min\lbrace c^\top f \mid Bf=b,\quad \ell\le f\le u\rbrace
```

or reports infeasibility. The work and depth bounds are

```math
\widetilde{O}(n+m)\thinspace\text{work},\qquad
\widetilde{O}(\sqrt{n})\thinspace\text{depth}.
```

## Choice of solver

Section 29 shifts lower bounds, removes fixed arcs and loops, checks balances and discards isolated vertices. Let $n'$ and $m'$ count the remaining vertices and arcs.

- **Sparse graphs, $m'\le (n')^{3/2}$.** The anchored IPM uses diagonal damping and local barriers. Its only graph primitives are a static hierarchical congestion approximator and a parallel Laplacian solver. It needs no advanced dynamic graph data structures. On the augmented graph with $N$ vertices and $M$ arcs, Section 28.1 bounds each call by $\widetilde{O}(\sqrt{N})$ trials. Each trial takes $\widetilde{O}(M/\sqrt{N})$ local work and polylogarithmic depth. The remaining events take $\widetilde{O}(M)$ total work. The reduction makes only polylogarithmically many calls.
- **Dense graphs, $m' > (n')^{3/2}$.** Section 29 adds a source and a sink to encode supplies and demands. Saturating the added arcs is equivalent to feasibility. By [Theorem 1.2 of van den Brand, Gholizadeh, Jiang and de Vos](https://arxiv.org/pdf/2503.13274#page=4), this minimum-cost maximum-flow computation takes $\widetilde{O}(m'+(n')^{3/2})=\widetilde{O}(m')$ work and $\widetilde{O}(\sqrt{n'})$ depth.

## Earlier work on anchored dynamics

[Square-root depth for anchored minimum-cost flow dynamics](parallel-depth.pdf) · [TeX source](parallel-depth.tex)

The earlier manuscript develops the implicit updates and the static cut hierarchy. Contracting inactive tree links reduces the preconditioner to a diagonal block and a grounded Laplacian. The later manuscript adds local barriers and a changing projection to control the number of parallel steps.

[A · Exact minimum-cost flow and maximum flow](../README.md) · [Primal-dual ℓ₂ IPM](../l2-ipm/README.md) · [Graph algorithms overview](../../README.md)
