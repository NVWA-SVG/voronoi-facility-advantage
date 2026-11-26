# A Linear Lower Bound on the Facility Advantage in the One-Round Discrete Voronoi Game on a Line

**Author:** [NVWA-SVG](https://github.com/NVWA-SVG) *(AI-assisted research and verification)*  
**Date:** November 26, 2026  
> **Disclaimer:** Prepared with AI assistance for mathematical exploration, proof drafting, and code verification. All citations to prior work are for academic discussion only; if any material inadvertently raises copyright or attribution concerns, please contact the author for immediate revision or removal.

> **Abstract.** In the one-round discrete Voronoi game on the real line, a leader $\mathcal{P}$ places $k$ facilities and a follower $\mathcal{Q}$ responds with $\ell$ facilities to compete for a finite multiset $V \subset \mathbb{R}$ of $n$ voters, with ties broken in favor of $\mathcal{P}$. The *facility advantage* $k^*(\ell)$ is the smallest $k$ such that $\mathcal{P}$ guarantees at least $n/2$ voters on every instance $V$. Recently, Maharaj ([arXiv:2609.24936v1](https://arxiv.org/abs/2609.24936v1), 2026) proved $k^*(\ell) \le 2\ell - 1$, verified $k^*(\ell) \ge \ell + 1$ for $2 \le \ell \le 6$, and conjectured that $k^*(\ell) = \ell + 1$ for all $\ell \ge 2$.
>
> We refute this conjecture by proving that for every positive integer $m$,
> $$k^*(2m) \;\ge\; \left\lceil \frac{9m}{4} \right\rceil \;=\; \left\lceil \frac{9}{8}\cdot 2m \right\rceil.$$
> In particular, $k^*(10) \ge 12 > 11$, witnessed by an explicit 45-voter instance consisting of five well-separated copies of Maharaj's 9-voter base instance, and asymptotically $\liminf_{\ell \to \infty} k^*(\ell)/\ell \ge 9/8 > 1$.

---

## 1. Introduction

Let $V \subset \mathbb{R}$ be a finite multiset of $n = |V|$ voters. Player $\mathcal{P}$ selects a set $P \subset \mathbb{R}$ of $k$ facility locations, and player $\mathcal{Q}$ then selects a set $Q \subset \mathbb{R}$ of $\ell$ facility locations. A voter $v \in V$ is won by $\mathcal{P}$ if $\operatorname{dist}(v, P) \le \operatorname{dist}(v, Q)$ and strictly won by $\mathcal{Q}$ if $\operatorname{dist}(v, Q) < \operatorname{dist}(v, P)$. Player $\mathcal{P}$ wins if $\mathcal{P}$ retains at least $n/2$ voters. The *facility advantage* $k^*(\ell)$ is the least $k \ge 1$ such that $\mathcal{P}$ wins every finite instance $V \subset \mathbb{R}$.

Maharaj (2026) proved $k^*(\ell) \le 2\ell - 1$, determined $k^*(1) = 1$ and $k^*(2) = 3$, proved $k^*(\ell) \ge \ell + 1$ for $2 \le \ell \le 6$, and posed:

> **Conjecture 1 (Maharaj, 2026).** For every $\ell \ge 2$, $k^*(\ell) = \ell + 1$.

We refute Conjecture 1 and establish the linear lower bound $k^*(2m) \ge \lceil 9m/4 \rceil$.

---

## 2. A Linear Lower Bound on the 9-Voter Gadget

Let $V_1 = \{0, 0, 1, 2, 3, 3, 4, 5, 5\}$ (total weight $9$, multiplicities $(2,1,1,2,1,2)$). For each integer $k \ge 0$, define
$$g(k) := \inf_{|P|=k} \sup_{|Q|=2} \bigl|\{v \in V_1 : \operatorname{dist}(v, Q) < \operatorname{dist}(v, P)\}\bigr|.$$

**Lemma 1.** *For every integer $k \ge 0$, $g(k) \ge 9 - 2k$. More precisely, $g(0)=9$, $g(1)=7$, $g(2)=5$, $g(3)=3$, $g(4)=2$, $g(5)=1$, and $g(k)=0$ for $k \ge 6$.*

*Proof.* Fix any $P \subset \mathbb{R}$ with $|P|=k$.
- **$k = 0$:** Any single facility of $\mathcal{Q}$ captures all $9$ voters.
- **$k = 1$:** Write $P = \{p_1\}$. Since every position in $V_1$ has multiplicity at most $2$, at least $7$ voters remain unabsorbed in $(-\infty, p_1) \cup (p_1, +\infty)$. Placing $Q = \{p_1 - \varepsilon, p_1 + \varepsilon\}$ for sufficiently small $\varepsilon > 0$ captures all $\ge 7$ unabsorbed voters.
- **$k = 2$:** By Theorem 4.2 of Maharaj (2026), $\Gamma_{2,2}(V_1) = 4$, so $\mathcal{Q}$ captures at least $9 - 4 = 5$ voters. Independently, [`code/verify_continuum.py`](../code/verify_continuum.py) proves $g(2) \ge 5$ directly over all continuous $(p_1, p_2) \in \mathbb{R}^2$ via an exact 91-cell decomposition.
- **$k = 3$:**
  1. If $P = \{0, 3, 5\}$, take $Q = \{1.5, 4\}$, capturing $\{1, 2, 4\}$ (weight $3$).
  2. If $P \ne \{0, 3, 5\}$, some multiplicity-2 point $v^* \in \{0, 3, 5\} \setminus P$ is unabsorbed, and $P$ absorbs at most $2 + 2 + 1 = 5$ voters, leaving $\ge 4$ unabsorbed voters. If another unabsorbed voter $u$ lies in a gap distinct from the gap $G^*$ containing $v^*$, then $Q = \{v^*, u\}$ captures weight $\ge 3$. Otherwise all $\ge 4$ unabsorbed voters lie in $G^*$: 1 facility clears an outer gap and 2 facilities $\{a+\varepsilon, b-\varepsilon\}$ clear an inner gap $(a, b)$, capturing all $\ge 4$ voters.
- **$k = 4$:** Since $V_1$ has $6$ distinct positions, at least $2$ positions remain unabsorbed, so $g(4) \ge 2 > 1 = 9 - 2(4)$.
- **$k \ge 5$:** Trivially $g(k) \ge 0 > 9 - 2k$. $\square$

---

## 3. Multi-Copy Construction, Decoupling, and Main Theorem

For any integer $m \ge 1$, set $c_t := 1000(t - 1)$ and define the $9m$-voter instance
$$V^{(m)} := \bigsqcup_{t=1}^{m} (V_1 + c_t).$$

**Lemma 2 (Decoupling).** *For any $P \subset \mathbb{R}$ of size $k$, partition $\mathbb{R}$ into $I_1 = (-\infty, 500)$, $I_t = [c_t - 500, c_t + 500)$ ($2 \le t \le m-1$), $I_m = [c_m - 500, +\infty)$, and set $P_t = P \cap I_t$, $k_t = |P_t|$. Then there exists $Q = \bigcup_{t=1}^m Q_t$ with $|Q_t| \le 2$ ($|Q| \le 2m$) such that $Q_t$ strictly captures at least $g(k_t)$ voters of $V_1 + c_t$ against the full set $P$.*

*Proof.* Every $p \in P \setminus P_t$ has distance $\ge 495$ from $V_1 + c_t \subset [c_t, c_t + 5]$. If $P_t \cap [c_t - 10, c_t + 15] = \emptyset$, then every $p \in P$ is at distance $> 10$ from $V_1 + c_t$, so $Q_t = \{c_t + 2.5\}$ captures all $9 \ge g(k_t)$ voters. Otherwise, take an optimal 2-facility response $Q_t$ against $P_t$: inner gaps of $P_t$ are also inner gaps of $P$; for a right outer gap $(p_{\max}, +\infty)$ containing voters of $V_1 + c_t$, we have $c_t - 10 \le p_{\max} < c_t + 5$, so $q = p_{\max} + \varepsilon$ has distance $< 15 \ll 495$ to all voters in that gap and is unaffected by $P \setminus P_t$; left outer gaps are symmetric. $\square$

**Theorem 1.** *For every $m \ge 1$, $k^*(2m) \ge \lceil 9m/4 \rceil$. Consequently, $k^*(\ell) \ge \lceil \frac{9}{4}\lfloor \ell/2 \rfloor \rceil$ for all $\ell \ge 2$, and $\liminf_{\ell\to\infty} k^*(\ell)/\ell \ge 9/8$.*

*Proof.* On $V^{(m)}$ with $\ell = 2m$, for any $k < 9m/4$ and any $P \subset \mathbb{R}$ of size $k$, Lemmas 1 and 2 give a placement $Q$ of at most $2m$ facilities capturing at least
$$\sum_{t=1}^{m} g(k_t) \;\ge\; \sum_{t=1}^{m} (9 - 2k_t) \;=\; 9m - 2k \;>\; \frac{9m}{2} \;=\; \frac{|V^{(m)}|}{2}$$
voters. Thus $\mathcal{P}$ loses for every $k < 9m/4$, proving $k^*(2m) \ge \lceil 9m/4 \rceil$. Monotonicity in $\ell$ yields the general bound. $\square$

**Corollary 1.** *Conjecture 1 of Maharaj (2026) is false: $k^*(10) \ge 12 > 11$ (via $V^{(5)}$, 45 voters), and the conjecture fails for every even $\ell \ge 10$ and every odd $\ell \ge 19$.*
