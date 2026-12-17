# D.2 · ℓ₁ oblivious routing for minimum-cost transshipment

> **Verification status.** The claims in this manuscript are unverified.

[Electrical ℓ₁ oblivious routing for minimum-cost transshipment](l1-electrical-oblivious-routing.pdf) · [TeX source](l1-electrical-oblivious-routing.tex) · Theorems 1.1 and 1.2

**One linear router meets every balanced demand exactly and, with high probability, costs at most $2\ln n$ times the optimum for every demand.** Construction and each exact application of the router or its transpose take $\widetilde{O}(m)$ work and $\widetilde{O}(1)$ parallel depth.

## Prior work and discussion

[Kyng, Probst Gutenberg and Rieder, Theorem 1.4 (FOCS 2025)](https://arxiv.org/pdf/2510.09124#page=6) already achieved the asymptotically tight $O(\log n)$ competitive ratio for ℓ₁ oblivious routing with near-linear work and polylogarithmic depth. Their analysis uses random-shift decompositions.

The manuscript gives an **alternative construction based on electrical flows**. It starts with a minimum spanning tree and gradually restores the original lengths of off-tree edges. Each update keeps the reference flow on edges of high electrical stretch and uses an electrical flow to route the net demand from the remaining edges. This preserves the demand exactly. A bound on electrical localization yields the explicit factor $2\ln n$.

## Theorem 1.1 · Linear oblivious routing

Let $G$ be a connected undirected graph with $n\ge 2$ vertices and $m\le n^{O(1)}$ edges. Each length $\ell_e$ is a positive rational with an $O(\log n)$-bit numerator and denominator. Parallel edges are allowed.

Orient the edges and remove one vertex column from the edge-by-vertex incidence matrix $B$, with positive sign at the tail. The demand $d\in\mathbb{R}^{n-1}$ specifies net outflow at the remaining vertices. Balance fixes the omitted coordinate. With $C=\mathrm{diag}(\ell_e)$, the minimum transshipment cost is

```math
\mathrm{OPT}_{\ell}(d)
=\min_{B^\top f=d}\Vert Cf\Vert_1
=\min_{B^\top f=d}\sum_{e\in E}\ell_e\vert f_e\vert.
```

For any fixed $a>0$, randomized preprocessing constructs a dyadic linear circuit $R$ with $B^\top R=I$. With probability at least $1-n^{-a}$, the following bound holds simultaneously for all real demands, including those chosen in response to earlier answers.

```math
\Vert CRd\Vert_1 \le 2\ln n\thinspace\mathrm{OPT}_{\ell}(d).
```

On a randomized PRAM with concurrent reads, exclusive writes and $\Theta(\log n)$-bit words, construction, evaluation of $Rd$ and evaluation of $R^\top x$ each use $\widetilde{O}(m)$ work and $\widetilde{O}(1)$ depth. Exact evaluation assumes integer numerators and a common binary scale $2^{-b}$, with numerator bit lengths and $b$ both $O(\log n)$. The bounds include all multiword arithmetic.

## Theorem 1.2 · Short answers

The same preprocessing supports a query that returns an exactly feasible flow with $O(\log n)$ bits per coordinate for word-size dyadic demands. It preserves the cost bound on the same success event and has the same work and depth bounds. Rounding can make this query nonlinear. The original linear circuit remains available for exact queries.

[Oblivious routing overview](../README.md) · [D.1 · ℓ∞ congestion](../linf/README.md) · [D.3 · Linear-time ℓ∞ routing](../linear-time/README.md) · [Graph algorithms overview](../../README.md)
