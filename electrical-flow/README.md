# M · Electrical flow in expected linear time for fixed accuracy

> **Verification status.** The claims in this manuscript are unverified.

[Theorem 1](electrical-flow.pdf#page=1) · [Proof](electrical-flow.pdf#page=5) · [PDF](electrical-flow.pdf) · [TeX source](electrical-flow.tex) · [Prompting screenshots](#prompting)

This draft is a one-shot reproduction of [Trevor Vaughn’s electrical flow result](https://github.com/t-vaughn/algos_research). The proposed solver returns **edge currents that meet demand exactly**. At fixed accuracy, its expected work is linear in the number of edges.

## Error and running time

Consider a connected undirected graph with $m$ edges, positive conductances $w_e$ and a zero-sum demand $b$. Write $\mathcal E(i)=\sum_e i_e^2/w_e$ for the energy of a flow $i$. The electrical flow $i^\star$ minimizes this energy among flows meeting $b$.

For $0<\varepsilon<1$, Theorem 1 gives **$O(m\log(2/\varepsilon))$ expected running time including preprocessing**. For $0<\varepsilon\le 1/2$, this simplifies to $O(m\log(1/\varepsilon))$. The algorithm returns a feasible flow $\widehat i$ on every run, with

```math
\mathbb E\sum_e\frac{(\widehat i_e-i_e^\star)^2}{w_e}
\le \varepsilon\,\mathcal E(i^\star).
```

Since both flows meet the same demand, the left side equals the expected excess energy. Thus $\mathbb E\,\mathcal E(\widehat i)\le(1+\varepsilon)\mathcal E(i^\star)$.

The analysis counts exact real arithmetic, square roots, comparisons and independent uniform real draws at unit cost. [Section 7](electrical-flow.pdf#page=21) handles arbitrary positive real conductances.

## How the solver restores feasibility

The recursive solver estimates currents using sampled graphs. [Section 4](electrical-flow.pdf#page=13) bounds the error on edges omitted by sampling. Taking the median of several estimates separately on each edge improves accuracy, but the resulting currents can violate flow conservation. The [correction step](electrical-flow.pdf#page=2) routes the remaining imbalance to restore exact feasibility. The intermediate vertex potentials have a weaker error guarantee.

## Prompting

The initial prompt asked for a Laplacian or electrical flow solver with an expected error bound. It instructed the model to exclude material posted in the preceding two weeks from any web search. A single “continue” preceded the first draft. A subsequent request to state the main theorem explicitly led to the 23-page version included here.

1. [Original prompt, follow-up and proposed theorem](screenshots/01-prompt-and-result.png)
2. [Method, limitations and first draft](screenshots/02-method-and-limitations.png)
3. [Request for an explicit main theorem and revised manuscript](screenshots/03-main-theorem.png)

[Graph algorithms overview](../README.md)
