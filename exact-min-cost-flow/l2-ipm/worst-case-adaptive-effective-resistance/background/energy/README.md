# Fully dynamic electrical energy queries against an adaptive adversary

> **Verification status.** The primal-dual ℓ₂ IPM and its companion results are only partially verified. Some parts of the proofs received more scrutiny than others during development.

Open [the proof](fully-dynamic-adaptive-energy.pdf) or its [editable LaTeX source](fully-dynamic-adaptive-energy.tex). Theorem 1.1 states the guarantee. Proposition 3.1 treats adaptive terminal selection, Lemma 4.1 builds the adaptive leaf, and Section 6 proves simultaneous correctness and the total work bound.

To rebuild the main PDF, run this command from the directory containing this README with TeX Live and latexmk installed.

```sh
latexmk -pdf fully-dynamic-adaptive-energy.tex
```

## Manuscripts used in the proof

Each item below is an independent LaTeX document. The main proof cites their results by statement number.

| Manuscript | Where it is used |
| --- | --- |
| [Fully dynamic approximate energy](manuscripts/fully-dynamic-approximate-energy.tex) | The original oblivious hierarchy, including the conductance split and energy composition. |
| [Adaptive Schur complements with low recourse](manuscripts/adaptive-schur-low-recourse.tex) | The exact version cited in the proof. See Lemmas 44, 54, 62 and 63 and Theorem 61 in Section 19. |
| [Terminal sets and linear walk congestion](manuscripts/terminal-sets-linear-walk-congestion.tex) | First-hit interception and the terminal augmentation used in the Schur manuscript. |
| [Certifying expander refreshes](manuscripts/certifying-expander-refreshes.tex) | The matrix certificate and the cost of refreshes selected from an adaptive history. |
| [Adaptive Schur complements for dynamic energy queries](manuscripts/adaptive-schur-hierarchy-proofs.tex) | Chapter 4 gives the earlier terminal-selection and residual-closure argument. |
| [Earlier adaptive Schur construction](manuscripts/adaptive-schur.tex) | Source for the frozen-graph walk construction developed further in the low-recourse manuscript. |
| [Decremental worst-case sparsification](manuscripts/decremental-worst-case-sparsification.tex) | The decremental companion cited in the Schur manuscript's worst-case sections. |
| [Counterexample for online Schur-complement loads](manuscripts/online_schur_load_counterexample.tex) | The working note cited as “comb” in the earlier energy-query manuscript. |

The counterexample source uses two numeric equation references without defining their LaTeX labels. In its PDF, the reference after the Dirichlet-to-Neumann argument means equation (2), and the one after the per-arrival lower bound means equation (1). The tagged equations appear in the source. The main energy proof and its two direct companion manuscripts rebuild with their references resolved.

## Submitted papers

The two supplied PDFs identify the exact submitted versions used in the proof. I located only the PDFs for those versions.

- [Goranci, Kyng, Probst Gutenberg, Zhao and Zöcklein, submission 839](references/839-2.pdf). The hitting-set construction is cited as Definition 3.9 and Lemma 3.11.
- [Probst Gutenberg, Yeh and Zöcklein, submission 894](references/894.pdf). The Schur and refresh manuscripts cite its adaptive spectral sparsifier.

## Published and preprint sources

The entries below link to the main TeX file of each arXiv source package and to the paper record. Each directory preserves the submission's component files. The original Schur walk paper is also available as a [PDF](references/dggp-1906.10530.pdf).

| Paper | Editable source | Paper record |
| --- | --- | --- |
| Fully Dynamic Spectral Vertex Sparsifiers and Applications | [TeX](references/arxiv/1906.10530v1/main.tex) | [arXiv 1906.10530v1](https://arxiv.org/abs/1906.10530v1) |
| Near-Optimal Algorithm for Directed Expander Decompositions | [TeX](references/arxiv/2403.04542/main.tex) | [arXiv 2403.04542](https://arxiv.org/abs/2403.04542) |
| An Online Sparsification Algorithm from the Book | [TeX](references/arxiv/2607.23098/main.tex) | [arXiv 2607.23098](https://arxiv.org/abs/2607.23098) |
| User-Friendly Tail Bounds for Sums of Random Matrices | [TeX](references/arxiv/1004.4389/User-Friendly-focm-vf.tex) | [arXiv 1004.4389](https://arxiv.org/abs/1004.4389) |
| Freedman’s Inequality for Matrix Martingales | [TeX](references/arxiv/1101.3039/Martingales-ecp-v2.tex) | [arXiv 1101.3039](https://arxiv.org/abs/1101.3039) |
| Fully-Dynamic Graph Sparsifiers Against an Adaptive Adversary | [TeX](references/arxiv/2004.08432v3/main-blackbox.tex) | [arXiv 2004.08432v3](https://arxiv.org/abs/2004.08432v3) |
| Expander Decomposition and Pruning | [TeX](references/arxiv/1812.08958/main_decomp.tex) | [arXiv 1812.08958](https://arxiv.org/abs/1812.08958) |
| The Expander Hierarchy and Its Applications to Dynamic Graph Algorithms | [TeX](references/arxiv/2005.02369/main_RaeckeTree.tex) | [arXiv 2005.02369](https://arxiv.org/abs/2005.02369) |
| Structured Recursive Separator Decompositions for Planar Graphs in Linear Time | [TeX](references/arxiv/1208.2223/tr3.tex) | [arXiv 1208.2223](https://arxiv.org/abs/1208.2223) |
| Expander Pruning with Polylogarithmic Worst-Case Recourse and Update Time | [TeX](references/arxiv/2504.00544/main.tex) | [arXiv 2504.00544](https://arxiv.org/abs/2504.00544) |
| Almost-Linear Time Algorithms for Decremental Graphs | [TeX](references/arxiv/2407.10830/main.tex) | [arXiv 2407.10830](https://arxiv.org/abs/2407.10830) |
| Sparsified Cholesky Solvers for SDD Linear Systems | [TeX](references/arxiv/1506.08204/paper.tex) | [arXiv 1506.08204](https://arxiv.org/abs/1506.08204) |
| Graph Sparsification by Effective Resistances | [TeX](references/arxiv/0803.0929/paper.tex) | [arXiv 0803.0929](https://arxiv.org/abs/0803.0929) |
| Dynamic Connectivity, Minimum Spanning Tree, and 2-Edge Connectivity with Polylogarithmic Worst-Case Update Time | [TeX](references/arxiv/2610.00491/main.tex) | [arXiv 2610.00491](https://arxiv.org/abs/2610.00491) |

For the following background works, the bibliographies point to the published paper or the authors’ book website. I did not locate matching LaTeX sources.

- Holm, de Lichtenberg and Thorup, *Poly-Logarithmic Deterministic Fully-Dynamic Algorithms for Connectivity, Minimum Spanning Tree, 2-Edge, and Biconnectivity*. [Journal article](https://doi.org/10.1145/502090.502095) and [full text](https://www.cs.princeton.edu/courses/archive/fall07/cos521/handouts/poly.pdf).
- Lyons and Peres, *Probability on Trees and Networks*. [Authors’ book page and full text](https://rdlyons.pages.iu.edu/prbtree/).
- Arora and Kale, *A Combinatorial, Primal-Dual Approach to Semidefinite Programs*. [Journal article](https://doi.org/10.1145/2837020).
