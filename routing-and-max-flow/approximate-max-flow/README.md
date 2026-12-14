# A.2 · Approximate maximum flow in undirected graphs

[Electrical routing and capacity doubling](../laplacian-max-flow.tex) · [PDF](../laplacian-max-flow.pdf)

**Only $\widetilde O(1)$ approximate Laplacian solves for fixed accuracy.** [Peng’s Theorem 3.3](https://arxiv.org/pdf/1411.7631#page=7) already gives near-linear time for fixed-accuracy undirected maximum flow. Here the only graph solver needed is a static approximate Laplacian solver, even during preprocessing.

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

## Counting the solves

A maximum spanning tree gives the initial [oblivious router](../oblivious-routing/README.md) before any Laplacian solve. Preprocessing uses $\widetilde O(1)$ solves to restore capacities by doubling. The flow rounds add $\widetilde O(\varepsilon^{-2})$ solves. This count includes applications of the transpose of each fixed approximate inverse.

The work bound includes the solver constructions, graph passes and certificate checks in the real-arithmetic model. Here $\widetilde O$ hides powers of $\log(2m+2n)$, so the dependence on $1/\varepsilon$ remains explicit.

[Shared manuscript](../README.md) · [Repository overview](../../README.md)
