# L · Exact parallel maximum flow and minimum cut

Contributed by [Wuwei Yuan](https://ywwywwyww.github.io/). Astra 6.3 obtained this result in one shot. Added December 21, 2026.

> **Verification status.** The claims in this manuscript are unverified.

[Theorem 1.1](main.pdf#page=4) · [PDF](main.pdf) · [TeX source](main.tex) · [Bibliography](references.bib) · [Proof guide](main.pdf#page=8)

## Near-linear work and sub-square-root depth

The proposed algorithm computes **exact directed maximum flow and minimum cut in near-linear work and sub-square-root depth at every graph density**. The same absolute constant $\varepsilon>0$ works for sparse and dense graphs.

```math
\text{Work}=\widetilde{O}(m+n),\qquad
\text{Depth}=O(n^{1/2-\varepsilon}).
```

**Input.** A directed multigraph with $n$ vertices, $m\le n^{C_m}$ arcs, distinct terminals $s,t$ and integer capacities $0\le u_e\le n^{C_u}$, for fixed $C_m,C_u>0$. Parallel and antiparallel arcs may have different capacities.

**Output.** Every run returns an integral maximum $s$–$t$ flow on the original arcs and a minimum $s$–$t$ cut. The algorithm checks feasibility, separation of $s$ and $t$, and equality of flow value and cut capacity. If any check fails or a subroutine aborts, it falls back to ordinary integral augmentation.

**Model and probability.** On a randomized parallel random-access machine (PRAM) with logarithmic word size, both resource bounds hold together with probability at least $1-(m+n)^{-c}$ for any fixed $c>0$. The analysis charges for multiword arithmetic. The exponent saving $\varepsilon$ is independent of $c$, $C_m$ and $C_u$.

## Comparison with prior work

The table compares exact directed maximum flow for polynomially bounded integer capacities. Van den Brand et al. solve minimum-cost maximum flow, so setting all costs to zero suffices. The [reduction for A.1 and A.2](../exact-min-cost-flow/README.md#corollary--exact-maximum-flow) adds a return arc $t\to s$ of cost $-1$ to turn maximum flow into a minimum-cost circulation.

| Algorithm | Model | Work | Depth |
| --- | --- | --- | --- |
| [Van den Brand, Gholizadeh, Jiang and de Vos, Theorem 1.2](https://arxiv.org/pdf/2503.13274v3#page=4) | PRAM | $\widetilde{O}(m+n^{3/2})$ | $\widetilde{O}(\sqrt n)$ |
| [A.1 · Anchored IPM and dense solver](../exact-min-cost-flow/anchored-ipm/README.md) (unverified) | Arithmetic PRAM | $\widetilde{O}(m+n)$ | $\widetilde{O}(\sqrt n)$ |
| **[L · Theorem 1.1](main.pdf#page=4)** (unverified) | Word PRAM | **$\widetilde{O}(m+n)$** | **$O(n^{1/2-\varepsilon})$** |

When $m=\Theta(n)$, the first work bound is $\widetilde{O}(n^{3/2})$ and the proposed bound is $\widetilde{O}(n)$. When $m=\Theta(n^2)$, all three work bounds are $\widetilde{O}(n^2)$. Section L saves a fixed power of $n$ in depth in both cases. This improvement applies to maximum flow and minimum cut. [A.1 and A.2](../exact-min-cost-flow/README.md) cover the more general minimum-cost problem.

- **Sequential exact flow.** [Wice, Theorem 2.1 in the first version](https://arxiv.org/pdf/2612.21496v1#page=2) gives near-linear expected sequential time for integral maximum flow and minimum cut with polynomially bounded capacities. [Section 2](main.pdf#page=9) explains how the parallel algorithm uses return arcs, capacity splitting and tree coordinates from that approach. The revised paper gives the maximum-flow bound in [Corollary 5.1](https://arxiv.org/pdf/2612.21496v2#page=20).
- **Parallel reductions.** [Haeupler, Jiang and Saranurak, Lemma 4.18](https://arxiv.org/pdf/2604.04752#page=22) reduce exact directed maximum flow to an approximate flow and cut oracle on directed acyclic graphs. The resulting work and depth depend on the oracle.
- **Approximate undirected flow.** [Grunau, Kyng and Zuzic, Theorem 1.1](https://arxiv.org/pdf/2511.06581#page=3) give $\widetilde{O}(m/\delta)$ work and $\widetilde{O}(1/\delta)$ depth for a $(1+\delta)$-approximation on undirected graphs.
- **Real capacities.** [Karczmarz and Pilarski, Theorem 1.1](https://drops.dagstuhl.de/storage/00lipics/lipics-vol388-esa2026/html/LIPIcs.ESA.2026.147/LIPIcs.ESA.2026.147.html) give a strongly polynomial parallel algorithm with $\widetilde{O}(mn)$ work and $\widetilde{O}(m+n)$ depth for finite real capacities. [Section K](../strongly-polynomial-max-flow/README.md) gives a separate sequential claim for real capacities.

**Related results.** [Section A.3](../exact-min-cost-flow/deterministic-max-flow/README.md) gives a deterministic sequential algorithm for the same integer-capacity problem in $O((m+n)\log^{O(1)}n)$ worst-case time. [Section N](../directed-global-min-cut/README.md) uses integral maximum flows to find a directed global or rooted minimum cut, where the input specifies at most one terminal.

## Why the depth depends on the number of vertices

A depth bound in terms of $\sqrt{m+n}$ can grow linearly in $n$ on a dense graph. The manuscript first saves a fixed power of the input size, then changes how it accounts for the work on arcs.

1. **Take larger steps.** [Sections 1.1–1.2](main.pdf#page=5) explain how short directed paths bound changes in vertex potentials. The [threshold algorithm](main.pdf#page=50) identifies the coordinates that need a nonlinear update. [Theorem 2.1](main.pdf#page=9) gives $O((m+n)^{1/2-\varepsilon_0})$ depth. When at most $n^{1+\varepsilon_0}$ arcs remain after merging parallel arcs, this gives $O(n^{1/2-\varepsilon_0/2})$ depth.
2. **Group light arcs on denser graphs.** [Section 23](main.pdf#page=105) assigns the arcs total weight $O(n)$. [Section 46](main.pdf#page=216) processes low-weight arcs in groups. [Section 47](main.pdf#page=239) combines signed circulations from successive levels before rounding to an integral flow.
3. **Certify the minimum cut.** [Section 3](main.pdf#page=13) uses one more flow computation to identify the vertices reachable from $s$ in the residual graph. They form the source side of the cut. The [final bound](main.pdf#page=244) includes this call and the checks on the original graph.

## Build

Run `latexmk -xelatex main.tex` in this directory to compile the manuscript with XeLaTeX and BibTeX.

[Graph algorithms overview](../README.md)
