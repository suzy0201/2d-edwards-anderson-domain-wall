# Polynomial decay of the domain-wall energy in the two-dimensional Gaussian Edwards–Anderson model

**Anonymous research draft · v1** &nbsp; [Paper (100 pages)](EA_Domain_Wall.pdf) · [Selected results (one page)](selected-results.pdf) · [LaTeX](main.tex) · [BibTeX](citation.bib) · [Release v1](https://github.com/suzy0201/2d-edwards-anderson-domain-wall/releases/tag/v1)

> **Statement on AI use.** I proposed the main mathematical ideas and guided the development of the proofs. Generative AI carried out the detailed derivations and drafted the manuscript.

This anonymous draft is shared for independent verification. A revised version may later be submitted to a journal.

## What is the energy cost of a domain wall?

Consider the zero-field Edwards–Anderson spin glass on an $L\times L$ square torus with independent standard Gaussian couplings. Keep the disorder sample fixed and reverse the signs of the $L$ couplings across one seam. This changes the boundary condition from periodic to antiperiodic in one direction. Write $D_L$ for the change in total ground-state energy and $m_L=\mathbb E|D_L|$.

**Theorem 1.1 (p. 2).** There are absolute constants $c,C>0$ and $0<\gamma\le a<1$ such that, for all integers $3\le r\le R$,

$$
c(R/r)^\gamma \le \frac{m_r}{m_R} \le C(R/r)^a.
$$

Thus the mean absolute energy difference tends to zero at a polynomial rate. Corollary 1.1 (p. 3) bounds the root mean square between $m_L$ and $\sqrt{2}\,m_L$. If the stiffness exponent $\lim_{L\to\infty}\log m_L/\log L$ exists, it lies strictly between $-1$ and $0$. **Existence and the exact value of the exponent remain open here.**

## Two further results

**Long rectangles (Proposition D.1, p. 92).** On an open $n\times w$ rectangle, fix both end columns at $+1$ and leave the other sides free. Reverse the spins in one end column. Here $D_{n,w}$ denotes **half** the absolute change in ground-state energy. For $n\ge w\ge3$,

$$
\mathbb E D_{n,w}\asymp (w/n)m_w.
$$

Let $d_{n,w}$ be the right density of $D_{n,w}$ at zero and define $\kappa_w=\lim_{n\to\infty}d_{n,w}/(n-1)$ at fixed width. For $w=o(n)$, the variable $(n-1)\kappa_w D_{n,w}$ converges to a mean-one exponential law, with convergence of every fixed positive moment. This extends the energy limit of [Shmalo (2026)](https://doi.org/10.5281/zenodo.25649493) to all sublinear widths. See pp. 3 and 92 for the comparison and for the separate questions of wall location and size.

**A path identity (Appendix A, p. 68).** Give the edges of a finite connected loopless multigraph independent exponential costs. Independently choose a uniform even-cardinality set of vertices $T$. Find the minimum-cost edge set with odd-degree set $T$. Toggling two distinct vertices $x,y$ in $T$ changes this minimizer along a path. The path from $x$ to $y$ has the same law as the one in a minimum-cost spanning tree directed toward $y$, with independent costs of the corresponding exponential rate on both orientations of each edge. On the unit-rate triangle, the probability of going through the third vertex is $3/8$.

## Where to check the proof

The proof relates the frequency of near ties between ground-state energies to an effective conductance.

| Pages | Argument |
| --- | --- |
| 1–5 | Model, results, prior work and outline |
| 5–16 | Density at zero, directed forests and conditional path laws |
| 16–37 | Boundary currents, crossing resistances and power bounds |
| 37–50 | Winding blocks and the upper bound on the energy |
| 50–68 | Marked components and the lower bound on the energy |
| 68–75 | Appendix A, the exponential-cost path identity |
| 75–91 | Appendices B and C, boundary and Green matrix estimates |
| 92–97 | Appendix D, the rectangle scaling law |
| 97–100 | References |

Corrections and references to related work are welcome through [GitHub Issues](https://github.com/suzy0201/2d-edwards-anderson-domain-wall/issues). Please give the version, page and equation or statement, and identify the first step that needs attention.

## Citation and source files

Please cite the title, version and [release URL](https://github.com/suzy0201/2d-edwards-anderson-domain-wall/releases/tag/v1). A [BibTeX entry](citation.bib) is included.

> *Polynomial decay of the domain-wall energy in the two-dimensional Gaussian Edwards–Anderson model*. Anonymous research draft, v1 (2026).

The [article source](main.tex) includes the bibliography and figures. The [one-page guide](selected-results.tex) is a separate LaTeX file. To build both with pdfLaTeX, run the following in a clean directory containing the two source files.

```sh
for pass in 1 2 3
do
  pdflatex -no-shell-escape -file-line-error -halt-on-error -interaction=nonstopmode main.tex || exit 1
done
for pass in 1 2
do
  pdflatex -no-shell-escape -file-line-error -halt-on-error -interaction=nonstopmode selected-results.tex || exit 1
done
```

The article builds as `main.pdf` and is distributed as `EA_Domain_Wall.pdf`. The v1 build used pdfTeX 1.40.26 (TeX Live 2024). Package versions can affect the PDF bytes.

## Version verification

[SHA256SUMS.txt](SHA256SUMS.txt) lists the checksums of both PDFs, both sources and the citation file. The private record is retained offline. Its digest allows a later check against the original record and this exact PDF.

```text
Manuscript SHA-256: 61092cc271772b830f68b36ea90320bfd3af2af9b6eb65511b18f924652221bc
Private record SHA-256: 52395ce36f7942fcfe2c3ba22f6407d6966eb701b82119c31e6ea82038376a96
```
