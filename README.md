# Graph algorithms

> **The one-shot results are unverified. We make no claim of ownership over these results and welcome anyone to independently write them up, verify them, and publish their findings.**
>
> The primal-dual ℓ₂ IPM and its companion results (A.2) are only partially verified. Some parts of the proofs received more scrutiny than others during development.

**Project contributors**

[Rasmus Kyng](https://rasmuskyng.com/) · [Maximilian Probst Gutenberg](https://sites.google.com/view/maximilianprobst/) · [Ioannis Dorkofikis](https://algopt.inf.ethz.ch/index.html) · [Aurelio Sulser](https://inf.ethz.ch/utils/search.MjQ3NzQ3.html) · [Wuwei Yuan](https://ywwywwyww.github.io/) · [Gernot Zöcklein](https://gzoeck.github.io/)

> **Development history.** Astra 6.3 obtained each result added through December 30, 2026 in one shot, with two exceptions. The [primal-dual ℓ₂ IPM for exact minimum-cost flow](exact-min-cost-flow/l2-ipm/README.md) and [fully dynamic effective resistance and electrical energy](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/README.md) came from a month-long collaboration between human researchers and Astra.

Each problem note states the theorem claimed in the manuscript, its hypotheses and its computational model. Each section links to the PDFs and TeX sources.

For **parallel directed reachability**, the [January 1 revision of J.1](parallel-reachability/reachability/README.md) lowers the leading depth exponent from [approximately 0.1144](parallel-reachability/archive/2026-12-30/README.md) to **$2/27\approx 0.0741$** with almost-linear work, even on sparse graphs.

For **exact directed maximum flow** with polynomially bounded nonnegative integer capacities, [Section A.3](exact-min-cost-flow/deterministic-max-flow/README.md) claims **deterministic worst-case time $O((m+n)\log^{O(1)}n)$**. The parallel algorithm in [Section L](parallel-max-flow/README.md) gives $\widetilde{O}(m+n)$ work and $O(n^{1/2-\varepsilon})$ depth jointly with high probability at every density. Both return an integral maximum flow and a minimum $s$–$t$ cut.

For **directed global and rooted minimum cut** with polynomially bounded positive integer capacities, [Section N](directed-global-min-cut/README.md) gives a deterministic reduction to integral maximum flow. It yields almost-linear time with published flow algorithms and near-linear time assuming the [maximum-flow bound in A.3](exact-min-cost-flow/deterministic-max-flow/main.pdf#page=3).

For **exact directed minimum-cost flow** with polynomially bounded integral data, the proposed algorithm achieves **$\widetilde{O}(\sqrt{n})$ depth at every graph density** with $\widetilde{O}(n+m)$ work. It combines a novel anchored interior-point method (IPM) for sparse graphs with an existing solver for dense graphs. A separate primal-dual $\ell_2$ IPM uses dynamic Schur complement data structures. Exact maximum flow follows as a corollary.

For **directed maximum flow with arbitrary nonnegative real capacities**, [Section K](strongly-polynomial-max-flow/README.md) proposes a deterministic, strongly polynomial algorithm that computes an exact maximum flow and a minimum cut in **$m^{1+o(1)}$ time**.

## Problems and main results

| Problem | Main guarantee |
| --- | --- |
| [A · Exact directed minimum-cost flow and maximum flow](exact-min-cost-flow/README.md) | Near-linear parallel work for minimum-cost flow (A.1 and A.2) and deterministic near-linear worst-case time for maximum flow (A.3). |
| [A.1 · Anchored IPM](exact-min-cost-flow/anchored-ipm/README.md) | **$\widetilde{O}(\sqrt{n})$ depth at every graph density** with $\widetilde{O}(n+m)$ work. |
| [A.2 · Primal-dual ℓ₂ IPM](exact-min-cost-flow/l2-ipm/README.md) | $\widetilde{O}(m)$ work and $\widetilde{O}(\sqrt{m})$ depth using dynamic Schur complement data structures for primal currents and dual voltages under adaptive updates |
| [A.2.1 · Fully dynamic effective resistance and electrical energy](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/README.md) | **$n^{o(1)}$ worst-case time per update and query** for $(1+\varepsilon)$ approximation against an adaptive adversary |
| [A.3 · Deterministic exact maximum flow](exact-min-cost-flow/deterministic-max-flow/README.md) | An integral maximum flow and a minimum $s$–$t$ cut in **$O((m+n)\log^{O(1)}n)$ worst-case time** for polynomially bounded nonnegative integer capacities. |
| [B · Weighted and uniform spanning-tree sampling](uniform-spanning-trees/README.md) | **Exact sampling in weighted graphs takes near-linear expected work and polylogarithmic expected depth on a word RAM with $\Theta(\log n)$-bit words.** It uses essentially $\widetilde{O}(1)$ approximate Laplacian solves per tree. |
| [C · Approximate capacitated undirected minimum-cost flow](approximate-min-cost-flow/README.md) | The flow meets demand exactly, uses at most 1 + ε times the capacity of each edge and is at most (1 + ε) OPT in length. The algorithm uses $\widetilde{O}(m/\varepsilon)$ work and $\widetilde{O}(1/\varepsilon)$ depth. |
| [D · Oblivious routing for ℓ∞ and ℓ₁](oblivious-routing/README.md) | D.1 and D.2 give competitive bounds with **leading term $2\ln n$** and polylogarithmic depth. D.3 gives **linear-time ℓ∞ routing** for weighted graphs with a polynomial capacity ratio. |
| [D.1 · ℓ∞ oblivious routing for multicommodity congestion](oblivious-routing/linf/README.md) | **$(2+o(1))\ln n$** competitive ratio with $\widetilde{O}(m)$ expected construction work and $\widetilde{O}(m)$ work per application. |
| [D.2 · ℓ₁ oblivious routing for minimum-cost transshipment](oblivious-routing/l1/README.md) | Competitive ratio **at most $2\ln n$** with $\widetilde{O}(m)$ work for construction and each application on a word PRAM. |
| [D.3 · Linear-time ℓ∞ oblivious routing and a single weighted Laplacian](oblivious-routing/linear-time/README.md) | **$n^{o(1)}$-competitive** for $u_{\max}/u_{\min}\le n^{O(1)}$. **$O(m)$ work** to construct and to apply, with $n^{o(1)}$ and polylogarithmic depth, respectively. The same preprocessing gives conductances for **one Laplacian solve per demand**. |
| [E · Constructive bipartite matching](bipartite-matching/README.md) | **Outputs the edges of a maximum-cardinality matching in deterministic $\mathrm{NC}^3$.** The elementary, self-contained proof fits in three pages and uses no coding theory. |
| [F · Vertex sparsifiers](vertex-sparsifiers/README.md) | **No size bound polynomial in $k$ and $1/\varepsilon$** even with unrestricted Steiner vertices and success probability $1-n^{-10}$ for each fixed terminal cut. The flow lower bounds concern simultaneous preservation of all demands. |
| [G · Minimum-degree spanning trees](minimum-degree-spanning-trees/README.md) | Maximum degree at most $\Delta^\star+1$ in $m^{1+o(1)}$ expected time via a **direct reduction to $O(\log^2 m)$ maximum matching instances** on general graphs of size $O(m\log n)$ each. |
| [H · Decremental maximum flow](decremental-max-flow/README.md) | Fixed-pair value estimates in $\widetilde{O}(m/\varepsilon^3)$ total time on connected unit-capacity graphs |
| [I · Conditional hardness of high-accuracy Fiedler vectors](laplacian-precision/README.md) | **Sparse linear systems reduce to Fiedler vectors** on connected, simple, unweighted regular graphs. A truly subquadratic vector algorithm with polylogarithmic dependence on precision gives a truly subquadratic solver for polynomially conditioned systems with $\widetilde O(n)$ nonzeros. |
| [J · Parallel directed reachability and shortest paths](parallel-reachability/README.md) | **Almost-linear work and sub-square-root depth at every density**, including sparse directed graphs. Both algorithms always return exact answers. |
| [J.1 · Single-source reachability](parallel-reachability/reachability/README.md) | **$n^{2/27+o(1)}$ depth with $2/27\approx 0.0741$** and $(n+m)n^{o(1)}$ work simultaneously with high probability. |
| [J.2 · Exact BFS and signed-integer SSSP](parallel-reachability/sssp/README.md) | **$O(n^{1/2-1/215})$ depth** with high probability and $(m+n)2^{O(\sqrt{\log n})}$ work on every run for polynomially bounded signed integer weights. |
| [K · Strongly polynomial maximum flow](strongly-polynomial-max-flow/README.md) | Exact directed maximum flow and a minimum cut in **$m^{1+o(1)}$ deterministic time** for arbitrary finite nonnegative real capacities. |
| [L · Exact parallel maximum flow and minimum cut](parallel-max-flow/README.md) | **$\widetilde{O}(m+n)$ work and $O(n^{1/2-\varepsilon})$ depth** jointly with high probability at every density, for polynomially bounded nonnegative integer capacities and an absolute constant $\varepsilon>0$. |
| [N · Directed global and rooted minimum cut](directed-global-min-cut/README.md) | **Deterministic reduction to integral maximum flow** with $O_{c_0}((m+n)\log^{20}(2n))$ total flow input size and additional work for positive integer capacities at most $n^{c_0}$. |

Unless a statement specifies otherwise, $n$ counts vertices and $m$ counts edges or arcs. Work counts all operations, and depth measures the longest chain of dependent operations. **Near-linear** bounds allow polylogarithmic overhead, which $\widetilde{O}$ suppresses. **Almost-linear** bounds such as $m^{1+o(1)}$ allow subpolynomial overhead.

## [A · Exact minimum-cost flow and maximum flow in directed graphs](exact-min-cost-flow/README.md)

For polynomially bounded integral capacities, costs and balances, A.1 and A.2 find a minimum-cost integral flow or establish infeasibility. Both also solve maximum flow by [adding a return arc of cost $-1$](exact-min-cost-flow/README.md#corollary--exact-maximum-flow). A.3 solves maximum flow directly and returns a minimum cut.

### [A.1 · Anchored IPM](exact-min-cost-flow/anchored-ipm/README.md)

**The algorithm achieves $\widetilde{O}(n+m)$ work and $\widetilde{O}(\sqrt{n})$ depth at every graph density** with high probability. On sparse graphs, the anchored IPM combines damping and local barriers with a static hierarchical congestion approximator and parallel Laplacian solves. It requires no advanced dynamic graph data structures in this regime. On dense graphs, Section 29 uses [Theorem 1.2 of van den Brand, Gholizadeh, Jiang and de Vos](https://arxiv.org/pdf/2503.13274#page=4).

[Main theorem](exact-min-cost-flow/anchored-ipm/Vertex_Depth_Anchored_Flow.pdf) · [TeX source](exact-min-cost-flow/anchored-ipm/Vertex_Depth_Anchored_Flow.tex) · [Earlier anchored dynamics](exact-min-cost-flow/anchored-ipm/parallel-depth.pdf) · [TeX source](exact-min-cost-flow/anchored-ipm/parallel-depth.tex)

### [A.2 · Primal-dual ℓ₂ IPM](exact-min-cost-flow/l2-ipm/README.md)

**Dynamic Schur complement data structures** maintain sparse spectral approximations of terminal Schur complements under adaptive updates. They support the primal current and dual voltage computations. A scalar gain test selects the step.

**Theorem I1.2.** On directed multigraphs with polynomially bounded integral capacities, costs and demands, the algorithm returns an optimal integral flow or a violated cut. Both types of output admit deterministic verification. In the exact real-arithmetic model, work is $\widetilde{O}(m)$ and depth is $\widetilde{O}(\sqrt{m})$ in expectation and with high probability. Reading separately listed isolated vertices adds their input size to the work.

The five TeX sources share a directory so the first can include the other four as a single volume. Within this series, I, P, D, S and A identify papers. In particular, paper D concerns voltage updates and paper A supplies common tools.

| Paper | PDF and source | Principal result | Uses |
| --- | --- | --- | --- |
| I | [PDF](exact-min-cost-flow/l2-ipm/01-min-cost-flow.pdf) · [`01-min-cost-flow.tex`](exact-min-cost-flow/l2-ipm/01-min-cost-flow.tex) | Theorems I1.1 and I1.2 give the interior-point reduction and a certified exact minimum-cost flow algorithm. | P, D |
| P | [PDF](exact-min-cost-flow/l2-ipm/02-primal.pdf) · [`02-primal.tex`](exact-min-cost-flow/l2-ipm/02-primal.tex) | Theorem P1.1 maintains feasible currents with bounded energy and controls the circulation introduced by updates. | S, A |
| D | [PDF](exact-min-cost-flow/l2-ipm/03-dual.pdf) · [`03-dual.tex`](exact-min-cost-flow/l2-ipm/03-dual.tex) | Theorem D1.1 provides voltage increments, their exact gain and reports of signed slack changes. | S, A |
| S | [PDF](exact-min-cost-flow/l2-ipm/04-schur.pdf) · [`04-schur.tex`](exact-min-cost-flow/l2-ipm/04-schur.tex) | Theorem S1.1 maintains approximate Schur complements with a bounded number of edits per adaptive batch. | A |
| A | [PDF](exact-min-cost-flow/l2-ipm/05-adaptive-tools.pdf) · [`05-adaptive-tools.tex`](exact-min-cost-flow/l2-ipm/05-adaptive-tools.tex) | Sections A1–A4 treat confidence bounds, adaptive choices, terminal walks and expander pruning. | Independent |

**Reading order for A.2.** Begin with I for the optimization theorem. To follow the proof dependencies, read A, then S, then P and D in either order, and finally I. The notes [A.2.2 · Primal currents and dual voltages](exact-min-cost-flow/l2-ipm/currents-and-voltages/README.md) and [A.2.3 · Dynamic Schur complements under adaptive updates](exact-min-cost-flow/l2-ipm/adaptive-graph-algorithms/README.md) specify the schedules, error bounds and permitted feedback. Section I5 verifies these hypotheses along the primal-dual $\ell_2$ IPM trajectory.

#### [A.2.1 · Fully dynamic effective resistance and electrical energy](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/README.md)

[PDF](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/worst-case-adaptive-effective-resistance.pdf) · [TeX](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/worst-case-adaptive-effective-resistance.tex) · [Supporting manuscripts](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/MANUSCRIPTS.md)

**A separate result from the work on the primal-dual $\ell_2$ IPM** gives a fully dynamic $(1+\varepsilon)$-approximate oracle for effective resistance and electrical energy. Starting with $m_0$ edges on $n$ named vertices, preprocessing costs $(m_0+n)n^{o(1)}$. Every edge insertion, deletion, pairwise resistance query and energy query for a demand of polylogarithmic support costs

```math
\exp(O((\log(2n))^{3/4}))=n^{o(1)}
\quad\text{word operations in the worst case}.
```

For fixed $0 < \beta < 1/10$ and $(\log(2n))^{-\beta}\le\varepsilon\le1$, all answers are simultaneously correct with high probability over polynomially many operations on polylogarithmic-bit inputs. An adaptive adversary may choose each operation from all previous answers. Infeasible demands have infinite energy.

The fully dynamic result builds on [*Incremental All-Pairs Effective Resistance in Almost-Linear Time*](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/background/energy/references/839-2.pdf), [STOC 2027 submission 839](https://sigact-stoc.github.io/stoc2027/) by Goranci, Kyng, Probst Gutenberg, Zhao and Zöcklein. Their insertion-only result gives amortized bounds against an oblivious adversary.

### [A.3 · Deterministic exact maximum flow in near-linear time](exact-min-cost-flow/deterministic-max-flow/README.md)

Contributed by [Wuwei Yuan](https://ywwywwyww.github.io/).

[Theorem 1.1](exact-min-cost-flow/deterministic-max-flow/main.pdf#page=3) · [PDF](exact-min-cost-flow/deterministic-max-flow/main.pdf) · [TeX source](exact-min-cost-flow/deterministic-max-flow/main.tex) · [Bibliography](exact-min-cost-flow/deterministic-max-flow/references.bib) · [Algorithm](exact-min-cost-flow/deterministic-max-flow/main.pdf#page=6)

For distinct terminals $s,t$ and polynomially bounded nonnegative integer capacities, the proposed deterministic algorithm returns an integral maximum flow on the original arcs and a minimum $s$–$t$ cut in **$O((m+n)\log^{O(1)}n)$ worst-case word-RAM time**. It tests integer flow values by reducing the flow on artificial arcs, rounds along Euler tours and verifies optimality against a residual cut.

**Prior work.** [Van den Brand et al., Theorem 1.1](https://arxiv.org/pdf/2309.16629#page=4) give deterministic almost-linear time for the more general minimum-cost flow problem with polynomially bounded integral data. [Wice, Corollary 5.1](https://arxiv.org/pdf/2612.21496v2#page=20) gives near-linear expected time for maximum flow and minimum cut. A.3 claims polylogarithmic overhead deterministically in the worst case, including on sparse graphs.

## [B · Weighted and uniform spanning-tree sampling](uniform-spanning-trees/README.md)

[Sampling theorem](uniform-spanning-trees/README.md) · [PDF](uniform-spanning-trees/weighted-trees.pdf) · [TeX](uniform-spanning-trees/weighted-trees.tex) · [Earlier unweighted paper](uniform-spanning-trees/ust-torus.pdf) · [TeX](uniform-spanning-trees/ust-torus.tex)

**We can sample spanning trees exactly in weighted undirected graphs with near-linear expected work and polylogarithmic expected depth on a randomized word RAM with $\Theta(\log n)$-bit words.** The sampler uses essentially $\widetilde{O}(1)$ approximate Laplacian solves per tree.

Let $G$ have $n\ge 2$ vertices and $m\le n^{O(1)}$ edges with nonnegative rational weights $w_e$. Assume the positive-weight edges connect all vertices and each numerator and denominator has $O(\log n)$ bits. For every spanning tree $T_0$,

```math
\Pr[T=T_0]=\frac{\prod_{e\in T_0}w_e}
{\displaystyle\sum_{S\in\mathcal{T}(G)}\prod_{e\in S}w_e},
```

where $\mathcal{T}(G)$ is the set of spanning trees. Equal positive weights give the exact uniform distribution.

The earlier unweighted result counts exact arithmetic operations. The weighted algorithm accounts for finite precision and rounding. Including preprocessing, it uses $O(m\log^3 n\thinspace(\log\log n)^2\log\log\log n)$ word operations and $O(\log^3 n\thinspace(\log\log n)^2)$ parallel depth in expectation and with high probability. The [theorem statement](uniform-spanning-trees/README.md) gives the dense-graph improvement and the capped variant.

**Previous bounds.** With $\widetilde{O}(m)$ work, [Anari, Liu and Vuong, Corollary 6](https://arxiv.org/pdf/2204.02570#page=6) together with [parallel resistance estimation](https://arxiv.org/pdf/2304.14345#page=16) give $\widetilde{O}(n)$ depth for inverse-polynomial total variation error. [Anari, Hu, Saberi and Schild](https://doi.org/10.4230/LIPIcs.ITCS.2021.83) achieve polylogarithmic expected depth for exact sampling with polynomial work.

## [C · Approximate capacitated undirected minimum-cost flow](approximate-min-cost-flow/README.md)

[PDF](approximate-min-cost-flow/area-polylog-flow.pdf) · [`area-polylog-flow.tex`](approximate-min-cost-flow/area-polylog-flow.tex)

Let $B$ map signed flows to net inflow. For feasible demand $d$, positive integer capacities $u$ and nonnegative integer edge lengths $\ell$, let OPT(d) be the minimum total length of a flow meeting $d$ under the original capacities. For polynomially bounded capacities and lengths and every $0 < \varepsilon\le1$, the algorithm returns, with high probability, a flow $f$ satisfying

```math
Bf=d,\quad
\vert f_e\vert\le (1+\varepsilon)u_e\quad(e\in E),\quad
\sum_{e\in E}\ell_e\vert f_e\vert\le (1+\varepsilon)\thinspace\mathrm{OPT}(d).
```

**The flow meets demand exactly, has congestion at most 1 + ε and is at most (1 + ε) OPT(d) in length.** The area-convex solver and recursive graph construction use $\widetilde{O}(m/\varepsilon)$ work and $\widetilde{O}(1/\varepsilon)$ depth in the parallel arithmetic model, excluding the cost of reading isolated vertices.

**Previous bounds.** [Haeupler et al., Theorem 1.1](https://arxiv.org/pdf/2510.20456#page=5) approximate throughput under a cost budget in $m^{1+o(1)}$ work and $m^{o(1)}$ depth for $\varepsilon > 1/\mathrm{polylog}(n)$. [Kyng and Sulser, Theorem 1.1](https://doi.org/10.4230/LIPIcs.ICALP.2026.136) achieve exact demand balance and both approximation guarantees on unit-capacity, unit-length graphs of conductance $\phi$ in $\widetilde{O}(m/(\varepsilon\phi))$ work and $\widetilde{O}(1/(\varepsilon\phi))$ depth.

## [D · Oblivious routing via Laplacian solves](oblivious-routing/README.md)

Each construction fixes a linear router before seeing any demands. In D.1 and D.2, building the router and applying it or its transpose each take $\widetilde{O}(1)$ parallel depth and $\widetilde{O}(m)$ work. The construction work bound in D.1 holds in expectation. D.3 gives a linear-time construction for graphs with a polynomial capacity ratio.

### [D.1 · ℓ∞ oblivious routing for multicommodity congestion](oblivious-routing/linf/README.md)

[Theorem 1.1](oblivious-routing/linf/README.md) · [PDF](oblivious-routing/linf/electrical-oblivious-routing.pdf) · [TeX](oblivious-routing/linf/electrical-oblivious-routing.tex) · [Word RAM](oblivious-routing/linf/word-ram-oblivious-routing.pdf) · [TeX](oblivious-routing/linf/word-ram-oblivious-routing.tex)

**The multicommodity congestion ratio is at most $2\ln n+O((\ln n)^{2/3})=(2+o(1))\ln n$.** For a connected undirected graph with positive capacities, randomized preprocessing constructs a linear map that routes every balanced demand exactly. With high probability the bound holds simultaneously for every finite list of demands.

In exact real arithmetic, the only solver required is an approximate Laplacian solver. With $L=\ln(2m)$, preprocessing uses $O(L^7)$ solver operations, including the final refinement in Appendix A. Applying the router or its transpose uses $O(L^4)$ inverse applications. All randomness is confined to preprocessing.

**Earlier parallel construction.** [Henzinger, Münk and Räcke, Theorem 2 and Corollary 1 (STOC 2026)](https://arxiv.org/pdf/2511.03716#page=4) construct a hierarchical congestion approximator in **$\widetilde{O}(m)$ work and $\widetilde{O}(1)$ parallel depth**. The approximation factors are $O(\log^2 n\log\log n)$ for one commodity and $O(\log^3 n\log\log n)$ for multiple commodities.

For comparison, we assume that the oblivious routing scheme from [their Lemma 18](https://arxiv.org/pdf/2511.03716#page=58) has the same work and depth bounds as the hierarchy. Under this assumption, the competitive ratio improves from **$O(\log^3 n\log\log n)$ to $(2+o(1))\ln n$**. [Räcke](https://doi.org/10.1145/1374376.1374415) obtained $O(\log n)$ with polynomial preprocessing.

### [D.2 · ℓ₁ oblivious routing for minimum-cost transshipment](oblivious-routing/l1/README.md)

[Theorem 1.1](oblivious-routing/l1/README.md) · [PDF](oblivious-routing/l1/l1-electrical-oblivious-routing.pdf) · [TeX](oblivious-routing/l1/l1-electrical-oblivious-routing.tex)

**The router meets every balanced demand exactly. With high probability, its cost is at most $2\ln n$ times the optimum simultaneously for all demands.** The cost of a flow $f$ is $\sum_e \ell_e\vert f_e\vert$ on a connected undirected graph with positive edge lengths $\ell_e$. The word PRAM bounds assume $m\le n^{O(1)}$, rational lengths with $O(\log n)$-bit numerators and denominators, and word-size dyadic inputs for exact evaluation.

**Prior work and discussion.** [Kyng, Probst Gutenberg and Rieder, Theorem 1.4 (FOCS 2025)](https://arxiv.org/pdf/2510.09124#page=6) achieved the asymptotically tight $O(\log n)$ competitive ratio for ℓ₁ routing in near-linear work and polylogarithmic depth using random-shift decompositions. The manuscript gives an **alternative based on electrical flows**. It keeps the flow on edges of high electrical stretch and electrically reroutes the imbalance from the remaining edges.

### [D.3 · Linear-time ℓ∞ oblivious routing and a single weighted Laplacian](oblivious-routing/linear-time/README.md)

[Theorems 1 and 2](oblivious-routing/linear-time/README.md) · [PDF](oblivious-routing/linear-time/two-theorems-oblivious-routing.pdf) · [TeX](oblivious-routing/linear-time/two-theorems-oblivious-routing.tex)

**We can construct and apply an $n^{o(1)}$-competitive ℓ∞ oblivious router in linear time on weighted graphs.** Assume a connected undirected graph with $m\le n^{O(1)}$ edges and positive capacities $u_e$ satisfying $u_{\max}/u_{\min}\le n^{O(1)}$. Randomized preprocessing takes **$O(m)$ work and $n^{o(1)}$ parallel depth**. With high probability, both outputs below achieve the stated congestion bound simultaneously for every list of demands.

- **Theorem 1 · Linear-time routing.** A fixed linear map routes each balanced demand exactly and deterministically in **$O(m)$ work and polylogarithmic depth**.
- **Theorem 2 · A single weighted Laplacian.** The same preprocessing computes positive conductances in linear time. With only these weights, we can route each demand using **one exact Laplacian solve** on the original graph plus $O(m)$ work. Congestion is measured against the input capacities $u_e$.

**Prior work.** [Goranci, Henzinger, Räcke and Sricharan (SODA 2027)](https://meetings.siam.org/sess/dsp_talk.cfm?p=166126) show that a single $O(\log n)$-competitive electrical routing exists for every capacitated undirected graph. Their abstract gives no construction time. Theorem 2 computes the weights in linear time for the weaker $n^{o(1)}$ guarantee when the capacity ratio is polynomially bounded.

## [E · Constructive bipartite matching in NC](bipartite-matching/README.md)

[PDF](bipartite-matching/matching-by-parity-self-contained.pdf) · [TeX](bipartite-matching/matching-by-parity-self-contained.tex)

**The algorithm outputs the edges of a maximum-cardinality matching in any bipartite graph in deterministic $\mathrm{NC}^3$.** On $K_{n,n}$ with polynomially bounded integer costs, it constructs a minimum-cost perfect matching in polynomial work and $O(\log^3(2n))$ bit depth.

Our **elementary, self-contained proof** fits in just three pages, including the parallel implementation. It uses only integer arithmetic, elementary linear algebra, parity, monotonicity and basic graph theory. It requires **no coding theory**.

[Chatterjee, Ghosh, Gurjar, Raj and Thierauf](https://eccc.weizmann.ac.il/report/2026/100/) previously solved the search problem in deterministic $\mathrm{NC}^3$ by reducing it to computations of optimal matching weights. Here parity and monotonicity turn a nonzero integer kernel vector into edge copies. Repeatedly pairing and selecting copies yields the matching directly.

## [F · Counterexamples for cut and flow vertex sparsifiers](vertex-sparsifiers/README.md)

[PDF](vertex-sparsifiers/terminal-cut-counterexamples.pdf) · [`terminal-cut-counterexamples.tex`](vertex-sparsifiers/terminal-cut-counterexamples.tex)

[Moitra’s Open Question 2](https://people.csail.mit.edu/moitra/docs/sicomp-moitra.pdf#page=24) asks whether adding $k^{O(1)}$ nonterminals can improve the approximation of terminal cuts. The draft addresses a stronger requirement.

**Can every $k$-terminal graph be compressed to $\mathrm{poly}(k,1/\varepsilon)$ vertices while preserving every terminal minimum cut within a factor $1+\varepsilon$?** [Chen et al., Section 4.2.1](https://arxiv.org/pdf/2005.02368#page=24) and [Liu, Section 1](https://arxiv.org/pdf/2011.15101#page=2) pose this question. The draft gives a **negative answer**, even allowing polynomial dependence on $\log n$ and arbitrary Steiner vertices.

The first family requires $2^{\Omega(\sqrt{k})}$ Steiner vertices at error $\Theta(k^{-5/2})$. The second has $m$ vertices, $m$ edges and $\lfloor m^c\rfloor$ terminals for fixed $0 < c < 1$. At two-sided error $\Theta((\log m)^{-6})$, both the vertex and edge lower bounds are $\Omega(m/\log^2 m)$ for weighted inputs and $\Omega(m/\log^4 m)$ for unweighted inputs. Both constructions use vanishing error and leave the fixed-error case open.

**Both cut lower bounds hold even for a [for-each guarantee](vertex-sparsifiers/README.md#for-each-terminal-cuts).** For every fixed $S\subseteq T$, the sampled graph need only preserve that cut within a factor $1+\varepsilon$ with probability at least $1-n^{-10}$. The proof uses only $O(\log^2 n)$ fixed queries. The [multicommodity-flow bounds](vertex-sparsifiers/README.md) assume simultaneous preservation of all demands.

## [G · Minimum-degree spanning trees](minimum-degree-spanning-trees/README.md)

[PDF](minimum-degree-spanning-trees/main%2854%29.pdf) · [`main(54).tex`](minimum-degree-spanning-trees/main%2854%29.tex)

For a connected undirected graph, write $\Delta^\star$ for the minimum possible maximum degree of a spanning tree. The Las Vegas algorithm always returns a tree of maximum degree at most $\Delta^\star+1$ in $m^{1+o(1)}$ expected time.

The additive-one approximation **reduces directly to $O(\log^2 m)$ instances of exact maximum-cardinality matching** on general graphs. Each instance has $O(m\log n)$ vertices and edges in total.

**Previous bound.** [Bhattacharya, Farokhnejad, Saranurak and Wang, Theorem 1.1](https://arxiv.org/pdf/2607.11413v2#page=5) achieve the same $\Delta^\star+1$ guarantee deterministically in $\widehat{O}(m\sqrt{n})$ time, where $\widehat{O}$ hides a factor of $n^{o(1)}$.

## [H · Decremental maximum-flow value](decremental-max-flow/README.md)

[PDF](decremental-max-flow/level-smoothing.pdf) · [`level-smoothing.tex`](decremental-max-flow/level-smoothing.tex)

For a connected undirected unit-capacity graph undergoing online edge deletions, the fixed-demand test uses $\widetilde{O}(m/\varepsilon^2)$ total time. For a fixed pair $s,t$, the value estimates satisfy $F_i/(1+\varepsilon)\le\widehat F_i\le F_i$ simultaneously over the deletion sequence with high probability, in $\widetilde{O}(m/\varepsilon^3)$ total time. Here $F_i$ is the maximum-flow value after update $i$.

**Previous bound.** [Van den Brand et al., Theorem 1.6](https://arxiv.org/pdf/2407.10830#page=6) give a threshold test that implies $m^{1+o(1)}/\varepsilon$ total time for value estimates, even on directed capacitated graphs. For fixed $\varepsilon$, the result here reduces the overhead on unit-capacity undirected graphs to polylogarithmic factors.

## [I · Hardness of computing high-accuracy Fiedler vectors](laplacian-precision/README.md)

[Main theorem](laplacian-precision/README.md) · [PDF](laplacian-precision/Laplacian-precision.pdf#page=9) · [TeX](laplacian-precision/Laplacian-precision.tex)

**Solving a sparse linear system reduces to finding a vector with a nearly optimal Rayleigh quotient.** For the Laplacian $L$ of a connected, simple, unweighted regular graph, it suffices to return a unit vector $y\perp\mathbf 1$ with

```math
y^\top Ly\le(1+\rho)\lambda_2(L)
```

for inverse-polynomial $\rho$. The reduction knows $\lambda_2$ in advance. It recovers the solution from the vector’s coordinates, and either sign gives the same answer.

**Running-time consequence.** Suppose the vector algorithm succeeds with probability at least $2/3$ in $\widetilde O(m^{1+\alpha}\,\mathrm{polylog}(2/\rho))$ time for fixed $0\le\alpha<1$, where $m$ counts graph edges. For a nonsingular real $n\times n$ system with polynomial condition number and $\widetilde O(n)$ nonzeros, this gives inverse-polynomial relative residual and solution error in **$O(n^{2-\delta})$ expected arithmetic time for every fixed $0<\delta<1-\alpha$**.

**Algebraic connectivity.** A separate reduction uses a scalar $\lambda_2$ estimate to decide a promised rank problem. The manuscript also gives an adaptive algorithm for estimating $\lambda_2$ on positively weighted graphs. It runs in near-linear time at inverse-polynomial accuracy when only polylogarithmically many nonzero eigenvalues lie below $2\lambda_2$, counting multiplicities.

## [J · Parallel directed reachability and shortest paths](parallel-reachability/README.md)

Both algorithms return exact answers on every run. The January 1 reachability draft gives a self-contained proof. The strongest BFS and SSSP depth bound uses [Sato’s Theorem 2 on 2-comparable triples](https://hexagonmath.org/pdf/2612.00688v1#page=2), with a self-contained alternative in [Appendix A of J.2](parallel-reachability/sssp/main.pdf#page=38).

### [J.1 · Single-source reachability](parallel-reachability/reachability/README.md)

[Theorem 1.1](parallel-reachability/reachability/main.pdf#page=1) · [PDF](parallel-reachability/reachability/main.pdf) · [TeX source](parallel-reachability/reachability/main.tex) · [Depth exponent](parallel-reachability/reachability/main.pdf#page=19) · [Algorithm summary](parallel-reachability/reachability/main.pdf#page=33)

Given a source $s$, the randomized algorithm finds exactly the vertices reachable from $s$. The unverified manuscript claims **$n^{2/27+o(1)}$ depth** and $(n+m)n^{o(1)}$ work simultaneously with high probability. The leading depth exponent is **$2/27\approx 0.0741$** at every graph density.

The [December 30 manuscript contributed by Wuwei Yuan](parallel-reachability/archive/2026-12-30/README.md) reduces reachability to adaptive searches on topologically ordered directed acyclic graphs. The January revision [shares one list of sampled lower endpoints](parallel-reachability/reachability/main.pdf#page=11) across subgraphs so that several searches can reuse the same preparation. The [prediction recovery bounds](parallel-reachability/archive/2026-12-30/README.md#smaller-reachable-sets-and-prediction-errors) retain the December 30 exponent.

**Prior work.** [Jambulapati, Liu and Sidford](https://arxiv.org/pdf/1905.08841#page=2) and [Ashvinkumar et al.](https://arxiv.org/pdf/2605.03892#page=5) give $\widetilde O(m)$ work and $n^{1/2+o(1)}$ depth when $m=\Theta(n)$. The latter bound improves with density and covers reachability both from and to $s$. J.1 allows subpolynomial work overhead and gives the same depth bound on sparse and dense graphs.

### [J.2 · Exact parallel BFS and signed-integer SSSP](parallel-reachability/sssp/README.md)

Contributed by [Wuwei Yuan](https://ywwywwyww.github.io/).

[Theorem 1.1](parallel-reachability/sssp/main.pdf#page=2) · [PDF](parallel-reachability/sssp/main.pdf) · [TeX source](parallel-reachability/sssp/main.tex) · [Bibliography](parallel-reachability/sssp/references.bib)

For polynomially bounded signed integer weights, the randomized algorithm computes exact single-source shortest paths (SSSP) in **$O(n^{1/2-1/215})$ depth with high probability** and $(m+n)2^{O(\sqrt{\log n})}$ work on every run. It returns all distances, a shortest-path tree on the vertices at finite distance and a reachable negative cycle if one exists. Unit weights give exact breadth-first search (BFS) levels and a BFS tree.

**Prior work.** [Fischer et al.](https://arxiv.org/pdf/2410.20959#page=3) achieved $n^{1/2+o(1)}$ depth with near-linear work for signed weights. For nonnegative weights, [Hoppenworth et al., Theorem 4](https://arxiv.org/pdf/2611.05061#page=4) give a density-dependent bound that can be faster on dense graphs. J.2 keeps its depth saving on sparse graphs and handles negative weights.

## [K · Strongly polynomial maximum flow in almost-linear time](strongly-polynomial-max-flow/README.md)

[Theorem 1](strongly-polynomial-max-flow/real-capacities-standalone.pdf#page=1) · [PDF](strongly-polynomial-max-flow/real-capacities-standalone.pdf) · [TeX source](strongly-polynomial-max-flow/real-capacities-standalone.tex)

**The proposed deterministic algorithm returns an exact maximum $s$–$t$ flow and a minimum cut in $m^{1+o(1)}$ operations.** The input is a list of $m$ directed arcs with arbitrary finite nonnegative real capacities. The bound is independent of the capacity magnitudes and the gaps between cut values. The algorithm uses only addition, subtraction and exact comparison on capacities.

Each residual step subtracts the same amount from every surviving cut value. This preserves the differences between those values exactly, even though the interior-point method solves auxiliary problems on a bounded grid.

**Prior work.** [Orlin](https://doi.org/10.1145/2488608.2488705) established a strongly polynomial $O(mn)$ time bound for general graphs. [Dadush, Orlin, Sidford and Végh, Theorem 1.4](https://arxiv.org/pdf/2510.20368#page=6) achieve $m^{1+o(1)}D$ time when the input includes a representing tree of depth $D$. The proposed bound requires no such tree.

## [L · Exact parallel maximum flow and minimum cut](parallel-max-flow/README.md)

Contributed by [Wuwei Yuan](https://ywwywwyww.github.io/).

[Theorem 1.1](parallel-max-flow/main.pdf#page=4) · [PDF](parallel-max-flow/main.pdf) · [TeX source](parallel-max-flow/main.tex) · [Bibliography](parallel-max-flow/references.bib) · [Proof guide](parallel-max-flow/main.pdf#page=8)

**Exact directed maximum flow takes near-linear work and sub-square-root depth even on sparse graphs.** The input is a directed multigraph with $m\le n^{O(1)}$ arcs and polynomially bounded nonnegative integer capacities. The randomized algorithm always returns an integral maximum $s$–$t$ flow on the original arcs and a minimum $s$–$t$ cut. With high probability it uses $\widetilde{O}(m+n)$ work and $O(n^{1/2-\varepsilon})$ depth simultaneously. The same constant $\varepsilon>0$ works at every density.

**Prior work.** [Van den Brand, Gholizadeh, Jiang and de Vos, Theorem 1.2](https://arxiv.org/pdf/2503.13274v3#page=4) give $\widetilde{O}(m+n^{3/2})$ work and $\widetilde{O}(\sqrt n)$ depth for minimum-cost maximum flow, which includes maximum flow by setting all costs to zero. [Section A.1](exact-min-cost-flow/anchored-ipm/README.md) claims near-linear work at every density with the same square-root depth bound. Section L improves the depth exponent for maximum flow and minimum cut. The minimum-cost flow bound remains unchanged.

## [N · Directed global and rooted minimum cut](directed-global-min-cut/README.md)

Contributed by [Wuwei Yuan](https://ywwywwyww.github.io/).

[Theorem 1.1 and Corollaries 1.2–1.3](directed-global-min-cut/main.pdf#page=2) · [PDF](directed-global-min-cut/main.pdf) · [TeX source](directed-global-min-cut/main.tex) · [Bibliography](directed-global-min-cut/references.bib) · [Reduction outline](directed-global-min-cut/main.pdf#page=3)

The global problem minimizes the capacity leaving a nonempty proper vertex set. The rooted problem requires the set to exclude a specified sink. For $n\ge2$ and positive integer capacities at most $n^{c_0}$ with fixed $c_0\ge0$, the proposed deterministic reduction finds **the value and one optimal side using only integral maximum flow**. Total input size across all flow calls and additional word operations are each $O_{c_0}((m+n)\log^{20}(2n))$.

**Running time.** With the [published deterministic flow algorithm](https://arxiv.org/pdf/2309.16629#page=4), Corollary 1.3 gives $(m+n)^{1+o(1)}$ word-RAM time. Assuming [A.3, Theorem 1.1](exact-min-cost-flow/deterministic-max-flow/main.pdf#page=3) with logarithmic exponent $\gamma$, Corollary 1.2 gives **$O_{c_0,\gamma}((m+n)\log^{20+\gamma}(2n))$ worst-case time**.

**Prior work.** [Fleischmann, Li, Saranurak and Wang, Theorem 1.1](https://arxiv.org/pdf/2610.10898v2#page=1) give a randomized reduction for directed global minimum cut with $\widetilde{O}(m)$ total flow input size and additional time for $n\le m\le n^{O(1)}$ and polynomially bounded positive integer capacities. N claims a deterministic reduction of near-linear total size for both problems.

## Results by date added

### January 1, 2027

- [J.1 · Parallel directed reachability](parallel-reachability/reachability/README.md) lowers the leading depth exponent from [approximately 0.1144](parallel-reachability/archive/2026-12-30/README.md) to **$2/27\approx 0.0741$** with almost-linear work. The BFS and SSSP bounds in [J.2](parallel-reachability/sssp/README.md) are unchanged.

### December 30, 2026

[Wuwei Yuan](https://ywwywwyww.github.io/) contributed all three results. Astra 6.3 obtained each in one shot.

- [J.1 · Parallel directed reachability](parallel-reachability/archive/2026-12-30/README.md) lowers the leading depth exponent from [0.492](parallel-reachability/archive/2026-12-21/README.md) to $2-4\sqrt{2}/3\approx 0.1144$ with almost-linear work.
- [A.3 · Deterministic exact maximum flow](exact-min-cost-flow/deterministic-max-flow/README.md) gives near-linear worst-case time for polynomially bounded nonnegative integer capacities.
- [N · Directed global and rooted minimum cut](directed-global-min-cut/README.md) reduces both problems deterministically to integral maximum flow with near-linear total input size and additional work.

### December 21, 2026

[Wuwei Yuan](https://ywwywwyww.github.io/) contributed all three results. Astra 6.3 obtained each in one shot.

- [L · Exact parallel maximum flow and minimum cut](parallel-max-flow/README.md) achieves **near-linear work and sub-square-root depth** at every graph density for polynomially bounded integer capacities.
- [J.1 · Parallel directed reachability](parallel-reachability/archive/2026-12-21/README.md) improves the [December 18 depth bound](parallel-reachability/archive/2026-12-18/README.md) from $O(n^{1/2-10^{-6}})$ to $n^{0.492+o(1)}$ with the same almost-linear work bound.
- [J.2 · Exact parallel BFS and signed-integer SSSP](parallel-reachability/sssp/README.md) achieves $O(n^{1/2-1/215})$ depth with high probability at every graph density.

### December 19, 2026

- [K · Strongly polynomial maximum flow in almost-linear time](strongly-polynomial-max-flow/README.md)

### December 18, 2026

- [J · Parallel directed reachability](parallel-reachability/archive/2026-12-18/README.md) (archived original)

### December 17, 2026

- [D.3 · Linear-time ℓ∞ oblivious routing and a single weighted Laplacian](oblivious-routing/linear-time/README.md) for weighted graphs with a polynomial capacity ratio
- [I · Hardness of computing high-accuracy Fiedler vectors](laplacian-precision/README.md)

### December 15, 2026

- [D.2 · ℓ₁ oblivious routing for minimum-cost transshipment](oblivious-routing/l1/README.md)

### December 14, 2026

- [A.1 and A.2 · Exact directed minimum-cost flow](exact-min-cost-flow/README.md), including the [anchored IPM](exact-min-cost-flow/anchored-ipm/README.md), the [primal-dual ℓ₂ IPM](exact-min-cost-flow/l2-ipm/README.md) and its [dynamic resistance and energy result](exact-min-cost-flow/l2-ipm/worst-case-adaptive-effective-resistance/README.md)
- [B · Weighted and uniform spanning-tree sampling](uniform-spanning-trees/README.md)
- [C · Approximate capacitated undirected minimum-cost flow](approximate-min-cost-flow/README.md)
- [D.1 · ℓ∞ oblivious routing for multicommodity congestion](oblivious-routing/linf/README.md)
- [E · Constructive bipartite matching](bipartite-matching/README.md)
- [F · Cut and flow vertex sparsifiers](vertex-sparsifiers/README.md)
- [G · Minimum-degree spanning trees](minimum-degree-spanning-trees/README.md)
- [H · Decremental maximum-flow value](decremental-max-flow/README.md)

## Open problems & failed prompts

**Maximum flow — resolved on December 21, 2026.** Earlier attempts to achieve $O(n^{1/2-\varepsilon})$ parallel depth with almost-linear work failed. [Wuwei Yuan’s new manuscript (Section L)](parallel-max-flow/README.md) achieves this depth with near-linear work for polynomially bounded nonnegative integer capacities. The proof remains unverified.

We spent at least two hours prompting Astra 6.3 on each of the following problems. They remain open in this repository.

| Problem | Open question |
| --- | --- |
| Approximate sparsest cut | Can we improve the $O(\sqrt{\log m})$ upper bound on the approximation ratio or prove a stronger lower bound on that ratio? |
| Minimum-cost flow | For polynomially bounded inputs, can we compute a minimum-cost flow with almost-linear work $m^{1+o(1)}$ and parallel depth $n^{o(1)}$? |
| Decremental expander hierarchy | Can we maintain an expander hierarchy with approximation factor $\widetilde{O}(1)$ using $\widetilde{O}(m)$ total work over all edge deletions, where $m$ is the initial number of edges? |
| Matching in general graphs | Can we reduce the time for maximum-cardinality matching from almost-linear $m^{1+o(1)}$ to near-linear $\widetilde{O}(m)$? |

We also asked Astra 6.3 for a deterministic version of the [anchored IPM in A.1](exact-min-cost-flow/anchored-ipm/README.md). It did not produce one on the first attempt.
