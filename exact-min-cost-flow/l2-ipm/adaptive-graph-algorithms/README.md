# A.2.3 · Dynamic Schur complements under adaptive updates

> **Verification status.** The primal-dual ℓ₂ IPM and its companion results are only partially verified. Some parts of the proofs received more scrutiny than others during development.

Supporting results for [A.2 · Primal-dual ℓ₂ IPM for exact directed minimum-cost flow](../README.md)

[Low-recourse Schur complements under adaptive updates](../04-schur.tex) · [PDF](../04-schur.pdf) · Theorem S1.1

For a weighted graph Laplacian $L$ and terminal set $T$, define the terminal Schur complement by

```math
x^\top\thinspace\mathrm{Schur}(L,T)x
=\min_{y:\thinspace y\vert_T=x} y^\top Ly.
```

## Theorem S1.1 · One fixed initial graph

Let $m$ bound the global input size. Start with an undirected graph with $M$ edges, bounded support degree and positive conductances whose largest-to-smallest ratio is polynomial in $m$. Assume $1\le h\le M$, $0 < \varepsilon < 1$, and $h$, $\varepsilon^{-1}$ and the version-tree depth are polylogarithmic in $m$. There are $\widetilde{O}(M/h)$ prescribed terminals initially and $\widetilde{O}(M/h)$ terminal additions and edge deletions on each root-to-leaf path. Both endpoints become terminals before an edge is deleted.

Each batch may depend on all preceding outputs. For any fixed $q > 0$, with probability at least $1-m^{-q}$ simultaneously over polynomially many batches, each version admits a maintained nonnegatively weighted terminal graph $H$ satisfying

```math
(1-\varepsilon)\thinspace\mathrm{Schur}(L,T)
\preceq L_H\preceq
(1+\varepsilon)\thinspace\mathrm{Schur}(L,T).
```

Here $L$ is the current Laplacian, $T$ includes the auxiliary terminals, and $\preceq$ is the positive semidefinite order. The graph has $\widetilde O_{\varepsilon}(M/h)$ edges and vertices. A batch of $b\ge1$ events changes $\widetilde O_{\varepsilon}(b)$ edge or vertex records relative to its parent. These bounds hide powers of $\log m$ and $\varepsilon^{-1}$.

For $P=\mathrm{poly}(h,\varepsilon^{-1},\log m)$, local initialization costs $O(MP)$ work and a batch costs $O(bP)$ work and $O(P)$ depth. The confidence amplification in Lemma A1.1 is charged separately across all calls at a step.

## Supporting lemmas from [Shared tools for adaptive graph algorithms](../05-adaptive-tools.tex) · [PDF](../05-adaptive-tools.pdf)

**Lemma A2.1 · Adaptive branching.** Suppose initialization fails with probability at most $p_0$. For each certified parent and admissible batch, fresh randomness produces a certified child with failure probability at most $p_1$, leaving the parent unchanged. For at most $J$ requests selected from the revealed history, the probability of any failure is at most $p_0+Jp_1$.

**Lemma A3.1 · Excursion covariance.** Let $T$ meet each connected component, let $F=V\setminus T$, and put $A=W^{1/2}B$ for the diagonal conductance matrix $W$ and edge-by-vertex incidence matrix $B$. A conductance-weighted random walk starting at $u\in T$ stops at its first positive return to $T$. Give each path $p$ from $u$ mass $\nu(p)=d_u\Pr_u(p)/2$, where $d_u$ is weighted degree. For its signed edge traversal vector $\chi_p$,

```math
\sum_p \nu(p)\thinspace W^{-1/2}\chi_p\chi_p^\top W^{-1/2}
=\mathrm{proj}_{\ker(A_F^\top)}.
```

The sum ranges over all starting terminals and excursions. Here $A_F$ consists of the columns indexed by $F$ and the right side is the orthogonal projector.

**Lemma A4.1 · Parallel pruning.** Let the initial unweighted parts have conductance at least $\varphi > 0$, and let $D\ge1$ bound the polylogarithmic version depth. Given the certificates of Section A4, a batch of $b$ deletions permits refinement separating $O(bD/\varphi)$ initial degree volume and creating $\widetilde{O}(b)$ new crossing edges. Work is $b\thinspace\mathrm{poly}(\varphi^{-1},\log m,D)$ and depth is $\mathrm{poly}(\varphi^{-1},\log m,D)$.

## Fully dynamic queries

The [separate resistance and energy result](../worst-case-adaptive-effective-resistance/README.md) combines a Schur-complement construction with scheduled rebuilding. It allows both edge insertions and deletions and gives $n^{o(1)}$ worst-case time per operation against adaptive choices.

[Repository overview](../../../README.md)
