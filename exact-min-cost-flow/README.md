# A · Exact minimum-cost flow and maximum flow in directed graphs

> **Verification status.** The anchored IPM (A.1) and deterministic maximum-flow algorithm (A.3) are unverified. The primal-dual ℓ₂ IPM and its companion results (A.2) are only partially verified. Some parts of their proofs received more scrutiny than others during development.

For polynomially bounded integral inputs, A.1 and A.2 solve minimum-cost flow in parallel. A.1 achieves **$\widetilde{O}(\sqrt{n})$ depth at every graph density** with near-linear work. Both methods also solve maximum flow by adding one return arc. A.3 solves maximum flow directly in **deterministic near-linear worst-case time**.

| Method | Parallel work or sequential time | Parallel depth | Main paper |
| --- | --- | --- | --- |
| [A.1 · Anchored IPM and dense solver](anchored-ipm/README.md) | $\widetilde{O}(n+m)$ work | $\widetilde{O}(\sqrt{n})$ | [PDF](anchored-ipm/Vertex_Depth_Anchored_Flow.pdf) · [TeX](anchored-ipm/Vertex_Depth_Anchored_Flow.tex) |
| [A.2 · Primal-dual ℓ₂ IPM](l2-ipm/README.md) | $\widetilde{O}(m)$ work plus the cost of reading isolated vertices | $\widetilde{O}(\sqrt{m})$ | [PDF](l2-ipm/01-min-cost-flow.pdf) · [TeX](l2-ipm/01-min-cost-flow.tex) |
| [A.3 · Deterministic exact maximum flow](deterministic-max-flow/README.md) | $O((m+n)\log^{O(1)}n)$ worst-case time | Sequential | [PDF](deterministic-max-flow/main.pdf) · [TeX](deterministic-max-flow/main.tex) |

## Minimum-cost flow in A.1 and A.2

Let $G=(V,E)$ be a directed graph with $n$ vertices and $m\ge1$ arcs. Let $u\in\mathbb Z_{\ge0}^E$, $c\in\mathbb{Z}^E$ and $b\in\mathbb{Z}^V$ denote capacities, costs and balances. Write $B^\top f$ for net inflow. Both methods seek an integral minimizer of

```math
\min\lbrace c^\top f \mid B^\top f=b,\quad 0\le f\le u\rbrace
```

or determine that the instance is infeasible. The anchored IPM (A.1) uses net outflow in the balance equations, which reverses the sign of $b$.

## Guarantees and algorithmic ingredients

**A.1 · Exact flow at every graph density.** The guarantee holds with high probability in the randomized arithmetic PRAM model. The algorithm chooses a solver after shifting integral lower bounds and discarding isolated vertices. The novel anchored IPM uses static hierarchical congestion approximators and parallel Laplacian solves for sparse graphs. For dense graphs, Section 29 reduces the problem to the minimum-cost maximum-flow problem solved by [Theorem 1.2 of van den Brand, Gholizadeh, Jiang and de Vos](https://arxiv.org/pdf/2503.13274#page=4).

**A.2 · Primal-dual ℓ₂ IPM, Theorem I1.2.** Dynamic Schur complement data structures support adaptive updates to primal currents and dual voltages. On directed multigraphs with polynomially bounded integral data, the algorithm returns an optimal integral flow or a violated cut, with a deterministically verifiable certificate. In the exact real-arithmetic model, work is $\widetilde{O}(m)$ and depth is $\widetilde{O}(\sqrt{m})$ in expectation and jointly with probability at least $1-m^{-q}$ for each fixed $q > 0$. Separately listed isolated vertices add their input size to the work.

**[A.2.1 · Fully dynamic effective resistance and electrical energy](l2-ipm/worst-case-adaptive-effective-resistance/README.md).** The work on the primal-dual ℓ₂ IPM also yields a separate oracle that supports $(1+\varepsilon)$-approximate pairwise resistance and sparse electrical-energy queries against an adaptive adversary. Each insertion, deletion and query takes $n^{o(1)}$ worst-case time under the stated precision assumptions.

## Corollary · Exact maximum flow

For distinct $s,t\in V$, A.1 and A.2 retain their respective bounds for computing an integral flow attaining

```math
F^\star=\max\lbrace F\ge0 \mid
B^\top f=F(\mathbf{e}_t-\mathbf{e}_s),\quad 0\le f\le u\rbrace.
```

**Proof.** Set the original costs and all vertex demands to zero. Add an arc $t\to s$ of cost $-1$ and capacity $\sum_{e\in E}u_e$. A flow of value $F$ extends to a circulation by sending $F$ units on the new arc. Conversely, any circulation carrying $F$ units on that arc restricts to a flow of value $F$. The circulation costs $-F$, so the minimum cost is $-F^\star$. The added capacity is at most $mU$ if each original capacity is at most $U$, preserving the stated asymptotic bounds.

## [A.3 · Deterministic exact maximum flow](deterministic-max-flow/README.md)

For polynomially bounded nonnegative integer capacities, [Theorem 1.1](deterministic-max-flow/main.pdf#page=3) gives an integral maximum flow on the original arcs and a minimum $s$–$t$ cut in **$O((m+n)\log^{O(1)}n)$ deterministic worst-case time** on a word RAM. The algorithm tests integer flow values, rounds along Euler tours and verifies optimality using a residual cut.

[Wuwei Yuan](https://ywwywwyww.github.io/) contributed this manuscript. Astra 6.3 obtained the result in one shot.

For the same integer-capacity problem, [Section L](../parallel-max-flow/README.md) claims near-linear parallel work and sub-square-root depth at every density. The near-linear running time for [directed global and rooted minimum cut in Section N](../directed-global-min-cut/README.md) assumes the bound in A.3.

[Repository overview](../README.md)
