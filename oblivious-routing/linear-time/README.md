# D.3 · Linear-time ℓ∞ oblivious routing and a single weighted Laplacian

> **Verification status.** Both theorems in this manuscript are unverified.

[Linear-time oblivious routing and a single weighted Laplacian](two-theorems-oblivious-routing.pdf) · [TeX source](two-theorems-oblivious-routing.tex) · Theorems 1 and 2

**On undirected graphs with a polynomial capacity ratio, we can construct and apply an $n^{o(1)}$-competitive oblivious router in linear time.** The same preprocessing computes edge conductances in linear time so that **one weighted Laplacian solve per demand** achieves the same competitive bound under the original capacities.

| Operation | Work | Parallel depth |
| --- | --- | --- |
| Randomized preprocessing for both theorems | $O(m)$ | $n^{o(1)}$ |
| Theorem 1 · Apply the fixed router to one demand | $O(m)$ | $\mathrm{polylog}(n)$ |
| Theorem 2 · Route using only the conductances | One exact Laplacian solve plus $O(m)$ | Depth of the solve plus one parallel pass over the edges |

## Shared guarantee

Let $G$ be a connected undirected graph with $n\ge 2$ vertices, $m\le n^{O(1)}$ edges and positive capacities $u_e$ satisfying $u_{\max}/u_{\min}\le n^{O(1)}$. Orient the edges, let $B$ be the edge-by-vertex incidence matrix and put $D_u=\operatorname{diag}(u_e)$. For a balanced demand $b$, a feasible flow $f$ satisfies $B^\top f=b$.

For a finite list of demands, the congestion of flows $f^j$ is the largest fraction of capacity used on any edge,

```math
\operatorname{cong}_u(f^1,\ldots,f^k)
=\max_{e\in E}\frac{\sum_{j=1}^k\vert f^j_e\vert}{u_e}.
```

Both routers achieve at most $\Gamma(m)$ times the minimum congestion of any fractional multicommodity routing of the same demands, where

```math
\Gamma(m)=m^{\alpha_m}=n^{o(1)},\qquad
\alpha_m=(3+o(1))\frac{\log\log\log m}{\log\log m}.
```

For any fixed $a>0$ and sufficiently large $m$, a single preprocessing run succeeds with probability at least $1-m^{-a}$. On success, both bounds hold simultaneously for every list of demands. The leading constant $3$ in $\alpha_m$ is independent of the fixed exponent in the capacity ratio bound.

## How the construction handles weighted graphs

Preprocessing groups edges by powers of two. Edge $e$ belongs to class $j_e=\lfloor\log_2(u_e/u_{\min})\rfloor$ and has rounded capacity $\lambda_e=2^{j_e}$. Since $u_{\min}\lambda_e\le u_e<2u_{\min}\lambda_e$, transferring the competitive bound back to the original capacities costs a factor of at most two, paid once. Demands stay unchanged.

The algorithm partitions a maximum spanning tree for $\lambda$ into components, contracts them and samples crossing edges separately within each capacity class. Each sampled edge uses one record regardless of its capacity. This keeps the total work linear in the number of edges.

The randomized PRAM uses $\Theta(\log(2m))$-bit words. Section 2 computes the classes in linear work for integer or rational capacities that fit in a constant number of words per edge after a common rescaling. For arbitrary real capacities, the algorithm needs the class indices as input or constant-time access to the binary exponent of $u_e/u_{\min}$.

## Theorem 1 · Construct and apply the router in linear time

The algorithm builds a fixed linear circuit on the sampled graph. For each demand, the circuit supplies currents on the sampled edges. A final tree traversal routes the remaining imbalance exactly. The resulting linear map $U$ satisfies

```math
B^\top Ub=b,\qquad
\Vert D_u^{-1}UB^\top D_u\Vert_{\infty\to\infty}\le\Gamma(m).
```

Application is deterministic. For real demands the work bound counts arithmetic operations. For polynomially bounded integer demands, Section 5 gives an exact representation using one record per edge and a shared table of dyadic fractions. A rounded version stores a short value per edge and preserves exact conservation, though rounding can make the map nonlinear.

## Theorem 2 · Compute weights for one Laplacian solve

Keep only the positive dyadic conductances $c_e$, each encoded in $O(\log(2m))$ bits. Set $C=\operatorname{diag}(c_e)$. For each demand $b$, solve once for the potentials $p$ and return the electrical flow $f$.

```math
(B^\top CB)p=b,\qquad f=CBp,\qquad
\Vert D_u^{-1}CB(B^\top CB)^\dagger B^\top D_u\Vert_{\infty\to\infty}\le\Gamma(m).
```

The computed conductances $c_e$ determine the electrical flow. The original capacities $u_e$ determine its congestion. The linear construction time covers finding the conductances. An exact solve is charged separately for each demand.

Sections 14–16 also give a numerical solver using the prepared circuit in $O(m)$ arithmetic work and polylogarithmic depth. A final tree pass can restore exact conservation after an approximate solve. The corrected flow may differ from the exact electrical flow.

## Prior work and discussion

**A single electrical routing.** [Goranci, Henzinger, Räcke and Sricharan (SODA 2027)](https://meetings.siam.org/sess/dsp_talk.cfm?p=166126) prove that every capacitated undirected graph admits a choice of resistances giving an $O(\log n)$-competitive electrical routing. Their conference abstract states this existence result and gives no running time for finding the resistances. Theorem 2 here computes conductances in $O(m)$ work for graphs with a polynomial capacity ratio and gives the weaker $n^{o(1)}$ competitive bound.

**Mixtures of electrical routings.** [Goranci, Henzinger, Räcke, Sachdeva and Sricharan (ITCS 2024)](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ITCS.2024.55) construct a convex combination of $O(\sqrt m)$ electrical routings with competitive ratio $O(\log^2 n)$ in $\widetilde O(m^{3/2})$ time and $\widetilde O(\sqrt m)$ depth. Section 8 adapts their method for estimating edge loads.

**Construction and application time.** [Kelner, Lee, Orecchia and Sidford, Theorem 19 (SODA 2014)](https://arxiv.org/pdf/1304.2338#page=17) give an $n^{o(1)}$-competitive oblivious routing with $m\,n^{o(1)}$ time for construction and application when the capacity ratio is polynomially bounded. With the same capacity ratio assumption and the input representation above, Theorem 1 here gives $O(m)$ time for each operation. [D.1](../linf/README.md) gives the sharper $(2+o(1))\ln n$ competitive bound with near-linear work.

[Oblivious routing overview](../README.md) · [D.1 · ℓ∞ congestion](../linf/README.md) · [D.2 · ℓ₁ transshipment](../l1/README.md) · [Graph algorithms overview](../../README.md)
