# A · Approximate maximum flow in undirected graphs

[Electrical routing and capacity doubling](../laplacian-max-flow.tex) · [PDF](../laplacian-max-flow.pdf)

Let $G=(V,E)$ be an undirected graph with $n\ge2$ vertices, $m$ edges and capacities $c_e\ge0$. After orienting the edges, let $Bf$ denote net outflow and let $c(\delta S)$ be the total capacity of the edges crossing $S$.

## Theorem 1.1 · A certified flow and cut

For distinct $s,t\in V$ and $0<\varepsilon\le 1$, a randomized algorithm returns a flow $f$, a value $F\ge 0$ and a set $S$ with $s\in S$ and $t\notin S$ such that

$$
\begin{gathered}
Bf = F(\mathbf e_s-\mathbf e_t),\qquad |f_e|\le c_e \quad(e\in E),\\
F \le \operatorname{maxflow}_G(s,t)\le c(\delta S) \le (1+\varepsilon)F .
\end{gathered}
$$

The algorithm verifies the certificate before returning. It uses $\widetilde O(\varepsilon^{-2})$ approximate Laplacian solves and $\widetilde O((m+n)\varepsilon^{-2})$ total work in expectation and, up to logarithmic factors, with high probability.

The work bound counts real-arithmetic operations, including construction of the Laplacian solvers. The algorithm uses the [oblivious router](../oblivious-routing/README.md) to produce the certificate.

[Shared manuscript](../README.md) · [Repository overview](../../README.md)
