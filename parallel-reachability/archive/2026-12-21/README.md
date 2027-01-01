# J.1 · Parallel directed reachability (December 21, 2026)

> **Archived version.** This manuscript is dated December 20 and was added on December 21. The [December 30 revision](../2026-12-30/README.md) lowered the leading depth exponent from $0.492$ to about $0.1144$. The [January 1, 2027 revision](../../reachability/README.md) gives $2/27\approx 0.0741$ with almost-linear work.

Contributed by [Wuwei Yuan](https://ywwywwyww.github.io/).

> **Verification status.** The claims in this manuscript are unverified.

[Theorem 1.1](main.pdf#page=2) · [PDF](main.pdf) · [TeX source](main.tex) · [Bibliography](references.bib) · [December 18 version](../2026-12-18/README.md)

## Exact single-source reachability

Given a directed graph with $n$ vertices, $m$ edges and a source $s$, the randomized algorithm always returns exactly the vertices reachable from $s$, including $s$ itself. The December 21 revision improves the leading depth exponent from **0.499999 to 0.492**, even when $m=\Theta(n)$.

```math
\text{Work}=(m+n)^{1+o(1)},\qquad
\text{Depth}=n^{123/250+o(1)}=n^{0.492+o(1)}.
```

The two bounds hold simultaneously with probability at least $1-n^{-c}$ for any fixed $c>0$, after adjusting the sampling constants. The algorithm uses a parallel random-access machine (PRAM) with $O(\log n)$-bit words. With parallel edges, it assumes $m\le n^{O(1)}$ so the edge list is addressable.

The exponent $123/250$ uses [Sato’s Theorem 2](https://hexagonmath.org/pdf/2612.00688v1#page=2) on 2-comparable triples. The [self-contained proof in Appendix A](main.pdf#page=89) gives **$n^{98/197+o(1)}$ depth** with the same work and probability guarantees.

## How the depth improves

The [original algorithm](../2026-12-18/parallel-reachability-proof.pdf#page=19) built shortcuts sequentially on small directed acyclic graphs (DAGs) of maximum total degree three. The revision builds them recursively on shallow DAGs, where each reachable pair already has a path with a bounded number of edges.

1. **Cover the rest of a path.** [Section 2](main.pdf#page=4) groups intervals into chains. Each vertex records the last endpoint of each sampled chain that can reach it. Once a path meets a sampled interval, either a shortcut through an endpoint covers the path or one of these indices stays constant along the remaining suffix.
2. **Recurse on smaller graphs.** [Sections 3–4](main.pdf#page=14) use the constant index to cover the suffix with small subgraphs. The bound on 2-comparable triples limits how much these subgraphs overlap. [Section 5](main.pdf#page=21) extends the construction to arbitrary directed graphs using the shallow-graph reduction of [Haeupler, Jiang and Saranurak](https://arxiv.org/pdf/2508.20302#page=2).
3. **Certify the answer.** Every shortcut follows a directed path in the input. A bounded breadth-first search therefore finds only reachable vertices. If the set contains $s$ and no original edge leaves it, it contains every reachable vertex. Ordinary search on the input supplies the fallback.

## Correcting predicted answers

[Theorem 17.5](main.pdf#page=84) starts with one predicted reachability bit per vertex and an upper bound $k$ on the number of wrong bits. It recovers the exact set in $(m+n)n^{o(1)}$ work and $(1+k)^{0.492}n^{o(1)}$ depth. For this variant, correctness and both resource bounds hold jointly with high probability.

## Prior work

[Jambulapati, Liu and Sidford, Theorem 1](https://arxiv.org/pdf/1905.08841#page=2) give $\widetilde{O}(m)$ work and $n^{1/2+o(1)}$ depth. [Ashvinkumar, Bernstein, Probst Gutenberg and Saranurak, Theorem 1](https://arxiv.org/pdf/2605.03892#page=5) compute reachability both from and to $s$ in $\widetilde{O}(m)$ work. Their depth improves polynomially on square-root depth for $m\ge n^{1+\delta}$ with fixed $\delta>0$ and can be smaller on dense graphs. The proposed algorithm saves $1/125$ in the depth exponent for reachability from $s$ at every density.

[J · Overview](../../README.md) · [J.2 · Exact BFS and signed-integer SSSP](../../sssp/README.md) · [Graph algorithms overview](../../../README.md)
