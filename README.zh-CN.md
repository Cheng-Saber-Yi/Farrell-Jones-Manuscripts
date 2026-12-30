# Farrell–Jones 猜想研究稿

[English](README.md)

本仓库收录十一篇研究稿，主要研究代数 K 理论和二次 L 理论中的组装映射，也包括一篇关于 Karoubi L 理论中图组装的论文。

> **研究进展** · 十一篇论文均为研究稿，尚未确认有独立的人工审查者完整核验全部证明。下文概括各稿提出的结论。这些稿件未声称解决一般形式的 Farrell–Jones 猜想。

## 代数 K 理论

| 编号 | 论文 PDF | 页数 | LaTeX |
|:---|:---|---:|:---|
| M01 | [低次整系数 K 理论组装中的循环检测与阿贝尔群收缩](papers/M01/M01-Low-Degree-Integral-Assembly.pdf) | 15 | [正文](papers/M01/main.tex) · [参考文献](papers/M01/references.tex) |
| M02 | [树作用与三维庞加莱对偶群的整系数代数 K 理论组装](papers/M02/M02-Tree-Actions-and-Poincare-Duality.pdf) | 33 | [正文](papers/M02/main.tex) · [参考文献](papers/M02/references.tex) |
| M03 | [带符号 Higman 群与树作用群的代数 K 理论](papers/M03/M03-Signed-Higman-Groups.pdf) | 34 | [正文](papers/M03/main.tex) · [参考文献](papers/M03/references.tex) |
| M04 | [代数 K 理论中的整系数 Dennis 迹、局部轨道检验与延迟消去](papers/M04/M04-Dennis-Traces-and-Delayed-Cancellation.pdf) | 31 | [正文](papers/M04/main.tex) · [参考文献](papers/M04/references.tex) |

## 二次 L 理论及相关组装问题

| 编号 | 论文 PDF | 页数 | LaTeX |
|:---|:---|---:|:---|
| M05 | [上同调维数为二时整系数二次 L 理论组装映射的单射性](papers/M05/M05-Quadratic-Assembly-in-Dimension-Two.pdf) | 20 | [正文](papers/M05/main.tex) · [参考文献](papers/M05/references.tex) |
| M06 | [终极下二次 L 理论组装的单一次数检验与单一系数环](papers/M06/M06-One-Degree-Tests.pdf) | 17 | [正文](papers/M06/main.tex) · [参考文献](papers/M06/references.tex) |
| M07 | [树作用群的周期轴与整系数二次 L 理论组装](papers/M07/M07-Periodic-Axes-and-Quadratic-Assembly.pdf) | 16 | [正文](papers/M07/main.tex) · [参考文献](papers/M07/references.tex) |
| M08 | [首次返回与 Karoubi L 理论的图组装](papers/M08/M08-First-Returns-and-Graph-Assembly.pdf) | 13 | [正文](papers/M08/main.tex) · [参考文献](papers/M08/references.tex) |
| M09 | [有限覆盖与整系数二次 L 理论组装中的关系](papers/M09/M09-Finite-Covers-and-Relations.pdf) | 20 | [正文](papers/M09/main.tex) · [参考文献](papers/M09/references.tex) |
| M10 | [树收缩与整系数二次 L 理论组装中的有限阶类](papers/M10/M10-Tree-Retractions-and-Finite-Order-Classes.pdf) | 33 | [正文](papers/M10/main.tex) · [参考文献](papers/M10/references.tex) |
| M11 | [Thompson 群 F 的整系数二次 L 理论组装映射的分裂单射性](papers/M11/Thompson-F-Split-Injectivity.pdf) | 14 | [正文](papers/M11/main.tex) · [参考文献](papers/M11/references.tex) |

## 阅读指南

- **树作用。** M02 研究顶点稳定子的整上同调维数至多为二时的 K 理论组装，以及三维庞加莱对偶群的情形。M03 研究带加性范畴系数的 K 理论，重点处理带符号 Higman 群。M07 在顶点群局部幂零的条件下研究二次 L 理论组装，结论涵盖有限花环积。该稿另有一个针对局部虚循环边群的相对定理，限于通常的组装映射。M10 从单个树作用构造收缩，将分裂推广到有限多个树作用组成的图表，并给出一族相互独立的四阶类。
- **检测与归约。** M01 对无挠群构造低次阿贝尔群收缩，对任意群则在第四次检测模 16 的阿贝尔化。M04 结合 Dennis 迹与局部轨道检验给出单射判据，并指出即使固定群和环，迹的消去也可能延迟任意多步。M05 研究整上同调维数至多为二时组装映射的整系数单射性。M06 将所有群和系数的二次 L 理论组装同构问题归约为一个零次映射的余核是否有限生成，并用同一映射的核给出单射判据。M09 对无限二面体群与某些群的直积，刻画哪些有限覆盖族能够检测组装源，并在具体直和分量上计算各限制映射的公共核。
- **Thompson 群 F。** M11 的主张是，对 F 及其换位子群 F′，整系数二次 L 理论组装映射在每个次数上都有阿贝尔群同态意义下的左逆。证明利用每个二进有理点处的左、右斜率恢复插入的环面类。这里使用带标准对合的整数群环，结论不涉及满射性或谱层面的收缩。
- **图组装。** M08 研究图上的庞加莱 ∞-范畴局部系统。这里的组装映射以空间为指标。要将它与子群族的组装映射联系起来，还需要另行论证。

## 研究过程与审查

十一篇稿件在构思候选证明、撰写论文、核对参考文献和复核证明时均广泛使用了生成式 AI。M11 的 LaTeX 源码由最初的八页 PDF 重建，随后又作了修订。各稿均附有更详细的方法说明草稿，具体人工贡献和完整的工具使用记录仍待确认。多轮 AI 复核和有限算例检验都不足以确立证明的正确性或研究成果的优先权。

## 编译论文

每篇论文的目录中都包含一份 PDF 和两份 LaTeX 源文件。安装较新版本的 TeX Live 后，从仓库根目录运行以下命令。编译其他论文时，将 `M05` 换成相应编号。

```sh
cd papers/M05
pdflatex -no-shell-escape -halt-on-error main.tex
pdflatex -no-shell-escape -halt-on-error main.tex
pdflatex -no-shell-escape -halt-on-error main.tex
```

本地编译生成 `main.pdf`。仓库中收录的 PDF 以论文主题命名，重新编译不会覆盖它。
