# A.1 · Oblivious routing in undirected graphs

[Electrical routing and capacity doubling](../laplacian-max-flow.tex) · [PDF](../laplacian-max-flow.pdf)

Let $G=(V,E)$ be an undirected graph with $n\ge2$ vertices, $m$ edges and capacities $c_e$. Fix an orientation and let $Bf$ denote net outflow.

## Theorem 1.2 · Linear oblivious routing

Suppose $G$ is connected and $c_e>0$ for all $e$. With high probability, randomized preprocessing constructs a linear map $R:\mathbf 1^\perp\to\mathbb R^E$ with $BRb=b$ for every balanced demand $b\in\mathbf 1^\perp\subseteq\mathbb R^V$. Simultaneously for every finite list $b_1,\ldots,b_k$ of such demands,

$$
\max_{e\in E}\frac{\sum_{i=1}^k |(Rb_i)_e|}{c_e}
\le 40(2\ln n+1)
\min_{\substack{f_1,\ldots,f_k\\ Bf_i=b_i\ \forall i}}
\max_{e\in E}\frac{\sum_{i=1}^k |(f_i)_e|}{c_e}.
$$

Preprocessing and each application of $R$ or $R^\top$ use $\widetilde O(m)$ work and $\widetilde O(1)$ Laplacian solves. These bounds count real-arithmetic operations, including solver construction.

[Shared manuscript](../README.md) · [Application to maximum flow](../approximate-max-flow/README.md) · [Repository overview](../../README.md)
