# Guide to the proof and supporting manuscripts

> **Verification status.** The primal-dual ℓ₂ IPM and its companion results are only partially verified. Some parts of the proofs received more scrutiny than others during development.

[Theorem statement](README.md) · [Original proof guide](PROOF-GUIDE.md) · [Earlier energy guide and references](background/energy/README.md)

## Main proof and its inputs

The first paper proves the worst-case bound. Its proof invokes Theorem 119 and Lemma 66 of the second paper. The third paper explains why the conductance decomposition remains valid under adaptive queries. The original decomposition appears in Section 2 of *Fully dynamic approximate energy* below.

| Document | PDF | TeX |
| --- | --- | --- |
| Fully dynamic effective resistance with subpolynomial worst-case time | [Read](worst-case-adaptive-effective-resistance.pdf) | [Source](worst-case-adaptive-effective-resistance.tex) |
| Adaptive Schur complements for arbitrary reduction factors | [Read](manuscripts/adaptive-schur-arbitrary-k.pdf) | [Source](manuscripts/adaptive-schur-arbitrary-k.tex) |
| Fully dynamic electrical energy queries against an adaptive adversary | [Read](background/energy/fully-dynamic-adaptive-energy.pdf) | [Source](background/energy/fully-dynamic-adaptive-energy.tex) |

## Background on energy queries

| Document | PDF | TeX |
| --- | --- | --- |
| Fully dynamic approximate energy | [Read](background/energy/manuscripts/fully-dynamic-approximate-energy.pdf) | [Source](background/energy/manuscripts/fully-dynamic-approximate-energy.tex) |
| Adaptive Schur complements with low recourse | [Read](background/energy/manuscripts/adaptive-schur-low-recourse.pdf) | [Source](background/energy/manuscripts/adaptive-schur-low-recourse.tex) |
| Terminal sets and linear walk congestion | [Read](background/energy/manuscripts/terminal-sets-linear-walk-congestion.pdf) | [Source](background/energy/manuscripts/terminal-sets-linear-walk-congestion.tex) |
| Certifying expander refreshes | [Read](background/energy/manuscripts/certifying-expander-refreshes.pdf) | [Source](background/energy/manuscripts/certifying-expander-refreshes.tex) |
| Adaptive Schur complements for dynamic energy queries | [Read](background/energy/manuscripts/adaptive-schur-hierarchy-proofs.pdf) | [Source](background/energy/manuscripts/adaptive-schur-hierarchy-proofs.tex) |
| Earlier adaptive Schur construction | [Read](background/energy/manuscripts/adaptive-schur.pdf) | [Source](background/energy/manuscripts/adaptive-schur.tex) |
| Decremental worst-case sparsification | [Read](background/energy/manuscripts/decremental-worst-case-sparsification.pdf) | [Source](background/energy/manuscripts/decremental-worst-case-sparsification.tex) |
| Counterexample for online Schur-complement loads | [Read](background/energy/manuscripts/online_schur_load_counterexample.pdf) | [Source](background/energy/manuscripts/online_schur_load_counterexample.tex) |

## Background on Schur complements and expander refreshes

| Document | PDF | TeX |
| --- | --- | --- |
| Adaptive Schur complements with worst-case recourse | [Read](background/schur/adaptive-schur-worst-case.pdf) | [Source](background/schur/adaptive-schur-worst-case.tex) |
| Separating conductance from the cost of adaptive expander refreshes | [Read](background/schur/conductance-uniform-refresh.pdf) | [Source](background/schur/conductance-uniform-refresh.tex) |
| Worst-case recourse for electrical refreshes on a decremental expander | [Read](background/schur/direct-worst-case-refresh.pdf) | [Source](background/schur/direct-worst-case-refresh.tex) |
| Electrical-direction refreshes for decremental spectral sparsification | [Read](background/schur/electrical-refresh.pdf) | [Source](background/schur/electrical-refresh.tex) |
| Implementing local electrical refreshes on a decremental expander | [Read](background/schur/expander-refresh.pdf) | [Source](background/schur/expander-refresh.tex) |
| Local spectral slack and worst-case adaptive expander refreshes | [Read](background/schur/local-slack-refresh.pdf) | [Source](background/schur/local-slack-refresh.tex) |
| Local centering and conductance-independent recourse | [Read](background/schur/recourse-and-local-centering.pdf) | [Source](background/schur/recourse-and-local-centering.tex) |
| Conductance-independent sparsity and recourse for adaptive expander refreshes | [Read](background/schur/sparse-adaptive-expander-refresh.pdf) | [Source](background/schur/sparse-adaptive-expander-refresh.tex) |
| Worst-case update work for adaptive expander sparsification | [Read](background/schur/worst-case-expander-refresh.pdf) | [Source](background/schur/worst-case-expander-refresh.tex) |

## Reference papers

The following papers are background references included with the proof. The [energy package guide](background/energy/README.md) identifies the submitted versions [839](background/energy/references/839-2.pdf) and [894](background/energy/references/894.pdf), the [supplied spectral vertex sparsification paper](background/energy/references/dggp-1906.10530.pdf) and the arXiv records for these source packages.

| Document | PDF | TeX |
| --- | --- | --- |
| Fully Dynamic Spectral Vertex Sparsifiers and Applications | [Read](background/energy/references/arxiv/1906.10530v1/main.pdf) | [Source](background/energy/references/arxiv/1906.10530v1/main.tex) |
| Near-Optimal Algorithm for Directed Expander Decompositions | [Read](background/energy/references/arxiv/2403.04542/main.pdf) | [Source](background/energy/references/arxiv/2403.04542/main.tex) |
| An Online Sparsification Algorithm from the Book | [Read](background/energy/references/arxiv/2607.23098/main.pdf) | [Source](background/energy/references/arxiv/2607.23098/main.tex) |
| User-Friendly Tail Bounds for Sums of Random Matrices | [Read](background/energy/references/arxiv/1004.4389/User-Friendly-focm-vf.pdf) | [Source](background/energy/references/arxiv/1004.4389/User-Friendly-focm-vf.tex) |
| Freedman’s Inequality for Matrix Martingales | [Read](background/energy/references/arxiv/1101.3039/Martingales-ecp-v2.pdf) | [Source](background/energy/references/arxiv/1101.3039/Martingales-ecp-v2.tex) |
| Fully-Dynamic Graph Sparsifiers Against an Adaptive Adversary | [Read](background/energy/references/arxiv/2004.08432v3/main-blackbox.pdf) | [Source](background/energy/references/arxiv/2004.08432v3/main-blackbox.tex) |
| Expander Decomposition and Pruning | [Read](background/energy/references/arxiv/1812.08958/main_decomp.pdf) | [Source](background/energy/references/arxiv/1812.08958/main_decomp.tex) |
| The Expander Hierarchy and Its Applications to Dynamic Graph Algorithms | [Read](background/energy/references/arxiv/2005.02369/main_RaeckeTree.pdf) | [Source](background/energy/references/arxiv/2005.02369/main_RaeckeTree.tex) |
| Structured Recursive Separator Decompositions for Planar Graphs in Linear Time | [Read](background/energy/references/arxiv/1208.2223/tr3.pdf) | [Source](background/energy/references/arxiv/1208.2223/tr3.tex) |
| Expander Pruning with Polylogarithmic Worst-Case Recourse and Update Time | [Read](background/energy/references/arxiv/2504.00544/main.pdf) | [Source](background/energy/references/arxiv/2504.00544/main.tex) |
| Almost-Linear Time Algorithms for Decremental Graphs | [Read](background/energy/references/arxiv/2407.10830/main.pdf) | [Source](background/energy/references/arxiv/2407.10830/main.tex) |
| Sparsified Cholesky Solvers for SDD Linear Systems | [Read](background/energy/references/arxiv/1506.08204/paper.pdf) | [Source](background/energy/references/arxiv/1506.08204/paper.tex) |
| Graph Sparsification by Effective Resistances | [Read](background/energy/references/arxiv/0803.0929/paper.pdf) | [Source](background/energy/references/arxiv/0803.0929/paper.tex) |
| Dynamic Connectivity, Minimum Spanning Tree, and 2-Edge Connectivity with Polylogarithmic Worst-Case Update Time | [Read](background/energy/references/arxiv/2610.00491/main.pdf) | [Source](background/energy/references/arxiv/2610.00491/main.tex) |

## Build notes

The original TeX files are preserved. The PDFs correspond to the standalone documents in the tables. Files included by a main document are typeset as part of that document.

The online Schur-load counterexample refers to two equations by number without defining the labels. The PDF build supplied the missing labels for equations (1) and (2) in a temporary copy. The [earlier guide](background/energy/README.md) identifies both references. The bibliography for arXiv 2407.10830 was rebuilt with Biber from the supplied bibliography database.

[Back to the primal-dual ℓ₂ IPM](../README.md)
