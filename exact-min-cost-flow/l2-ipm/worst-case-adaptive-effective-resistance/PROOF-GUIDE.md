# Fully dynamic effective resistance with subpolynomial worst-case time

> **Verification status.** The primal-dual ℓ₂ IPM and its companion results are only partially verified. Some parts of the proofs received more scrutiny than others during development.

[Read the proof](worst-case-adaptive-effective-resistance.pdf) or [open its LaTeX source](worst-case-adaptive-effective-resistance.tex).

Theorem 1.1 gives the worst-case bound for each insertion, deletion, and resistance query under feedback from all preceding query answers. Its hypotheses specify the precision, operation horizon, and weight encoding.

Lemma 2.2 gives the number of edge edits that one operation sends to a version’s private child. Lemma 3.1 gives the calendar for constructing and catching up a replacement with a fixed budget per tick. Section 4 composes the probability guarantees and solves the worst-case recurrence (4.1).

## Mathematical inputs

| Source | Use |
| --- | --- |
| [Schur manuscript supplied with the request](manuscripts/adaptive-schur-arbitrary-k.tex) · [PDF](manuscripts/adaptive-schur-arbitrary-k.pdf) | Section 30, Theorem 119 supplies the decremental compressor with prescribed terminal additions and worst-case public recourse. Lemma 66 supplies ordinary fully dynamic edge sparsification. |
| [Original dynamic energy manuscript](background/energy/manuscripts/fully-dynamic-approximate-energy.tex) | Section 2 supplies the two-layer conductance split and its recursive weight bounds. |
| [Earlier adaptive energy manuscript](background/energy/fully-dynamic-adaptive-energy.tex) | Section 2 explains why the split’s hitting-set guarantee survives feedback. Lemma 4.2 gives the rounded-weight estimate. |

The proof uses the supplied single-level theorem as a mathematical input. Its hypotheses and the three source documents above are included so the reduction can be checked against the exact manuscript versions.

The [earlier energy package guide](background/energy/README.md) identifies its supporting manuscripts, arXiv sources, and the two submitted papers available as PDFs. The [additional Schur and expander manuscripts](background/schur/) include the [earlier worst-case Schur theorem](background/schur/adaptive-schur-worst-case.tex), the [local spectral slack construction](background/schur/local-slack-refresh.tex), and the [conductance-independent refresh construction](background/schur/sparse-adaptive-expander-refresh.tex). Identical local source files shared by those packages appear once. The bibliographies in the individual manuscripts identify further published background.

## Building the proof

Run this command from the directory containing this guide with a standard TeX Live installation.

```sh
latexmk -norc -pdf worst-case-adaptive-effective-resistance.tex
```

The main document has an embedded bibliography. The cited mathematical manuscripts are independent LaTeX documents.
