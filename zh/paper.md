# 一维单轮离散 Voronoi 博弈中设施优势的线性下界

**作者**：[NVWA-SVG](https://github.com/NVWA-SVG)（AI 辅助研究与验证）  
> **声明**：本文在问题探索、证明撰写与代码核验过程中使用了 AI 辅助。对已有文献（包括 `arXiv:2609.24936v1`）的引用仅用于学术讨论，若有任何内容涉及侵权或署名疏漏，请联系作者第一时间修改或删除。

> **摘要**：在一维单轮离散 Voronoi 博弈中，先手 $\mathcal{P}$ 在实数轴上放置 $k$ 个设施，后手 $\mathcal{Q}$ 随后放置 $\ell$ 个设施，共同争夺 $n$ 个带重数的选民 $V \subset \mathbb{R}$（平局归 $\mathcal{P}$）。定义**设施优势** $k^*(\ell)$ 为使 $\mathcal{P}$ 在所有选民分布上均能保底赢得至少 $n/2$ 名选民的最小设施数。Maharaj（arXiv:2609.24936v1, 2026）证明了 $k^*(\ell) \le 2\ell - 1$，验证了 $2 \le \ell \le 6$ 时 $k^*(\ell) \ge \ell + 1$，并提出核心猜想：**对一切 $\ell \ge 2$，$k^*(\ell) = \ell + 1$**。
>
> 本文证伪了该猜想，证明对任意正整数 $m \ge 1$，均有
> $$k^*(2m) \;\ge\; \left\lceil \frac{9m}{4} \right\rceil \;=\; \left\lceil \frac{9}{8}\cdot 2m \right\rceil.$$
> 特别地，当 $m = 5$（$\ell = 10$）时，5 份远距离平移拼接的 45 选民实例给出 $k^*(10) \ge 12 > 11$；渐近地，$\liminf_{\ell \to \infty} k^*(\ell)/\ell \ge 9/8 > 1$。全文证明完全初等、自洽，并附带零依赖的精确有理数与连续统 $\mathbb{R}^2$ 胞腔分解验证脚本。

---

## 1. 引言

设 $V \subset \mathbb{R}$ 为有限多重集（共 $n = |V|$ 个选民）。在一维单轮离散 Voronoi 博弈（等价于路径上单位需求的绝对 $(\ell \mid k)$-centroid 问题）中：
1. 先手 $\mathcal{P}$ 选择 $k$ 个设施位置 $P \subset \mathbb{R}$；
2. 后手 $\mathcal{Q}$ 随后选择 $\ell$ 个设施位置 $Q \subset \mathbb{R}$；
3. 选民 $v \in V$ 归 $\mathcal{P}$ 当且仅当 $\operatorname{dist}(v, P) \le \operatorname{dist}(v, Q)$，严格归 $\mathcal{Q}$ 当且仅当 $\operatorname{dist}(v, Q) < \operatorname{dist}(v, P)$。

若 $\mathcal{P}$ 赢得至少 $n/2$ 名选民则 $\mathcal{P}$ 获胜；等价地，若 $\mathcal{Q}$ 严格抢走超过 $n/2$ 名选民则 $\mathcal{Q}$ 获胜。定义博弈值为
$$\Gamma_{k,\ell}(V) := \max_{|P|=k} \min_{|Q|=\ell} \bigl|\{v \in V : \operatorname{dist}(v, P) \le \operatorname{dist}(v, Q)\}\bigr|,$$
设施优势 $k^*(\ell)$ 定义为使所有有限多重集 $V \subset \mathbb{R}$ 均满足 $\Gamma_{k,\ell}(V) \ge |V|/2$ 的最小正整数 $k$。

Maharaj（arXiv:2609.24936v1）证明了 $k^*(\ell) \le 2\ell - 1$，$k^*(1) = 1$，$k^*(2) = 3$，并构造了整数位置实例 $F(\ell)$ 证明 $2 \le \ell \le 6$ 时 $k^*(\ell) \ge \ell + 1$，据此提出：

> **Conjecture 1（Maharaj, 2026）**：对一切 $\ell \ge 2$，$k^*(\ell) = \ell + 1$。

本文通过多副本远距离拼接构造彻底证伪该猜想，并证明 $k^*(\ell)$ 的增长斜率严格大于 $1$（至少为 $9/8$）。

---

## 2. 9 选民基础组件上的线性下界

取原文 $\ell = 2$ 的 9 选民实例：
$$V_1 = \{0, 0, 1, 2, 3, 3, 4, 5, 5\} \quad (\text{位置 } 0,1,2,3,4,5 \text{ 的重数依次为 } 2,1,1,2,1,2).$$

记 $L(V_1; P, Q) := |\{v \in V_1 : \operatorname{dist}(v, Q) < \operatorname{dist}(v, P)\}|$ 为 $\mathcal{Q}$ 严格抢走的选民数，对任意整数 $k \ge 0$ 定义
$$g(k) := \inf_{|P|=k} \sup_{|Q|=2} L(V_1; P, Q).$$

### 引理 1（$V_1$ 上的线性下界）
对一切整数 $k \ge 0$，均有
$$g(k) \ge 9 - 2k.$$
更精确地，$g(0)=9, g(1)=7, g(2)=5, g(3)=3, g(4)=2, g(5)=1$，且对 $k \ge 6$ 有 $g(k)=0$。

**证明**：任取 $|P|=k$。落在 $P$ 上的选民被 $\mathcal{P}$ 吸收，其余选民落在 $\mathbb{R} \setminus P$ 的各开区间（gap）中。
- **$k = 0$**：$\mathcal{Q}$ 任放 1 个设施即可拿走全部 9 人，$g(0) = 9 = 9 - 2(0)$。
- **$k = 1$**：设 $P = \{p_1\}$。$V_1$ 任意位置重数 $\le 2$，故 $p_1$ 最多吸收 2 人，剩余 $\ge 7$ 人分布在左右两侧外区间。取足够小的 $\varepsilon > 0$，令 $Q = \{p_1 - \varepsilon, p_1 + \varepsilon\}$ 即可抢走全部未吸收选民，故 $g(1) \ge 7 = 9 - 2(1)$。
- **$k = 2$**：由原文 Theorem 4.2，$\Gamma_{2,2}(V_1) = 4$，故 $\mathcal{Q}$ 至少抢走 $9 - 4 = 5 = 9 - 2(2)$ 人（第 4 节还通过连续统 $\mathbb{R}^2$ 的 91 胞腔精确分解给出了不依赖半整数离散化的独立机检证明）。
- **$k = 3$**：分两种情形：
  1. 若 $P = \{0, 3, 5\}$，取 $Q = \{1.5, 4\}$：$1, 2$ 到 $1.5$ 的距离均为 $0.5 < 1$，$4$ 到 $4$ 的距离为 $0 < 1$，故 $\mathcal{Q}$ 抢走 $\{1, 2, 4\}$ 共 3 人。
  2. 若 $P \ne \{0, 3, 5\}$，则三个重数为 2 的点 $\{0, 3, 5\}$ 中至少有一个未被吸收，记为 $v^*$；且 $P$ 最多吸收 $2 + 2 + 1 = 5$ 人，至少留出 4 名未吸收选民。若存在另一未吸收选民 $u$ 与 $v^*$ 处于不同区间，取 $Q = \{v^*, u\}$ 至少抢走 $2 + 1 = 3$ 人；否则全部 $\ge 4$ 名未吸收选民落在同一区间 $G^*$ 内——若 $G^*$ 为外侧区间，1 个设施清空；若 $G^* = (a, b)$ 为内侧区间，取 $Q = \{a + \varepsilon, b - \varepsilon\}$ 清空全部 $\ge 4$ 人。
  综上 $g(3) \ge 3 = 9 - 2(3)$。
- **$k = 4$**：$V_1$ 有 6 个不同位置，4 个设施至少留出 2 个未吸收位置 $u, v$，取 $Q = \{u, v\}$ 至少抢走 2 人，故 $g(4) \ge 2 > 1 = 9 - 2(4)$。
- **$k \ge 5$**：显然 $g(k) \ge 0 > 9 - 2k$。$\square$

---

## 3. 多副本拼接与主定理

对任意整数 $m \ge 1$，令 $c_t := 1000(t - 1)$（$t = 1, \dots, m$），构造 $9m$ 名选民的实例：
$$V^{(m)} := \bigsqcup_{t=1}^{m} (V_1 + c_t).$$

### 引理 2（严格解耦）
任取 $k$ 个设施 $P \subset \mathbb{R}$。用 $I_1 = (-\infty, 500)$、$I_t = [c_t - 500, c_t + 500)$（$2 \le t \le m-1$）、$I_m = [c_m - 500, +\infty)$ 将 $\mathbb{R}$ 划分为 $m$ 个互不相交的区域，记 $P_t = P \cap I_t$、$k_t = |P_t|$（满足 $\sum_{t=1}^m k_t = k$）。则存在 $Q = \bigcup_{t=1}^m Q_t$（$|Q_t| \le 2$，故 $|Q| \le 2m$），使得 $\mathcal{Q}$ 在每个副本 $V_1 + c_t$ 上面对完整的 $P$ 仍至少抢走 $g(k_t)$ 名选民。

**证明**：对任意 $t$，$P \setminus P_t$ 中每个设施到副本 $V_1 + c_t \subset [c_t, c_t + 5]$ 的距离均 $\ge 495$。
- 若 $P_t \cap [c_t - 10, c_t + 15] = \emptyset$，则 $P$ 中所有设施到副本 $t$ 的距离均 $> 10$；取 $Q_t = \{c_t + 2.5\}$（到副本 $t$ 任意选民距离 $\le 2.5 < 10$）即可用 1 个设施拿走全部 $9 \ge g(k_t)$ 人。
- 否则 $P_t \cap [c_t - 10, c_t + 15] \ne \emptyset$。取 $\mathcal{Q}$ 针对孤立副本 $V_1 + c_t$ 与 $P_t$ 的最优 2 设施策略 $Q_t$：$P_t$ 的内侧区间同时是 $P$ 的内侧区间，完全不受 $P \setminus P_t$ 影响；对于含副本 $t$ 选民的右外侧区间 $(p_{\max}, +\infty)$，必有 $c_t - 10 \le p_{\max} < c_t + 5$，故取 $q = p_{\max} + \varepsilon$ 到副本 $t$ 任意选民距离 $< 15 \ll 495$，不受 $P \setminus P_t$ 影响；左外侧区间对称。$\square$

### 定理 1（设施优势的线性下界）
对任意正整数 $m \ge 1$，
$$k^*(2m) \;\ge\; \left\lceil \frac{9m}{4} \right\rceil.$$
从而对一切 $\ell \ge 2$，有 $k^*(\ell) \ge \left\lceil \frac{9}{4}\lfloor \ell/2 \rfloor \right\rceil$，且 $\liminf_{\ell \to \infty} k^*(\ell)/\ell \ge 9/8$。

**证明**：在 $V^{(m)}$ 上取 $\ell = 2m$。对任意 $k < 9m/4$ 及 $\mathcal{P}$ 的任意 $k$ 设施方案 $P$，由引理 2 与引理 1，$\mathcal{Q}$ 用不超过 $2m$ 个设施至少抢走
$$\sum_{t=1}^{m} g(k_t) \;\ge\; \sum_{t=1}^{m} (9 - 2k_t) \;=\; 9m - 2k \;>\; \frac{9m}{2} \;=\; \frac{|V^{(m)}|}{2}$$
名选民，故 $\mathcal{Q}$ 严格获胜。取 $k = \lceil 9m/4 \rceil - 1 < 9m/4$ 即得 $k^*(2m) \ge \lceil 9m/4 \rceil$；再由 $k^*(\ell)$ 关于 $\ell$ 的单调性即得一般结论。$\square$

### 推论 1（证伪 Conjecture 1）
Maharaj（2026）的 Conjecture 1（$k^*(\ell) = \ell + 1$）不成立：
- **最小反例**：取 $m = 5$（$\ell = 10$，$N = 45$），当 $k = 11$ 时 $\mathcal{Q}$ 至少抢走 $45 - 22 = 23 > 22.5$ 人，故 **$k^*(10) \ge 12 > 11$**；
- 该猜想对所有偶数 $\ell \ge 10$ 及所有奇数 $\ell \ge 19$ 均不成立。

---

## 4. 零依赖机器复核

本目录附带两个纯 Python 标准库（无任何第三方依赖、零浮点误差）的独立验证脚本：
- `verify_continuum.py`：将 $\mathbb{R}$ 按 $\{0,1,2,3,4,5\}$ 划分为 13 个原子区域，对 $\mathbb{R}^2$（$p_1 \le p_2$）的全部 91 个连续胞腔用单调下确界区间宽度界严格验证 $g(2) \ge 5$，不依赖半整数离散化定理。
- `verify_exact.py`：用 `fractions.Fraction` 精确有理数在半整数网格 $\frac{1}{2}\mathbb{Z} \cap [-1, 6]$ 上核验全部 $g(0..6) = (9,7,5,3,2,1,0)$，并穷举验证 $m=5, k=11$ 的全部 37 种有序分配方案均满足 $\mathcal{Q}$ 至少抢走 $23 > 22.5$ 人。
