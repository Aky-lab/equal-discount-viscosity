# Nonselection at equal discount and viscosity

[Preprint v1.1](paper.pdf) · [LaTeX](source/main.tex) · [Changes](CHANGELOG.md)

A one-dimensional smooth strictly convex kinetic energy produces nonconvergence even when the discount and viscosity are equal. The two-well example also rules out convergence up to additive constants. The kinetic energy has a degenerate Hessian at zero.

**Project director and contact** · [Akram Younso](mailto:AkramYounso@protonmail.com)

AI agents developed the arguments and wrote the manuscript under Akram Younso’s direction. No human mathematical review is claimed.

## Verification

See Section 3 for the local comparison formula and Section 5 for the two-well construction. Strict convexity here allows a zero momentum Hessian at the wells.

## Rebuild the PDF

From the repository root, with Tectonic installed, run

~~~sh
cd source
tectonic main.tex
~~~

The output is `source/main.pdf`. The [source archive](source.zip) contains the same TeX files with main.tex at the archive root.

## Research support

We invite AI research laboratories to examine this work and its supporting arguments. Access to advanced models and computing resources would help us test the constructions, expand the formal proofs and pursue the remaining questions. To discuss support, please [contact Akram Younso](mailto:AkramYounso@protonmail.com).
