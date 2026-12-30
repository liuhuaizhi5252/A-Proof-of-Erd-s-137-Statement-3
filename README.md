# Multiple Unitary Prime Factors in Products of Consecutive Integers

This repository contains the LaTeX source and compiled PDF proving Erdős's 1982 strengthening of Problem #137 (`multiple_powerful_factors`), relying on the $abc$ theorem established in *The $abc$ conjecture* (OpenAI, December 11, 2026).

## Main Result

For $m, n \ge 1$, let $N(m,n) = \prod_{j=1}^{n}(m+j)$. For every fixed $k \in \mathbb{N}$, there exists $n_0(k) \in \mathbb{N}$ such that for all $n \ge n_0(k)$ and all $m \ge 1$, there exist at least $k$ distinct primes $p$ satisfying $p \mid N(m,n)$ and $p^2 \nmid N(m,n)$ (written $p \parallel N(m,n)$).

## Proof Overview & Methodology

Assume for contradiction that at most $k - 1$ primes satisfy $p \parallel N(m,n)$.

1. **Smooth/Powerful Decomposition & Index Deletion**
   - Factor each term as $m + j = A_j B_j$, where $A_j$ is $n$-smooth and $B_j$ is $n$-rough.
   - Remove one maximizer of $v_p(m+j)$ for each prime $p \le n$, together with the (at most $k-1$) indices where some prime $p > n$ satisfies $p \parallel B_j$.
   - By Chebyshev's bound, the remaining set $J \subseteq \{1,\dots,n\}$ satisfies $|J| \ge n - \frac{2n}{\ln n} \ge \frac{99}{100}n$. For every $j \in J$, $B_j$ is powerful ($\operatorname{rad}(B_j) \le \sqrt{B_j}$), and $\prod_{j \in J} A_j \mid n!$, hence $\sum_{j\in J} \ln A_j \le n\ln n$.

2. **Four-Case Analysis in $m$** (for $n \ge 12$, covering all $m \ge 1$)
   - **Case 1 ($1 \le m \le 10n$):** The interval $\big(\max(m, \frac{m+n}{2}),\, m+n\big]$ has length $\ge \frac{n}{2} \ge \frac{1}{22}(m+n)$. By the Prime Number Theorem, it contains $\ge k$ primes $p$, each dividing $N(m,n)$ uniquely as $m < p \le m+n < 2p$.
   - **Case 2 ($10n < m < n^2 - n$):** Since $m+j < n^2$, no prime $p > n$ can divide $B_j$ to power $\ge 2$, forcing $B_j = 1$ and $A_j = m+j > 10n$. Then $\prod_{j \in J} A_j > (10n)^{|J|}$ contradicts $\prod_{j\in J} A_j \mid n!$ via Stirling's upper bound.
   - **Case 3 ($m > n^{33/10}$):** Averaging over consecutive triples $\{j-1, j, j+1\} \subseteq J$ finds a triple with $A_{j-1}A_j A_{j+1} \le n^{25/8}$. Applying the $abc$ inequality ($\varepsilon = \frac{1}{100}$) to $1 + (m+j-1)(m+j+1) = (m+j)^2$ forces $m \ll n^{2525/776} < n^{33/10}$, a contradiction.
   - **Case 4 ($n^2 - n \le m \le n^{33/10}$):** At least $\frac{12}{25}n$ indices $j \in J$ satisfy $A_j \le \frac{9}{10}n^2 < m+j$, so $B_j > 1$ is divisible by $p^2$ for some prime $p > n$. Writing $x = r d^2 \in (m, m+n]$ ($d > n$), the range $1 \le r \le m^{1/5}$ has at most one solution per $r$ (contributing $\le n^{33/50}$), while the dyadic range $m^{1/5} < r \le \frac{2m}{n^2}$ is bounded via the Erdős–Turán inequality and van der Corput's second-derivative exponential sum estimate on $f(r) = -\sqrt{m/r}$, yielding $N_{\mathrm{bad}} \ll n^{33/50} + n^{4/5}\ln n = o(n) < \frac{12}{25}n$.

## Files & Build

- `main.tex` — LaTeX source (`amsart`)
- `main.pdf` — Compiled manuscript

Compile with:
```bash
pdflatex main.tex
pdflatex main.tex
