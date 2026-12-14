# C · Exact parallel minimum-cost flow in directed graphs

The two versions of the anchored IPM give depth bounds in terms of the number of arcs $m$ and the number of vertices $n$, respectively. A separate primal-dual $\ell_2$ IPM uses dynamic Schur complement data structures. For polynomially bounded integral data, the claimed bounds are as follows.

| Method | Work | Depth | Main paper |
| --- | --- | --- | --- |
| [C.1.1 · Anchored IPM, arc bound](anchored-ipm/README.md) | $\widetilde O(n+m)$ | $\widetilde O(\sqrt m)$ | [PDF](anchored-ipm/parallel-depth.pdf) · [TeX](anchored-ipm/parallel-depth.tex) |
| [C.1.2 · Anchored IPM, vertex bound](anchored-ipm/README.md) | $\widetilde O(n+m)$ | $\widetilde O(\sqrt n)$ | [PDF](anchored-ipm/Vertex_Depth_Anchored_Flow.pdf) · [TeX](anchored-ipm/Vertex_Depth_Anchored_Flow.tex) |
| [C.2 · Primal-dual ℓ₂ IPM](l2-ipm/README.md) | $\widetilde O(m)$ plus the cost of reading isolated vertices | $\widetilde O(\sqrt m)$ | [PDF](l2-ipm/01-min-cost-flow.pdf) · [TeX](l2-ipm/01-min-cost-flow.tex) |

## Common problem

Let $G=(V,E)$ be a directed graph with $n$ vertices and $m\ge1$ arcs. Let $u\in\mathbb Z_{\ge0}^E$, $c\in\mathbb Z^E$ and $b\in\mathbb Z^V$ denote capacities, costs and balances. Write $B^\top f$ for net inflow. All three algorithms seek an integral minimizer of

$$
\min\left\{c^\top f\ \middle|\ B^\top f=b,\quad 0\le f\le u\right\}
$$

or determine that the instance is infeasible. The anchored IPM (C.1) uses net outflow in the balance equations, which reverses the sign of $b$.

## Guarantees and algorithmic ingredients

**C.1.1 · Anchored IPM, arc bound.** The algorithm also permits integral lower bounds $0\le\ell\le u$. For $u_e\le U$, $|c_e|\le C$ and $N=2+n+m+U+C$, the claimed work is $(n+m)\log^{O(1)}N$ and the depth is $\sqrt{1+m}\log^{O(1)}N$ with high probability. The model charges polylogarithmic cost for arithmetic on numbers of $\log^{O(1)}N$ bits.

The method uses a static hierarchical congestion approximator and parallel Laplacian solves without advanced dynamic graph data structures.

**C.1.2 · Anchored IPM, vertex bound.** On polynomially bounded integral inputs, the manuscript proposes $\widetilde O(n+m)$ work and $\widetilde O(\sqrt n)$ depth with high probability in the randomized arithmetic PRAM model. The sparse case combines local barriers and damping with a static cut hierarchy and parallel Laplacian solves. Section 29 treats dense graphs separately.

**C.2 · Primal-dual ℓ₂ IPM, Theorem I1.2.** Dynamic Schur complement data structures support adaptive updates to primal currents and dual voltages. On directed multigraphs with polynomially bounded integral data, the algorithm returns an optimal integral flow or a violated cut, with a deterministically verifiable certificate. In the exact real-arithmetic model, work is $\widetilde O(m)$ and depth is $\widetilde O(\sqrt m)$ in expectation and jointly with probability at least $1-m^{-q}$ for each fixed $q>0$. Separately listed isolated vertices add their input size to the work.

**[C.2.1 · Fully dynamic effective resistance and electrical energy](l2-ipm/worst-case-adaptive-effective-resistance/README.md).** The work on the primal-dual ℓ₂ IPM also yields a separate oracle that supports $(1+\varepsilon)$-approximate pairwise resistance and sparse electrical-energy queries against an adaptive adversary. Each insertion, deletion and query takes $n^{o(1)}$ worst-case time under the stated precision assumptions.

## Corollary · Exact maximum flow

For distinct $s,t\in V$, each method retains its respective bounds for computing an integral flow attaining

$$
F^\star=\max\left\{F\ge0\ \middle|\
B^\top f=F(\mathbf e_t-\mathbf e_s),\quad 0\le f\le u\right\}.
$$

**Proof.** Set the original costs and all vertex demands to zero. Add an arc $t\to s$ of cost $-1$ and capacity $\sum_{e\in E}u_e$. A flow of value $F$ extends to a circulation by sending $F$ units on the new arc. Conversely, any circulation carrying $F$ units on that arc restricts to a flow of value $F$. The circulation costs $-F$, so the minimum cost is $-F^\star$. The added capacity is at most $mU$ if each original capacity is at most $U$, preserving the stated asymptotic bounds.

[Repository overview](../README.md)
