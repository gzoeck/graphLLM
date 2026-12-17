# D.1 · ℓ∞ oblivious routing for multicommodity congestion

> **Verification status.** The claims in both the exact-arithmetic and word-RAM manuscripts are unverified.

[Oblivious routing by averaging electrical flows](electrical-oblivious-routing.pdf) · [TeX source](electrical-oblivious-routing.tex) · Theorem 1.1 and Appendix A

[Electrical oblivious routing on a word RAM](word-ram-oblivious-routing.pdf) · [TeX source](word-ram-oblivious-routing.tex) · Theorems 1.1 and 1.2

The first manuscript uses **exact real arithmetic**. The second achieves the same congestion bound on a **randomized word RAM with $O(\log n)$-bit words**, assuming $m\le n^{O(1)}$ and positive rational capacities whose numerators and denominators have $O(\log n)$ bits.

**The multicommodity congestion ratio is at most $(2+o(1))\ln n$. Construction and each application of the router or its transpose take $\widetilde{O}(1)$ parallel depth.** Preprocessing uses $\widetilde{O}(m)$ expected work and each application uses $\widetilde{O}(m)$ work. Both use only $\widetilde{O}(1)$ approximate Laplacian solver operations.

## Previous competitive ratios

**Parallel construction of a congestion approximator.** [Henzinger, Münk and Räcke (STOC 2026)](https://doi.org/10.1145/3798129.3800851) construct a hierarchical congestion approximator in **$O(m\thinspace\mathrm{polylog}(n))$ work and $O(\mathrm{polylog}(n))$ parallel depth**. [Theorem 2](https://arxiv.org/pdf/2511.03716#page=4) gives approximation factor $O(\log^2 n\log\log n)$ for single-commodity congestion with high probability. By the flow–cut gap, the same hierarchy gives $O(\log^3 n\log\log n)$ for multicommodity congestion (Corollary 1).

**Competitive ratio at the same work and depth.** [Lemma 18](https://arxiv.org/pdf/2511.03716#page=58) gives an oblivious routing scheme with competitive ratio at most $8\lambda\alpha$, where $\alpha$ is the single-commodity approximation factor and $\lambda=O(\log n)$ is the multicommodity flow–cut gap. For this comparison, we assume the scheme has the same work and depth bounds as the hierarchy. At $\widetilde{O}(m)$ work and $\widetilde{O}(1)$ parallel depth, the competitive ratio thus improves from **$O(\log^3 n\log\log n)$ to $(2+o(1))\ln n$**.

**With more preprocessing.** [Räcke (STOC 2008)](https://doi.org/10.1145/1374376.1374415) obtained the asymptotically optimal $O(\log n)$ ratio using tree decompositions. [Hajiaghayi (2026)](https://arxiv.org/abs/2611.05189) gives a polynomial-time construction supported on at most $m$ spanning trees. [Goranci et al., Theorem 1.1](https://arxiv.org/pdf/2303.02491#page=2) obtained $O(\log^2 n)$ by averaging $O(\sqrt{m})$ electrical routings in $\widetilde{O}(m^{3/2})$ work and $\widetilde{O}(\sqrt{m})$ depth. Substituting the localization estimate of [Gurel-Gurevich, Nachmias and Sachdeva, Theorem 1.3](https://arxiv.org/pdf/2605.24130#page=2) gives $O(\log n)$ at the same higher construction cost.

## Theorem 1.1 · Linear oblivious routing in exact real arithmetic

Let $G=(V,E)$ be a connected undirected graph with $n\ge2$ vertices, $m$ edges and positive real capacities $c_e$. Fix an orientation and let $B$ be the vertex-by-edge incidence matrix, positive at each tail. For a finite list of balanced demands $d_1,\ldots,d_k\in\mathbf{1}^\perp$, define the optimal joint congestion by

```math
\mathrm{OPT}(d_1,\ldots,d_k)=
\min_{f^1,\ldots,f^k:\thinspace Bf^i=d_i\thinspace\forall i}
\max_{e\in E}\frac{\sum_{i=1}^k \vert f^i_e\vert}{c_e}.
```

For each fixed $a > 0$, randomized preprocessing constructs a linear map $R:\mathbf{1}^\perp\to\mathbb{R}^E$ with $BRd=d$ for every balanced demand $d$. With probability at least $1-(2m)^{-a}$, simultaneously for every such list,

```math
\max_{e\in E}\frac{\sum_{i=1}^k \vert(Rd_i)_e\vert}{c_e}
\le \alpha_n\thinspace\mathrm{OPT}(d_1,\ldots,d_k),
```

where the logarithm is natural and the competitive factor satisfies

```math
\alpha_n=2\ln n+O((\ln n)^{2/3})=(2+o(1))\ln n.
```

All randomness is confined to preprocessing. Later demands may depend on the answers to earlier ones.

## Solver operations and work

Put $L=\ln(2m)$ and $D=1+\ln(1+L)$. One solver operation constructs a fixed approximate Laplacian inverse, applies it, or applies its transpose. The bounds count real-arithmetic operations.

| Operation | Solver operations | Work |
| --- | --- | --- |
| Preprocessing, including the final refinement | $O(L^7)$ | $O(mL^8D^{13})$ in expectation |
| One application of $R$ or $R^\top$ | $O(L^4)$ | $O(mL^5D^{13})$ |

A maximum spanning tree gives the initial router after the off-tree capacities are scaled down. At each doubling, the algorithm averages electrical routings, clips the load on each edge and calls the preceding router once to repair the imbalance. Appendix A shows how one final refinement obtains the leading constant $2$ within the preprocessing bound.

## Parallel implementation

The depth bound follows by scheduling the word-RAM construction in parallel. There are $O(\log m)$ doubling stages and a final refinement. Each stage has polylogarithmically many rounds. Within a round, the edge updates, independent probes and walks run in parallel. Sorting, tree sums and medians take polylogarithmic depth. The solver has $O(\log m)$ elimination levels and logarithmically many refinement steps. The geometric tails of the sampling retries give polylogarithmic depth with high probability.

For word-size dyadic demands, a path in the stored circuit crosses at most one solver per stage. The word-RAM manuscript bounds the number of successive operations on a path by $O(\log^3 m)$ and the bit length of intermediate values by $O(\log^4 m)$. Parallel sums and tree operations therefore give $\widetilde{O}(1)$ depth for exact evaluation in either direction. The work exponents in the table above concern the real-arithmetic implementation.

[Oblivious routing overview](../README.md) · [D.2 · ℓ₁ transshipment](../l1/README.md) · [D.3 · Linear-time ℓ∞ routing](../linear-time/README.md) · [Graph algorithms overview](../../README.md)
