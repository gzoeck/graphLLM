# F · Lower bounds for cut and flow vertex sparsifiers

> **Verification status.** The claimed lower bounds for cut and flow sparsifiers are unverified.

[Two lower bounds for approximate terminal cut sparsifiers](terminal-cut-counterexamples.tex) · [PDF](terminal-cut-counterexamples.pdf) · Theorems 1 and 2

## The polynomial-size question

**Does every undirected graph with $n$ vertices and $k$ terminals admit a cut sparsifier of quality $1+\varepsilon$ with $\mathrm{poly}(k,1/\varepsilon)$ vertices?** Theorem 1 of the draft gives a **negative answer**, even with arbitrary Steiner vertices and polynomial dependence on $\log n$.

**Moitra’s earlier question.** In the expanded version of his FOCS 2009 paper, [Ankur Moitra asks in Section 8, Open Question 2](https://people.csail.mit.edu/moitra/docs/sicomp-moitra.pdf#page=24) whether adding $k^{O(1)}$ nonterminals can improve the approximation of the terminal cut function. Theorem 1 rules out quality $1+\varepsilon$ with size polynomial in both $k$ and $1/\varepsilon$. It leaves room for other improvements over sparsifiers using only terminals.

[Li Chen, Gramoz Goranci, Monika Henzinger, Richard Peng and Thatchaphol Saranurak, Section 4.2.1, p. 24](https://arxiv.org/pdf/2005.02368#page=24) pose both size bounds immediately before Theorem 4.13. [Yang P. Liu, Section 1, p. 2](https://arxiv.org/pdf/2011.15101#page=2) also asks about a polynomial bound in $k/\varepsilon$ up to logarithmic factors.

## Terminal cuts

Let $J$ be a finite undirected graph with nonnegative real edge capacities $w$ and terminal set $T$. For $S\subseteq T$, define

```math
\lambda_J(S)=
\min_{X\subseteq V(J),\thinspace X\cap T=S}
\sum_{e\in\delta_J(X)} w_e.
```

A sparsifier $H$ may have arbitrary topology and nonnegative real capacities, with $T\subseteq V(H)$. All inequalities between cut functions hold pointwise on $2^T$.

## Theorem 1 · Dependence on terminal count and accuracy

For every integer $d\ge4$, there is a graph $G_d$ with positive integer capacities and $k=16d(d+1)$ terminals such that, for $\varepsilon=1/(32d^5)$,

```math
\lambda_{G_d}\le\lambda_H\le(1+\varepsilon)\lambda_{G_d}
\quad\Longrightarrow\quad
\vert V(H)\setminus T\vert> 2^{d/4}.
```

**Why this refutes both size bounds.** Counting the vertices in the construction (Sections 8 and 10) gives

```math
n=k+(4d+3)2^d,\qquad \log n=\Theta(d).
```

Thus $k=\Theta(d^2)$, $1/\varepsilon=32d^5$ and $\log n$ are all polynomially bounded in $d$. Any fixed polynomial in these parameters grows more slowly than $2^{d/4}$. The argument allows arbitrary topology and edge capacities in $H$.

The same conclusion holds for two-sided error $\delta=\varepsilon/(2+\varepsilon)$. Scaling all capacities of a $(1\pm\delta)$ sparsifier by $1/(1-\delta)$ gives the one-sided guarantee because $(1+\delta)/(1-\delta)=1+\varepsilon$.

## Theorem 2 · Dependence on input size

For each fixed $0 < c < 1$ and arbitrarily large $m$, there exist a simple graph $G$ with positive integer capacities, $m$ vertices, $m$ edges and $\lfloor m^c\rfloor$ terminals, and an error $\varepsilon=\Theta((\log m)^{-6})$ such that every sparsifier $H$ with $(1-\varepsilon)\lambda_G\le\lambda_H\le(1+\varepsilon)\lambda_G$ satisfies

```math
\min\lbrace \vert V(H)\vert,\vert E(H)\vert\rbrace=\Omega(m/\log^2 m).
```

For simple unweighted inputs the corresponding lower bound is $\Omega(m/\log^4 m)$. Both bounds rule out size $\widetilde{O}(m/k)\thinspace\mathrm{poly}(1/\varepsilon)$ on this sequence, since $m/k=\Theta(m^{1-c})$ and $1/\varepsilon$ is polylogarithmic in $m$.

## Corollary · Multicommodity flow

For a nonnegative terminal demand matrix $D$ with zero diagonal and total mass one, let $\rho_J(D)$ be the largest $\alpha$ for which $\alpha D$ is simultaneously routable by fractional flows in $J$. For every nonempty proper subset $S$ of $T$,

```math
\lambda_J(S)=\max_{\mathrm{supp}(D)\subseteq S\times(T\setminus S)}\rho_J(D).
```

Every routing is bounded by the separating cut capacity. If $\lambda_J(S) > 0$, decompose a maximum flow from $S$ to $T\setminus S$ into paths and normalize its endpoint demands by $\lambda_J(S)$ to attain equality. For $\lambda_J(S)=0$, the cut bound gives equality directly. Taking maxima therefore transfers both lower bounds to sparsifiers satisfying the corresponding inequalities for $\rho_G(D)$ and $\rho_H(D)$ for every $D$.

**Scope.** The corollary rules out joint polynomial size for flow sparsifiers as well. Both families have $\varepsilon\to0$, so they leave room for a bound of $k^{f(\varepsilon)}$ at each fixed $\varepsilon > 0$.

[Moitra’s 2011 thesis, p. 123](https://people.csail.mit.edu/moitra/docs/thesis.pdf#page=123) asks whether some function of $k$ bounds the number of nonterminals needed for constant-quality flow sparsifiers. [Andoni, Gupta and Krauthgamer](https://arxiv.org/abs/1310.3252) also consider quality $1+\varepsilon$ with arbitrary size $f(k,\varepsilon)$. The lower bounds here do not settle either question.

[Repository overview](../README.md)
