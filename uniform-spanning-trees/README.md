# B · Uniform spanning trees

[Parallel spanning tree sampling by a periodic change of variables](ust-torus.tex) · [PDF](ust-torus.pdf) · Sections 1, 4, 11 and 13

## Theorem · Parallel sampling

Let $G$ be a connected, unweighted, undirected graph with $n\ge 2$ vertices, $m$ edges and spanning-tree set $\mathcal T(G)$. For $0<\varepsilon<1/2$ and a sufficiently large absolute constant $C$, put

$$
K=\left\lceil C\log(2m/\varepsilon)\right\rceil,\qquad
h=\log(2K),\qquad g=\log(2h).
$$

There is a randomized parallel algorithm that terminates almost surely and returns a spanning tree $T$ with

$$
\Pr[T=T_0]=\frac{1}{|\mathcal T(G)|}
\qquad \text{for every }T_0\in\mathcal T(G).
$$

Including preprocessing, the following bounds hold in expectation and with probability at least $1-\varepsilon$ in the parallel arithmetic model.

$$
\text{Work}=O(mK^3h^2g),\qquad
\text{depth}=O(K^3h^2).
$$

The algorithm uses $O(K)$ Laplacian preconditioner constructions and $O(K^2)$ single-vector applications. For fixed $\gamma>0$, if $n\ge K$ and $m\ge nK^{2+\gamma}$, the work improves to $O_\gamma(mK^2)$ with depth $O_\gamma(K^3h^2)$.

**Bounded-time variant.** With deterministic resource caps at the stated bounds, the output is always a spanning tree and its law has total variation distance at most $\varepsilon$ from the uniform distribution on $\mathcal T(G)$.

[Repository overview](../README.md)
