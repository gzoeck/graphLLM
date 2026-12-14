# D.1 · A novel interior-point method for exact minimum-cost flow

[Square-root depth for anchored minimum-cost flow dynamics](parallel-depth.tex) · [PDF](parallel-depth.pdf)

> **The proposed IPM uses static hierarchical congestion approximators and requires no advanced dynamic graph data structures.** Its linear algebra uses standard parallel solves of grounded Laplacian systems.

## Theorem · Exact minimum-cost flow by anchored dynamics

Let $G=(V,E)$ be a directed graph with $n$ vertices and $m$ arcs. For each arc $e$, let $\ell_e,u_e,c_e$ be integers satisfying $0\le\ell_e\le u_e\le U$ and $|c_e|\le C$. Let $b\in\mathbb Z^V$ be the prescribed net outflow, given in the word-size or canonical encoding of the draft. Let $B$ be the vertex-by-arc incidence matrix with positive sign at the tail. Put $N=2+n+m+U+C$.

With high probability, a randomized parallel algorithm finds an integral minimizer of

$$
\min\left\{c^\top f\ \middle|\ Bf=b,\quad \ell\le f\le u\right\}
$$

or reports infeasibility. In the parallel work–depth model, the claimed bounds are

$$
\begin{aligned}
\text{Work} &\le (n+m)\log^{O(1)}N,\\
\text{Depth} &\le \sqrt{1+m}\,\log^{O(1)}N .
\end{aligned}
$$

The model charges polylogarithmic cost for arithmetic on numbers of polylogarithmic bit length. For $n=O(m)$ and polynomially bounded data, these bounds simplify to $\widetilde O(m)$ work and $\widetilde O(\sqrt m)$ depth.

## Selective implicit steps

The method maintains a strictly interior flow in an augmented graph. In the anchored dynamics, only coordinates with large estimated velocity and those required by the cut and cost trees receive implicit updates. The draft bounds both the number of steps and the active-set size by $\widetilde O(\sqrt m)$ after isolated vertices are removed.

Each flow phase uses a single static hierarchy of cuts as its congestion approximator. Contracting inactive tree links reduces the preconditioner to a diagonal block and a grounded Laplacian. Each active system takes near-linear work in its own size and polylogarithmic depth. A balanced tree tracks when inactive coordinates need updates.

Sections 3–9 describe the steps and linear solves. Sections 10–11 use the reduction from *Anchored dynamics for exact minimum-cost flow*. Appendix B restates the flow-phase analysis and proves integral recovery. The [family C overview](../README.md) compares this method with the [standard IPM](../standard-ipm/README.md).

[Repository overview](../../README.md)
