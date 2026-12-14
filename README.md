# Graph algorithms

> **Development history.** Astra 6.3 obtained each result presented here in one shot, with two exceptions. The [ℓ₂ IPM for exact minimum-cost flow](exact-min-cost-flow/l2-ipm/README.md) and [fully dynamic effective resistance and electrical energy](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/README.md) came from a month-long collaboration between human researchers and Astra.

This collection studies routing, flow, spanning trees, matching and the limits of graph compression. Follow each problem link for the theorem claimed in the manuscript, its hypotheses and its computational model. Each section links to the PDFs and TeX sources.

Six papers describe two interior-point methods (IPMs) for **exact directed minimum-cost flow**. For polynomially bounded integral data with $n=O(m)$, the manuscripts claim $\widetilde O(m)$ work and $\widetilde O(\sqrt m)$ depth for both methods. Exact maximum flow follows from either result.

## Problems and main results

| Problem | Main guarantee |
| --- | --- |
| [A.1 · Oblivious routing](routing-and-max-flow/oblivious-routing/README.md) | $O(\log n)$ congestion ratio with $\widetilde O(1)$ Laplacian solves and $\widetilde O(m)$ work for construction and per application |
| [A.2 · Approximate maximum flow](routing-and-max-flow/approximate-max-flow/README.md) | **Only $\widetilde O(1)$ approximate Laplacian solves for fixed accuracy.** The expected count is $\widetilde O(\varepsilon^{-2})$ for a certified flow and cut |
| [B · Uniform spanning trees](uniform-spanning-trees/README.md) | **Essentially $\widetilde O(1)$ approximate Laplacian solves.** Exact uniform sampling in near-linear expected work and polylogarithmic expected depth |
| [C · Exact directed minimum-cost flow](exact-min-cost-flow/README.md) | An optimal integral flow or a proof of infeasibility in $\widetilde O(m)$ work and $\widetilde O(\sqrt m)$ depth under the bounds above |
| [C.1 · Anchored IPM](exact-min-cost-flow/anchored-ipm/README.md) | A novel method using static congestion approximators and parallel Laplacian solves, with no advanced dynamic graph data structures |
| [C.2 · ℓ₂ IPM](exact-min-cost-flow/l2-ipm/README.md) | The standard $\ell_2$ IPM with adaptive data structures for primal currents and dual voltages |
| [C.2.1 · Fully dynamic effective resistance and electrical energy](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/README.md) | **$n^{o(1)}$ worst-case time per update and query** for $(1+\varepsilon)$ approximation against an adaptive adversary |
| [D · Approximate undirected minimum-cost flow](approximate-min-cost-flow/README.md) | Exact demand balance in $\widetilde O(m/\varepsilon)$ work and $\widetilde O(1/\varepsilon)$ depth, with cost and congestion factors $1+\varepsilon$ |
| [E.1 · Vertex sparsifiers](vertex-sparsifiers/README.md) | **Negative answer to the polynomial-size question** for approximate terminal cuts, even with unrestricted Steiner vertices. The lower bounds extend to fractional multicommodity flows |
| [E.2 · Bipartite matching](bipartite-matching/README.md) | **A self-contained three-page proof** that bipartite matching is in deterministic $\mathrm{NC}^3$ |
| [E.3 · Decremental maximum flow](decremental-max-flow/README.md) | Fixed-pair value estimates in $\widetilde O(m/\varepsilon^3)$ total time on connected unit-capacity graphs |
| [E.4 · Minimum-degree spanning trees](minimum-degree-spanning-trees/README.md) | Maximum degree at most $\Delta^\star+1$ in $m^{1+o(1)}$ expected time |

A.1 and A.2 share [one manuscript](routing-and-max-flow/README.md). The two exact flow methods in C.1 and C.2 solve the same problem. C.2.1 is a separate result from the work on the ℓ₂ IPM.

Unless a statement specifies otherwise, $n$ counts vertices and $m$ counts edges or arcs. Work counts all operations, and depth measures the longest chain of dependent operations. The notation $\widetilde O$ suppresses polylogarithmic factors specified in each result. A bound of $m^{1+o(1)}$ allows subpolynomial overhead.

## A · Oblivious routing and approximate maximum flow

[PDF](routing-and-max-flow/laplacian-max-flow.pdf) · [`laplacian-max-flow.tex`](routing-and-max-flow/laplacian-max-flow.tex)

**Approximate maximum flow via Laplacian solves.** Near-linear time for fixed-accuracy undirected maximum flow was already known from [Peng, Theorem 3.3](https://arxiv.org/pdf/1411.7631#page=7). The draft reduces the problem to $\widetilde O(1)$ approximate Laplacian solves for fixed $\varepsilon$, including preprocessing. It builds the initial router on a maximum spanning tree and restores capacities by successive doublings, without calling a max-flow oracle.

- **[A.1 · Oblivious routing, Theorem 1.2](routing-and-max-flow/oblivious-routing/README.md).** For a connected undirected graph with positive capacities, randomized preprocessing constructs a linear oblivious router with competitive ratio at most $40(2\ln n+1)$ simultaneously for every finite list of balanced demands, with high probability. Construction and each application of the map or its transpose use $\widetilde O(m)$ work and $\widetilde O(1)$ Laplacian solves.
- **[A.2 · Approximate maximum flow, Theorem 1.1](routing-and-max-flow/approximate-max-flow/README.md).** For an undirected graph with nonnegative capacities, distinct $s,t$ and $0<\varepsilon\le1$, the algorithm returns a feasible flow of value $F$ and a separating cut $S$ with $F\le\operatorname{maxflow}_G(s,t)\le c(\delta S)\le(1+\varepsilon)F$. Expected total work is $\widetilde O((m+n)/\varepsilon^2)$ with $\widetilde O(\varepsilon^{-2})$ approximate Laplacian solves.

## B · Uniform spanning trees

[PDF](uniform-spanning-trees/ust-torus.pdf) · [`ust-torus.tex`](uniform-spanning-trees/ust-torus.tex)

**Sampling one tree takes essentially $\widetilde O(1)$ approximate Laplacian solves.** Each iteration applies a constant-quality Laplacian preconditioner to one vector. Including auxiliary probes, the exact sampler uses $O(\log^2(2m/\varepsilon))$ applications in expectation and with probability at least $1-\varepsilon$.

For a connected unweighted undirected graph on $n\ge2$ vertices, the exact sampler assigns each spanning tree probability $1/|\mathcal T(G)|$, where $\mathcal T(G)$ is the set of spanning trees. Sections 2–4 give the sampling reduction. Sections 5–11 analyze the Laplacian preconditioners.

Let $K=\lceil C\log(2m/\varepsilon)\rceil$ for a sufficiently large constant $C$ and $0<\varepsilon<1/2$, with $h=\log(2K)$ and $g=\log(2h)$. The arithmetic bounds are

$$
O(mK^3h^2g)\ \text{work},\qquad O(K^3h^2)\ \text{depth}.
$$

The exact sampler attains these bounds in expectation and with probability at least $1-\varepsilon$. Its capped variant always obeys the resource bounds and has total variation error at most $\varepsilon$. Both use $O(K)$ preconditioner constructions. The [sampling theorem](uniform-spanning-trees/README.md) explains the rare correction step for exact sampling.

## C · Exact parallel minimum-cost flow in directed graphs

Both methods seek an integral minimum-cost flow or establish infeasibility. For polynomially bounded integral inputs with $n=O(m)$, both drafts claim $\widetilde O(m)$ work and $\widetilde O(\sqrt m)$ depth. Exact maximum flow follows by adding a return arc of cost $-1$ and setting all original costs and demands to zero, as shown in the [family C overview](exact-min-cost-flow/README.md).

### [C.1 · Anchored IPM with static congestion approximators](exact-min-cost-flow/anchored-ipm/README.md)

[PDF](exact-min-cost-flow/anchored-ipm/parallel-depth.pdf) · [`parallel-depth.tex`](exact-min-cost-flow/anchored-ipm/parallel-depth.tex)

> **The novel anchored IPM requires no advanced dynamic graph data structures.** It uses a static hierarchical congestion approximator for routing and a standard parallel Laplacian solver for its active systems.

The method applies implicit damping only to a small set of coordinates. Both the number of steps and the active-set size are $\widetilde O(\sqrt{m})$ after isolated vertices are removed. The preconditioner reduces to a diagonal block and a grounded Laplacian on a contracted cut hierarchy.

The draft permits integral lower and upper bounds in $[0,U]$, integral balances and integral costs in $[-C,C]$. For $N=2+n+m+U+C$, it claims $(n+m)\log^{O(1)}N$ work and $\sqrt{1+m}\log^{O(1)}N$ depth with high probability.

### [C.2 · ℓ₂ IPM with adaptive electrical data structures](exact-min-cost-flow/l2-ipm/README.md)

**Theorem I1.2.** On directed multigraphs with polynomially bounded integral capacities, costs and demands, the algorithm returns an optimal integral flow or a violated cut. Both types of output admit deterministic verification. In the exact real-arithmetic model, work is $\widetilde O(m)$ and depth is $\widetilde O(\sqrt m)$ in expectation and with high probability. Reading separately listed isolated vertices adds their input size to the work.

The five TeX sources share a directory so the first can include the other four as a single volume. Within this series, I, P, D, S and A identify papers. In particular, paper D concerns voltage updates and paper A supplies common tools.

| Paper | PDF and source | Principal result | Uses |
| --- | --- | --- | --- |
| I | [PDF](exact-min-cost-flow/l2-ipm/01-min-cost-flow.pdf) · [`01-min-cost-flow.tex`](exact-min-cost-flow/l2-ipm/01-min-cost-flow.tex) | Theorems I1.1 and I1.2 give the interior-point reduction and a certified exact minimum-cost flow algorithm. | P, D |
| P | [PDF](exact-min-cost-flow/l2-ipm/02-primal.pdf) · [`02-primal.tex`](exact-min-cost-flow/l2-ipm/02-primal.tex) | Theorem P1.1 maintains feasible currents with bounded energy and controls the circulation introduced by updates. | S, A |
| D | [PDF](exact-min-cost-flow/l2-ipm/03-dual.pdf) · [`03-dual.tex`](exact-min-cost-flow/l2-ipm/03-dual.tex) | Theorem D1.1 provides voltage increments, their exact gain and reports of signed slack changes. | S, A |
| S | [PDF](exact-min-cost-flow/l2-ipm/04-schur.pdf) · [`04-schur.tex`](exact-min-cost-flow/l2-ipm/04-schur.tex) | Theorem S1.1 approximates terminal Schur complements with a bounded number of edits per adaptive batch. | A |
| A | [PDF](exact-min-cost-flow/l2-ipm/05-adaptive-tools.pdf) · [`05-adaptive-tools.tex`](exact-min-cost-flow/l2-ipm/05-adaptive-tools.tex) | Sections A1–A4 treat confidence bounds, adaptive choices, terminal walks and expander pruning. | Independent |

**Reading order for C.2.** Begin with I for the optimization theorem. To follow the proof dependencies, read A, then S, then P and D in either order, and finally I. The notes [C.2.2 · Primal currents and dual voltages](exact-min-cost-flow/l2-ipm/currents-and-voltages/README.md) and [C.2.3 · Schur complements under adaptive updates](exact-min-cost-flow/l2-ipm/adaptive-graph-algorithms/README.md) specify the schedules, error bounds and permitted feedback. Section I5 verifies these hypotheses along the $\ell_2$ IPM trajectory.

#### [C.2.1 · Fully dynamic effective resistance and electrical energy](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/README.md)

[PDF](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/worst-case-adaptive-effective-resistance.pdf) · [TeX](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/worst-case-adaptive-effective-resistance.tex) · [Supporting manuscripts](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/MANUSCRIPTS.md)

**A separate result from the work on the $\ell_2$ IPM** gives a fully dynamic $(1+\varepsilon)$-approximate oracle for effective resistance and electrical energy. Starting with $m_0$ edges on $n$ named vertices, preprocessing costs $(m_0+n)n^{o(1)}$. Every edge insertion, deletion, pairwise resistance query and energy query for a demand of polylogarithmic support costs

$$
\exp\!\bigl(O((\log(2n))^{3/4})\bigr)=n^{o(1)}
\quad\text{word operations in the worst case}.
$$

For fixed $0<\beta<1/10$ and $(\log(2n))^{-\beta}\le\varepsilon\le1$, all answers are simultaneously correct with high probability over polynomially many operations on polylogarithmic-bit inputs. An adaptive adversary may choose each operation from all previous answers. Infeasible demands have infinite energy.

The fully dynamic result builds on [*Incremental All-Pairs Effective Resistance in Almost-Linear Time*](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/background/energy/references/839-2.pdf), [STOC 2027 submission 839](https://sigact-stoc.github.io/stoc2027/) by Goranci, Kyng, Probst Gutenberg, Zhao and Zöcklein. Their insertion-only result gives amortized bounds against an oblivious adversary.

## D · Approximate undirected minimum-cost flow

[PDF](approximate-min-cost-flow/area-polylog-flow.pdf) · [`area-polylog-flow.tex`](approximate-min-cost-flow/area-polylog-flow.tex)

Let $B$ map signed flows to net inflow. For feasible demand $d$, positive integer capacities $u$, nonnegative integer lengths $\ell$ and $0<\varepsilon\le1$, let $\operatorname{OPT}(d)$ be the least cost under the original capacities. For polynomially bounded capacities and lengths, the claimed output satisfies, with high probability,

$$
\begin{gathered}
Bf=d,\qquad |f_e|\le(1+\varepsilon)u_e\quad(e\in E),\\
\sum_{e\in E}\ell_e |f_e|\le(1+\varepsilon)\operatorname{OPT}(d).
\end{gathered}
$$

Demand balance is exact. The two multiplicative allowances apply to edge congestion and cost. The area-convex solver and recursive graph construction use $\widetilde O(m/\varepsilon)$ work and $\widetilde O(1/\varepsilon)$ depth in the parallel arithmetic model, excluding the cost of reading isolated vertices.

## E · Further graph algorithms and lower bounds

### [E.1 · Counterexamples for cut and flow vertex sparsifiers](vertex-sparsifiers/README.md)

[PDF](vertex-sparsifiers/terminal-cut-counterexamples.pdf) · [`terminal-cut-counterexamples.tex`](vertex-sparsifiers/terminal-cut-counterexamples.tex)

[Moitra’s Open Question 2](https://people.csail.mit.edu/moitra/docs/sicomp-moitra.pdf#page=24) asks whether adding $k^{O(1)}$ nonterminals can improve the approximation of terminal cuts. The draft addresses a stronger requirement.

**Can every $k$-terminal graph be compressed to $\operatorname{poly}(k,1/\varepsilon)$ vertices while preserving every terminal minimum cut within a factor $1+\varepsilon$?** [Chen et al., Section 4.2.1](https://arxiv.org/pdf/2005.02368#page=24) and [Liu, Section 1](https://arxiv.org/pdf/2011.15101#page=2) pose this question. The draft gives a **negative answer**, even allowing polynomial dependence on $\log n$ and arbitrary Steiner vertices.

The first family requires $2^{\Omega(\sqrt{k})}$ Steiner vertices at error $\Theta(k^{-5/2})$. The second has $m$ vertices, $m$ edges and $\lfloor m^c\rfloor$ terminals for fixed $0<c<1$. At two-sided error $\Theta((\log m)^{-6})$, both the vertex and edge lower bounds are $\Omega(m/\log^2 m)$ for weighted inputs and $\Omega(m/\log^4 m)$ for unweighted inputs. [The theorem note](vertex-sparsifiers/README.md) derives the corresponding multicommodity-flow bounds. Both constructions use vanishing error and leave the fixed-error case open.

### [E.2 · A short, self-contained proof that bipartite matching is in NC](bipartite-matching/README.md)

[PDF](bipartite-matching/matching-by-parity-self-contained.pdf) · [`matching-by-parity-self-contained.tex`](bipartite-matching/matching-by-parity-self-contained.tex)

**The self-contained proof fits on three pages.** Sections 1–5 give a deterministic $\mathrm{NC}^3$ algorithm for bipartite matching. For $K_{n,n}$ with polynomially bounded integer costs, it finds a minimum-cost perfect matching with polynomial work and $O(\log^3(2n))$ bit depth. The same bounds hold for maximum-cardinality matching by assigning unit cost to missing edges and zero cost to original edges. Page 4 contains a worked example and historical context.

### [E.3 · Decremental maximum-flow value](decremental-max-flow/README.md)

[PDF](decremental-max-flow/level-smoothing.pdf) · [`level-smoothing.tex`](decremental-max-flow/level-smoothing.tex)

For a connected undirected unit-capacity graph undergoing online edge deletions, the fixed-demand test uses $\widetilde O(m/\varepsilon^2)$ total time. For a fixed pair $s,t$, the value estimates satisfy $F_i/(1+\varepsilon)\le\widehat F_i\le F_i$ simultaneously over the deletion sequence with high probability, in $\widetilde O(m/\varepsilon^3)$ total time. Here $F_i$ is the maximum-flow value after update $i$.

### [E.4 · Minimum-degree spanning trees](minimum-degree-spanning-trees/README.md)

[PDF](minimum-degree-spanning-trees/main%2854%29.pdf) · [`main(54).tex`](minimum-degree-spanning-trees/main%2854%29.tex)

For a connected undirected graph, write $\Delta^\star$ for the minimum possible maximum degree of a spanning tree. The Las Vegas algorithm always returns a tree of maximum degree at most $\Delta^\star+1$ in $m^{1+o(1)}$ expected time. Its reduction uses general-graph maximum-cardinality matching.
