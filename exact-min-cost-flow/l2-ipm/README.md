# A.2 · Primal-dual ℓ₂ IPM for exact directed minimum-cost flow

> **Verification status.** The primal-dual ℓ₂ IPM and its companion results are only partially verified. During the month-long collaboration, the team checked some parts of the proofs more thoroughly than others.

[Minimum-cost flow from two electrical data structures](01-min-cost-flow.tex) · [PDF](01-min-cost-flow.pdf) · Theorem I1.2

The **primal-dual $\ell_2$ interior-point method (IPM)** uses [dynamic Schur complement data structures](adaptive-graph-algorithms/README.md) to support [primal currents and dual voltages](currents-and-voltages/README.md). These structures maintain sparse spectral approximations of terminal Schur complements as edges are deleted and terminals are added. Each update batch may depend on previous answers. A scalar gain test chooses between a primal current step and a dual voltage step.

> **Development history.** This result grew out of a month-long collaboration between human researchers, Astra 6 and Astra 6.2. Astra 6.3 completed the remaining steps of the proof.

## Theorem I1.2 · Exact minimum-cost flow or infeasibility certificate

Let $G=(V,E)$ be a directed multigraph with $m\ge 1$ arcs. Let $U\in\mathbb Z_{\ge 0}^E$, $c\in\mathbb{Z}^E$ and $b\in\mathbb{Z}^V$ be capacities, costs and demands of magnitude at most $m^{O(1)}$. The incidence matrix $B\in\mathbb{R}^{E\times V}$ has a positive sign at the head of each arc, so $B^\top f$ is net inflow.

There is a randomized parallel algorithm that returns an integral minimizer of

```math
\min\lbrace c^\top f \mid B^\top f=b,\quad 0\le f\le U\rbrace
```

if the problem is feasible. Otherwise it returns a set $S\subseteq V$ violating

```math
-U(\delta^+(S))\le b(S)\le U(\delta^-(S)).
```

Here $\delta^+(S)$ and $\delta^-(S)$ are the arcs leaving and entering $S$, respectively, and a vector evaluated on a set denotes the sum of its entries. Each output has a deterministically verifiable certificate.

In the exact real-arithmetic model, expected work is $\widetilde{O}(m)$ and expected depth is $\widetilde{O}(\sqrt{m})$. For each fixed $q > 0$, both bounds hold jointly with probability at least $1-m^{-q}$. Separately listed isolated vertices add their input size to the work.

The [family A overview](../README.md) compares this implementation with the [anchored IPM](../anchored-ipm/README.md) and derives exact maximum flow as a corollary.

## The primal-dual ℓ₂ step

Let $A=W^{1/2}B$ be the weighted incidence matrix for the current positive diagonal weights $W$, let $v\ne0$ be the scaled gradient in Section I3, and let $\zeta$ be the voltage tolerance specified in Section I1. Under the current and voltage guarantees, the selected direction $q$ satisfies

```math
q\in\ker(A^\top)\cup\mathrm{im}(A),\qquad
\Vert q\Vert_2\le1,\qquad v^\top q\ge\zeta\Vert v\Vert_2.
```

The two subspaces correspond to a circulation and a voltage gradient in scaled coordinates.

## [A.2.1 · Fully dynamic effective resistance and electrical energy](worst-case-adaptive-effective-resistance/README.md)

The work on the primal-dual $\ell_2$ IPM also yields a separate data structure with **$n^{o(1)}$ worst-case time for each update and each query against an adaptive adversary**.

It supports edge insertions and deletions, $(1+\varepsilon)$-approximate effective resistance between any pair, and $(1+\varepsilon)$-approximate minimum electrical energy for demands of polylogarithmic support. All answers are valid simultaneously with high probability, even when later operations depend on earlier answers. The [eight-page proof](worst-case-adaptive-effective-resistance/worst-case-adaptive-effective-resistance.pdf) specifies the precision and operation limits in Theorem 1.1 and extends the result to sparse demands in Section 4.

The fully dynamic result builds on [*Incremental All-Pairs Effective Resistance in Almost-Linear Time*](worst-case-adaptive-effective-resistance/background/energy/references/839-2.pdf), the STOC 2027 submission by Goranci, Kyng, Probst Gutenberg, Zhao and Zöcklein.

## Supporting results for the IPM

Theorem I1.1 reduces exact minimum-cost flow to two electrical data structures. Section I5 verifies their guarantees along the interior-point trajectory.

- [A.2.2 · Primal currents and dual voltages](currents-and-voltages/README.md) states the guarantees for each data structure and specifies the allowed update schedules.
- [A.2.3 · Dynamic Schur complements under adaptive updates](adaptive-graph-algorithms/README.md) gives the graph algorithms used by both data structures.

[Repository overview](../../README.md)
