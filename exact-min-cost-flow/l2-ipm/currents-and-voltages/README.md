# A.2.2 · Primal currents and dual voltages

> **Verification status.** The primal-dual ℓ₂ IPM and its companion results are only partially verified. Some parts of the proofs received more scrutiny than others during development.

Supporting results for [A.2 · Primal-dual ℓ₂ IPM for exact directed minimum-cost flow](../README.md)

[Feasible currents on a changing graph](../02-primal.tex) · [PDF](../02-primal.pdf) · Theorem P1.1

[Voltage updates and signed slack detection](../03-dual.tex) · [PDF](../03-dual.pdf) · Theorem D1.1

## Common hypotheses

Consider the scheduled calls of the [primal-dual ℓ₂ IPM](../01-min-cost-flow.tex), under the input conditions of Sections P1 and D1. The graph has at most $m$ live edges, polynomial conductance range and a polylogarithmic number of dyadic input scales. There are $\mathrm{polylog}(m)$ phases and $\widetilde{O}(\sqrt{m})$ steps in total. At step $t$ within a phase, let $p_t$ be the largest power of two dividing $t$. Each aligned interval of length $h$ closes with $\widetilde{O}(h^2)$ changes and requested addresses. Decisions may depend on past public outputs.

Let $v$ be the current input vector on edges, $B$ the edge-by-vertex incidence matrix and $W$ the positive diagonal conductance matrix. Put

```math
A=W^{1/2}B,\qquad L=A^\top A,\qquad
\Pi=AL^\dagger A^\top,
```

where $L^\dagger$ is the Moore–Penrose inverse. All norms below use Euclidean coordinates except where indicated. Each result below has $\widetilde{O}(m)$ expected total work and polylogarithmic depth per step. Its guarantees hold simultaneously over the scheduled calls with probability at least $1-m^{-q}$ for any fixed $q > 0$.

## Theorem P1.1 · Feasible currents

On a centered prefix with $0.97\le f_es_e/\mu\le1.03$ for flow $f$, slack $s$ and phase parameter $\mu > 0$, the current $x$ for input $v$ satisfies

```math
A^\top x=A^\top v,\qquad
\Vert x\Vert_2\le G\Vert\Pi v\Vert_2+\xi\Vert v\Vert_2,
```

where $G=\mathrm{polylog}(m)$ and $\xi$ may be any prescribed inverse polylogarithm. Thus $W^{1/2}(v-x)$ is a circulation. For the structural correction $c_t$, post-step slack $s^+$ and prescribed sufficiently small inverse-polylogarithmic tolerance $\delta$,

```math
B^\top c_t=0,\qquad
\Vert(s^+\odot c_t)/\mu\Vert_\infty\le\delta,\qquad
\Vert(s^+\odot c_t)/\mu\Vert_2\le p_t\delta.
```

Here $\odot$ denotes coordinatewise multiplication. For $w_e=W_{ee}$, a requested nominal flow reading has absolute error at most $\delta\sqrt{\mu w_e}$. The flow materialized at phase end is exactly feasible.

## Theorem D1.1 · Voltage increments

For a prescribed $0 < \zeta\le1/32$ with $\zeta^{-1}=\mathrm{polylog}(m)$, the algorithm represents a voltage $\phi$ satisfying

```math
\Vert A\phi-\Pi v\Vert_2\le\zeta\Vert v\Vert_2.
```

It returns $v^\top A\phi$ exactly before the caller selects the step multiplier. For a scheduled interval $(a,b\rbrack$, the signed reports identify precisely the eligible edges $e$ for which

```math
\vert(B(Y_b-Y_a))_e\vert\ge\tau\widetilde{s}_e,
```

where $Y$ is the committed price history, $\tau$ is the reporting threshold, and $\widetilde s_e$ is the unchanged slack estimate. Eligibility requires continuous presence and no refresh in the interval interior. The schedule requires $\mu/\widetilde s_e^2\le 2w_e^{(t)}$ throughout the interval. A committed increment $\alpha_t\phi_t$ obeys $\Vert A_t\alpha_t\phi_t\Vert_2\le\eta\sqrt{\mu}$ and $\vert\alpha_t\vert\Vert v_t\Vert_2=O(\eta\sqrt{\mu})$, where $1+\eta^2/\tau^2$ is polylogarithmic in $m$.

[Repository overview](../../../README.md)
