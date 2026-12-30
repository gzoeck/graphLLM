# J · Parallel directed reachability and shortest paths

> **Verification status.** The claims in both manuscripts are unverified.

**December 30, 2026.** The new reachability manuscript lowers the leading depth exponent from [0.492](archive/2026-12-21/README.md) to **approximately 0.1144**, including on sparse graphs. The bounds for exact breadth-first search (BFS) and single-source shortest paths (SSSP) are unchanged.

| Problem | Work | Parallel depth | Manuscript |
| --- | --- | --- | --- |
| [J.1 · Directed reachability](reachability/README.md) | $(m+n)^{1+o(1)}$ | $n^{\beta+o(1)}$, $\beta\approx 0.1144$ | [PDF](reachability/main.pdf) · [TeX](reachability/main.tex) · [BibTeX](reachability/references.bib) |
| [J.2 · Exact BFS and signed-integer SSSP](sssp/README.md) | $(m+n)2^{O(\sqrt{\log n})}$ | $O(n^{1/2-1/215})$ | [PDF](sssp/main.pdf) · [TeX](sssp/main.tex) · [BibTeX](sssp/references.bib) |

Both main algorithms are randomized and always return exact answers. For J.1 the work and depth bounds hold together with high probability. For J.2 the work bound holds on every run and the depth bound holds with high probability.

## What changes for shortest paths

Suppose the graph consists of the two unit edges $s\to u\to v$. Knowing that $s$ reaches $v$ settles the reachability question. A BFS algorithm must also report that $v$ has distance two.

- [J.1](reachability/README.md) queries directed acyclic graphs with supplied topological orders. Each query reports only a set of vertices. Those answers determine which subgraphs to search next. The new proof is self-contained.
- [J.2](sssp/README.md) assigns each shortcut the weight of an original walk. It uses approximate distances on positive weights to recover exact distances and handles reachable negative cycles separately. Its strongest bound uses [Sato’s Theorem 2](https://hexagonmath.org/pdf/2612.00688v1#page=2) on 2-comparable triples. The self-contained [Appendix A](sssp/main.pdf#page=38) gives $O(n^{1/2-1/233})$ depth with the same work bound.

## Comparison with prior work

For $m=\Theta(n^{1+\zeta})$ with $0\le\zeta\le1$, [Ashvinkumar et al., Theorem 1](https://arxiv.org/pdf/2605.03892#page=5) for reachability and [Hoppenworth et al., Theorem 4](https://arxiv.org/pdf/2611.05061#page=4) for nonnegative integer SSSP give $\widetilde{O}(m)$ work and depth

```math
n^{1/2-\zeta/(2\omega-2)+o(1)},
```

where $\omega$ is the exponent for parallel matrix multiplication at polylogarithmic depth. Both give a leading exponent of $1/2$ when $m=\Theta(n)$. J.1 and J.2 each save a fixed power of $n$ on sparse graphs with subpolynomial work overhead. The density-dependent SSSP bound can give smaller depth on dense graphs with nonnegative weights.

## Reachability revisions

| Date added | Leading depth exponent | Method |
| --- | --- | --- |
| [December 18](archive/2026-12-18/README.md) | $0.499999$ | Sequential shortcut construction on small graphs |
| [December 21](archive/2026-12-21/README.md) | $123/250=0.492$ | Recursive shortcuts with Sato’s bound, or $98/197$ with the [self-contained argument](archive/2026-12-21/main.pdf#page=89) |
| [December 30](reachability/README.md) | $2-4\sqrt{2}/3\approx 0.1144$ | Adaptive queries on ordered DAGs |

[Wuwei Yuan](https://ywwywwyww.github.io/) contributed all three reachability manuscripts and the December 21 BFS and SSSP manuscript. Astra 6.3 obtained each result in one shot.

## Files and build

From either the [reachability](reachability/) or [SSSP](sssp/) directory, run `latexmk -xelatex main.tex` to build `main.pdf` with XeLaTeX and BibTeX.

[Graph algorithms overview](../README.md)
