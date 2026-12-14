# D.2 · Standard IPM for exact directed minimum-cost flow

[Minimum-cost flow from two electrical data structures](01-min-cost-flow.tex) · [PDF](01-min-cost-flow.pdf) · Theorem I1.2

## Theorem I1.2 · Exact minimum-cost flow or infeasibility certificate

Let $G=(V,E)$ be a directed multigraph with $m\ge 1$ arcs. Let $U\in\mathbb Z_{\ge 0}^E$, $c\in\mathbb Z^E$ and $b\in\mathbb Z^V$ be capacities, costs and demands of magnitude at most $m^{O(1)}$. The incidence matrix $B\in\mathbb R^{E\times V}$ has a positive sign at the head of each arc, so $B^\top f$ is net inflow.

There is a randomized parallel algorithm that returns an integral minimizer of

$$
\min\left\{c^\top f \ \middle|\ B^\top f=b,\quad 0\le f\le U\right\}
$$

if the problem is feasible. Otherwise it returns a set $S\subseteq V$ violating

$$
-U(\delta^+(S))\le b(S)\le U(\delta^-(S)).
$$

Here $\delta^+(S)$ and $\delta^-(S)$ are the arcs leaving and entering $S$, respectively, and a vector evaluated on a set denotes the sum of its entries. Each output has a deterministically verifiable certificate.

In the exact real-arithmetic model, expected work is $\widetilde O(m)$ and expected depth is $\widetilde O(\sqrt m)$. For each fixed $q>0$, both bounds hold jointly with probability at least $1-m^{-q}$. Separately listed isolated vertices add their input size to the work.

The [family C overview](../README.md) compares this implementation with the [anchored IPM](../anchored-ipm/README.md) and derives exact maximum flow as a corollary.

## Supporting results

Theorem I1.1 reduces the optimization problem to the [current and voltage guarantees](currents-and-voltages/README.md). Both constructions use the [adaptive graph results](adaptive-graph-algorithms/README.md). Section I5 establishes their joint use along the interior-point trajectory.

[Repository overview](../../README.md)
