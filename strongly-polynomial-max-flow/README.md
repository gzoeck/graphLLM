# K · Strongly polynomial maximum flow in almost-linear time

> **Verification status.** The claims in this manuscript are unverified.

[Theorem 1](real-capacities-standalone.pdf#page=1) · [PDF](real-capacities-standalone.pdf) · [TeX source](real-capacities-standalone.tex) · [Algorithm summary, page 40](real-capacities-standalone.pdf#page=40)

## Exact directed maximum flow with real capacities

Given a list of $m\ge 1$ directed arcs on $n$ vertices, distinct terminals $s,t$ and arbitrary finite nonnegative real capacities, the proposed deterministic algorithm returns **an exact maximum $s$–$t$ flow and a minimum cut in $m^{1+o(1)}$ operations**. It reports the flow on every input arc and lists the vertices on the source side of the cut. Scanning or explicitly labeling all $n$ vertices adds $O(n)$ time if the input or output format requires it.

**Strong polynomiality.** The operation bound is independent of the magnitudes of the capacities and the gaps between cut values. The algorithm can copy real values, initialize registers to zero, add, subtract and compare. Only comparison outcomes pass to the discrete computation. After vertex names are compressed, the word size is $O(\log(m+2))$ bits. The bound counts every word operation, including work on multiword numbers. For rational inputs, intermediate values have polynomial bit length.

## How the algorithm distinguishes nearly equal cuts

Even a path with two arcs of capacities $1$ and $1+\varepsilon$ has two cut values only $\varepsilon$ apart. The algorithm must identify the smaller cut for every $\varepsilon>0$. The manuscript separates the approximate computation of a step from the exact update of the residual network.

1. **Preserve cut differences.** [Section 2](real-capacities-standalone.pdf#page=5) uses comparisons to place active capacities on a bounded grid for an auxiliary problem. The residual update subtracts the same amount from every surviving cut value. Each surviving cut therefore keeps its exact gap above the minimum.
2. **Reuse work across scales.** [Sections 3–5](real-capacities-standalone.pdf#page=9) cycle through three copies of the interior-point method, retaining state between uses. [Sections 6–10](real-capacities-standalone.pdf#page=15) use one graph hierarchy to search for signed cycles, estimate distances and route changing demands.
3. **Recover and certify the flow.** [Section 13](real-capacities-standalone.pdf#page=41) reverses the contractions and residual updates to recover the flow on the original arcs. The verifier checks capacities and conservation, then searches the residual graph from $s$. If $t$ is unreachable, the reached vertices define a cut whose capacity equals the flow value.

## Where the time bound comes from

For each fixed integer $k\ge 1$, [Lemma 2](real-capacities-standalone.pdf#page=3) claims a worst-case bound of $m^{1+1/(10k)+o(1)}$ on sufficiently large reduced instances. The algorithm in [Section 14](real-capacities-standalone.pdf#page=43) tries $k$ from $\lceil\log_2(m+2)\rceil$ down to one. It budgets $O(m^{1+1/k})$ operations per attempt and accepts the first flow that passes exact verification.

For any fixed $k$, that attempt succeeds within budget on sufficiently large inputs if the algorithm reaches it. Earlier attempts have no larger budget. This bounds the total time of the same algorithm by $m^{1+1/k+o(1)}$ for every fixed $k$, giving the claimed $m^{1+o(1)}$ time.

The time analysis depends on the number of updates passed down the hierarchy in [Sections 7–8](real-capacities-standalone.pdf#page=21) and the accounting for delayed flow changes in [Section 10](real-capacities-standalone.pdf#page=34). [Section 15](real-capacities-standalone.pdf#page=46) describes the limits of the finite checks reported in the draft.

## Prior work

[Orlin](https://doi.org/10.1145/2488608.2488705) established a strongly polynomial $O(mn)$ time bound for general graphs. [Dadush, Orlin, Sidford and Végh, Theorem 1.4](https://arxiv.org/pdf/2510.20368#page=6) give a deterministic $m^{1+o(1)}D$ time bound when supplied with a rooted tree of depth $D$ in which the endpoints of each arc are related by ancestry. The proposed algorithm applies to arbitrary directed graphs without a supplied tree.

For polynomially bounded nonnegative integer capacities, [Section L](../parallel-max-flow/README.md) gives a parallel algorithm with near-linear work and sub-square-root depth. [Section A.3](../exact-min-cost-flow/deterministic-max-flow/README.md) claims deterministic worst-case time $O((m+n)\log^{O(1)}n)$ on a word RAM. A.3 uses integrality to search over flow values and round the result.

[Graph algorithms overview](../README.md)
