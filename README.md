# Graph algorithms

**Project contributors**

[Rasmus Kyng](https://rasmuskyng.com/) · [Maximilian Probst Gutenberg](https://sites.google.com/view/maximilianprobst/) · [Ioannis Dorkofikis](https://algopt.inf.ethz.ch/index.html) · [Aurelio Sulser](https://inf.ethz.ch/utils/search.MjQ3NzQ3.html) · [Gernot Zöcklein](https://gzoeck.github.io/)

> **Development history.** Astra 6.3 obtained each result presented here in one shot, with two exceptions. The [primal-dual ℓ₂ IPM for exact minimum-cost flow](exact-min-cost-flow/l2-ipm/README.md) and [fully dynamic effective resistance and electrical energy](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/README.md) came from a month-long collaboration between human researchers and Astra.

This collection studies routing, flow, spanning trees, matching and the limits of graph compression. Follow each problem link for the theorem claimed in the manuscript, its hypotheses and its computational model. Each section links to the PDFs and TeX sources.

The manuscripts propose two families of interior-point methods (IPMs) for **exact directed minimum-cost flow**. For polynomially bounded integral inputs, the anchored IPM has two versions with $\widetilde O(n+m)$ work. Their respective depth bounds are $\widetilde O(\sqrt m)$ and $\widetilde O(\sqrt n)$. The primal-dual $\ell_2$ IPM uses dynamic Schur complement data structures and achieves $\widetilde O(\sqrt m)$ depth. Exact maximum flow follows as a corollary.

## Problems and main results

| Problem | Main guarantee |
| --- | --- |
| [A · Oblivious routing](oblivious-routing/README.md) | **$(2+o(1))\ln n$ competitive ratio.** Construction and each application use only $\widetilde O(1)$ approximate Laplacian solves. Construction takes $\widetilde O(m)$ expected work and each application takes $\widetilde O(m)$ work. |
| [B · Uniform spanning trees](uniform-spanning-trees/README.md) | **Uniform sampling is exact and takes near-linear expected work and polylogarithmic expected depth.** It uses essentially $\widetilde O(1)$ approximate Laplacian solves per tree. |
| [C · Exact directed minimum-cost flow](exact-min-cost-flow/README.md) | An optimal integral flow or a determination of infeasibility in near-linear work |
| [C.1 · Anchored IPM](exact-min-cost-flow/anchored-ipm/README.md) | Both versions use $\widetilde O(n+m)$ work. The [arc bound](exact-min-cost-flow/anchored-ipm/parallel-depth.pdf) is $\widetilde O(\sqrt m)$ and the [vertex bound](exact-min-cost-flow/anchored-ipm/Vertex_Depth_Anchored_Flow.pdf) is $\widetilde O(\sqrt n)$. |
| [C.2 · Primal-dual ℓ₂ IPM](exact-min-cost-flow/l2-ipm/README.md) | $\widetilde O(m)$ work for $n=O(m)$ and $\widetilde O(\sqrt m)$ depth using dynamic Schur complement data structures for primal currents and dual voltages under adaptive updates |
| [C.2.1 · Fully dynamic effective resistance and electrical energy](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/README.md) | **$n^{o(1)}$ worst-case time per update and query** for $(1+\varepsilon)$ approximation against an adaptive adversary |
| [D · Approximate undirected minimum-cost flow](approximate-min-cost-flow/README.md) | Exact demand balance in $\widetilde O(m/\varepsilon)$ work and $\widetilde O(1/\varepsilon)$ depth, with cost and congestion factors $1+\varepsilon$ |
| [E.1 · Vertex sparsifiers](vertex-sparsifiers/README.md) | **Negative answer to the polynomial-size question** for approximate terminal cuts, even with unrestricted Steiner vertices. The lower bounds extend to fractional multicommodity flows |
| [E.2 · Bipartite matching](bipartite-matching/README.md) | **A self-contained three-page proof** that bipartite matching is in deterministic $\mathrm{NC}^3$ |
| [E.3 · Decremental maximum flow](decremental-max-flow/README.md) | Fixed-pair value estimates in $\widetilde O(m/\varepsilon^3)$ total time on connected unit-capacity graphs |
| [E.4 · Minimum-degree spanning trees](minimum-degree-spanning-trees/README.md) | Maximum degree at most $\Delta^\star+1$ in $m^{1+o(1)}$ expected time |

Unless a statement specifies otherwise, $n$ counts vertices and $m$ counts edges or arcs. Work counts all operations, and depth measures the longest chain of dependent operations. The notation $\widetilde O$ suppresses polylogarithmic factors specified in each result. A bound of $m^{1+o(1)}$ allows subpolynomial overhead.

## A · Oblivious routing via Laplacian solves

[Theorem 1.1](oblivious-routing/README.md) · [PDF](oblivious-routing/electrical-oblivious-routing.pdf) · [TeX](oblivious-routing/electrical-oblivious-routing.tex)

**The multicommodity congestion ratio is at most $2\ln n+O((\ln n)^{2/3})=(2+o(1))\ln n$.** For a connected undirected graph with positive capacities, randomized preprocessing constructs a linear map that routes every balanced demand exactly. With high probability the bound holds simultaneously for every finite list of demands.

The only solver required is an approximate Laplacian solver. With $L=\ln(2m)$, preprocessing uses $O(L^7)$ solver operations, including the final refinement in Appendix A. Applying the router or its transpose uses $O(L^4)$ inverse applications. All randomness is confined to preprocessing.

## B · Uniform spanning trees

[Sampling theorem](uniform-spanning-trees/README.md) · [PDF](uniform-spanning-trees/ust-torus.pdf) · [TeX](uniform-spanning-trees/ust-torus.tex)

**The algorithm samples a spanning tree from the exact uniform distribution in near-linear expected work and polylogarithmic expected depth.** It uses essentially $\widetilde O(1)$ approximate Laplacian solves per tree.

For a connected unweighted undirected graph on $n\ge2$ vertices, each spanning tree has probability $1/|\mathcal T(G)|$, where $\mathcal T(G)$ is the set of spanning trees. Each solve applies a constant-quality Laplacian preconditioner to one vector. Including auxiliary probes, the sampler uses $O(\log^2(2m/\varepsilon))$ applications in expectation and with probability at least $1-\varepsilon$.

Let $K=\lceil C\log(2m/\varepsilon)\rceil$ for a sufficiently large constant $C$ and $0<\varepsilon<1/2$, with $h=\log(2K)$ and $g=\log(2h)$. The arithmetic bounds are

$$
O(mK^3h^2g)\ \text{work},\qquad O(K^3h^2)\ \text{depth}.
$$

The exact sampler attains these bounds in expectation and with probability at least $1-\varepsilon$. Its capped variant always obeys the resource bounds and has total variation error at most $\varepsilon$. Both use $O(K)$ preconditioner constructions. The [sampling theorem](uniform-spanning-trees/README.md) explains the rare correction step for exact sampling.

## C · Exact parallel minimum-cost flow in directed graphs

For polynomially bounded integral capacities, costs and balances, each algorithm seeks an optimal integral flow or establishes infeasibility. The [exact flow overview](exact-min-cost-flow/README.md) compares the guarantees and derives exact maximum flow by adding a return arc of cost $-1$.

### [C.1 · Anchored IPM](exact-min-cost-flow/anchored-ipm/README.md)

Both versions claim $\widetilde O(n+m)$ work with high probability. Their depth bounds depend on different graph parameters.

- **C.1.1 · Arc count.** The [first paper](exact-min-cost-flow/anchored-ipm/parallel-depth.pdf) gives $\widetilde O(\sqrt m)$ depth. The novel anchored IPM uses a static hierarchical congestion approximator and parallel Laplacian solves without advanced dynamic graph data structures. [TeX source](exact-min-cost-flow/anchored-ipm/parallel-depth.tex)
- **C.1.2 · Vertex count.** The [second paper](exact-min-cost-flow/anchored-ipm/Vertex_Depth_Anchored_Flow.pdf) gives $\widetilde O(\sqrt n)$ depth. The sparse case combines damping and local barriers with a static cut hierarchy and parallel Laplacian solves. Section 29 describes the separate dense case. [TeX source](exact-min-cost-flow/anchored-ipm/Vertex_Depth_Anchored_Flow.tex)

### [C.2 · Primal-dual ℓ₂ IPM](exact-min-cost-flow/l2-ipm/README.md)

**Dynamic Schur complement data structures** maintain sparse spectral approximations of terminal Schur complements under adaptive updates. They support the primal current and dual voltage computations. A scalar gain test selects the step.

**Theorem I1.2.** On directed multigraphs with polynomially bounded integral capacities, costs and demands, the algorithm returns an optimal integral flow or a violated cut. Both types of output admit deterministic verification. In the exact real-arithmetic model, work is $\widetilde O(m)$ and depth is $\widetilde O(\sqrt m)$ in expectation and with high probability. Reading separately listed isolated vertices adds their input size to the work.

The five TeX sources share a directory so the first can include the other four as a single volume. Within this series, I, P, D, S and A identify papers. In particular, paper D concerns voltage updates and paper A supplies common tools.

| Paper | PDF and source | Principal result | Uses |
| --- | --- | --- | --- |
| I | [PDF](exact-min-cost-flow/l2-ipm/01-min-cost-flow.pdf) · [`01-min-cost-flow.tex`](exact-min-cost-flow/l2-ipm/01-min-cost-flow.tex) | Theorems I1.1 and I1.2 give the interior-point reduction and a certified exact minimum-cost flow algorithm. | P, D |
| P | [PDF](exact-min-cost-flow/l2-ipm/02-primal.pdf) · [`02-primal.tex`](exact-min-cost-flow/l2-ipm/02-primal.tex) | Theorem P1.1 maintains feasible currents with bounded energy and controls the circulation introduced by updates. | S, A |
| D | [PDF](exact-min-cost-flow/l2-ipm/03-dual.pdf) · [`03-dual.tex`](exact-min-cost-flow/l2-ipm/03-dual.tex) | Theorem D1.1 provides voltage increments, their exact gain and reports of signed slack changes. | S, A |
| S | [PDF](exact-min-cost-flow/l2-ipm/04-schur.pdf) · [`04-schur.tex`](exact-min-cost-flow/l2-ipm/04-schur.tex) | Theorem S1.1 maintains approximate Schur complements with a bounded number of edits per adaptive batch. | A |
| A | [PDF](exact-min-cost-flow/l2-ipm/05-adaptive-tools.pdf) · [`05-adaptive-tools.tex`](exact-min-cost-flow/l2-ipm/05-adaptive-tools.tex) | Sections A1–A4 treat confidence bounds, adaptive choices, terminal walks and expander pruning. | Independent |

**Reading order for C.2.** Begin with I for the optimization theorem. To follow the proof dependencies, read A, then S, then P and D in either order, and finally I. The notes [C.2.2 · Primal currents and dual voltages](exact-min-cost-flow/l2-ipm/currents-and-voltages/README.md) and [C.2.3 · Dynamic Schur complements under adaptive updates](exact-min-cost-flow/l2-ipm/adaptive-graph-algorithms/README.md) specify the schedules, error bounds and permitted feedback. Section I5 verifies these hypotheses along the primal-dual $\ell_2$ IPM trajectory.

#### [C.2.1 · Fully dynamic effective resistance and electrical energy](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/README.md)

[PDF](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/worst-case-adaptive-effective-resistance.pdf) · [TeX](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/worst-case-adaptive-effective-resistance.tex) · [Supporting manuscripts](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/MANUSCRIPTS.md)

**A separate result from the work on the primal-dual $\ell_2$ IPM** gives a fully dynamic $(1+\varepsilon)$-approximate oracle for effective resistance and electrical energy. Starting with $m_0$ edges on $n$ named vertices, preprocessing costs $(m_0+n)n^{o(1)}$. Every edge insertion, deletion, pairwise resistance query and energy query for a demand of polylogarithmic support costs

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
