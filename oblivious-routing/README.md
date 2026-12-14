# A · Oblivious routing via Laplacian solves

[Oblivious routing by averaging electrical flows](electrical-oblivious-routing.pdf) · [TeX source](electrical-oblivious-routing.tex) · Theorem 1.1 and Appendix A

**The multicommodity congestion ratio is at most $(2+o(1))\ln n$.** The only solver required is an approximate Laplacian solver. Preprocessing takes $\widetilde O(m)$ expected work. Each application of the router or its transpose takes $\widetilde O(m)$ work. Both use only $\widetilde O(1)$ Laplacian solver operations.

## Theorem 1.1 · Linear oblivious routing

Let $G=(V,E)$ be a connected undirected graph with $n\ge2$ vertices, $m$ edges and positive real capacities $c_e$. Fix an orientation and let $B$ be the vertex-by-edge incidence matrix, positive at each tail. For a finite list of balanced demands $d_1,\ldots,d_k\in\mathbf 1^\perp$, define the optimal joint congestion by

$$
\operatorname{OPT}(d_1,\ldots,d_k)=
\min_{\substack{f^1,\ldots,f^k\\ Bf^i=d_i\ \forall i}}
\max_{e\in E}\frac{\sum_{i=1}^k |f^i_e|}{c_e}.
$$

For each fixed $a>0$, randomized preprocessing constructs a linear map $R:\mathbf 1^\perp\to\mathbb R^E$ with $BRd=d$ for every balanced demand $d$. With probability at least $1-(2m)^{-a}$, simultaneously for every such list,

$$
\max_{e\in E}\frac{\sum_{i=1}^k |(Rd_i)_e|}{c_e}
\le \alpha_n\,\operatorname{OPT}(d_1,\ldots,d_k),
$$

where the logarithm is natural and the competitive factor satisfies

$$
\alpha_n=2\ln n+O\big((\ln n)^{2/3}\big)=(2+o(1))\ln n .
$$

All randomness is confined to preprocessing. Later demands may depend on the answers to earlier ones.

## Solver operations and work

Put $L=\ln(2m)$ and $D=1+\ln(1+L)$. One solver operation constructs a fixed approximate Laplacian inverse, applies it, or applies its transpose. The bounds count real-arithmetic operations.

| Operation | Solver operations | Work |
| --- | --- | --- |
| Preprocessing, including the final refinement | $O(L^7)$ | $O(mL^8D^{13})$ in expectation |
| One application of $R$ or $R^\top$ | $O(L^4)$ | $O(mL^5D^{13})$ |

A maximum spanning tree gives the initial router after the off-tree capacities are scaled down. At each doubling, the algorithm averages electrical routings, clips the load on each edge and calls the preceding router once to repair the imbalance. Appendix A shows how one final refinement obtains the leading constant $2$ within the preprocessing bound.

[Graph algorithms overview](../README.md)
