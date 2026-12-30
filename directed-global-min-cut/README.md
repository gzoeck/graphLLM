# N · Directed global and rooted minimum cut

Contributed by [Wuwei Yuan](https://ywwywwyww.github.io/). Astra 6.3 obtained this result in one shot. Added December 30, 2026.

> **Verification status.** The claims in this manuscript are unverified. The near-linear running time in Corollary 1.2 also assumes the unverified [deterministic maximum-flow theorem in A.3](../exact-min-cost-flow/deterministic-max-flow/main.pdf#page=3).

[Theorem 1.1 and Corollaries 1.2–1.3](main.pdf#page=2) · [PDF](main.pdf) · [TeX source](main.tex) · [Bibliography](references.bib) · [Reduction outline](main.pdf#page=3)

## Which cut does the algorithm find?

For a vertex set $S$, write $\rho(S)$ for the total capacity of the arcs leaving $S$. The algorithm returns **the minimum value and one side attaining it**.

| Problem | Minimize $\rho(S)$ over |
| --- | --- |
| Global minimum cut | All nonempty proper subsets of $V$ |
| Rooted minimum cut with sink $r$ | All nonempty subsets of $V\setminus\lbrace r\rbrace$ |

For example, consider two vertices joined by an arc of capacity $7$ from $s$ to $r$ and an arc of capacity $2$ from $r$ to $s$. The rooted cut with sink $r$ has value $7$. The global cut can choose the side $\lbrace r\rbrace$ and has value $2$.

**Input and model.** A directed multigraph with $n\ge2$ vertices, $m$ arcs and **positive integer capacities** at most $n^{c_0}$ for any fixed $c_0\ge0$. Loops, parallel and opposite arcs, and isolated vertices are allowed. The word RAM uses $\Theta_{c_0}(\log(2+n+m))$-bit words.

## Deterministic reduction to integral maximum flow

[Theorem 1.1](main.pdf#page=2) uses only integral maximum flow. If call $i$ has $p_i$ vertices and $q_i$ arcs, the reduction bounds two costs separately.

```math
\begin{aligned}
\sum_i(p_i+q_i) & = O_{c_0}\big((m+n)\log^{20}(2n)\big),\\
\text{Additional word operations} & = O_{c_0}\big((m+n)\log^{20}(2n)\big).
\end{aligned}
```

The sum allows many small calls. Each instance has distinct terminals, $2\le p_i\le n+2$, $q_i\le2p_i^2$ and nonnegative integer capacities at most $p_i^2$. The oracle must return an integral maximum flow on the supplied arcs. The reduction recovers cut sides from the residual networks.

## Running time with different flow algorithms

The reduction stands independently of [Section A.3](../exact-min-cost-flow/deterministic-max-flow/README.md). The cost of the flow calls determines the full running time. Write $L=\lceil\log_2(2n)\rceil$.

| Flow algorithm | Consequence for either cut problem | Deterministic time |
| --- | --- | --- |
| [Van den Brand et al. (2023), Theorem 1.1](https://arxiv.org/pdf/2309.16629#page=4) | Corollary 1.3, word RAM | $(m+n)^{1+o(1)}$ |
| [Van den Brand et al. (2024), Theorem 6.17](https://arxiv.org/pdf/2407.10830#page=50) | Corollary 1.3, in the model of the static flow algorithm | $(m+n)2^{O_{c_0}(L^{5/6}\log(2L))}$ |
| **[A.3 · Theorem 1.1](../exact-min-cost-flow/deterministic-max-flow/main.pdf#page=3)** (unverified) | Corollary 1.2, conditional worst-case word RAM | **$O_{c_0,\gamma}((m+n)\log^{20+\gamma}(2n))$** |

**Why the exponents add.** Suppose the algorithm in A.3 takes $O((p+q)\log^\gamma(2p))$ time for an absolute constant $\gamma$. Each call satisfies $\log(2p)=O(\log(2n))$. Multiplying the total input size by the largest overhead per vertex or arc gives Corollary 1.2.

For the two published minimum-cost flow algorithms, [Section 7.4](main.pdf#page=21) adds a return arc of cost $-1$ to recover the required flow. [Appendix A](main.pdf#page=23) gives the deterministic routing argument used in the explicit 2024 bound.

**Many parallel arcs.** A scan and two bucket sorts remove loops and merge parallel arcs with the same ordered endpoints. Let $m'$ count the remaining arcs. [Corollaries 1.2 and 1.3](main.pdf#page=2) charge the full overhead only on the smaller graph. The conditional time becomes $O_{c_0,\gamma}(m+n+(m'+n)L^{20+\gamma})$. The corresponding 2024 bound is $O_{c_0}(m+n)+(m'+n)2^{O_{c_0}(L^{5/6}\log(2L))}$.

## Comparison with prior work

- [Hao and Orlin](https://doi.org/10.1006/jagm.1994.1043) give a deterministic $\widetilde O(mn)$ algorithm for weighted directed global minimum cut using a sequence of related maximum-flow problems.
- [Fleischmann, Li, Saranurak and Wang, Theorem 1.1](https://arxiv.org/pdf/2610.10898v2#page=1) give a randomized reduction for directed global minimum cut with $\widetilde O(m)$ total flow input size and additional time for $n\le m\le n^{O(1)}$ and polynomially bounded positive integer capacities. They repeatedly [sample a new arborescence](https://arxiv.org/pdf/2610.10898v2#page=2) and succeed with high probability. N claims polylogarithmic overhead deterministically for both global and rooted cuts.
- The [earlier unpublished reduction discussed in Section 1.1](main.pdf#page=3) used a separate cut player on undirected graphs to obtain near-linear overhead. The present construction uses integral maximum flow alone.

## From global cuts to rooted searches

1. **Try both orientations.** Fix any sink $r$. A side excluding $r$ is a candidate for the rooted problem. A side containing $r$ has the same outgoing capacity as its complement in the reversed graph. Solve both rooted instances, complement the reversed answer and keep the cheaper cut.
2. **Locate a small cut.** [Section 2](main.pdf#page=4) tests whether the rooted optimum lies below a threshold. It marks sets of vertices called receivers at successive scales and searches for a cut meeting one set while avoiding the next.
3. **Construct receivers using flows.** [Sections 3–4](main.pdf#page=7) join directed paths between terminals. A failed join identifies a split with little capacity in the backward direction. Successful joins give a circulation that certifies groups for contraction. [Sections 5–6](main.pdf#page=12) contract these groups and then restore them while controlling congestion.

**Input size.** With numbered vertices, an arc list and an output list of vertices, [Section 1.1](main.pdf#page=3) allows $m+1$ in place of $m+n$. If $m<n-1$, some nonroot vertex has no outgoing arc and gives a zero cut. Scanning every vertex or writing a membership vector adds $O(n)$.

## Build

Run `latexmk -xelatex main.tex` in this directory to compile the manuscript with XeLaTeX and BibTeX.

[A.3 · Deterministic exact maximum flow](../exact-min-cost-flow/deterministic-max-flow/README.md) · [Graph algorithms overview](../README.md)
