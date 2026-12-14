# A · Oblivious routing and approximate maximum flow

[Electrical routing and capacity doubling](laplacian-max-flow.tex) · [PDF](laplacian-max-flow.pdf) · Theorems 1.1 and 1.2

On an undirected capacitated graph, the paper constructs a linear routing map by starting with a maximum spanning tree and restoring capacities by successive doublings. A second multiplicative-weights procedure uses the map to compute a flow and a cut.

- **[Oblivious routing, Theorem 1.2](oblivious-routing/README.md).** On a connected graph with positive capacities, one map routes all balanced demands with competitive ratio at most $40(2\ln n+1)$ with high probability. Construction and each application of the map or its transpose use $\widetilde O(m)$ work and $\widetilde O(1)$ Laplacian solves.
- **[Approximate maximum flow, Theorem 1.1](approximate-max-flow/README.md).** For nonnegative capacities, distinct terminals $s,t$ and $0<\varepsilon\le1$, the algorithm certifies a feasible flow and a separating cut within a factor $1+\varepsilon$ in $\widetilde O((m+n)/\varepsilon^2)$ expected work.

[Repository overview](../README.md)
