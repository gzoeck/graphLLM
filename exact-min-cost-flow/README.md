# A · Exact parallel minimum-cost flow in directed graphs

> **Verification status.** The anchored IPM results (A.1) are unverified. The primal-dual ℓ₂ IPM and its companion results (A.2) are only partially verified. Some parts of their proofs received more scrutiny than others during development.

For polynomially bounded integral inputs, the proposed algorithm solves exact directed minimum-cost flow in **$\widetilde{O}(n+m)$ work and $\widetilde{O}(\sqrt{n})$ depth at every graph density**. The separate primal-dual $\ell_2$ IPM uses dynamic Schur complement data structures.

| Method | Work | Depth | Main paper |
| --- | --- | --- | --- |
| [A.1 · Anchored IPM and dense solver](anchored-ipm/README.md) | $\widetilde{O}(n+m)$ | $\widetilde{O}(\sqrt{n})$ | [PDF](anchored-ipm/Vertex_Depth_Anchored_Flow.pdf) · [TeX](anchored-ipm/Vertex_Depth_Anchored_Flow.tex) |
| [A.2 · Primal-dual ℓ₂ IPM](l2-ipm/README.md) | $\widetilde{O}(m)$ plus the cost of reading isolated vertices | $\widetilde{O}(\sqrt{m})$ | [PDF](l2-ipm/01-min-cost-flow.pdf) · [TeX](l2-ipm/01-min-cost-flow.tex) |

## Common problem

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

For distinct $s,t\in V$, each method retains its respective bounds for computing an integral flow attaining

```math
F^\star=\max\lbrace F\ge0 \mid
B^\top f=F(\mathbf{e}_t-\mathbf{e}_s),\quad 0\le f\le u\rbrace.
```

**Proof.** Set the original costs and all vertex demands to zero. Add an arc $t\to s$ of cost $-1$ and capacity $\sum_{e\in E}u_e$. A flow of value $F$ extends to a circulation by sending $F$ units on the new arc. Conversely, any circulation carrying $F$ units on that arc restricts to a flow of value $F$. The circulation costs $-F$, so the minimum cost is $-F^\star$. The added capacity is at most $mU$ if each original capacity is at most $U$, preserving the stated asymptotic bounds.

For maximum flow and minimum cut with polynomially bounded nonnegative integer capacities, [Section L](../parallel-max-flow/README.md) claims near-linear work and sub-square-root depth at every density. [Section M](../deterministic-max-flow/README.md) claims deterministic near-linear worst-case sequential time for the same problem.

[Repository overview](../README.md)
