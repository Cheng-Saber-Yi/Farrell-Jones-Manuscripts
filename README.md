# Farrell–Jones Manuscripts

**Yi Cheng and Yuetong Luo**

Eleven research drafts on assembly maps in algebraic K-theory and quadratic L-theory, with a related study of graph assembly for Karoubi L-theory.

> **Status** · The manuscripts are works in progress. Independent human verification remains unconfirmed. The collection does not claim a solution of the general Farrell–Jones conjecture.

## Algebraic K-theory

| ID | Manuscript (PDF) | Pages | Source |
|:---|:---|---:|:---|
| M01 | [Cyclic detection and abelian retractions in low-degree integral assembly](papers/M01/M01-Low-Degree-Integral-Assembly.pdf) | 15 | [TeX](papers/M01/main.tex) · [References](papers/M01/references.tex) |
| M02 | [Integral algebraic K-assembly for tree actions and three-dimensional Poincaré duality groups](papers/M02/M02-Tree-Actions-and-Poincare-Duality.pdf) | 33 | [TeX](papers/M02/main.tex) · [References](papers/M02/references.tex) |
| M03 | [Algebraic K-theory of signed Higman groups and groups acting on trees](papers/M03/M03-Signed-Higman-Groups.pdf) | 32 | [TeX](papers/M03/main.tex) · [References](papers/M03/references.tex) |
| M04 | [Integral Dennis traces, local orbit tests and delayed cancellation in algebraic K-theory](papers/M04/M04-Dennis-Traces-and-Delayed-Cancellation.pdf) | 31 | [TeX](papers/M04/main.tex) · [References](papers/M04/references.tex) |

## Quadratic L-theory and related assembly problems

| ID | Manuscript (PDF) | Pages | Source |
|:---|:---|---:|:---|
| M05 | [Integral injectivity of quadratic assembly in cohomological dimension two](papers/M05/M05-Quadratic-Assembly-in-Dimension-Two.pdf) | 19 | [TeX](papers/M05/main.tex) · [References](papers/M05/references.tex) |
| M06 | [One-degree tests and a single ring for ultimate quadratic assembly](papers/M06/M06-One-Degree-Tests.pdf) | 17 | [TeX](papers/M06/main.tex) · [References](papers/M06/references.tex) |
| M07 | [Periodic axes and integral quadratic assembly for groups acting on trees](papers/M07/M07-Periodic-Axes-and-Quadratic-Assembly.pdf) | 16 | [TeX](papers/M07/main.tex) · [References](papers/M07/references.tex) |
| M08 | [First returns and graph assembly for Karoubi L-theory](papers/M08/M08-First-Returns-and-Graph-Assembly.pdf) | 13 | [TeX](papers/M08/main.tex) · [References](papers/M08/references.tex) |
| M09 | [Finite covers and relations in integral quadratic assembly](papers/M09/M09-Finite-Covers-and-Relations.pdf) | 20 | [TeX](papers/M09/main.tex) · [References](papers/M09/references.tex) |
| M10 | [Tree retractions and finite-order classes in integral quadratic assembly](papers/M10/M10-Tree-Retractions-and-Finite-Order-Classes.pdf) | 33 | [TeX](papers/M10/main.tex) · [References](papers/M10/references.tex) |
| M11 | [Integral split injectivity of quadratic L-theory assembly for Thompson’s group F](papers/M11/Thompson-F-Split-Injectivity.pdf) | 13 | [TeX](papers/M11/main.tex) · [References](papers/M11/references.tex) |

## Reading guide

- **Tree actions.** M02 studies integral K-assembly for low-dimensional stabilizers and abstract Poincaré duality groups. M03 studies K-theory with additive coefficients. M07 treats quadratic L-theory with finite wreath products for locally nilpotent vertex groups. Its separate relative result for locally virtually cyclic edges concerns ordinary assembly. M10 constructs a retraction for a tree action, splits the diagram for finitely many trees and exhibits independent classes of order four.
- **Detection and reduction.** M01 distinguishes low-degree group retractions for torsion-free groups from detection modulo 16 for arbitrary groups. M04 gives a Dennis trace criterion with local orbit tests and describes arbitrarily long delays in trace cancellation for a fixed group and ring. M05 studies integral injectivity in cohomological dimension at most two. M06 reduces universal quadratic assembly to finite generation of the cokernel of one degree-zero map. It gives a separate kernel test for injectivity. M09 characterizes detection by finite covers for certain products with the infinite dihedral group and computes common restriction kernels on explicit summands.
- **Thompson’s group F.** M11 states that integral quadratic L-theory assembly for F and its commutator subgroup F′ has a left inverse as a homomorphism of abelian groups in every degree. The proof uses the two one-sided slopes at each dyadic point to recover an inserted torus class. The claim uses the integral group ring with its standard involution and makes no assertion of surjectivity or a retraction of spectra.
- **Graph assembly.** M08 concerns local systems of Poincaré ∞-categories on graphs. Its assembly map is indexed by a space. A comparison with assembly for a family of subgroups would require a separate argument.

## Research process

Generative AI was used extensively in developing candidate arguments, drafting the manuscripts, checking references and reviewing proofs. This disclosure covers all eleven manuscripts. The LaTeX source for M11 was reconstructed and revised from the original eight-page PDF. All eleven manuscripts include more detailed provisional methodology statements. The human contributions and complete tool history have yet to be confirmed. Neither repeated AI review nor finite computational checks establish mathematical correctness or priority.

## Building a manuscript

Each manuscript directory contains the PDF and its two LaTeX source files. With a recent TeX Live installation, run the following commands from the repository root, replacing M05 with the desired manuscript ID.

```sh
cd papers/M05
pdflatex -no-shell-escape -halt-on-error main.tex
pdflatex -no-shell-escape -halt-on-error main.tex
pdflatex -no-shell-escape -halt-on-error main.tex
```

The local build produces `main.pdf`. The tracked PDF has a descriptive filename so rebuilding leaves it unchanged.
