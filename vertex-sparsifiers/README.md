# F.01 · Lower bounds for terminal cut sparsifiers

[Two lower bounds for approximate terminal cut sparsifiers](terminal-cut-counterexamples.tex) · [PDF](terminal-cut-counterexamples.pdf) · Theorems 1 and 2

Let $J$ be a finite undirected graph with nonnegative real edge capacities $w$ and terminal set $T$. For $S\subseteq T$, define

$$
\lambda_J(S)=
\min_{\substack{X\subseteq V(J)\\ X\cap T=S}}
\sum_{e\in\delta_J(X)} w_e .
$$

A sparsifier $H$ may have arbitrary topology and nonnegative real capacities, with $T\subseteq V(H)$. All inequalities between cut functions hold pointwise on $2^T$.

## Theorem 1 · Dependence on terminal count and accuracy

For every integer $d\ge4$, there is a graph $G_d$ with positive integer capacities and $k=16d(d+1)$ terminals such that, for $\varepsilon=1/(32d^5)$,

$$
\lambda_{G_d}\le\lambda_H\le(1+\varepsilon)\lambda_{G_d}
\quad\Longrightarrow\quad
|V(H)\setminus T|>2^{d/4}.
$$

Consequently, no polynomial in $k$ and $1/\varepsilon$ bounds the required size uniformly over all inputs.

## Theorem 2 · Dependence on input size

For each fixed $0<c<1$ and arbitrarily large $m$, there exist a simple graph $G$ with positive integer capacities, $m$ vertices, $m$ edges and $\lfloor m^c\rfloor$ terminals, and an $\varepsilon=\Theta((\log m)^{-6})$, such that

$$
\begin{gathered}
(1-\varepsilon)\lambda_G\le\lambda_H\le(1+\varepsilon)\lambda_G\\
\Longrightarrow\quad
\min\{|V(H)|,|E(H)|\}=\Omega(m/\log^2 m).
\end{gathered}
$$

For simple unweighted inputs the corresponding lower bound is $\Omega(m/\log^4 m)$.

## Corollary · Multicommodity flow

For a nonnegative terminal demand matrix $D$ with zero diagonal and total mass one, let $\rho_J(D)$ be the largest $\alpha$ for which $\alpha D$ is simultaneously routable by fractional flows in $J$. For $\varnothing\ne S\subsetneq T$,

$$
\lambda_J(S)=\max_{\operatorname{supp}D\subseteq S\times(T\setminus S)}\rho_J(D).
$$

Every routing is bounded by the separating cut capacity. If $\lambda_J(S)>0$, decompose a maximum flow from $S$ to $T\setminus S$ into paths and normalize its endpoint demands by $\lambda_J(S)$ to attain equality. For $\lambda_J(S)=0$, the cut bound gives equality directly. Taking maxima therefore transfers both lower bounds to sparsifiers satisfying the corresponding inequalities for $\rho_G(D)$ and $\rho_H(D)$ for every $D$.

[Repository overview](../README.md)
