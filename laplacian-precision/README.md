# I · Hardness of computing high-accuracy Fiedler vectors

> **Verification status.** The reductions and the adaptive algorithm are unverified.

[High-accuracy algebraic connectivity](Laplacian-precision.pdf) · [TeX source](Laplacian-precision.tex) · [Fiedler vector reduction, pages 9–11](Laplacian-precision.pdf#page=9)

**Solving a polynomially conditioned sparse linear system reduces to computing a high-accuracy Fiedler vector**, with an arbitrarily small increase in the running-time exponent. The reduction uses connected, simple, unweighted regular graphs. It already knows the second eigenvalue of the Laplacian. The coordinates of the vector encode the solution.

## Main theorem · From Fiedler vectors to a sparse solver

Let $L$ be the combinatorial Laplacian of a graph with $m$ edges. A Fiedler vector is a unit eigenvector for its second-smallest eigenvalue $\lambda_2(L)$. The reduction only asks for a vector $y$ satisfying

```math
\Vert y\Vert_2=1,\qquad y\perp\mathbf 1,\qquad
y^\top Ly\le(1+\rho)\lambda_2(L).
```

Suppose an algorithm returns such a vector with probability at least $2/3$ on every connected, simple, unweighted regular graph in $\widetilde O(m^{1+\alpha}\operatorname{polylog}(2/\rho))$ time for some fixed $0\le\alpha<1$. **Inverse-polynomial relative error in the Rayleigh quotient suffices.**

Let $A$ be a nonsingular real $n\times n$ matrix with $\kappa_2(A)\le n^C$ for fixed $C\ge0$, and set $S=n+\operatorname{nnz}(A)$. For any fixed $\beta>0$ and $0<\nu\le1/2$, the reduction solves $Ax=b$ in expected real-arithmetic time

```math
\widetilde O_{C,\beta}\!\left(S^{(1+\beta)(1+\alpha)}\log(2/\nu)\right).
```

The returned $\widehat x$ satisfies both $\Vert A\widehat x-b\Vert_2\le\nu\Vert b\Vert_2$ and $\Vert\widehat x-A^{-1}b\Vert_2\le\nu\Vert A^{-1}b\Vert_2$.

**Subquadratic consequence.** For $S=\widetilde O(n)$ and inverse-polynomial $\nu$, the expected time is $O(n^{2-\delta})$ for every fixed $0<\delta<1-\alpha$. For example, a vector algorithm with $\alpha=1/2$ gives $\widetilde O(n^{13/8})$ expected time by choosing $\beta=1/12$.

## How the vector encodes a solution

1. **Encode a correction.** Scale and round the current residual equation to a sparse integer system $C_1 x=d$. The matrix $[C_1\quad -d]$ has a one-dimensional kernel spanned by $(C_1^{-1}d,1)$.
2. **Build the graph.** The construction embeds that line in the Fiedler eigenspace of a regular graph with $\widetilde O_{C,\beta}(S^{1+\beta})$ edges. On the success event, $\lambda_2$ is simple and the relative gap to $\lambda_3$ is at least inverse polynomial. This turns a small Rayleigh quotient error into control of the vector up to sign.
3. **Decode and check.** Sum over vertex clusters, take differences between paired copies and apply a sparse map. Dividing by the coordinate corresponding to the appended $1$ cancels the arbitrary sign. Accept the correction only if it at least halves the residual on the original system. Otherwise retry with fresh randomness.

## What a scalar eigenvalue estimate gives

**Promised rank test, pages 4–8.** For an integer matrix $M$, let $s$ count rows, columns and nonzeros together, and suppose $\vert M_{ij}\vert\le s^C$ for fixed $C$. A separate randomized reduction distinguishes $\ker M\ne\lbrace 0\rbrace$ from $\sigma_{\min}(M)\ge s^{-C}$ using one estimate of $\lambda_2$ with inverse-polynomial relative error. For each fixed $\eta>0$, the construction takes $\widetilde O_{C,\eta}(s^{1+\eta})$ work and produces a connected, simple, unweighted regular graph with at most that many edges and $\lambda_{\max}/\lambda_2=O(1)$.

This is a decision problem related to [Bafna and Vyas, Definition 4.10](https://arxiv.org/pdf/2106.13210#page=20). In the linear solve reduction, $\lambda_2$ is already known before the vector query. The scalar estimate alone supplies no solution coordinates. Neither reduction establishes an unconditional time lower bound.

## Adaptive algorithm for algebraic connectivity

On a connected undirected graph with $N$ vertices, $m$ edges and positive weights, let $k$ count the nonzero eigenvalues below $2\lambda_2$, including multiplicities. For $0<\varepsilon\le 1/2$, the algorithm returns $\lambda_2\le s\le(1+\varepsilon)\lambda_2$ with high probability in

```math
\widetilde O\!\left((mk+Nk^2)\log(2/\varepsilon)\right)
```

real-arithmetic operations. It uses [Kyng and Sachdeva’s approximate Cholesky factorization](https://arxiv.org/pdf/1605.02353#page=5) and selects a subspace adaptively. The bound is near-linear for polylogarithmic $k$, even with repeated eigenvalues. On the graphs used to encode linear solves, $k$ can be large even though $\lambda_2$ is simple.

[Graph algorithms overview](../README.md)
