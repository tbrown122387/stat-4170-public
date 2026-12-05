# Final Project Plan v1 — CS 1: Making $\hat{\boldsymbol\mu}$ Trustworthy

**Status:** revision of `plan.md`, for group review. No new code has been written. It has two parts:
- **Part I** summarizes why CS 1's baseline failed and the review of `plan.md` that led to this version.
- **Part II** is the revised plan.

Changes from `plan.md` are listed in §0.

---

## 0. What changed from `plan.md`

| # | Change | Why |
|---|---|---|
| 1 | **Ledoit-Wolf covariance dropped** (old M1). Every method uses CS 1's single-index $\hat{\boldsymbol\Sigma}$ | The group expects little gain from it. It is also not neutral: it would *raise* sector correlations (Part I, §B.1), which CS 1 §3.3 showed increases leverage. Holding $\hat{\boldsymbol\Sigma}$ fixed means every difference between methods comes from $\boldsymbol\mu$ |
| 2 | **Black-Litterman with an equilibrium prior is the reference model** (B0). M0, the sample mean, stays as the baseline the prompt requires | BL with no views reproduces the market portfolio. That is a sensible starting point to build from, and every later method is measured against both M0 and B0 |
| 3 | **Market weights recovered by SPY replication** | Historical sector cap weights aren't freely available, but SPY is approximately a cap-weighted mix of the 11 sectors, so a constrained regression recovers them using data through $t$ only |
| 4 | **Risk aversion set consistently: $\gamma = \delta$** for the BL family, with M0 run at both $\gamma = 10$ and $\gamma = \delta$ | With $\gamma = 10$ and full investment, the no-view BL portfolio is about 75–80% minimum variance, which would hide any μ improvement (Part I, §B.2) |
| 5 | **Non-market factors moved from the prior to BL views**, with confidence calibrated from estimation error | A multi-factor prior can rebuild the leveraged long/short sector bets that sank the baseline (Part I, §B.3) |
| 6 | **Sortino ratio added** to every tearsheet | It is one of the group's two target metrics |
| 7 | **Diagnostic step added:** measure the baseline's realized beta to SPY and split its return into market and long/short-spread parts | This tests the explanation of the baseline's failure with data, not just argument |
| 8 | Simulation truths revised to match the new priors | Fairness. The "prior is right" case now covers both the equilibrium prior and the factor prior |

---

# Part I — Conversation summary

## A. Why the CS 1 portfolio did so badly

CS 1's walk-forward MPT portfolio returned **−5.1% a year** with a Sharpe of **−0.11** and a **−58%** drawdown. Equal weight and SPY each had a Sharpe of about 1.04 and drawdowns of 19–25%. The out-of-sample period was 2020-06 to 2026-09, with weekly rebalancing, $\gamma = 10$, 10 bps costs and a 50 bps/yr fee. The notebook's own results explain the failure:

1. **$\hat{\boldsymbol\mu}$ is mostly noise.** At $n = 504$ (the burn-in length), the relative error of $\hat{\boldsymbol\mu}$ is about 1.02 (CS 1 §2.1). The 95% bootstrap interval includes zero for 8 of 11 sectors (§2.3). The "CAPM μ" is exactly the sample mean (§2.2), so the strategy was in effect "bet on whatever sectors did well in the past."
2. **The optimizer magnifies that noise.** $\mathbf w^* \propto \hat{\boldsymbol\Sigma}^{-1}\hat{\boldsymbol\mu}$, and sectors are highly correlated (average off-diagonal correlation ≈ 0.68). Inverting $\hat{\boldsymbol\Sigma}$ turns small differences in estimated means between near-duplicate sectors into large long/short positions. Gross exposure averaged 3.0x and peaked at 7.0x. CS 1 §3.3 shows how strong this effect is: raising correlations took leverage from 5x to 451x.
3. **The hedges were riskier than the model believed.** Single-index CAPM understates sector correlations by up to 0.34 (§2.2), and correlations jump in crises (§2.3). The result was 23% volatility from a portfolio meant to be cautious.
4. **It held too little market exposure during a strong rally.** Using the §2.2 betas, the Section 3 base portfolio has an estimated **net beta of about 0.4**. *(This is our own arithmetic, not a notebook result; §6, step 0 checks it.)* It gave up most of the equity premium during a period when SPY returned about 17% a year, and spent its risk budget on spread bets.
5. **Costs made it worse but were not the main cause.** Turnover of 13.3x a year cost 6.9% of capital, about 1.6% a year including the fee. The gap to equal weight was about 20% a year.

**Bonus result (CS 1 §6):** minimum variance, which ignores $\boldsymbol\mu$, cut the drawdown to 29% and turnover to 3.0x, but its Sharpe was only 0.09. A better $\hat{\boldsymbol\Sigma}$ makes bets smaller and safer. It does not create returns.

## B. Review of `plan.md`

The core of `plan.md` is correct and is kept. A factor regression with an intercept returns the sample mean, so factors can only change $\hat{\boldsymbol\mu}$ as a **prior** ($\alpha = 0$) or as **predictors**. The evaluation design is also kept: simulation with a known truth, a floor and a ceiling, pre-registration, and a power analysis. The review raised three issues:

### B.1 Covariance cleaning is not neutral
Ledoit-Wolf shrinks *from* the sample covariance $\mathbf S$ *toward* the single-index target $\mathbf F$. CS 1 already uses $\mathbf F$ at full strength ($\delta = 1$), so estimating $\hat\delta < 1$ moves the matrix back toward $\mathbf S$. That raises sector correlations, which CS 1 §3.3 links to higher leverage. Combined with the group's expectation of a small gain, the step is dropped. It goes to future work.

### B.2 The γ / full-investment trap
With the budget constraint $\mathbf 1^\top\mathbf w = 1$, the optimal weights are $\mathbf w^*(\gamma) = \mathbf w_{\text{mv}} + \mathbf z/\gamma$ (CS 1 §3.1). For an equilibrium prior $\boldsymbol\pi = \delta\boldsymbol\Sigma\mathbf w_{\text{mkt}}$ (with $\mathbf 1^\top\mathbf w_{\text{mkt}} = 1$):

$$\mathbf w^* = \frac{\delta}{\gamma}\,\mathbf w_{\text{mkt}} + \Big(1 - \frac{\delta}{\gamma}\Big)\,\mathbf w_{\text{mv}} .$$

*Derivation:* $\mathbf w^* = \boldsymbol\Sigma^{-1}(\boldsymbol\pi - \lambda\mathbf 1)/\gamma$ with $\lambda = (\mathbf 1^\top\boldsymbol\Sigma^{-1}\boldsymbol\pi - \gamma)/(\mathbf 1^\top\boldsymbol\Sigma^{-1}\mathbf 1) = (\delta - \gamma)/(\mathbf 1^\top\boldsymbol\Sigma^{-1}\mathbf 1)$.

With a realistic $\delta \approx 2$–$2.5$ and $\gamma = 10$, the no-view portfolio is only about 20–25% market and 75–80% minimum variance. Minimum variance was the Sharpe-0.09 portfolio. Any reasonably scaled $\boldsymbol\mu$ gets pulled toward minimum variance, which could hide the very improvement we're testing. **Setting $\gamma = \delta$ makes no-view BL equal $\mathbf w_{\text{mkt}}$ exactly.**

### B.3 A multi-factor prior can rebuild the baseline's problem
The 11 sectors differ only slightly in their SMB, HML and MOM loadings. To capture those premia, the optimizer has to build factor exposure out of sector long/short positions, and small differences in loadings mean large positions. That is the same error-amplifying mechanism, now driven by beta estimation error and not by mean error. In contrast, a **market-only** prior with the single-index $\boldsymbol\Sigma = \boldsymbol\beta\boldsymbol\beta^\top\sigma_m^2 + \mathbf D$ gives tangency weights

$$\boldsymbol\Sigma^{-1}\boldsymbol\beta\lambda_m \;\propto\; \mathbf D^{-1}\boldsymbol\beta ,$$

which are all positive: a long-only, diversified portfolio. *(This holds for the tangency or cash-allowed portfolio. Under the budget constraint it is again blended with $\mathbf w_{\text{mv}}$ unless $\gamma$ matches; see B.2.)* So the non-market factors enter as **BL views with explicit confidence**, where their influence can be controlled, rather than as the prior.

Also, "the factors explain returns" means they explain them **in the same period**. Betas are well estimated; the uncertainty lives in the premia $\boldsymbol\lambda$. Explaining returns well does not mean forecasting them well.

### B.4 A realistic target
Roughly match SPY and 1/N on Sharpe and Sortino, with a smaller drawdown and a demonstrably more trustworthy $\hat{\boldsymbol\mu}$. Consistently *beating* SPY with 11 sector ETFs and public factors is unlikely, and the prompt accepts an honest negative result.

---

# Part II — Revised plan

## 1. The problem

Mean-variance weights $\mathbf w^* \propto \hat{\boldsymbol\Sigma}^{-1}\hat{\boldsymbol\mu}$ are only as good as $\hat{\boldsymbol\mu}$, and CS 1 showed $\hat{\boldsymbol\mu}$ is mostly noise at realistic sample sizes.

**The bar the prompt sets:** show, **out of sample and against CS 1's plug-in sample-mean baseline (M0)**, that our approach gives a more trustworthy $\hat{\boldsymbol\mu}$ or a portfolio less damaged by $\boldsymbol\mu$ risk. An honest negative result is acceptable; a cherry-picked win is not.

**Question:** *Starting from a Black-Litterman equilibrium prior, how much do factor and momentum information improve $\hat{\boldsymbol\mu}$, how much of the damage from μ-estimation error does that remove compared with the sample mean, and with about 6 years of out-of-sample data, can we even tell?*

### Baseline numbers (CS 1 §5.2, as submitted)

| Metric | M0 (CS 1 MPT) | Equal weight | SPY |
|---|---|---|---|
| Annualized return | −5.1% | +15.2% | +17.3% |
| Annualized volatility | 23% | — | — |
| Sharpe ($r_f = 0$) | −0.11 | 1.04 | 1.04 |
| Sortino | *to compute* | *to compute* | *to compute* |
| Max drawdown | −58% | 19–25% | 19–25% |
| Turnover | 13.3×/yr | — | — |
| Costs paid | 6.9% of initial capital | — | — |

---

## 2. Data

Unchanged from `plan.md` §3, except that FF5's RMW and CMA are needed only if the view set uses them (§9, Q1).

| Source | Series | Role |
|---|---|---|
| Sector ETFs (yfinance, as in CS 1) | XLC, XLY, XLP, XLE, XLF, XLV, XLI, XLB, XLRE, XLK, XLU, SPY; 2018-06-20 onward | Investable universe; SPY also used to recover $\mathbf w_{\text{mkt}}$ |
| Ken French `F-F_Research_Data_Factors_daily` | Mkt-RF, SMB, HML, RF | Betas, premia, $\delta$, excess returns |
| Ken French `F-F_Momentum_Factor_daily` | MOM | Momentum factor |
| Ken French `F-F_Research_Data_5_Factors_2x3_daily` | RMW, CMA | Only if FF5 is used |

Kept from `plan.md`:
- No pre-2018 ETF history, because of the 2018 GICS reorganization.
- No extra tickers (DIA, QQQ, IWM) in the main analysis.
- Cached, committed French CSVs.
- **A pinned sample end date.**
- **Excess returns** $r_{i,t} - rf_t$ for all estimation, with the baseline reported both on CS 1's raw-return basis and on an excess-return basis.

---

## 3. Fixed components (the same for every method)

- **Covariance:** CS 1's single-index estimate $\hat{\boldsymbol\Sigma} = \hat{\boldsymbol\beta}\hat{\boldsymbol\beta}^\top\hat\sigma_m^2 + \hat{\mathbf D}$, refit on excess returns through $t$. No Ledoit-Wolf.
- **Optimizer:** $\max_{\mathbf w}\ \mathbf w^\top\boldsymbol\mu - \tfrac{\gamma}{2}\mathbf w^\top\hat{\boldsymbol\Sigma}\mathbf w$ s.t. $\mathbf 1^\top\mathbf w = 1$, in closed form. Robust MV (B5) is the only exception.
- **Backtester:** CS 1's `simulate()`, unchanged: $T_0 = 504$, weekly rebalancing, 10 bps costs, 50 bps/yr fee, and the same timing (estimate through $t$, trade at $t$'s close, earn $t+1$).
- **Risk aversion:**
  - $\delta$ is the implied market risk aversion, $\hat\delta = \hat\lambda_{\text{mkt}} / \hat\sigma^2_{\text{mkt}}$, from French Mkt-RF over the pre-registered long window (§9, Q2). Expected to be about 2–2.5.
  - **BL family (B0–B5): $\gamma = \delta$.**
  - **M0 is run twice:** at $\gamma = 10$ (reproducing CS 1) and at $\gamma = \delta$ (the like-for-like comparison).

---

## 4. Methods

**Notation:** $k = 11$ sectors, $n$ = days of history at $t$, $\bar{\mathbf r}$ = sample mean of excess returns, $\mathbf B$ = $k \times m$ factor betas, $\boldsymbol\lambda$ = factor premia, $\tau$ = BL prior scaling.

### 4.1 M0 — sample mean (required baseline)
CS 1's portfolio as submitted. Its μ is the sample mean (`plan.md` §2).

### 4.2 B0 — Black-Litterman equilibrium prior, no views (reference model)

**Step 1: recover market weights by SPY replication.** On a trailing window $W$ (pre-registered; §9, Q3) ending at $t$:

$$\hat{\mathbf w}_{\text{mkt},t} = \arg\min_{\mathbf w}\ \big\|\, \mathbf r_{\text{SPY}} - \mathbf R_{\text{sectors}}\,\mathbf w \,\big\|^2 \quad \text{s.t. } \mathbf w \ge 0,\ \mathbf 1^\top\mathbf w = 1 ,$$

solved with SLSQP or NNLS plus normalization.

**Step 2: the equilibrium prior.**

$$\boldsymbol\pi_t = \hat\delta\,\hat{\boldsymbol\Sigma}_t\,\hat{\mathbf w}_{\text{mkt},t} .$$

**Unit checks:**
- The replication $R^2$ should be ≈ 0.99 or higher.
- The weights should sum to 1, and their composition should roughly match published S&P sector weights (e.g., XLK as the largest).
- **With $\gamma = \delta$, the optimizer must return $\hat{\mathbf w}_{\text{mkt}}$ exactly.**
- B0's backtest should then track SPY closely. The differences are replication error and costs.

### 4.3 B1 — factor prior with α = 0 (factors as the prior)
$\boldsymbol\mu_{\text{prior}} = \hat{\mathbf B}\hat{\boldsymbol\lambda}$, with $\hat{\mathbf B}$ estimated on 2018+ ETF data through $t$ and $\hat{\boldsymbol\lambda}$ from French history through $t$. This is kept as its own row because the group wants to test factors with α = 0. B.3 explains why it may rebuild long/short bets. The weight path and gross exposure are reported to check this directly.

### 4.4 B2 — Bayes-Stein shrinkage toward the equilibrium prior
Jorion (1986), with the target $\boldsymbol\pi_t$ from B0:

$$\hat{\boldsymbol\mu}_{\text{BS}} = (1-\hat w)\,\bar{\mathbf r} + \hat w\,\boldsymbol\pi, \qquad \hat w = \frac{k+2}{(k+2) + n\,(\bar{\mathbf r}-\boldsymbol\pi)^\top\tilde{\mathbf S}^{-1}(\bar{\mathbf r}-\boldsymbol\pi)}, \qquad \tilde{\mathbf S} = \tfrac{n-1}{n-k-2}\mathbf S .$$

$\hat w_t$ is plotted over time to show how much the data believes the prior.

**Honesty note:** $\boldsymbol\pi$ is partly estimated from the same data, so the James-Stein dominance guarantee doesn't strictly hold.

### 4.5 B3 — BL with factor-premia views (factors as views)
The non-market factors (SMB, HML, MOM; plus RMW and CMA if FF5) enter as absolute views on each sector:

$$\mathbf P = \mathbf I_k, \qquad \mathbf q = \boldsymbol\pi + \hat{\mathbf B}_{-m}\hat{\boldsymbol\lambda}_{-m},$$

where $-m$ means "excluding the market factor," which the prior already covers.

**View confidence from estimation error, not tuning:**

$$\Omega_{ii} = \hat{\mathbf b}_{i}^\top\,\widehat{\text{Var}}(\hat{\boldsymbol\lambda}_{-m})\,\hat{\mathbf b}_{i} + \hat{\boldsymbol\lambda}_{-m}^\top\,\widehat{\text{Var}}(\hat{\mathbf b}_{i})\,\hat{\boldsymbol\lambda}_{-m} .$$

Here $\hat{\mathbf b}_i$ is row $i$ of $\hat{\mathbf B}_{-m}$. The first term is premium uncertainty and the second is beta uncertainty. The posterior is the standard BL formula:

$$\hat{\boldsymbol\mu}_{\text{BL}} = \big[(\tau\boldsymbol\Sigma)^{-1} + \mathbf P^\top\boldsymbol\Omega^{-1}\mathbf P\big]^{-1}\big[(\tau\boldsymbol\Sigma)^{-1}\boldsymbol\pi + \mathbf P^\top\boldsymbol\Omega^{-1}\mathbf q\big] .$$

**Unit check:** as $\boldsymbol\Omega \to \infty$, B3 reduces to B0.

### 4.6 B4 — B3 plus sector-momentum views (price-signal views)
Add sector momentum: the 12-1 month return computed from our own prices (Moskowitz & Grinblatt 1999). The view form (relative top-3 minus bottom-3, or absolute z-score tilts) and $\tau$ are pre-registered (§9, Q4). $\boldsymbol\Omega$ for these views is calibrated from the signal's own past forecast errors, using only forecasts made before $t$.

**Double-counting check:** the MOM factor (a B3 view) and sector momentum (a B4 view) overlap. B4 is run both with and without MOM among the B3 views.

**Ablation:** momentum views on top of B0 alone, to separate the contribution of the factor views from that of the momentum views.

### 4.7 B5 — robust MV (optimizer change)
Unchanged from `plan.md` §4.5:

$$\max_{\mathbf w}\ \mathbf w^\top\hat{\boldsymbol\mu} - \kappa\sqrt{\mathbf w^\top\boldsymbol\Omega_\mu\mathbf w} - \tfrac{\gamma}{2}\mathbf w^\top\hat{\boldsymbol\Sigma}\mathbf w \quad \text{s.t. } \mathbf 1^\top\mathbf w = 1 .$$

It is applied to whichever of B2–B4 does best **in simulation, not on real out-of-sample data**. $\boldsymbol\Omega_\mu$ must not be proportional to $\boldsymbol\Sigma$; otherwise B5 is just a larger $\gamma$ (Scherer 2002). We show that equivalence explicitly. The default for $\boldsymbol\Omega_\mu$ is the BL posterior covariance.

### 4.8 Reference points

| Reference | What it is |
|---|---|
| **Floor: minimum variance** | Ignores μ (CS 1 §6; Sharpe 0.09) |
| **Ceiling: oracle** | Realized out-of-sample mean, used in advance; deliberate look-ahead, labeled as such |
| **1/N** | No estimation (DeMiguel et al. 2009) |
| **SPY** | The market; B0 should nearly reproduce it |

**Headline score:** the fraction of the floor-to-ceiling gap each method closes, using the certainty-equivalent return $\text{CE} = \bar r_p - \tfrac{\gamma}{2}\hat\sigma_p^2$, annualized and net of costs:

$$G = \frac{\text{CE}_{\text{method}} - \text{CE}_{\text{floor}}}{\text{CE}_{\text{oracle}} - \text{CE}_{\text{floor}}} .$$

### 4.9 Method grid

| ID | $\hat{\boldsymbol\mu}$ | $\gamma$ | Optimizer | Isolates |
|---|---|---|---|---|
| M0 | Sample mean | 10 and $\delta$ | MV | Required baseline |
| **B0** | **BL, equilibrium prior, no views** | $\delta$ | MV | **Reference model** |
| B1 | Factor prior $\mathbf B\boldsymbol\lambda$, α = 0 | $\delta$ | MV | Factors as the prior |
| B2 | Bayes-Stein toward $\boldsymbol\pi$ | $\delta$ | MV | Shrinking the data toward equilibrium |
| B3 | BL + factor-premia views | $\delta$ | MV | Factors as views |
| B4 | BL + factor views + momentum views | $\delta$ | MV | The price signal |
| B5 | Best of B2–B4 (chosen in simulation) | $\delta$ | Robust MV | The optimizer |
| — | Floor, ceiling, 1/N, SPY | — | — | — |

All methods use the single-index $\hat{\boldsymbol\Sigma}$.

---

## 5. Evaluation design

### 5.1 Part A: simulation with known truth
Draw $n \in \{252, 504, 1260, 2520\}$ days from $N(\boldsymbol\mu^*, \boldsymbol\Sigma^*)$, about 1000 replications. Truths, revised for fairness:

| Truth | $\boldsymbol\mu^*$ | Favors |
|---|---|---|
| T1 | Equilibrium $\boldsymbol\pi$ | B0, B2 |
| T2 | Factor prior $\mathbf B\boldsymbol\lambda$ | B1, B3 |
| T3 | 2018+ sample means (real alphas) | M0; shrinkage must back off |
| T4 | $\tfrac12(\boldsymbol\pi + \bar{\mathbf r})$ | The realistic middle |

**Metrics:**
- Relative error $\|\hat{\boldsymbol\mu} - \boldsymbol\mu^*\| / \|\boldsymbol\mu^*\|$, comparable to CS 1 §2.1.
- CE loss of $\hat{\mathbf w}$ against the true optimum.
- The distribution of the Bayes-Stein weight $\hat w$.

**Centerpiece:** Broadie's (1993) true, estimated and actual frontiers.

Because the real-data Sharpe standard error is about 0.4, **the simulation is the main evidence and the backtest supports it.**

### 5.2 Part B: real-data walk-forward
- **Diagnostic (new, run first):** the baseline's realized beta to SPY, and a split of its return into a market part ($\hat\beta \cdot r_{\text{SPY}}$) and a spread/residual part. This tests Part I §A.4.
- **Forecast-level metrics:** out-of-sample $R^2$ against the sample mean (Campbell & Thompson 2008), cross-sectional rank IC with a t-stat, and Diebold-Mariano tests against M0 and B0.
- **Portfolio-level metrics:** annualized return, volatility, **Sharpe**, **Sortino**, max drawdown, turnover, costs paid, CE return, $G$, average and maximum gross exposure, and net beta.
  - Sortino = annualized mean excess return / annualized downside deviation, with downside deviation $\sqrt{\tfrac{1}{T}\sum_t \min(r_t - rf_t, 0)^2}$ (target = RF).
- **Significance:** Ledoit & Wolf (2008) Sharpe-difference test with a block bootstrap, against M0, B0 and 1/N. The same bootstrap is used for Sortino differences.
- **Power analysis:** state the smallest detectable Sharpe difference at 80% power before running anything.

### 5.3 Rules to keep ourselves honest
1. **Pre-register** $\delta$'s window, $W$, $\tau$, $\kappa$, the view forms, the factor set and the λ window before any real out-of-sample run. If anything changes after seeing results, report both versions.
2. **No look-ahead:** $\hat{\mathbf w}_{\text{mkt}}$, $\hat\delta$, betas, premia, momentum and every $\boldsymbol\Omega$ use data through $t$ only. The oracle is the single labeled exception.
3. **Report every method in the grid**, including failures.
4. **Same frictions for everyone.** If a method wins through lower turnover, say that this is the mechanism.

---

## 6. Notebook structure (`final-project/final_project.ipynb`)

| Section | Contents |
|---|---|
| 0. Diagnostic | Baseline realized beta and market/spread return split |
| 1. Data pipeline | ETF and French downloads, caching, alignment, pinned end date, excess returns |
| 2. Baseline reproduction | M0 at $\gamma = 10$ matching CS 1's tearsheet; excess-return version; M0 at $\gamma = \delta$; Sortino for M0, 1/N and SPY |
| 3. Reference model | SPY replication, $\hat\delta$, B0, and its unit checks (returns $\mathbf w_{\text{mkt}}$; tracks SPY) |
| 4. Estimators | B1–B5, each with a unit check (e.g., BL with $\boldsymbol\Omega\to\infty$ returns $\boldsymbol\pi$; robust with $\kappa = 0$ returns MV) |
| 5. Simulation study | T1–T4, error and CE-loss curves, Broadie frontiers |
| 6. Real-data walk-forward | Full grid, tearsheets, forecast metrics, $G$, $\hat w_t$ over time |
| 7. Inference | Power analysis, Sharpe/Sortino difference tests, Diebold-Mariano |
| 8. Robustness | $\gamma = 10$ vs. $\gamma = \delta$, $\kappa$ curve, factor-set swap, replication-window $W$ |
| 9. Verdict | What worked and why; recommendation to CS 1's portfolio manager |

**Future work (out of scope):** Ledoit-Wolf $\boldsymbol\Sigma$, gross exposure caps, IWM rerun.

---

## 7. Possible split of work

| Workstream | Scope | Depends on |
|---|---|---|
| A. Data, baseline, diagnostic | Notebook sections 0–2 | — |
| B. Reference model | Section 3: SPY replication, $\hat\delta$, B0 | A |
| C. Estimators | Section 4: B1–B5 | B |
| D. Simulation | Section 5 | C |
| E. Backtest and inference | Sections 6–7 | A, C |
| F. Report and presentation | Sections 8–9, write-up, slides | All |

---

## 8. Risks

| Risk | Mitigation |
|---|---|
| B0 just reproduces SPY, so "improvements" are measured against a strong benchmark | That is intended: it is the honest bar. Report gains against M0 and against B0 separately |
| SPY replication is noisy or unstable over short windows | Pre-register $W$; check $R^2$ and the weights' stability; robustness over $W$ |
| $\hat\delta$ depends on the estimation window | Pre-register the window; report sensitivity |
| B1 rebuilds leveraged long/short bets | Expected (Part I, §B.3); reported via gross exposure. It motivates B3 |
| Nothing beats B0, 1/N or SPY | Acceptable per the prompt; the simulation and power analysis explain why |
| Too little history to calibrate the momentum $\boldsymbol\Omega$ | Conservative (large) $\boldsymbol\Omega$ until forecasts accumulate; state this |
| Robust MV collapses to a $\gamma$ change | Handled by the choice of $\boldsymbol\Omega_\mu$; shown explicitly |
| Scope creep | Grid fixed in §4.9 |

---

## 9. Open questions for the group

1. **View factor set:** Carhart (SMB, HML, MOM) or FF5 + MOM (adds RMW and CMA, from 1963)? *Leaning: Carhart for the main run, FF5 + MOM as robustness.*
2. **Long window for $\hat\delta$ and $\hat{\boldsymbol\lambda}$:** 1926+ or 1963+? *Leaning: 1963+, so every factor shares one window.*
3. **SPY replication window $W$:** 252 days or the full expanding window? *Leaning: 252 days, since sector weights drift over time.*
4. **Momentum views:** relative or absolute; $\tau = 1/n$ or a fixed 0.05?
5. **Robust MV:** confirm the BL posterior covariance for $\boldsymbol\Omega_\mu$; choose $\kappa$.
6. **Constraint:** keep full investment with $\gamma = \delta$ (recommended), or drop it and allow cash at $\gamma = 10$? Sharpe is unchanged by scaling, so the cash version keeps the market's Sharpe at lower risk, but it changes the comparison with CS 1.
7. **Sample end date:** pin to the French data's last date at download time?
8. **Rebalancing:** keep weekly for comparability? *Leaning: yes.*
9. **Who takes which workstream**, and internal deadlines.

---

## 10. References

As in `plan.md` §10, plus:
- Michaud, R. (1989). The Markowitz optimization enigma: is "optimized" optimal? *Financial Analysts Journal*. (Error maximization; Part I.)
- Sortino, F. & Price, L. (1994). Performance measurement in a downside risk framework. *Journal of Investing*.
- Idzorek, T. (2005). A step-by-step guide to the Black-Litterman model. (Practical calibration of $\tau$ and $\boldsymbol\Omega$.)
