# A.3 · Deterministic exact maximum flow in near-linear time

Contributed by [Wuwei Yuan](https://ywwywwyww.github.io/). Astra 6.3 obtained this result in one shot. Added December 30, 2026.

> **Verification status.** The claims in this manuscript are unverified.

[Theorem 1.1](main.pdf#page=3) · [PDF](main.pdf) · [TeX source](main.tex) · [Bibliography](references.bib) · [Proof outline](main.pdf#page=4) · [Algorithm](main.pdf#page=6)

## Exact directed maximum flow and minimum cut

The proposed algorithm returns **an integral maximum $s$–$t$ flow on the original arcs and a minimum $s$–$t$ cut**. Its deterministic worst-case running time at every density is

```math
O\big((m+n)\log^{O(1)}n\big).
```

**Input.** A directed multigraph with $n$ vertices, $m$ arcs, distinct terminals $s,t$ and integer capacities $0\le u_e\le n^{c_0}$ for any fixed $c_0\ge0$. The graph may have loops, parallel and opposite arcs, and isolated vertices.

**Model.** On a word RAM with $\Theta(\log n)$-bit words, the algorithm assumes $m\le n^{O(1)}$. With $\Theta(\log(m+n))$-bit words it permits unrestricted multiplicity. The logarithmic exponent is absolute. The implicit constant may depend on $c_0$ and the word size. The algorithm does not need to know $c_0$.

## Comparison with prior work

| Result | Problem and guarantee | Sequential time |
| --- | --- | --- |
| [Van den Brand et al., Theorem 1.1](https://arxiv.org/pdf/2309.16629#page=4) | Deterministic exact minimum-cost flow with integral data bounded by $U$ for capacities and demands and $C$ for costs | $m^{1+o(1)}\log U\log C$ for $U,C\ge2$ |
| [Wice, Theorem 2.1](https://arxiv.org/pdf/2612.21496v1#page=2) | Las Vegas maximum flow and minimum cut for $m\ge1$ and integer capacities in $[0,U_0]$ | $O(m\log^{O(1)}(nU_0))$ in expectation |
| **[A.3 · Theorem 1.1](main.pdf#page=3)** (unverified) | Deterministic maximum flow and minimum cut for polynomially bounded nonnegative integer capacities | **$O((m+n)\log^{O(1)}n)$ in the worst case** |

For polynomially bounded inputs, [adding a return arc of cost $-1$](../README.md#corollary--exact-maximum-flow) gives maximum flow from the first row in almost-linear time. [Wice’s December 25 revision, Corollary 5.1](https://arxiv.org/pdf/2612.21496v2#page=20) gives polylogarithmic overhead in expectation. The proposed bound gives that overhead deterministically in the worst case, including $O(n)$ time to process the vertices.

**Sparse graphs.** The [comparison on page 4](main.pdf#page=4) reports two deterministic bounds from an unpublished December 20 manuscript, $\widetilde O(m+n\exp(O(\log n/\log\log n)))$ and $(m+n)\exp(O(\sqrt{\log n}))$. The first already gives near-linear time for $m\ge n^{1+\delta}$ with fixed $\delta>0$. When $m=\Theta(n)$, both bounds retain a superpolylogarithmic factor. The new claim gives $O(n\log^{O(1)}n)$ in that case.

## How the algorithm certifies a maximum flow

1. **Test a proposed value.** The [algorithm](main.pdf#page=6) merges parallel arcs and searches over integer flow values. [Section 2](main.pdf#page=7) adds artificial arcs so that sending half of every capacity satisfies the prescribed balances. The value is feasible exactly when a flow can satisfy those balances without using the artificial arcs.
2. **Update many cycles at once.** A tree edge can occur in many fundamental cycles. [Section 3](main.pdf#page=9) records each chord at two positions with opposite signs. The change on a tree edge becomes a signed interval sum. The algorithm tracks approximate sums at several time scales and [recovers an exact circulation](main.pdf#page=78) with an error bound independent of interval length.
3. **Round and verify.** Once the total artificial flow is below one, rounding along Euler tours eliminates it. The algorithm restores the original arc flows and finds the source side by residual reachability. [Section 17.5](main.pdf#page=87) checks capacities, conservation, terminal separation and equality of the flow value and cut capacity.

## Related results

- [K · Strongly polynomial maximum flow](../../strongly-polynomial-max-flow/README.md) allows arbitrary finite nonnegative real capacities and claims $m^{1+o(1)}$ operations. A.3 uses integrality in the value search and rounding.
- [L · Exact parallel maximum flow](../../parallel-max-flow/README.md) gives randomized work and depth bounds for the same integer-capacity problem.
- [N · Directed global and rooted minimum cut](../../directed-global-min-cut/README.md) can use the integral flows returned by A.3. Its near-linear running time is conditional on Theorem 1.1 here.

## Build

Run `latexmk -xelatex main.tex` in this directory to compile the manuscript with XeLaTeX and BibTeX.

[A · Exact minimum-cost flow and maximum flow](../README.md) · [Graph algorithms overview](../../README.md)
