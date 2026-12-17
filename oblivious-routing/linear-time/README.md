# D.3 · Linear-time ℓ∞ oblivious routing and a single weighted Laplacian

> **Verification status.** Both theorems in this manuscript are unverified.

[Linear-time oblivious routing and a single weighted Laplacian](two-theorems-oblivious-routing.pdf) · [TeX source](two-theorems-oblivious-routing.tex) · Theorems 1 and 2

**On undirected graphs with unit capacities, we can construct and apply an $n^{o(1)}$-competitive oblivious router in linear time.** The same preprocessing also computes edge conductances in linear time so that **one weighted Laplacian solve per demand** achieves the same competitive bound on the original graph.

| Operation | Work | Parallel depth |
| --- | --- | --- |
| Randomized preprocessing for both theorems | $O(m)$ | $n^{o(1)}$ |
| Theorem 1 · Apply the fixed router to one demand | $O(m)$ | $\mathrm{polylog}(n)$ |
| Theorem 2 · Route using only the conductances | One exact Laplacian solve plus $O(m)$ | Depth of the solve plus one parallel pass over the edges |

## Shared guarantee

Let $G$ be a connected undirected graph with $n\ge 2$ vertices and $m\le n^{O(1)}$ edges. Every edge has capacity one. Orient the edges and let $B$ be the edge-by-vertex incidence matrix. For a balanced demand $b$, a feasible flow $f$ satisfies $B^\top f=b$.

For each finite list of demands, sum the absolute flows of all commodities on each edge and take the maximum over edges. Both routers achieve congestion at most $\Gamma(m)$ times the optimal fractional multicommodity congestion on $G$, where

```math
\Gamma(m)=m^{\alpha_m}=n^{o(1)},\qquad
\alpha_m=(3+o(1))\frac{\log\log\log m}{\log\log m}.
```

For any fixed $a>0$ and sufficiently large $m$, a single preprocessing run succeeds with probability at least $1-m^{-a}$. On success, both bounds hold simultaneously for every list of demands.

## Theorem 1 · Construct and apply the router in linear time

The algorithm partitions a spanning tree into components, contracts them and samples edges between components. It builds a fixed linear circuit on this smaller graph. For each demand, the circuit supplies currents on the sampled edges. A final tree traversal routes the remaining imbalance exactly. The resulting linear map $U$ satisfies

```math
B^\top Ub=b,\qquad \Vert UB^\top\Vert_{\infty\to\infty}\le\Gamma(m).
```

Application is deterministic. For real demands the work bound counts arithmetic operations. For polynomially bounded integer demands, Section 5 gives an exact representation using one record per edge and a shared table of dyadic fractions. A rounded version stores a short value per edge and preserves exact conservation, though rounding can make the map nonlinear. Preprocessing uses a randomized PRAM with $\Theta(\log(2m))$-bit words.

## Theorem 2 · Compute weights for one Laplacian solve

Keep only the positive dyadic conductances $c_e$, each encoded in $O(\log(2m))$ bits. Set $C=\operatorname{diag}(c_e)$. For each demand $b$, solve once for the potentials $p$ and return the electrical flow $f$.

```math
(B^\top CB)p=b,\qquad f=CBp,\qquad
\Vert CB(B^\top CB)^\dagger B^\top\Vert_{\infty\to\infty}\le\Gamma(m).
```

The conductances determine the electrical flow. Congestion is still measured against the original unit capacities. The linear construction time covers finding the weights. An exact solve is charged separately for each demand.

Sections 14–16 also give a numerical solver using the prepared circuit in $O(m)$ arithmetic work and polylogarithmic depth. A final tree pass can restore exact conservation after an approximate solve. The corrected flow may differ from the exact electrical flow.

## Prior work and discussion

**A single electrical routing.** [Goranci, Henzinger, Räcke and Sricharan (SODA 2027)](https://meetings.siam.org/sess/dsp_talk.cfm?p=166126) prove that every capacitated undirected graph admits a choice of resistances giving an $O(\log n)$-competitive electrical routing. Their conference abstract states this existence result and gives no running time for finding the resistances. Theorem 2 here gives an explicit $O(m)$-work construction on unit-capacity graphs with the weaker $n^{o(1)}$ bound.

**Mixtures of electrical routings.** [Goranci, Henzinger, Räcke, Sachdeva and Sricharan (ITCS 2024)](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ITCS.2024.55) construct a convex combination of $O(\sqrt m)$ electrical routings with competitive ratio $O(\log^2 n)$ in $\widetilde O(m^{3/2})$ time and $\widetilde O(\sqrt m)$ depth. Section 8 adapts their method for estimating edge loads.

**Construction and application time.** [Kelner, Lee, Orecchia and Sidford, Theorem 19 (SODA 2014)](https://arxiv.org/pdf/1304.2338#page=17) give an $n^{o(1)}$-competitive oblivious routing with $m\,n^{o(1)}$ time for construction and application when the capacity ratio is polynomially bounded. For unit capacities, Theorem 1 here gives $O(m)$ time for each operation. For general capacities, [D.1](../linf/README.md) gives the sharper $(2+o(1))\ln n$ competitive bound with near-linear work.

[Oblivious routing overview](../README.md) · [D.1 · ℓ∞ congestion](../linf/README.md) · [D.2 · ℓ₁ transshipment](../l1/README.md) · [Graph algorithms overview](../../README.md)
