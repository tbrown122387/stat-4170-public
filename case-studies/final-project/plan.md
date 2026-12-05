# Final Project Plan — CS 1: Making $\hat{\boldsymbol\mu}$ Trustworthy

**Status:** draft for group review. No code has been written yet. Please comment on anything in §9 (Open Questions) before we start building.

---

## 1. The problem we're taking on

The final-project prompt's CS 1 problem: mean-variance weights $\mathbf{w}^* \propto \hat{\boldsymbol\Sigma}^{-1}\hat{\boldsymbol\mu}$ are only as good as $\hat{\boldsymbol\mu}$. CS 1 Section 2 showed $\hat{\boldsymbol\mu}$ is estimated so badly at realistic sample sizes that the "optimal" portfolio is mostly noise. Its relative error was still above 1 at $n = 504$ days and 0.45 at $n = 2520$. $\hat{\boldsymbol\Sigma}$ is comparatively well-behaved.

**The bar the prompt sets:** the project only counts if we show, **out of sample and against CS 1's plug-in sample-mean baseline**, that our approach gives a more trustworthy $\hat{\boldsymbol\mu}$ or a portfolio less damaged by $\boldsymbol\mu$ risk. An honest "it didn't work, and here's why" is explicitly acceptable. A cherry-picked win is not.

**Our one-sentence question:** *How much of the damage from $\boldsymbol\mu$-estimation error can structured estimation (factor priors, shrinkage, Bayesian views, robust optimization) remove, and with ~6 years of out-of-sample data, can we even tell?*

---

## 2. The observation the whole plan rests on

**CS 1's "CAPM $\hat{\boldsymbol\mu}$" is exactly the sample mean.** OLS with an intercept always fits through the averages, so

$$\hat\mu_i^{\text{CAPM}} = \hat\alpha_i + \hat\beta_i\,\bar r_{\text{SPY}} = \bar r_i .$$

CS 1 Section 2.2 confirmed this numerically (differences ≈ $10^{-14}$). Regressing on SPY changed only $\hat{\boldsymbol\Sigma}$ (it became the single-index $\boldsymbol\beta\boldsymbol\beta^\top\sigma_m^2 + \mathbf D$). It never touched $\hat{\boldsymbol\mu}$.

Consequences:

1. **CS 1's portfolio *is* the prompt's "plug-in sample-mean baseline."** We reuse it as-is.
2. **Swapping SPY for more factors, with intercepts kept, changes nothing about $\hat{\boldsymbol\mu}$.** It would just be the sample mean again. A factor model only helps $\boldsymbol\mu$ in two ways:
   - **(a) As a prior.** Set (or shrink) the alphas to zero, so $\mu_i = \boldsymbol\beta_i^\top\boldsymbol\lambda$. Instead of 11 noisy means we estimate a few factor premia $\boldsymbol\lambda$, from a much longer history, times betas, which are well estimated.
   - **(b) As predictors.** A signal known at $t$ (e.g. sector momentum) forecasts returns at $t+1$.

   The plan uses both: (a) is the prior and (b) supplies the views.

### Baseline numbers to beat (CS 1 Section 5.2, as submitted)

Walk-forward, expanding window, burn-in $T_0 = 504$ days, weekly rebalancing, $\gamma = 10$, fully invested ($\mathbf 1^\top\mathbf w = 1$), 10 bps per dollar traded, 50 bps/yr fee. Out-of-sample period is about 6.2 years.

| Metric | CS 1 MPT (baseline) | Equal weight | SPY |
|---|---|---|---|
| Annualized return | −5.1% | +15.2% | +17.3% |
| Annualized volatility | 23% | — | — |
| Sharpe ($r_f = 0$) | −0.11 | 1.04 | 1.04 |
| Max drawdown | −58% | 19–25% | 19–25% |
| Turnover | 13.3×/yr | — | — |
| Costs paid | 6.9% of initial capital | — | — |

The first notebook step reproduces these numbers exactly before changing anything (§6.2).

---

## 3. Data

### 3.1 What we use

| Source | Series | Window | Role |
|---|---|---|---|
| **Sector ETFs** (yfinance, adjusted close → daily simple returns, same as CS 1) | XLC, XLY, XLP, XLE, XLF, XLV, XLI, XLB, XLRE, XLK, XLU, plus SPY | 2018-06-20 onward (XLC's first full day) | The investable universe. Unchanged from CS 1 |
| **Ken French Data Library**: `F-F_Research_Data_Factors_daily` | Mkt-RF, SMB, HML, RF | 1926-07 onward | Factor returns (betas, premia); RF for excess returns |
| **Ken French**: `F-F_Momentum_Factor_daily` | MOM | 1926-11 onward | Momentum factor |
| **Ken French**: `F-F_Research_Data_5_Factors_2x3_daily` | adds RMW, CMA | 1963-07 onward | Only if we choose FF5 (§9, Q1) |

**What the French data is:** factor returns built by Kenneth French (Dartmouth) from CRSP, the database of every NYSE/AMEX/NASDAQ stock including delisted and bankrupt ones, so there is no survivorship bias. Each factor is the return on a long-short paper portfolio, rebuilt annually:
- Mkt is the value-weighted US market.
- SMB is small minus big.
- HML is cheap (high book-to-market) minus expensive.
- MOM is past-12-month winners minus losers.
- RF is the 1-month T-bill rate.

The values are in percent (we divide by 100), dated YYYYMMDD, on the same US trading calendar as the ETFs. They are total returns, which matches adjusted-close ETF returns.

**How it lines up with the ETFs:** the factors are *explanatory variables*, the same role SPY played in CS 1, not assets. We join on date, then:
- **Betas** come only from the 2018+ overlap: regress each sector's excess return on the factors.
- **Premia $\boldsymbol\lambda$** come from the factors' own long history and need no ETF data.

### 3.2 What we deliberately leave out, and why

- **Longer ETF history (the 9 original sectors go back to Dec 1998).** Not used. In 2018 the index's sector definitions (GICS) were reorganized, moving Google, Meta and Netflix out of XLK/XLY into the new XLC. Pre-2018 XLK and XLY are effectively different assets. XLRE (2015) and XLC (2018) would also leave an unbalanced panel. The French data gives us long history where it's actually needed (the premia) without this problem.
- **Dow (DIA), Nasdaq-100 (QQQ/NQ), Russell 2000 (IWM) as extra assets.** Not used in the main analysis, for three reasons:
  1. DIA and QQQ overlap heavily with the S&P sectors (all 30 Dow stocks are in the S&P 500; QQQ is dominated by the XLK/XLC/XLY mega-caps). Near-duplicate assets make $\hat{\boldsymbol\Sigma}$ near-singular, which is CS 1 §2.4's instability problem.
  2. Changing the universe breaks the like-for-like comparison with CS 1's baseline.
  3. The prompt explicitly lists "more tickers" as embellishment that doesn't count.

  Small-cap / whole-market exposure enters through the French Mkt and SMB factors instead. *Possible footnote:* a robustness rerun with IWM added (§9, Q8).

### 3.3 Pipeline and caching (same standard as CS 1–4)

- ETF returns are cached to `final-project/data/sector_etf_returns.csv`, using CS 1's loader logic, copied into the new notebook so it's self-contained.
- French files are downloaded programmatically from French's site (zipped CSVs, read with pandas; no new packages needed) and cached to `final-project/data/`. **The cached CSVs are committed** so everyone runs on an identical snapshot (French revises the files with each update) and the notebook runs offline.
- **We pin the sample end date.** French data lags by about 1–2 months, and CS 1's loader auto-extends to the latest trading day. We fix one end date for the whole project: the last date both sources cover as of the download. This keeps every number reproducible (§9, Q6).
- **Excess returns:** CS 1 used $r_f = 0$. We switch to excess returns $r_{i,t} - rf_t$ for all estimation, and to Sharpe ratios net of RF. To keep the comparison clean, the baseline is reported both ways: CS 1's raw-return version, to match the table above, and the excess-return version, which is the one all new methods are compared against.

---

## 4. Methods

**Notation:** $k = 11$ sectors, $n$ = days of history at decision time $t$, $\mathbf S$ = sample covariance, $\bar{\mathbf r}$ = sample mean of excess returns, $\mathbf B$ = $k \times m$ matrix of factor betas, $\boldsymbol\lambda$ = $m$-vector of factor premia.

**Optimizer:** the same as CS 1 unless stated otherwise: $\max_{\mathbf w}\ \mathbf w^\top\boldsymbol\mu - \tfrac{\gamma}{2}\mathbf w^\top\boldsymbol\Sigma\mathbf w$ s.t. $\mathbf 1^\top\mathbf w = 1$, closed form, $\gamma = 10$. **Only the inputs change.** Every method plugs a different $(\hat{\boldsymbol\mu}, \hat{\boldsymbol\Sigma})$ into the same optimizer and the same backtester.

### 4.1 Covariance: Ledoit-Wolf shrinkage (supporting piece)

CS 1's single-index $\hat{\boldsymbol\Sigma}$ is already the structured target of Ledoit & Wolf (2003), applied at full strength. We estimate the shrinkage intensity instead of assuming it:

$$\hat{\boldsymbol\Sigma}_{\text{LW}} = \hat\delta\,\mathbf F + (1-\hat\delta)\,\mathbf S, \qquad \mathbf F = \hat{\boldsymbol\beta}\hat{\boldsymbol\beta}^\top\hat\sigma_m^2 + \hat{\mathbf D},$$

with $\hat\delta$ from the paper's closed-form estimator, hand-coded (about 25 lines; quant-ts has no scikit-learn). A multifactor version $\mathbf F = \mathbf B\hat{\boldsymbol\Omega}_f\mathbf B^\top + \hat{\mathbf D}$ is a natural variant.

**Expectation:** a small effect, since the prompt itself says $\boldsymbol\Sigma$ isn't the bottleneck. We measure it in isolation (hold $\hat{\boldsymbol\mu}$ fixed, change only $\hat{\boldsymbol\Sigma}$) so it doesn't get credit for the $\boldsymbol\mu$ work.

### 4.2 $\boldsymbol\mu$, step 1: the factor-implied prior

$$\boldsymbol\mu_{\text{prior}} = \hat{\mathbf B}\,\hat{\boldsymbol\lambda}\quad(\text{alphas set to } 0).$$

- $\hat{\mathbf B}$ is regressed on 2018+ ETF data through date $t$.
- $\hat{\boldsymbol\lambda}$ is the average factor return over French's history through date $t$ (1926+ or 1963+; §9, Q2).

**Factor set:** Carhart 4-factor (Mkt, SMB, HML, MOM) or FF5 + MOM (§9, Q1).

**No look-ahead:** at every rebalance, both $\hat{\mathbf B}$ and $\hat{\boldsymbol\lambda}$ use only data through $t$.

**Why this should help:** the sector spread in $\mu_i$ now comes from betas, which are estimated about as precisely as $\boldsymbol\Sigma$, times premia estimated over ~60–100 years, instead of 8 years.

**Why it might not:** if sectors have real alphas, the prior is biased. The shrinkage step below lets the data push back.

### 4.3 $\boldsymbol\mu$, step 2: Bayes-Stein shrinkage toward the prior (headline estimator)

Jorion (1986), with the target generalized from his grand-mean target to our factor prior:

$$\hat{\boldsymbol\mu}_{\text{BS}} = (1-\hat w)\,\bar{\mathbf r} + \hat w\,\boldsymbol\mu_{\text{prior}}, \qquad \hat w = \frac{k+2}{(k+2) + n\,(\bar{\mathbf r}-\boldsymbol\mu_{\text{prior}})^\top\tilde{\mathbf S}^{-1}(\bar{\mathbf r}-\boldsymbol\mu_{\text{prior}})}, \qquad \tilde{\mathbf S} = \tfrac{n-1}{n-k-2}\mathbf S.$$

The shrinkage weight $\hat w$ is estimated from the data, not tuned. We plot $\hat w_t$ over time, which tells us how much the data believes the prior.

**Honesty note:** James-Stein's "always dominates the sample mean" guarantee assumes a target fixed in advance. Our target is partly estimated from the same data (the betas), so the guarantee doesn't strictly hold. That is one reason the empirical test matters. Jorion's original grand-mean target is also run as a comparison.

### 4.4 $\boldsymbol\mu$, step 3: Black-Litterman with momentum views (the "new factors from price data" piece)

This puts the prior and a price-based signal into one Bayesian model:

$$\hat{\boldsymbol\mu}_{\text{BL}} = \big[(\tau\boldsymbol\Sigma)^{-1} + \mathbf P^\top\boldsymbol\Omega^{-1}\mathbf P\big]^{-1}\big[(\tau\boldsymbol\Sigma)^{-1}\boldsymbol\pi + \mathbf P^\top\boldsymbol\Omega^{-1}\mathbf q\big].$$

- **Prior $\boldsymbol\pi$:** the factor prior from §4.2. Classic BL uses market-cap equilibrium $\gamma\boldsymbol\Sigma\mathbf w_{\text{mkt}}$, but historical sector cap weights aren't freely available, and the factor prior is better grounded anyway.
- **Views $(\mathbf P, \mathbf q)$:** from **sector momentum**, the 12-1 month return (past 12 months, skipping the most recent month), computed from our own price series. Sector-level momentum is documented by Moskowitz & Grinblatt (1999). Two candidate view forms:
  - **Relative:** top-3 sectors outperform bottom-3 by $q$.
  - **Absolute:** each sector's view is $\pi_i + c \cdot z_i$, where $z_i$ is its momentum z-score.

  We pick one before seeing out-of-sample results (§9, Q4).
- **View confidence $\boldsymbol\Omega$:** calibrated from the signal's *own past* forecast accuracy (its expanding-window forecast-error variance or rank IC), using only forecasts made before $t$. A weak signal gets a large $\boldsymbol\Omega$, and BL automatically leans on the prior.
- **$\tau$:** fixed ex ante; common choices are $1/n$ or 0.025–0.05 (§9, Q4).

**Not to be confused:** the MOM *factor* in the prior is stock-level momentum used as a risk exposure. The momentum *signal* here is a sector-level, time-varying forecast. They are different objects.

**Ablation:** we also run the momentum signal alone (no prior), to separate "the prior helped" from "the signal helped."

### 4.5 Representing uncertainty in the optimizer: robust mean-variance

This is what the prompt means by "robust or Bayesian estimation that explicitly represents estimation uncertainty instead of plugging in a point estimate." With an ellipsoidal uncertainty set $\{\boldsymbol\mu : (\boldsymbol\mu-\hat{\boldsymbol\mu})^\top\boldsymbol\Omega_\mu^{-1}(\boldsymbol\mu-\hat{\boldsymbol\mu}) \le \kappa^2\}$, the worst-case problem is

$$\max_{\mathbf w}\ \mathbf w^\top\hat{\boldsymbol\mu} - \kappa\sqrt{\mathbf w^\top\boldsymbol\Omega_\mu\mathbf w} - \tfrac{\gamma}{2}\mathbf w^\top\hat{\boldsymbol\Sigma}\mathbf w \quad \text{s.t. } \mathbf 1^\top\mathbf w = 1,$$

which can be solved with scipy (SLSQP, as in CS 1 §3.5). Setting $\kappa = 0$ recovers the baseline.

**A trap we must avoid:** if $\boldsymbol\Omega_\mu = \hat{\boldsymbol\Sigma}/n$, the textbook choice, the robust portfolio is just a mean-variance portfolio with a larger effective $\gamma$ (Scherer 2002). Robust optimization would then be a disguised change of risk aversion, not a new idea. To be genuinely different, $\boldsymbol\Omega_\mu$ must not be proportional to $\boldsymbol\Sigma$. Candidates:
- the BL posterior covariance (which views make non-proportional);
- a bootstrap covariance of $\hat{\boldsymbol\mu}$, extending CS 1 §2.3;
- the diagonal of $\hat{\boldsymbol\Sigma}/n$.

We will show the $\boldsymbol\Omega_\mu \propto \boldsymbol\Sigma$ equivalence explicitly. It is a good presentation point in itself. $\kappa$ gets a fixed value chosen ex ante, plus a sensitivity curve.

### 4.6 Reference points: floor and ceiling

| Reference | What it is | Why |
|---|---|---|
| **Floor: minimum variance** | Ignores $\boldsymbol\mu$ entirely (CS 1 Section 6) | The zero-information μ estimator |
| **Ceiling: oracle** | Simulation: true $\boldsymbol\mu^*$. Real data: the realized mean over the whole out-of-sample period, used in advance (look-ahead on purpose) | What a perfect $\boldsymbol\mu$ would buy |
| **Equal weight (1/N)** | No estimation at all | DeMiguel, Garlappi & Uppal (2009): MV rarely beats it out of sample |
| **SPY** | Buy the market | CS 1's benchmark |

**Headline score:** each estimator's *fraction of the floor-to-ceiling gap closed*,

$$G = \frac{\text{CE}_{\text{method}} - \text{CE}_{\text{floor}}}{\text{CE}_{\text{oracle}} - \text{CE}_{\text{floor}}},$$

where CE is the certainty-equivalent return $\bar r_p - \tfrac{\gamma}{2}\hat\sigma_p^2$ (annualized, net of costs). $G < 0$ means the μ estimate is worse than ignoring μ altogether. The baseline will probably score there.

### 4.7 Full method grid

| ID | $\hat{\boldsymbol\mu}$ | $\hat{\boldsymbol\Sigma}$ | Optimizer |
|---|---|---|---|
| M0 | Sample mean (CS 1 baseline) | Single-index (CS 1) | MV |
| M1 | Sample mean | Ledoit-Wolf | MV |
| M2 | Factor prior | Ledoit-Wolf | MV |
| M3 | Bayes-Stein → grand mean (Jorion original) | Ledoit-Wolf | MV |
| M4 | **Bayes-Stein → factor prior** | Ledoit-Wolf | MV |
| M5 | Momentum signal only | Ledoit-Wolf | MV |
| M6 | **Black-Litterman** (factor prior + momentum views) | Ledoit-Wolf | MV |
| M7 | Best of M4/M6, chosen in **simulation**, not on real OOS | Ledoit-Wolf | **Robust MV** |
| — | Floor, ceiling, 1/N, SPY | — | — |

Comparing M0 with M1 isolates $\boldsymbol\Sigma$. M1 through M6 isolate $\boldsymbol\mu$. M7 isolates the optimizer.

---

## 5. Evaluation design

Two complementary tests. Real returns are too noisy to rank estimators on their own (the Sharpe standard error over ~6 years is about 0.4), so we also test where the truth is known.

### 5.1 Part A: simulation with known truth (extends CS 1 §2.1)

Draw $n$ days from $N(\boldsymbol\mu^*, \boldsymbol\Sigma^*)$, apply every estimator, and measure against the truth. $n \in \{252, 504, 1260, 2520\}$, with about 1000 replications.

**Fairness is the key design choice.** If $\boldsymbol\mu^*$ is the factor prior, the prior wins by construction. So we run three truths:

| Truth | $\boldsymbol\mu^*$ | Tests |
|---|---|---|
| T1: prior is right | $\mathbf B\boldsymbol\lambda$ exactly | Best case for M2/M4/M6 |
| T2: prior is wrong | 2018+ sample means (real alphas) | Worst case, where shrinkage must back off |
| T3: in between | $\mathbf B\boldsymbol\lambda + 0.5\,\hat{\boldsymbol\alpha}$ | The realistic middle |

$\boldsymbol\Sigma^*$ is the full-sample covariance. An optional fat-tail variant uses a multivariate-t or bootstrapped residuals instead of the normal.

**Metrics:**
- Relative error $\|\hat{\boldsymbol\mu}-\boldsymbol\mu^*\|/\|\boldsymbol\mu^*\|$ (directly comparable to CS 1 §2.1).
- Certainty-equivalent loss of $\hat{\mathbf w}$ versus the true optimum $\mathbf w^*$, evaluated with $(\boldsymbol\mu^*, \boldsymbol\Sigma^*)$.
- The distribution of Bayes-Stein's $\hat w$ (does it correctly shrink more under T1 than T2?).

**Centerpiece figure: Broadie's (1993) three frontiers.** For each estimator:
- the **true** frontier, from $(\boldsymbol\mu^*, \boldsymbol\Sigma^*)$;
- the **estimated** frontier: what the optimizer thinks it can achieve with $(\hat{\boldsymbol\mu}, \hat{\boldsymbol\Sigma})$, which always sits *above* the truth because noise looks like opportunity;
- the **actual** frontier: the true risk and return of the portfolios the estimated frontier picks, which always sits *below* the truth.

The gap between estimated and actual is $\boldsymbol\mu$ risk in one picture. A better estimator should pull the two together and lift "actual" toward "true." Note that our optimal portfolio is on its *estimated* frontier by construction, so the interesting question is how far its *actual* point falls below.

### 5.2 Part B: real-data walk-forward

- **Engine:** CS 1's `simulate()`, unchanged: same $T_0 = 504$, weekly rebalancing, $\gamma = 10$, 10 bps costs, 50 bps/yr fee, same timing convention (estimate through $t$, trade at $t$'s close, earn $t+1$). Only the target-weight function changes per method.
- **Forecast-level metrics** (is $\hat{\boldsymbol\mu}$ itself better?):
  - Out-of-sample $R^2$ against the sample-mean forecast (Campbell & Thompson 2008 style), at the holding-period horizon.
  - Cross-sectional rank IC: Spearman correlation between $\hat{\boldsymbol\mu}_t$ and next-period realized returns across the 11 sectors, averaged over dates, with a t-stat.
  - Diebold-Mariano test on squared forecast-error differences against the baseline.
- **Portfolio-level metrics:** CS 1's six tearsheet rows (annualized return, volatility, Sharpe, max drawdown, turnover, costs), plus CE return and gap-closed $G$.
- **Significance:** the Ledoit & Wolf (2008) Sharpe-difference test with a block bootstrap (Ledoit-Wolf use a circular block bootstrap; the stationary bootstrap of Politis & Romano 1994 is the alternative) for each method against M0 and against 1/N. Strategies that share most of their inputs are highly correlated, which makes *differences* between them more detectable than standalone Sharpes. That's worth showing.
- **Power analysis:** state up front the smallest Sharpe difference we could detect at 80% power with our sample length and the observed correlation between strategies. A non-significant result then has a clear meaning.
- **Real-data frontier:** estimated frontier on CS 1's 60% training window against the realized out-of-sample mean and volatility of those same fixed portfolios on the 40% test window, with bootstrap bands.

### 5.3 Rules to keep ourselves honest

1. **Pre-register hyperparameters.** $\tau$, $\kappa$, the view form, the factor set and the λ window are fixed in this document or in simulation, *before* any real out-of-sample run. If we change one after seeing results, we report both versions and say so.
2. **No look-ahead anywhere:** betas, premia, momentum, view confidence and shrinkage weights use data through $t$ only. The oracle is the single intentional exception, and it is labeled as such.
3. **Report every method in the grid,** not just the winner.
4. **Same frictions for everyone:** costs are charged on turnover. A method that "wins" through lower turnover gets credit for that, but we say that's the mechanism.

---

## 6. Proposed notebook structure (`final-project/final_project.ipynb`)

| Section | Contents |
|---|---|
| 1. Data pipeline | ETF and French downloads, caching, date alignment, pinned end date, excess returns |
| 2. Baseline reproduction | Re-run CS 1's walk-forward and match its tearsheet; then the excess-return version of the same baseline |
| 3. Estimators | Ledoit-Wolf, factor prior, Bayes-Stein, momentum signal, Black-Litterman, robust MV, with a small unit check each (e.g. LW with $\delta=1$ reproduces CS 1's Σ; BL with no views returns the prior; robust with $\kappa=0$ returns MV) |
| 4. Simulation study | Truths T1–T3, error and CE-loss curves over $n$, Broadie frontiers |
| 5. Real-data walk-forward | Full grid, tearsheets, forecast metrics, gap-closed $G$, $\hat w_t$ over time |
| 6. Inference | Power analysis, Sharpe-difference tests, Diebold-Mariano |
| 7. Robustness | $\gamma$ sensitivity, $\kappa$ curve, factor-set swap, optional IWM rerun |
| 8. Verdict and recommendation | What worked, what didn't, why; closing paragraph addressed to CS 1's **portfolio manager** (per the prompt, the stakeholder whose scenario CS 1 was written for) |

Prose lives in markdown cells; code cells print labeled numbers only.

**Other deliverables:** the written report and the live presentation. Likely presentation figures: the "μ = sample mean" identity, the Broadie frontiers, the gap-closed bar chart with confidence intervals, and the $\hat w_t$ / BL-confidence time series.

---

## 7. Possible split of work

| Workstream | Scope | Depends on |
|---|---|---|
| A. Data and baseline | §6 sections 1–2: pipeline, caching, French alignment, reproduce CS 1 | — |
| B. Estimators | Section 3: LW, factor prior, Bayes-Stein, BL, robust MV, plus unit checks | A (data format only) |
| C. Simulation | Section 4: truths, error metrics, Broadie frontiers | B |
| D. Backtest and inference | Sections 5–6: grid runs, forecast metrics, bootstrap tests, power analysis | A, B |
| E. Report and presentation | Sections 7–8, write-up, slides | All |

B can start on synthetic data while A finishes. C and D can run in parallel.

---

## 8. Risks and what we'll do about them

| Risk | Mitigation |
|---|---|
| Nothing beats 1/N | Acceptable outcome per the prompt. The power analysis and simulation explain *why* (too little data to tell, or the prior is wrong), which is the substantive answer |
| Too little history to calibrate BL's $\boldsymbol\Omega$ (momentum needs 12 months, then forecasts need to accumulate) | Burn-in $T_0 = 504$ gives about 1 year of past forecasts at the first trade; use a conservative (large) $\boldsymbol\Omega$ until enough accumulate; state this |
| Robust MV collapses to a $\gamma$ change | Handled by design (§4.5); we show it explicitly |
| French data lag or revisions change numbers | Pinned end date plus committed cache (§3.3) |
| Scope creep before the presentation | Grid is fixed in §4.7. Anything else goes in "future work" |

---

## 9. Open questions for the group

1. **Factor set:** Carhart 4 (Mkt, SMB, HML, MOM; history from 1926) or FF5 + MOM (adds profitability and investment, but only from 1963)? *Leaning: Carhart 4 for the longest premia history, FF5 + MOM as a robustness check.*
2. **Premia window for $\hat{\boldsymbol\lambda}$:** full 1926+ or 1963+? The 1926+ window is longer and less noisy but includes very different markets. *Leaning: 1963+, so every factor shares one window.*
3. **Real-data oracle:** is "realized mean over the full out-of-sample period, known in advance" the right ceiling? (A per-period oracle that knows next week's returns would be absurdly high and uninformative.)
4. **BL details:** relative (top-3 minus bottom-3) or absolute views? $\tau = 1/n$ or a fixed 0.05?
5. **Robust MV uncertainty set:** BL posterior covariance, bootstrap covariance, or diagonal? And $\kappa$: a $\chi^2_k$ quantile (very conservative) or a smaller fixed value?
6. **Sample end date:** pin to the French data's last date at download time? (CS 1's own cached data ended 2026-09-02.)
7. **Rebalancing:** keep CS 1's weekly so the comparison stays clean? *Leaning: yes; frequency is not what this project is about.*
8. **IWM robustness rerun:** include as a footnote, or skip?
9. **Who takes which workstream** (§7), and internal deadlines working back from the presentation date.

---

## 10. References

- Black, F. & Litterman, R. (1992). Global portfolio optimization. *Financial Analysts Journal*.
- Broadie, M. (1993). Computing efficient frontiers using estimated parameters. *Annals of Operations Research*.
- Campbell, J. & Thompson, S. (2008). Predicting excess stock returns out of sample. *Review of Financial Studies*.
- Carhart, M. (1997). On persistence in mutual fund performance. *Journal of Finance*.
- DeMiguel, V., Garlappi, L. & Uppal, R. (2009). Optimal versus naive diversification: how inefficient is the 1/N portfolio strategy? *Review of Financial Studies*.
- Diebold, F. & Mariano, R. (1995). Comparing predictive accuracy. *Journal of Business & Economic Statistics*.
- Fama, E. & French, K. (1993; 2015). Three-factor and five-factor asset pricing models. *Journal of Financial Economics*.
- Goldfarb, D. & Iyengar, G. (2003). Robust portfolio selection problems. *Mathematics of Operations Research*.
- He, G. & Litterman, R. (1999). The intuition behind Black-Litterman model portfolios. Goldman Sachs working paper.
- Jorion, P. (1986). Bayes-Stein estimation for portfolio analysis. *Journal of Financial and Quantitative Analysis*.
- Ledoit, O. & Wolf, M. (2003). Improved estimation of the covariance matrix of stock returns with an application to portfolio selection. *Journal of Empirical Finance*.
- Ledoit, O. & Wolf, M. (2008). Robust performance hypothesis testing with the Sharpe ratio. *Journal of Empirical Finance*.
- Michaud, R. (1989). The Markowitz optimization enigma: is "optimized" optimal? *Financial Analysts Journal*.
- Moskowitz, T. & Grinblatt, M. (1999). Do industries explain momentum? *Journal of Finance*.
- Politis, D. & Romano, J. (1994). The stationary bootstrap. *Journal of the American Statistical Association*.
- Scherer, B. (2002). Can robust portfolio optimisation help to build better portfolios? *Journal of Asset Management*.
- French, K. Data Library: `mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html`
