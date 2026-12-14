# B · Uniform spanning trees

[Parallel spanning tree sampling by a periodic change of variables](ust-torus.tex) · [PDF](ust-torus.pdf) · Sections 1, 3, 4, 11 and 13

**The algorithm samples a spanning tree from the exact uniform distribution in near-linear expected work and polylogarithmic expected depth.** It uses essentially $\widetilde O(1)$ approximate Laplacian solves per tree. More precisely, it applies a constant-quality Laplacian preconditioner to one vector at a time, with $O(\log^2(2m/\varepsilon))$ applications in expectation and with probability at least $1-\varepsilon$.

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

For fixed $\gamma>0$, if $n\ge K$ and $m\ge nK^{2+\gamma}$, the work improves to $O_\gamma(mK^2)$ with depth $O_\gamma(K^3h^2)$.

**Bounded-time variant.** With deterministic resource caps at the stated bounds, the output is always a spanning tree and its law has total variation distance at most $\varepsilon$ from the uniform distribution on $\mathcal T(G)$.

## What counts as a solve

For a weighted Laplacian $L$, each iteration applies one symmetric linear operator $V$ to a single vector. On the zero-sum subspace the required approximation is

$$
\tfrac12 L^\dagger\preceq V\preceq 2L^\dagger ,
$$

where $L^\dagger$ is the Moore–Penrose pseudoinverse. The main loop makes $4K$ observations with $32K$ iterations each, hence at most $128K^2$ applications. Including auxiliary systems, Section 11 counts $O(K)$ constructions and $O(K^2)$ applications. For fixed or inverse-polynomial $\varepsilon$, both are $\widetilde O(1)$.

Section 4 removes the sampling bias by allowing rare, more expensive computations, including exact determinant evaluations. For the exact sampler, $\varepsilon$ controls the probability of exceeding the resource bounds. The output law is uniform for every admissible $\varepsilon$.

[Repository overview](../README.md)
