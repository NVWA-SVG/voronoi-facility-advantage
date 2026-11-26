# A Linear Lower Bound on the Facility Advantage in the One-Round Discrete Voronoi Game on a Line

**Author / 作者:** [NVWA-SVG](https://github.com/NVWA-SVG) *(AI-assisted research note / AI 辅助研究手稿)*  
> **Disclaimer / 声明：** This repository was created with AI assistance for mathematical exploration, proof drafting, and code verification. All references to prior work (including [arXiv:2609.24936v1](https://arxiv.org/abs/2609.24936v1)) are for academic discussion only; if any content inadvertently infringes upon copyright or attribution rights, please open an Issue or contact the repository owner for prompt revision or removal.  
> 本仓库在数学探索、证明撰写与代码验证过程中使用了 AI 辅助。文中对已有文献（包括 [arXiv:2609.24936v1](https://arxiv.org/abs/2609.24936v1)）的引用仅用于学术讨论；若有任何内容不慎涉及侵权或署名疏漏，请通过 Issue 联系，仓库维护者将第一时间修改或删除。

| Manuscript / 手稿 | Markdown | LaTeX |
| --- | --- | --- |
| English | [Read in English](en/paper.md) | [Source (`paper.tex`)](en/paper.tex) |
| 中文 | [阅读中文稿](zh/paper.md) | — |

## Summary

In the one-round discrete Voronoi game on the real line (equivalently, the absolute $(\ell \mid k)$-centroid problem on a path), a leader $\mathcal{P}$ places $k$ facilities and a follower $\mathcal{Q}$ responds with $\ell$ facilities to compete for a finite multiset $V \subset \mathbb{R}$ of $n$ voters, with ties broken in favor of $\mathcal{P}$. The **facility advantage** $k^*(\ell)$ is the smallest $k$ such that $\mathcal{P}$ guarantees at least $n/2$ voters on every instance $V$.

Maharaj ([arXiv:2609.24936v1](https://arxiv.org/abs/2609.24936v1), September 2026) proved $k^*(\ell) \le 2\ell - 1$, verified $k^*(\ell) \ge \ell + 1$ for $2 \le \ell \le 6$, and conjectured in **Conjecture 1** that $k^*(\ell) = \ell + 1$ for all $\ell \ge 2$.

We **refute Conjecture 1** by proving that for every integer $m \ge 1$,

$$k^*(2m) \;\ge\; \left\lceil \frac{9m}{4} \right\rceil \;=\; \left\lceil \frac{9}{8} \cdot 2m \right\rceil.$$

In particular:
- **Smallest explicit counterexample:** For $m = 5$ ($\ell = 10$, $N = 45$ voters, consisting of five well-separated copies of $V_1 = \{0,0,1,2,3,3,4,5,5\}$), $\mathcal{Q}$ captures at least $45 - 2(11) = 23 > 22.5$ voters against **any** $k = 11$ facilities of $\mathcal{P}$. Hence **$k^*(10) \ge 12 > 11$**.
- **Asymptotic separation:** $\liminf_{\ell \to \infty} k^*(\ell)/\ell \ge 9/8 > 1$, disproving Conjecture 1 for every even $\ell \ge 10$ and (by monotonicity) every odd $\ell \ge 19$.

| $m$ | $\ell = 2m$ | Voters $N = 9m$ | Conjecture 1 ($\ell + 1$) | Our lower bound $\lceil 9m/4 \rceil$ | Refutes Conjecture 1? |
| ---: | ---: | ---: | ---: | ---: | :---: |
| 1 | 2 | 9 | 3 | 3 | no |
| 2 | 4 | 18 | 5 | 5 | no |
| 3 | 6 | 27 | 7 | 7 | no |
| 4 | 8 | 36 | 9 | 9 | no |
| **5** | **10** | **45** | **11** | **12** | **YES** |
| 6 | 12 | 54 | 13 | 14 | **YES** |
| 7 | 14 | 63 | 15 | 16 | **YES** |
| 8 | 16 | 72 | 17 | 18 | **YES** |
| 9 | 18 | 81 | 19 | 21 | **YES** |
| 10 | 20 | 90 | 21 | 23 | **YES** |

## 中文摘要

在一维单轮离散 Voronoi 博弈中，先手 $\mathcal{P}$ 放置 $k$ 个设施、后手 $\mathcal{Q}$ 放置 $\ell$ 个设施，共同争夺实数轴上的 $n$ 个带重数选民（平局归 $\mathcal{P}$）。设施优势 $k^*(\ell)$ 是使 $\mathcal{P}$ 对一切选民分布都能保底赢得至少 $n/2$ 名选民的最小 $k$。Maharaj（[arXiv:2609.24936v1](https://arxiv.org/abs/2609.24936v1)，2026 年 9 月）在 **Conjecture 1** 中猜想对一切 $\ell \ge 2$ 均有 $k^*(\ell) = \ell + 1$。

本文利用 9 选民基础组件 $V_1 = \{0,0,1,2,3,3,4,5,5\}$ 上的统一线性下界 $g(k_i) \ge 9 - 2k_i$ 与 $m$ 副本远距离严格解耦构造，证明了：

$$k^*(2m) \;\ge\; \left\lceil \frac{9m}{4} \right\rceil \quad (\forall m \ge 1).$$

当 $m = 5$（$\ell = 10$，$N = 45$）时，$k = 11$ 必败于 $\mathcal{Q}$（$\mathcal{Q}$ 保底抢走 $23 > 22.5$ 人），从而 **$k^*(10) \ge 12 > 11$**，直接证伪 Conjecture 1，并给出渐近线性下界 $\liminf_{\ell\to\infty} k^*(\ell)/\ell \ge 9/8 > 1$。

## Exact Verification / 零依赖精确复核

Both verification scripts use only the Python 3 standard library (exact integer/rational arithmetic, zero floating-point error). Run from the repository root:

```sh
python3 code/verify_continuum.py
python3 code/verify_exact.py
```

- [`code/verify_continuum.py`](code/verify_continuum.py): Partitions $\mathbb{R}$ into 13 atomic regions determined by $\{0,1,2,3,4,5\}$ and verifies all $\binom{13+1}{2} = 91$ continuous cells of $\{(p_1, p_2) \in \mathbb{R}^2 : p_1 \le p_2\}$ via a monotone infimum gap-width lower bound, proving $g(2) \ge 5$ directly over the continuum $\mathbb{R}^2$.
- [`code/verify_exact.py`](code/verify_exact.py): Evaluates the exact Spoerhase–Wirth marginal sum in `fractions.Fraction` over the half-integer grid $\frac{1}{2}\mathbb{Z} \cap [-1, 6]$ for $k = 0, \dots, 6$, and exhaustively checks all $37$ sorted allocations summing to $k = 11$ across $m = 5$ copies.

## License

MIT License. Questions, corrections, and pull requests are welcome via Issues.
