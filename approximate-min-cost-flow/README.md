# D · Approximate parallel minimum-cost flow

[Approximate undirected minimum-cost flow in nearly linear work with area convexity](area-polylog-flow.tex) · [PDF](area-polylog-flow.pdf) · Theorem 1

## Theorem · Simultaneous cost and congestion bounds

Let $G=(V,E)$ be an undirected graph with $n$ vertices and $m=n^{O(1)}$ edges. Each edge has a positive integer capacity $u_e$ and a nonnegative integer length $\ell_e$, both polynomially bounded. Fix an orientation and let $Bf$ denote net inflow for a signed flow $f\in\mathbb R^E$.

For $d\in\mathbb R^V$, assume the feasible set in the following minimum is nonempty.

$$
\operatorname{OPT}(d)=
\min\left\{\sum_{e\in E}\ell_e |x_e| \ \middle|\
Bx=d,\quad |x_e|\le u_e\ \text{for all }e\right\}.
$$

For every $0<\varepsilon\le 1$, a randomized parallel algorithm returns, with high probability, a flow $f$ satisfying

$$
\begin{gathered}
Bf=d,\qquad |f_e|\le(1+\varepsilon)u_e\quad(e\in E),\\
\sum_{e\in E}\ell_e |f_e|\le(1+\varepsilon)\operatorname{OPT}(d).
\end{gathered}
$$

The algorithm uses $\widetilde O(m/\varepsilon)$ work and $\widetilde O(1/\varepsilon)$ depth with unit-cost arithmetic on demands. Reading isolated vertices adds $O(n)$ work. The suppressed factors are polylogarithmic in $4+n+m+\lceil1/\varepsilon\rceil$.

[Repository overview](../README.md)
