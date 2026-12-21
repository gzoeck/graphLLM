# J · Parallel directed reachability and shortest paths

Contributed by [Wuwei Yuan](https://ywwywwyww.github.io/).

> **Verification status.** The claims in both manuscripts are unverified.

**Monday, December 21, 2026.** The new reachability algorithm lowers the leading depth exponent from [0.499999](archive/2026-12-18/README.md) to **0.492**. The companion paper gives exact breadth-first search (BFS) and single-source shortest paths (SSSP) below square-root depth, including for signed integer weights. Astra 6.3 obtained each result in one shot.

| Problem | Work | Parallel depth | Manuscript |
| --- | --- | --- | --- |
| [J.1 · Directed reachability](reachability/README.md) | $(m+n)^{1+o(1)}$ | $n^{0.492+o(1)}$ | [PDF](reachability/main.pdf) · [TeX](reachability/main.tex) · [BibTeX](reachability/references.bib) |
| [J.2 · Exact BFS and signed-integer SSSP](sssp/README.md) | $(m+n)2^{O(\sqrt{\log n})}$ | $O(n^{1/2-1/215})$ | [PDF](sssp/main.pdf) · [TeX](sssp/main.tex) · [BibTeX](sssp/references.bib) |

Both randomized algorithms always return exact answers. For J.1 the work and depth bounds hold together with high probability. For J.2 the work bound holds on every run and the depth bound holds with high probability. Both results apply at every density, including $m=\Theta(n)$.

## What the shortcuts must preserve

Consider a directed path $s\to u\to v$ with two unit edges. Adding $s\to v$ leaves the reachable set unchanged. Counting the shortcut as one ordinary edge would give the wrong BFS level for $v$.

- [J.1](reachability/README.md) adds shortcuts between vertices already connected by a directed path. A bounded search can then find the reachable set in fewer rounds.
- [J.2](sssp/README.md) assigns each shortcut the weight of a walk in the input graph. It uses approximate distances on positive weights to recover exact distances and handles reachable negative cycles separately.

## Depth bounds and their assumptions

Both proofs use a counting bound to limit how many times a path or vertex enters smaller subproblems. The strongest bounds use [Shuma Sato, Theorem 2](https://hexagonmath.org/pdf/2612.00688v1#page=2) on 2-comparable triples. Each paper proves an alternative grid bound in its own Appendix A, with the same work guarantee.

| Input to the proof | Reachability depth | BFS and SSSP depth |
| --- | --- | --- |
| Sato’s six-interval bound | $n^{123/250+o(1)}$ | $O(n^{1/2-1/215})$ |
| Self-contained grid bound | $n^{98/197+o(1)}$ · [Appendix A](reachability/main.pdf#page=89) | $O(n^{1/2-1/233})$ · [Appendix A](sssp/main.pdf#page=38) |

## Comparison with prior work

For $m=\Theta(n^{1+\beta})$ with $0\le\beta\le1$, [Ashvinkumar et al., Theorem 1](https://arxiv.org/pdf/2605.03892#page=5) for reachability and [Hoppenworth et al., Theorem 4](https://arxiv.org/pdf/2611.05061#page=4) for nonnegative integer SSSP give $\widetilde{O}(m)$ work and depth

```math
n^{1/2-\beta/(2\omega-2)+o(1)},
```

where $\omega$ is the matrix multiplication exponent. When $m=\Theta(n)$, the leading exponent is $1/2$. The two manuscripts give fixed savings of $1/125$ and $1/215$ in this sparse case, with subpolynomial work overhead. The density-dependent bounds can give smaller depth on denser graphs.

## Files and build

Each paper has its own TeX source and bibliography. From either the [reachability](reachability/) or [SSSP](sssp/) directory, run `latexmk -xelatex main.tex` to build `main.pdf` with BibTeX.

[December 18 reachability archive](archive/2026-12-18/README.md) · [Graph algorithms overview](../README.md)
