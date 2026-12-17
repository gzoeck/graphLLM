# G · Minimum-degree spanning trees

> **Verification status.** The claims in this manuscript are unverified.

[An almost-linear-time additive-one approximation for minimum-degree spanning trees](main%2854%29.tex) · [PDF](main%2854%29.pdf) · Theorem 1

## Theorem · Additive-one approximation

Let $G=(V,E)$ be a connected undirected graph with $n$ vertices and $m$ edges. Define

```math
\Delta^\star(G)=
\min_{T\text{ spanning tree of }G}\thinspace\max_{v\in V}\deg_T(v).
```

In the word-RAM model of the general matching theorem cited in the draft, there is a Las Vegas algorithm that returns a spanning tree $T$ satisfying

```math
\max_{v\in V}\deg_T(v)\le\Delta^\star(G)+1.
```

Every output satisfies this inequality. The expected running time is $m^{1+o(1)}$. For each fixed $q > 0$, the running time is also $m^{1+o(1)}$ with probability at least $1-n^{-q}$.

## Direct reduction to maximum matching

The additive-one approximation reduces directly to **$O(\log^2 m)$ instances of exact maximum-cardinality matching** on general graphs. Each instance has $O(m\log n)$ vertices and edges in total.

Binary search tests $O(\log n)$ degree bounds $k$. Each test starts with an edgeless spanning forest. In each round, one matching instance either certifies $k<\Delta^\star$ or yields a degree-$k$ parity join. Using the join and an Euler tour, the algorithm reduces the number of components from $r$ to at most $\lceil r/2\rceil$ while keeping the maximum degree at most $k+1$.

Each test therefore takes at most $\lceil\log_2 n\rceil$ rounds. The total is $O(\log^2 n)$ matching instances, hence $O(\log^2 m)$ because a connected graph satisfies $n\le m+1$.

## Previous additive-one guarantee

[Bhattacharya, Farokhnejad, Saranurak and Wang, Theorem 1.1](https://arxiv.org/pdf/2607.11413v2#page=5) achieve the same $\Delta^\star+1$ guarantee deterministically in $\widehat{O}(m\sqrt{n})$ time. Here $\widehat{O}$ hides a factor of $n^{o(1)}$. Their [Theorem 1.2](https://arxiv.org/pdf/2607.11413v2#page=5) allows maximum degree $\lceil(1+\varepsilon)\Delta^\star\rceil+1$ and runs in $\widetilde{O}(m/\varepsilon^3)$ time for $0<\varepsilon<1$.

[Repository overview](../README.md)
