# C.1 · Anchored interior-point methods for exact directed minimum-cost flow

The two manuscripts give different depth bounds for a novel anchored IPM. Let $n$ count vertices and $m\ge 1$ count directed arcs. For polynomially bounded integral data, both claim near-linear work.

| Manuscript | Work | Depth | Files |
| --- | --- | --- | --- |
| C.1.1 · Bound in terms of arcs | $\widetilde O(n+m)$ | $\widetilde O(\sqrt m)$ | [PDF](parallel-depth.pdf) · [TeX](parallel-depth.tex) |
| C.1.2 · Bound in terms of vertices | $\widetilde O(n+m)$ | $\widetilde O(\sqrt n)$ | [PDF](Vertex_Depth_Anchored_Flow.pdf) · [TeX](Vertex_Depth_Anchored_Flow.tex) |

The depth bounds have the same order up to logarithmic factors when $m=\Theta(n)$. When $m=\Theta(n^2)$, the two bounds simplify to $\widetilde O(n)$ and $\widetilde O(\sqrt n)$, respectively.

## Problem

Let $G=(V,E)$ be a directed graph. Each arc $e$ has integral bounds $0\le\ell_e\le u_e$ and an integral cost $c_e$. Let $b\in\mathbb Z^V$ prescribe net outflow. With $B$ the vertex-by-arc incidence matrix, positive at the tail, find an integral minimizer of

$$
\min\left\{c^\top f\ \middle|\ Bf=b,\quad \ell\le f\le u\right\}
$$

or report infeasibility.

## C.1.1 · Depth in terms of the number of arcs

[Square-root depth for anchored minimum-cost flow dynamics](parallel-depth.pdf) · [TeX source](parallel-depth.tex)

**Theorem.** Assume $u_e\le U$, $|c_e|\le C$ and balances in the word-size or canonical encoding of the manuscript. Set $N=2+n+m+U+C$. With high probability, the randomized parallel algorithm solves the problem in

$$
(n+m)\log^{O(1)}N\ \text{work},\qquad
\sqrt{1+m}\,\log^{O(1)}N\ \text{depth}.
$$

The model charges polylogarithmic cost for arithmetic on numbers of polylogarithmic bit length. **The algorithm uses static hierarchical congestion approximators and parallel Laplacian solves, with no advanced dynamic graph data structures.**

The method maintains a strictly interior flow in an augmented graph. In the anchored dynamics, only coordinates with large estimated velocity and those required by the cut and cost trees receive implicit updates. The draft bounds both the number of steps and the active-set size by $\widetilde O(\sqrt m)$ after isolated vertices are removed.

Each flow phase uses a single static hierarchy of cuts as its congestion approximator. Contracting inactive tree links reduces the preconditioner to a diagonal block and a grounded Laplacian. Each active system takes near-linear work in its own size and polylogarithmic depth. A balanced tree tracks when inactive coordinates need updates.

Sections 3–9 describe the steps and linear solves. Sections 10–11 use the reduction from *Anchored dynamics for exact minimum-cost flow*. Appendix B restates the flow-phase analysis and proves integral recovery.

## C.1.2 · Depth in terms of the number of vertices

[Damping and local barriers for parallel minimum-cost flow](Vertex_Depth_Anchored_Flow.pdf) · [TeX source](Vertex_Depth_Anchored_Flow.tex) · Main theorem on page 1, analysis on page 46 and algorithm in Section 29

**Proposed theorem.** For polynomially bounded integral capacities, costs and balances, a randomized arithmetic PRAM algorithm returns an exact integral minimum-cost flow or detects infeasibility with high probability in

$$
\widetilde O(n+m)\ \text{work},\qquad
\widetilde O(\sqrt n)\ \text{depth}.
$$

**Sparse graphs.** The algorithm adds diagonal damping to each implicit step and adjusts local barriers using a changing projection. The graph primitives are a static cut hierarchy for congestion approximation and a parallel Laplacian solver. For an augmented graph with $N$ vertices and $M$ arcs, Section 28.1 bounds each call by $\widetilde O(\sqrt N)$ trials, each with $\widetilde O(M/\sqrt N)$ local work and polylogarithmic depth. The other events take $\widetilde O(M)$ total work.

**Dense graphs.** Section 29 uses the dense minimum-cost flow algorithm cited as reference [6] in the manuscript. Its $\widetilde O(m+n^{3/2})$ work is near-linear in this regime. The appendix gives the outer reduction and the recovery of an integral flow.

[Exact minimum-cost flow overview](../README.md) · [Primal-dual ℓ₂ IPM](../l2-ipm/README.md) · [Graph algorithms overview](../../README.md)
