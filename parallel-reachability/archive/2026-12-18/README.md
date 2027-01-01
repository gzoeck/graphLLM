# J · Parallel directed reachability (December 18, 2026)

> **Archived version.** The [December 21 revision](../2026-12-21/README.md) lowered the leading depth exponent from $0.499999$ to $0.492$. The [December 30 revision](../2026-12-30/README.md) reached about $0.1144$. The [January 1, 2027 revision](../../reachability/README.md) gives $2/27\approx 0.0741$ with almost-linear work.

Contributed by [Wuwei Yuan](https://ywwywwyww.github.io/).

> **Verification status.** The claims in this manuscript are unverified.

[Theorem 1](parallel-reachability-proof.pdf#page=1) · [PDF](parallel-reachability-proof.pdf) · [TeX source](parallel-reachability-proof.tex) · [Algorithm summary, page 19](parallel-reachability-proof.pdf#page=19)

## Exact single-source reachability

Given a directed graph with $n$ vertices, $m$ edges and a source $s$, the randomized algorithm returns exactly the vertices reachable from $s$, including $s$ itself. It achieves **almost-linear work and sub-square-root depth at every graph density**, even when $m=\Theta(n)$.

```math
\text{Work}=(m+n)^{1+o(1)},\qquad
\text{Depth}=O(n^{1/2-\varepsilon}),\qquad
\varepsilon=10^{-6}.
```

The answer is always exact. Both resource bounds hold together with probability at least $1-n^{-c}$ for any fixed $c>0$, after adjusting the sampling constants. The algorithm uses a concurrent-read, exclusive-write (CREW) PRAM with $\Theta(\log(2n))$-bit words. It accepts an edge list or adjacency lists.

## How shortcuts reduce the depth

A shortcut adds an edge from $u$ to $v$ only if $u$ can already reach $v$. Shortcuts can reduce the number of edges needed to reach a vertex while preserving the reachable set.

1. **Build shortcuts on small graphs.** Theorem 2 treats directed acyclic graphs on $N$ vertices with maximum total degree three. The sequential construction takes $N^{1+o(1)}$ time. With high probability, every reachable pair then has a path of at most $O(N^{1/2-\eta})$ hops, where $\eta=1/50000$. The construction uses chains of intervals to cover paths by small subgraphs. A bound on 2-comparable triples controls how much these subgraphs overlap.
2. **Process the subgraphs in parallel.** The algorithm groups mutually reachable vertices and sets aside selected edges to obtain an acyclic graph on the groups. It runs local shortcut constructions in parallel and lifts the shortcuts back to the original graph. With high probability, every pair within the current distance threshold retains a shortest path in at least one of the independent decompositions.
3. **Check the answer.** A bounded breadth-first search on the augmented graph can only find vertices reachable in the original graph. If the set contains $s$ and no original edge leaves it, it contains every reachable vertex. On a failed check or an aborted construction, the algorithm runs ordinary breadth-first search on the input.

## Prior work

[Jambulapati, Liu and Sidford, Theorem 1](https://arxiv.org/pdf/1905.08841#page=2) give $n^{1/2+o(1)}$ depth with $\widetilde O(m)$ work. [Ashvinkumar, Bernstein, Probst Gutenberg and Saranurak, Theorem 1](https://arxiv.org/pdf/2605.03892#page=5) give a density-dependent bound with $\widetilde O(m)$ work. Their depth drops below $n^{1/2}$ by a polynomial factor when $m\ge n^{1+\delta}$ for fixed $\delta>0$. The manuscript obtains a fixed saving in the depth exponent even for sparse graphs, with $(m+n)^{1+o(1)}$ work.

[Current reachability and shortest paths results](../../README.md) · [Graph algorithms overview](../../../README.md)
