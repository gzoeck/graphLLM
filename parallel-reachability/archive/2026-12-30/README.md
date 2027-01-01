# J.1 · Parallel directed reachability (December 30, 2026)

> **Archived version.** The [January 1, 2027 revision](../../reachability/README.md) lowers the leading depth exponent from about $0.1144$ to **$2/27\approx 0.0741$**. The bounds for smaller reachable sets and prediction errors below belong to this December 30 manuscript.

Contributed by [Wuwei Yuan](https://ywwywwyww.github.io/). Astra 6.3 obtained the December 30 result in one shot.

Revised December 30, 2026. [December 21 version](../2026-12-21/README.md) · [December 18 version](../2026-12-18/README.md)

> **Verification status.** The claims in this manuscript are unverified.

[Theorem 1.1](main.pdf#page=2) · [PDF](main.pdf) · [TeX source](main.tex) · [Bibliography](references.bib) · [Algorithm outline](main.pdf#page=3)

## Exact single-source reachability

Given a directed graph with $n$ vertices, $m$ edges and a source $s$, the randomized algorithm always returns the set $R$ of vertices reachable from $s$, including $s$. The December 30 revision lowers the leading depth exponent **from $0.492$ to approximately $0.1144$** at the same almost-linear work bound, even for $m=\Theta(n)$.

```math
\beta=2-\frac{4\sqrt{2}}{3}\approx 0.1144,\qquad
\text{Work}=(m+n)^{1+o(1)},\qquad
\text{Depth}=n^{\beta+o(1)}.
```

**Model and probability.** One uniform algorithm runs on a parallel random-access machine (PRAM) with $O(\log n)$-bit words. It counts active work, including sorting and resolving simultaneous writes. For lists with repeated edges the addressability assumption is $m\le n^{O(1)}$. Both bounds hold together with probability at least $1-n^{-c}$ for every fixed $c>0$ and all sufficiently large $n$. The algorithm needs neither a confidence parameter nor predictions. A fallback search can take longer on exceptional runs.

## Comparison with prior work

The first two rows assume $m=\Omega(n)$ and give polylogarithmic work overhead. The two J.1 manuscripts allow subpolynomial overhead. Here $\omega$ is the exponent for parallel matrix multiplication at polylogarithmic depth.

| Result | Work | Depth | Correctness |
| --- | --- | --- | --- |
| [Jambulapati, Liu and Sidford, Theorem 1](https://arxiv.org/pdf/1905.08841#page=2) | $\widetilde O(m)$ | $n^{1/2+o(1)}$ | With high probability |
| [Ashvinkumar et al., Theorem 1](https://arxiv.org/pdf/2605.03892#page=5) | $\widetilde O(m)$ | $(n^{\omega+o(1)}/m)^{1/(2\omega-2)}$ | With high probability, both directions |
| [J.1 · December 21](../2026-12-21/main.pdf#page=2) (unverified) | $(m+n)^{1+o(1)}$ | $n^{123/250+o(1)}$ | Every run |
| **[J.1 · December 30](main.pdf#page=2)** (unverified) | $(m+n)^{1+o(1)}$ | **$n^{\beta+o(1)}$, $\beta\approx 0.1144$** | Every run |

For $m=\Theta(n)$, both literature bounds give depth $n^{1/2+o(1)}$. For $m=\Theta(n^2)$, [Ashvinkumar et al., Table 1](https://arxiv.org/pdf/2605.03892#page=6) give an explicit $n^{0.136}$ bound. Their algorithm also finds the vertices that can reach $s$. Running J.1 on the graph and its reversal gives both sets within the same asymptotic bounds.

## How adaptive queries reduce the depth

The [December 21 proof](../2026-12-21/README.md) builds shortcuts and uses a bound on 2-comparable triples. The December 30 proof is self-contained. It uses the answers to searches on directed acyclic graphs (DAGs) to decide which smaller graphs to search next.

1. **Reduce to ordered DAGs.** [Theorem 2.2](main.pdf#page=5) represents paths in a general digraph using DAGs with supplied topological orders. A query returns just a set of vertices. The reduction transfers any rational depth exponent in $[0,1]$ from an almost-linear-work DAG solver that succeeds with constant probability greater than $1/2$.
2. **Search at most one interval per chain.** Write $a\leadsto b$ if $a$ reaches $b$ and let $I(a,b)$ consist of all $v$ with $a\leadsto v\leadsto b$. Reaching $a$ settles the entire interval positively. Missing $b$ rules out the entire interval. If each interval ends at a vertex that reaches the start of the next, at most one interval can have a missed start and a reached end. [Sections 3–4](main.pdf#page=9) use this observation to skip subgraphs. [Section 6](main.pdf#page=26) accounts separately for preparing subgraphs and searching the ones selected.
3. **Check the answer.** On an ordered DAG the answer must contain the source, be closed under outgoing edges and give each other reported vertex a predecessor in the set. Following predecessors proves reachability because the order strictly decreases. [Section 7.3](main.pdf#page=39) explains how the algorithm checks the result on the original graph and falls back to breadth-first search if necessary.

## Smaller reachable sets and prediction errors

**Without predictions**, [Corollaries 8.3 and 9.2](main.pdf#page=43) give depth $(1+\vert R\vert)^\beta n^{o(1)}$ and the sharper $(1+K_s)^\beta n^{o(1)}$, where $K_s=\max_{v\in R}\vert I(s,v)\vert$. For example, in a star with every arc pointing away from $s$, all $n$ vertices are reachable but $K_s=2$. The interval bound then gives $n^{o(1)}$ depth.

**With trusted samples**, [Theorem 8.1](main.pdf#page=40) gives $(n/r)^\beta n^{o(1)}$ additional depth given correct answers for $1\le r\le n$ vertices sampled independently and uniformly with replacement, independently of the algorithm. These three results always return the correct set. Almost-linear work and the depth bound hold jointly with high probability.

**With one predicted bit per vertex**, [Theorem 9.1](main.pdf#page=43) gives $(m+n)^{1+o(1)}$ work and $(1+k)^\beta n^{o(1)}$ depth. Supply a bound $k$ on the number of false positives in any interval whose endpoints are false positives, and likewise for false negatives. Count both endpoints and allow $a=b$. Here correctness and both resource bounds hold jointly with high probability. Exceptional runs can return an incorrect answer.

The [previous Theorem 17.5](../2026-12-21/main.pdf#page=84) used the total error count and exponent $0.492$. For example, on a DAG where no false positive reaches another and no false negative reaches another, the December 30 bound allows $k=1$ regardless of the total number of mistakes.

## Build

Run `latexmk -xelatex main.tex` in this directory to compile the manuscript with XeLaTeX and BibTeX.

[J · Overview](../../README.md) · [J.2 · Exact BFS and signed-integer SSSP](../../sssp/README.md) · [Graph algorithms overview](../../../README.md)
