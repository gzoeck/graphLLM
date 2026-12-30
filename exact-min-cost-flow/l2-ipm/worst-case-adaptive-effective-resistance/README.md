# A.2.1 · Fully dynamic effective resistance and electrical energy

> **Verification status.** The primal-dual ℓ₂ IPM and its companion results are only partially verified. Some parts of the proofs received more scrutiny than others during development.

[Main proof, 8 pages](worst-case-adaptive-effective-resistance.pdf) · [TeX](worst-case-adaptive-effective-resistance.tex) · [Proof guide](PROOF-GUIDE.md) · [Supporting manuscripts](MANUSCRIPTS.md)

**Each edge insertion, deletion and query takes $n^{o(1)}$ worst-case time.** The data structure gives a $(1+\varepsilon)$ approximation against an adaptive adversary that can choose the next operation after seeing every previous answer. Theorem 1.1 treats effective resistance. The final paragraph of Section 4 extends the same bounds to electrical energy for sparse demands.

> **Development history.** This result grew out of the same month-long collaboration between human researchers and Astra that produced the [primal-dual ℓ₂ IPM for exact minimum-cost flow](../README.md).

## From incremental to fully dynamic effective resistance

This result builds on [*Incremental All-Pairs Effective Resistance in Almost-Linear Time*](background/energy/references/839-2.pdf) by Gramoz Goranci, Rasmus Kyng, Maximilian Probst Gutenberg, Yibin Zhao and Gernot Zöcklein, [STOC 2027 submission 839](https://sigact-stoc.github.io/stoc2027/).

Their Theorem 1.1 starts with an empty graph and assumes a polynomially bounded conductance ratio. For inverse-polylogarithmic accuracy and a polynomial-length sequence fixed by an oblivious adversary, the amortized time per insertion or query is $n^{o(1)}$.

The [adaptive Schur-complement construction](manuscripts/adaptive-schur-arbitrary-k.tex) uses the random-walk hitting sets described in Definition 3.9 and Lemma 3.11 of that submission, together with the walk-sampling methods of Section 5. The hitting sets control how many distinct vertices a walk visits before reaching a terminal.

The fully dynamic result adds deletions, allows the adversary to use previous answers, and bounds the time of each operation in the worst case. The theorem below specifies its accuracy range.

## Problem

Let $G=(V,E)$ be an undirected multigraph on $n$ named vertices with positive conductances $w_e$. Orient the edges arbitrarily, let $B$ be the vertex-by-edge incidence matrix and define

```math
\mathcal{E}_G(d)=\min_{Bf=d}\sum_{e\in E}\frac{f_e^2}{w_e},
\qquad R_G(s,t)=\mathcal{E}_G(\mathbf{e}_s-\mathbf{e}_t).
```

An infeasible demand has energy $+\infty$. In particular, $R_G(s,t)=+\infty$ for disconnected vertices and $R_G(s,s)=0$. Updates insert an edge with a word-sized identifier or delete a live edge by its identifier. Components may split and rejoin.

## Theorem 1.1 · Worst-case time under adaptive updates

Fix constants $a,b,c > 0$ and $0 < \beta < 1/10$. Set $x=\log(2n)$. Let $m_0$ count the initial edges and $q$ count all subsequent updates and queries. Assume $m_0+q\le(2n)^a$, positive rational conductances encoded in $O(x^b)$ bits, and $x^{-\beta}\le\varepsilon\le1$.

There is a randomized online data structure using $\Theta(x)$-bit words, charging for multiword arithmetic, with the following bounds.

| Operation | Word operations |
| --- | --- |
| Initialization | $(m_0+n)n^{o(1)}$ |
| Each insertion or deletion | $\exp(O(x^{3/4}))=n^{o(1)}$ worst case |
| Each resistance or sparse energy query | $\exp(O(x^{3/4}))=n^{o(1)}$ worst case |

For every adversary using the history of answers, with probability at least $1-(2n)^{-c}$, **all answers are correct simultaneously**. For every finite resistance, the answer satisfies

```math
\frac{R_G(s,t)}{1+\varepsilon}
\le\widehat{R}(s,t)\le(1+\varepsilon)R_G(s,t).
```

Disconnected queries return $+\infty$. Deterministic time limits may be imposed on each operation, counting any overrun as a failure.

## Extension · Sparse electrical-energy queries

Under the same hypotheses, let each query specify a rational demand $d$ with $x^{O(1)}$ nonzero entries, each of $x^{O(1)}$ bits. The same preprocessing, worst-case operation and simultaneous probability bounds apply. The answer is $+\infty$ if some connected component has nonzero total demand. Otherwise,

```math
\frac{\mathcal{E}_G(d)}{1+\varepsilon}
\le\widehat{\mathcal{E}}(d)\le(1+\varepsilon)\mathcal{E}_G(d).
```

## Connection to the primal-dual ℓ₂ IPM

This is a separate result from the work on adaptive electrical data structures for the [primal-dual ℓ₂ IPM](../README.md). The flow proof uses [scheduled current and voltage updates](../currents-and-voltages/README.md) backed by [dynamic Schur complement data structures](../adaptive-graph-algorithms/README.md). The oracle here supports an online sequence of arbitrary edge insertions, deletions and scalar queries.

The reduction uses [Theorem 119 in Section 30 of the Schur manuscript](manuscripts/adaptive-schur-arbitrary-k.pdf) and its [source](manuscripts/adaptive-schur-arbitrary-k.tex). Each level forwards only polylogarithmically many edits per operation. A replacement is built and brought up to date while its predecessor continues to serve queries. This schedule gives the worst-case bound. The [earlier adaptive energy proof](background/energy/README.md) gives a total-work bound.

[A.2 · Primal-dual ℓ₂ IPM](../README.md) · [A · Exact minimum-cost flow and maximum flow](../../README.md) · [Graph algorithms overview](../../../README.md)
