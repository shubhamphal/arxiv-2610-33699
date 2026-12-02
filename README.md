# Exact Asymptotics of Fractional Completely Monotonic Degrees of Stirling Remainders (`arXiv:2610.33699`)

Self-contained Lean 4 formalization and companion AMS LaTeX paper resolving both the second and third open questions in Section 6 of Valmir Krasniqi, *"Noninteger completely monotonic degrees of Stirling remainders and their derivatives"* ([`arXiv:2610.33699v1`](https://arxiv.org/abs/2610.33699v1), October 2026).

## Mathematical Summary

For integers $n, m \ge 0$ and $x > 0$, let

$$R_n(x) := (-1)^n \left(\log\Gamma(x) - \Bigl(x - \frac{1}{2}\Bigr)\log x + x - \frac{1}{2}\log(2\pi) - \sum_{k=1}^{n} \frac{B_{2k}}{2k(2k-1)x^{2k-1}}\right)$$

be the sign-normalized $n$-th Stirling series remainder of $\log\Gamma(x)$, set $f_{n,m}(x) := (-1)^m R_n^{(m)}(x)$, and let

$$\delta_{n,m} := \mathrm{deg}_{\mathrm{cm}}^{\infty}(f_{n,m}) - (2n + m - 2), \qquad \mathrm{deg}_{\mathrm{cm}}^{\infty}(f) := \sup\bigl\{\rho \ge 0 : x^{\rho} f(x) \text{ is completely monotone on } (0, \infty)\bigr\}.$$

Krasniqi (`arXiv:2610.33699v1`) proved $\frac{3}{\pi} \le \liminf_{n \to \infty} (2n - 1)\delta_{n,m} \le \limsup_{n \to \infty} (2n - 1)\sup_{m \ge 0}\delta_{n,m} \le \frac{2\pi^2}{J}$, where

$$J := \int_0^{2\pi} \frac{1 - \cos w}{w}\,\mathrm{d}w \approx 2.4376533931, \qquad \frac{2\pi^2}{J} \approx 8.0976273566,$$

and asked whether $(2n - 1)\delta_{n,m}$ converges for each fixed $m \ge 0$, what the limit is, and what the optimal constant is in the uniform estimates across all $m \ge 0$. We prove unconditionally that Krasniqi's upper bound $\frac{2\pi^2}{J}$ is the exact universal limit both for every fixed $m \ge 0$ (independent of $m$) and uniformly after taking $\sup_{m \ge 0}$:

1. **Exact fixed-$m$ limit** (`Arxiv261033699.arxiv_2610_33699`): for every $m \in \mathbb{N}$, $\lim_{n \to \infty} (2n - 1)\delta_{n,m} = \frac{2\pi^2}{J}$ (and in particular $\frac{2n + m}{2\pi^2/J}\,\delta_{n,m} \to 1$).
2. **Sharp uniform limit** (`Arxiv261033699.arxiv_2610_33699_uniform`): $\lim_{n \to \infty} (2n - 1)\sup_{m \ge 0}\delta_{n,m} = \frac{2\pi^2}{J}$.

Both results follow from a uniform two-sided sandwich $\frac{c_1}{2n + m} \le \delta_{n,m} \le \max\!\bigl(\frac{c_2}{2n + m}, K \cdot 2^{-2n}\bigr)$ valid for every $0 < c_1 < \frac{2\pi^2}{J} < c_2$, all $n \ge N_{\mathrm{all}}(c_1, c_2)$, and all $m \ge 0$, proved from first principles via Binet's second $\log\Gamma$ formula, an exact Fubini–Riemann–Liouville fractional Laplace representation, sub-quadratic growth $J_k < k^2 J$ ($k \ge 2$), a four-region global positivity analysis of the rescaled oscillatory kernel $F_{N, c/N}(y)$ on $(0, \infty)$, and an elementary Post–Widder Gamma-moment concentration bound (without invoking Bernstein's theorem).

## Repository Layout

- `Arxiv261033699.lean` — complete Lean 4 proof (4,515 lines, 11 minimal Mathlib imports, zero `sorry`, strictly standard axioms `[propext, Classical.choice, Quot.sound]`).
- `Challenge.lean`, `Solution.lean`, `comparator.json` — standalone problem specification (60 lines) and solution entry point for independent kernel verification via [`comparator`](https://github.com/leanprover/comparator) (with `enable_nanoda: true`), verifying `Arxiv261033699.arxiv_2610_33699` and `Arxiv261033699.arxiv_2610_33699_uniform`.
- `paper/arxiv_2610_33699.tex`, `paper/arxiv_2610_33699.pdf` — self-contained AMS LaTeX paper with complete proofs and exact declaration-level alignment.
- `formalization.yaml` — Palomar schema `v0.4` metadata record.

## Building and Verification

Requires [`elan`](https://github.com/leanprover/elan) (uses `leanprover/lean4:v4.35.0-rc2` from `lean-toolchain`):

```bash
lake exe cache get
lake build
./scripts/verify-comparator.sh
```

## Authors and License

- **Authors**: Shubham Milind Phal and Gemini (Google DeepMind)
- **License**: Apache License 2.0 (`LICENSE`). Structured according to [PalomarTemplate](https://github.com/PalomarRegistry/PalomarTemplate).
