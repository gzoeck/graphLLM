# A · Oblivious routing and approximate maximum flow

[Electrical routing and capacity doubling](laplacian-max-flow.tex) · [PDF](laplacian-max-flow.pdf) · Theorems 1.1 and 1.2

**At fixed accuracy, only $\widetilde O(1)$ approximate Laplacian solves are needed for the entire flow computation.** A maximum spanning tree supplies the first router. Successive capacity doublings improve the router, and a second multiplicative-weights procedure computes the flow and cut. No max-flow oracle is needed to start the construction.

- **[A.1 · Oblivious routing, Theorem 1.2](oblivious-routing/README.md).** On a connected graph with positive capacities, one map routes all balanced demands with competitive ratio at most $40(2\ln n+1)$ with high probability. Construction and each application of the map or its transpose use $\widetilde O(m)$ work and $\widetilde O(1)$ Laplacian solves.
- **[A.2 · Approximate maximum flow, Theorem 1.1](approximate-max-flow/README.md).** For nonnegative capacities, distinct terminals $s,t$ and $0<\varepsilon\le1$, the algorithm certifies a feasible flow and a separating cut within a factor $1+\varepsilon$ using $\widetilde O(\varepsilon^{-2})$ approximate Laplacian solves and $\widetilde O((m+n)/\varepsilon^2)$ work in expectation.

[Repository overview](../README.md)
