# C · Approximate capacitated undirected minimum-cost flow

**The flow meets demand exactly, satisfies $|f_e|\le(1+\varepsilon)u_e$ on every edge and is at most $(1+\varepsilon)\operatorname{OPT}(d)$ in length.** Here $\operatorname{OPT}(d)$ is the minimum total length of a flow meeting demand $d$ under the original capacities.

[Theorem 1](area-polylog-flow.pdf) · [TeX source](area-polylog-flow.tex)

## Theorem · Simultaneous length and congestion bounds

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

## Previous parallel bounds

**General graphs.** [Haeupler, Jiang, Long, Saranurak and Wang, Theorem 1.1](https://arxiv.org/pdf/2510.20456#page=5) achieve $m^{1+o(1)}$ work and $m^{o(1)}$ depth for $\varepsilon>1/\operatorname{polylog}(n)$. They approximate the maximum $s$–$t$ throughput under a cost budget, allowing both edge and vertex capacities. For multiple sources and sinks this guarantee can leave some demand unrouted.

**Exact demand balance.** [Kyng and Sulser, Theorem 1.1, ICALP 2026](https://doi.org/10.4230/LIPIcs.ICALP.2026.136) obtain the simultaneous length and congestion guarantees on graphs of conductance $\phi$ with unit capacities and unit lengths, in $\widetilde O(m/(\varepsilon\phi))$ work and $\widetilde O(1/(\varepsilon\phi))$ depth. The result here removes the conductance dependence and allows polynomially bounded integral capacities and lengths.

[Repository overview](../README.md)
