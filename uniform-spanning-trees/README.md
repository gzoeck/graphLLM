# B · Weighted and uniform spanning-tree sampling

> **Verification status.** The sampling guarantees for both weighted and unweighted graphs are unverified.

**We can sample a spanning tree exactly in a weighted undirected graph with near-linear expected work and polylogarithmic expected depth on a randomized word RAM with $\Theta(\log n)$-bit words.** The sampler uses essentially $\widetilde{O}(1)$ approximate Laplacian solves per tree.

[Weighted spanning tree sampling on a word RAM](weighted-trees.pdf) · [TeX source](weighted-trees.tex) · Sections 1, 4–5 and 14–16

## Previous work and depth

**Near-linear work.** For inverse-polynomial total variation error, the best earlier depth bound we could verify with $\widetilde{O}(m)$ work is $\widetilde{O}(n)$. [Anari, Liu and Vuong, Corollary 6](https://arxiv.org/pdf/2204.02570#page=6) give $\widetilde{O}(m)$ preprocessing and $\widetilde{O}(n)$ time per weighted tree. The depth bound follows by using [parallel Laplacian solves](https://arxiv.org/pdf/2304.14345#page=2) to estimate the initial edge marginals, as suggested before Corollary 6, and then running the per-tree sampler sequentially.

**Exact sampling.** [Anari, Hu, Saberi and Schild](https://doi.org/10.4230/LIPIcs.ITCS.2021.83) obtained polylogarithmic expected depth with polynomial work. [Schild](https://arxiv.org/abs/1711.06455) gave an exact sequential sampler in $m^{1+o(1)}$ time for polynomial weight ratios. The result here combines exact sampling, $\widetilde{O}(m)$ expected work and $\widetilde{O}(1)$ expected depth.

## Theorem · Exact weighted sampling

Let $G=(V,E)$ be an undirected multigraph with $n\ge 2$ vertices and $m\le n^{O(1)}$ edges. Each edge $e$ has a nonnegative rational weight $w_e$ whose numerator and positive denominator each use at most $b=O(\log n)$ bits. Assume the positive-weight edges connect all vertices. Discard loops and zero-weight edges and keep parallel edges distinct.

Write $\mathcal{T}(G)$ for the set of spanning trees of the remaining graph. The algorithm returns a tree $T$ with

```math
\Pr[T=T_0]=
\frac{\prod_{e\in T_0}w_e}
{\displaystyle\sum_{S\in\mathcal{T}(G)}\prod_{e\in S}w_e}
\qquad\text{for every }T_0\in\mathcal{T}(G).
```

**Uniform sampling** follows by setting every weight to one. Each tree then has probability $1/\vert\mathcal{T}(G)\vert$.

## Word work and parallel depth

For $0 < \varepsilon < 1/2$, let $s=\lceil\log_2(1/\varepsilon)\rceil=O(\log n)$. For a sufficiently large constant $C$ divisible by $16$, set

```math
K=C(b+s+\lceil\log_2(2mn)\rceil).
```

Set $h=\lceil\log_2(2K)\rceil$ and $g=\lceil\log_2(2h)\rceil$.

Work counts word operations, including preconditioner construction and fixed-point arithmetic. Depth is measured on a parallel word RAM with concurrent reads and exclusive writes. For any fixed $\gamma > 0$, the following bounds hold in expectation and with probability at least $1-\varepsilon$.

| Graphs | Word operations | Parallel depth |
| --- | --- | --- |
| General | $O(mK^3h^2g)$ | $O(K^3h^2)$ |
| Dense, $n\ge K$ and $m\ge nK^{2+\gamma}$ | $O_\gamma(mK^2)$ | $O_\gamma(K^3h^2)$ |

The exact sampler uses a constant number of words per scalar on its usual execution path. Rare corrections use exact rational computations to preserve the target distribution. For this sampler, $\varepsilon$ controls the probability of exceeding the resource bounds. A capped variant always respects the bounds and returns a spanning tree whose law is within $\varepsilon$ of the target in total variation distance.

## What counts as a solve

For a weighted Laplacian $L$, each iteration applies a preconditioner to a single vector. The underlying symmetric operator $V$ satisfies

```math
\frac{1}{2} L^\dagger\preceq V\preceq 2L^\dagger
```

on the zero-sum subspace, where $L^\dagger$ is the Moore–Penrose pseudoinverse. The main loop makes $4K$ observations with $32K$ iterations each. Including the auxiliary resistance estimates, the sampler uses $O(K)$ constructions and $O(K^2)$ applications. Since $K=\Theta(\log n)$, this gives $O(\log^2 n)$ applications per tree.

## Earlier result · Uniform sampling in exact arithmetic

[Parallel spanning tree sampling by a periodic change of variables](ust-torus.tex) · [PDF](ust-torus.pdf) · Sections 1, 3–4, 11 and 13

The earlier algorithm samples uniformly from the spanning trees of a connected unweighted graph. It gives the same general and dense work and depth bounds in the parallel exact-arithmetic model with $K=\lceil C\log(2m/\varepsilon)\rceil$, $h=\log(2K)$ and $g=\log(2h)$. The new result recovers uniform sampling on a word RAM with $\Theta(\log n)$-bit words by setting all weights to one.

[Repository overview](../README.md)
