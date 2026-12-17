# D · Oblivious routing via Laplacian solves

> **Verification status.** All routing results are unverified.

An oblivious router fixes a linear map $R$ before seeing any demands. For each balanced demand $d$, the flow $Rd$ meets that demand exactly. D.1 and D.2 give competitive bounds with **leading term $2\ln n$**. For weighted graphs with a polynomial capacity ratio, D.3 gives **linear-time construction and application** with a subpolynomial congestion bound.

| Problem | Competitive ratio | Construction work | Work per demand | Parallel depth for construction / application |
| --- | --- | --- | --- | --- |
| [D.1 · ℓ∞ multicommodity congestion](linf/README.md) | $(2+o(1))\ln n$ | $\widetilde{O}(m)$ expected | $\widetilde{O}(m)$ | Both polylogarithmic |
| [D.2 · ℓ₁ minimum-cost transshipment](l1/README.md) | At most $2\ln n$ | $\widetilde{O}(m)$ | $\widetilde{O}(m)$ | Both polylogarithmic |
| [D.3 · ℓ∞ linear-time routing](linear-time/README.md) | $n^{o(1)}$ | **$O(m)$** | **$O(m)$** | $n^{o(1)}$ / polylogarithmic |
| [D.3 · ℓ∞ single electrical routing](linear-time/README.md) | $n^{o(1)}$ | **$O(m)$** | One exact Laplacian solve plus $O(m)$ | $n^{o(1)}$ / one solve plus parallel edge operations |

For D.1 and D.2, the application bounds also cover $R^\top$. Their finite-precision algorithms assume $m\le n^{O(1)}$, positive rational capacities or lengths with $O(\log n)$-bit numerators and denominators, and word-size dyadic inputs for exact evaluation.

## [D.1 · ℓ∞ oblivious routing](linf/README.md)

For each edge, sum the absolute flows of all commodities and divide by the edge’s capacity. Congestion is the maximum of these ratios. With high probability, for every finite list of demands, the router’s congestion is at most $(2+o(1))\ln n$ times the minimum achievable by routing the demands jointly.

[Theorem 1.1](linf/README.md) · [PDF](linf/electrical-oblivious-routing.pdf) · [TeX](linf/electrical-oblivious-routing.tex) · [Word RAM](linf/word-ram-oblivious-routing.pdf) · [TeX](linf/word-ram-oblivious-routing.tex)

## [D.2 · ℓ₁ oblivious routing](l1/README.md)

For a single demand, the cost is the sum of the absolute flows weighted by edge length. With high probability, the router achieves at most $2\ln n$ times the minimum cost simultaneously for every demand.

[Theorem 1.1](l1/README.md) · [PDF](l1/l1-electrical-oblivious-routing.pdf) · [TeX](l1/l1-electrical-oblivious-routing.tex)

## [D.3 · Linear-time ℓ∞ oblivious routing and a single weighted Laplacian](linear-time/README.md)

On connected undirected graphs with positive edge capacities satisfying $u_{\max}/u_{\min}\le n^{O(1)}$, one randomized construction takes **$O(m)$ work and $n^{o(1)}$ parallel depth**. It groups edges by powers of two and samples separately within each capacity class. With high probability, both outputs are $n^{o(1)}$-competitive for every list of demands.

- **Theorem 1.** A fixed linear router routes each demand exactly in $O(m)$ work and polylogarithmic depth. Construction and application both take linear sequential time.
- **Theorem 2.** Keep only the computed conductances. One exact weighted Laplacian solve on the original graph plus $O(m)$ work routes each demand. Congestion is measured using the original edge capacities.

[Theorems 1 and 2](linear-time/README.md) · [PDF](linear-time/two-theorems-oblivious-routing.pdf) · [TeX](linear-time/two-theorems-oblivious-routing.tex)

## Prior work and discussion

[Kyng, Probst Gutenberg and Rieder, Theorem 1.4 (FOCS 2025)](https://arxiv.org/pdf/2510.09124#page=6) achieved the asymptotically tight $O(\log n)$ competitive ratio for ℓ₁ routing using random-shift decompositions. D.2 gives an alternative based on electrical flows with the explicit bound $2\ln n$. The [ℓ∞ note](linf/README.md) discusses earlier congestion bounds.

[Goranci, Henzinger, Räcke and Sricharan (SODA 2027)](https://meetings.siam.org/sess/dsp_talk.cfm?p=166126) show that every capacitated undirected graph admits a single $O(\log n)$-competitive electrical routing. Their abstract gives no construction time. D.3 computes conductances in linear time for the weaker $n^{o(1)}$ guarantee when the capacity ratio is polynomially bounded.

[Graph algorithms overview](../README.md)
