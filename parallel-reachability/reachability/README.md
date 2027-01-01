# J.1 · Parallel directed reachability

Revised January 1, 2027. [December 30 version](../archive/2026-12-30/README.md) · [December 21 version](../archive/2026-12-21/README.md) · [December 18 version](../archive/2026-12-18/README.md)

> **Verification status.** The claims in this manuscript are unverified.

[Theorem 1.1](main.pdf#page=1) · [PDF](main.pdf) · [TeX source](main.tex) · [Proof strategy](main.pdf#page=2) · [Algorithm summary](main.pdf#page=33) · [References](main.pdf#page=34)

## Exact single-source reachability

Given a directed graph with $n$ vertices, $m$ edges and a source $s$, the randomized algorithm always returns exactly the vertices reachable from $s$, including $s$ itself. The leading depth exponent drops from [approximately 0.1144](../archive/2026-12-30/README.md) to **$2/27\approx 0.0741$** at every graph density.

```math
\text{Work}=(n+m)n^{o(1)},\qquad
\text{Depth}=n^{2/27+o(1)}.
```

**Probability.** The two bounds hold together with high probability. For any fixed $\varepsilon,c>0$ and all sufficiently large $n$, the same execution uses at most $(n+m)n^\varepsilon$ work and $n^{2/27+\varepsilon}$ depth with probability at least $1-n^{-c}$. Exceptional runs can take longer.

**Model.** The uniform algorithm runs on a parallel random-access machine (PRAM) with $O(\log(2n))$-bit words and independent fair random bits. [Section 2.1](main.pdf#page=3) explains how to use exclusive reads and writes with polylogarithmic overhead. Loops can be discarded. For polynomial-size inputs, sorting removes duplicate edges.

## Comparison with prior work

The first two rows assume $m=\Omega(n)$ and allow polylogarithmic work overhead. The two J.1 drafts allow subpolynomial overhead. Here $\omega$ denotes the matrix multiplication exponent at polylogarithmic parallel depth.

| Result | Work | Depth | Correctness |
| --- | --- | --- | --- |
| [Jambulapati, Liu and Sidford, Theorem 1](https://arxiv.org/pdf/1905.08841#page=2) | $\widetilde O(m)$ | $n^{1/2+o(1)}$ | With high probability |
| [Ashvinkumar et al., Theorem 1](https://arxiv.org/pdf/2605.03892#page=5) | $\widetilde O(m)$ | $(n^{\omega+o(1)}/m)^{1/(2\omega-2)}$ | With high probability, both directions |
| [J.1 · December 30, 2026](../archive/2026-12-30/main.pdf#page=2) (unverified) | $(m+n)^{1+o(1)}$ | $n^{\beta+o(1)}$, $\beta=2-4\sqrt{2}/3\approx 0.1144$ | Every run |
| **[J.1 · January 1, 2027](main.pdf#page=1)** (unverified) | $(n+m)n^{o(1)}$ | **$n^{2/27+o(1)}$, $2/27\approx 0.0741$** | Every run |

For $m=\Theta(n)$, the first two bounds give $n^{1/2+o(1)}$ depth. For $m=\Theta(n^2)$, [Ashvinkumar et al., Table 1](https://arxiv.org/pdf/2605.03892#page=6) give an explicit $n^{0.136}$ bound. Their algorithm also finds all vertices that can reach $s$. Running J.1 on the graph and its reversal gives both sets within the same asymptotic bounds.

**Polylogarithmic depth.** [Kogan and Parter, Theorem 1.1](https://arxiv.org/pdf/2608.13231#page=4) achieve polylogarithmic depth with $\widetilde O(T^{\omega/2})$ work, where $T$ counts ordered pairs in the transitive closure. A directed path has only $n-1$ edges but $\Theta(n^2)$ reachable pairs. On this input their work bound becomes $\widetilde O(n^\omega)$, while J.1 claims $n^{1+o(1)}$ work.

## How the exponent reaches 2/27

The draft builds on the [December 30 manuscript contributed by Wuwei Yuan](../archive/2026-12-30/README.md). It includes the reduction from general directed graphs to searches on directed acyclic graphs (DAGs) with a given topological order. Each search can use earlier answers to decide which subgraphs to visit.

1. **Share the preparation.** [Section 4.1](main.pdf#page=11) samples one list of lower endpoints at each stage. Several subgraphs can request the same part of the partition associated with a sampled endpoint. The algorithm prepares that part once for all of them.
2. **Count preparation and visits separately.** When a search crosses the boundary of a request, it can defer a suffix of a cell. [Lemma 4.1](main.pdf#page=13) limits how many positions on a chain can contribute such a suffix during a search. [Section 8](main.pdf#page=24) accounts for preparing the alternatives and visiting the selected subgraphs.
3. **Choose the depth exponent.** [Lemma 6.1](main.pdf#page=20) uses the minimum of $1/x+1/v+1/(vu)$ over positive $x,v,u$ with $x+v+u=1$. The minimum is $27/2$, attained at $(2/9,4/9,1/3)$. The analysis first obtains depth $n^{1/d+o(1)}$ for fixed rational $13<d<27/2$. [Section 9.3](main.pdf#page=31) combines these choices into one uniform algorithm with leading exponent $2/27$.
4. **Verify the answer.** The algorithm checks the topological orders and the reachability equations for the DAG searches. It checks that the final set contains the source and is closed under outgoing edges. If no attempt passes within the allotted budgets, it uses breadth-first search.

The [bounds for smaller reachable sets and prediction errors](../archive/2026-12-30/README.md#smaller-reachable-sets-and-prediction-errors) use the December 30 exponent. The January 1 theorem concerns ordinary single-source reachability.

## Build

Run `latexmk -pdf main.tex` in this directory, or run `pdflatex main.tex` three times. The source includes the bibliography.

[J · Overview](../README.md) · [J.2 · Exact BFS and signed-integer SSSP](../sssp/README.md) · [Graph algorithms overview](../../README.md)
