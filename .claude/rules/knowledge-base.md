---
paths:
  - "paper/**"
  - "talks/**"
  - "scripts/**"
  - "Figures/**"
  - "explorations/**"
---

# Project Knowledge Base — Calibrating the Calibration Factors

**Every paper section, simulation script, and talk slide must be consistent with this file.** When a claim, symbol, or assumption conflicts with what's here, update either the file or the artifact — never leave them out of sync.

This is **not** a pedagogical introduction. It is a reference. Entries are terse by design. For intuition, see the PIE paper (`background_materials/main2026-04-01.tex`) and the Meta–Kellogg proposal (`background_materials/Meta-Kellogg Proposal_ Calibrating the Calibration Factors.md`).

---

## 1. Research Questions Registry

From the proposal, with working labels. These will be refined by `/interview-me` in the next session. Until then, the labels below are authoritative.

| ID | Question | Working label |
|----|----------|---------------|
| RQ1 | How consistently do calibration factors perform relative to raw last-click metrics? | **Consistency** |
| RQ2 | Under what conditions can a calibration factor be transported across campaigns and over time? What are the guardrails? | **Transportability** |
| RQ3 | When should an advertiser run a first (or additional) RCT to refine `a`? | **RCT timing / VoI** |
| RQ4 | How does access to platform-supplied vertical-level priors change the above? | **Prior informativeness** |

Working hypothesis (subject to revision in ideation):

- An advertiser with one RCT does **better than raw LC** only when the true calibration factor `a` is stable and LC is a noisy proxy (RQ1).
- Transportability fails when the campaigns differ on unobservables that jointly drive `a` and LC (RQ2).
- The value of running another RCT is highest when (i) posterior over `a` is diffuse, (ii) stakes per decision are high, (iii) LC is a weak signal (RQ3).
- Platform-supplied vertical priors dominate when the advertiser has zero or one own-RCTs (RQ4).

---

## 2. Notation — Inherited from PIE

**Rule: use PIE's exact symbols for any concept PIE defines.** Section references point to `background_materials/main2026-04-01.tex`.

### 2.1 Per-user quantities (PIE §2.1)

| Symbol | Meaning |
|--------|---------|
| `i` | User index within a campaign |
| `r` | Campaign / RCT index |
| `Z_i^r ∈ {0, 1}` | Test-group assignment (1 = assigned to test) |
| `D_i^r ∈ {0, 1}` | Actual exposure (1 = exposed to ad) |
| `Y_i^r(d)` | Potential outcome for user `i` under exposure `d` |
| `Y_i^r` | Observed outcome: `Y_i^r = α_i^r + τ_i^r · D_i^r` |
| `α_i^r = Y_i^r(0)` | User-level baseline outcome |
| `τ_i^r = Y_i^r(1) − Y_i^r(0)` | User-level treatment effect |

### 2.2 Campaign-level quantities (PIE §2.1)

| Symbol | Meaning |
|--------|---------|
| `α_r = E[α_i^r \| r]` | **Campaign r's average baseline** (drawn from distribution `G_α`) |
| `τ_r = E[τ_i^r \| r]` | **Campaign r's ATE** (drawn from distribution `G_τ`) |
| `(α_r, τ_r)` | Structural parameters of campaign `r` |
| `N_tr`, `N_cr` | Test and control group sizes |
| `Ȳ_tr = (1/N_tr) Σ_{test} Y_i^r` | Test-group mean outcome |
| `Ȳ_cr = (1/N_cr) Σ_{control} Y_i^r` | Control-group mean outcome |
| `ε_tr`, `ε_cr` | Sampling errors in test / control means |
| `τ̂_r = Ȳ_tr − Ȳ_cr` | Unbiased ATE estimator under perfect compliance |

### 2.3 Model-level (PIE §2)

| Symbol | Meaning |
|--------|---------|
| `R` | Number of RCT campaigns |
| `𝓡 = {1, ..., R}` | Set of RCT campaign indices |
| `r′ ∉ 𝓡` | A non-experimental campaign |
| `f(·; θ)` | PIE's predictive model mapping campaign features to a causal target |
| `θ` | Predictive parameters (not causal) |
| `G_α`, `G_τ` | Cross-campaign distributions of `α_r`, `τ_r` |

### 2.4 Attribution / calibration (PIE footnote in §1, p. 2)

- **LC** = last-click conversions: count of conversions occurring within a fixed post-ad-click window (e.g., 7 or 14 days). An observational count metric, available for every campaign.
- **PIE's framing of calibration factor:** "the industry practice that scales attributed metrics by a single ratio from one RCT and reuses it thereafter." PIE generalizes beyond this to a campaign-specific learned map.

---

## 3. Notation — Our Paper

**This paper considers a single advertiser. All campaigns below are theirs; there is no cross-advertiser index.**

### 3.1 Distinct symbols (register here before using elsewhere)

| Symbol | Meaning | Rationale |
|--------|---------|-----------|
| `a` (lowercase Roman) | Single-advertiser calibration factor, relating LC to incremental lift | Distinct from PIE's `α_r` (baseline outcome) — collision would confuse readers |
| `t ∈ {1, ..., T}` | Time / RCT-index for this advertiser | Parallel role to PIE's `r`, but time-ordered and advertiser-indexed |
| `Y_t` | Incremental lift estimated from the advertiser's RCT at time `t` | Realized only when the advertiser runs an RCT at `t` |
| `LC_t` | Last-click count in period `t` | Observable for every period, RCT or not |
| `τ̂_t` | ATE estimate from the advertiser's period-`t` RCT (uses PIE's τ̂ role) | Same formula as PIE's `τ̂_r`; reindexed by time |
| `π(a)` | Prior over `a` | Either uninformative, or a vertical-based platform prior (see RQ4) |
| `p(a \| D_t)` | Posterior over `a` after observing data `D_t` = {(Y_s, LC_s) : RCT run at s ≤ t} ∪ {LC_s : no RCT at s} | Bayesian updating target |
| `U(·)` | Advertiser's utility / payoff function over campaign outcomes | To be specified in ideation; candidates: expected incremental ROAS, net profit |
| `δ_t ∈ {0, 1}` | Decision to run an RCT at period `t` (1 = run) | Drives selection / information structure |
| `VoI(δ_t=1; D_{t−1})` | Value of information from running an RCT at `t`, given posterior at `t−1` | Decision-theoretic primitive for RQ3 |

### 3.2 Canonical simple model (working)

At the first level of abstraction, we posit:

```text
Y_t = a · LC_t + η_t,    E[η_t] = 0
```

where `η_t` is noise. In PIE notation, the advertiser's period-`t` RCT produces `τ̂_t` which under perfect compliance estimates `τ_t`. Our simplest model sets `Y_t = τ_t` (or `τ̂_t` when observed), and posits a linear calibration `τ_t = a · LC_t + η_t`. Whether this relationship is literal (a constant `a` across campaigns for this advertiser) or approximate (an average of heterogeneous per-campaign `a_t`) is itself part of what the paper will unpack.

### 3.3 How our setup maps to PIE (connection table)

| Concept | PIE (platform) | Ours (single advertiser) | Notes |
|---------|----------------|--------------------------|-------|
| RCT index | `r` across many advertisers | `t` within one advertiser | Time-ordering matters for us |
| Training sample | `R` RCTs (thousands) | `T_RCT ≤ T` RCTs (likely 1–10) | Small-n regime |
| Feature vector | `X_r` (many post-determined features) | `LC_t` primarily | Could add more |
| Predictive target | `τ_r` | `τ_t` (same concept, sparse data) | |
| Predictive model | `f(X_r; θ)` — random forest | Linear Bayesian `Y = a · LC` (starting point) | Rich models possible; start simple |
| Population of generalization | Non-RCT campaigns at platform | Future campaigns by this advertiser | Selection: our advertiser decided which campaigns to RCT |
| What's pooled | Across advertisers + campaigns | Only across this advertiser's campaigns | Fundamental distinction |

**Implication (to be developed formally):** PIE enjoys Σ across thousands of campaigns that smooth noise; a single advertiser with T_RCT ≤ 10 faces a fundamentally different statistical regime — posterior variance, not point prediction, is the binding constraint.

---

## 4. Core Assumptions (Working Draft)

These are the assumptions the domain-reviewer will stress-test. If we can relax one, that's probably a paper contribution. If one is implicitly needed and unstated, that's a referee objection waiting to happen.

| # | Assumption | What breaks if false |
|---|-----------|---------------------|
| A1 | **SUTVA / no interference** across the advertiser's campaigns | Standard; inherited from PIE §2.1 |
| A2 | **Perfect compliance** within RCTs (`D_i^t = Z_i^t`) | Shift to IV / ITT framing (PIE §2.3 handles this) |
| A3 | **Stable `a` across this advertiser's campaigns** | Key — RQ2 is precisely about when this fails |
| A4 | **`LC_t` is observable for every period, RCT or not** | Industry practice assumption; almost always true |
| A5 | **Prior `π(a)` is correctly specified** | RQ4 — when prior comes from a platform vertical summary, need to characterize robustness |
| A6 | **RCT timing `δ_t` is (conditionally) exogenous** | If advertiser runs RCTs precisely when they suspect `a` is shifting, naive updating is biased (sequential selection — `bayesian-simulation-standards.md` §6) |
| A7 | **Linearity through origin: `Y = a · LC`** | If there's a non-zero intercept or non-linearity, one-parameter calibration is misspecified |

---

## 5. Known Traps (Anti-Patterns)

When writing paper or code, these are easy to get wrong:

| Trap | Where it hits | Prevention |
|------|--------------|-----------|
| Using `α` for the calibration factor | Notation collision with PIE's baseline `α_r` | Always use `a` (lowercase Roman) |
| Treating PIE's platform-level `R² = 0.88` as license to claim single-advertiser calibration works well | Misreads PIE's aggregate evidence | Keep platform-level and advertiser-level claims separate |
| Dropping zero-LC campaigns from log-space regressions | Silently biases regression | Model as count (Poisson / NB) or keep zeros on the linear scale |
| Naive Bayes update after posterior-driven RCT scheduling | Biases posterior | Model `δ_t` explicitly or defend the naive update |
| Reporting a posterior summary without MC SE | Overstates precision | `mean ± MC-SE` or at least ESS |
| Using rstan / brms defaults silently | Prior is "the default" nobody documented | Always specify `prior =` in script; register in this file under §3 |
| Claiming transportability without stating the observables being matched on | Referee will ask | State conditioning set explicitly |
| Writing "the calibration factor" without clarifying its population | Ambiguity between advertiser-average, campaign-specific, etc. | Subscript everything; define in §3 of the paper |

---

## 6. PIE Paper — Key Sections (for Quick Lookup)

When we cite or invoke PIE, these are the sections to check:

| What we need | PIE section | Roughly what's there |
|--------------|-------------|---------------------|
| PIE model statement with perfect compliance | §2.2 | `Ȳ_cr = θ_0 + θ_1 Ȳ_tr + ν_r` — the simplest PIE regression |
| Imperfect compliance generalization | §2.3 | Adds exposure rate, clicks |
| Sources of predictive power | §2.2 end | LLN decomposition showing why post-determined features carry information |
| Simulation conditions where PIE works | §2.4 | Six conditions (heterogeneity, correlation structure, selection) |
| Empirical R² on 2,226 RCTs | §5 | 0.88 overall, varies by subgroup |
| Transportability / extrapolation | §5 extrapolation subsection | Advertiser-out R² = 0.72 vs. own-advertiser R² = 0.87 |
| Decision-making framework | §6 | 8–12% disagreement with RCT decisions |
| Industry calibration factor (what we study) | §1, footnote | PIE's one-line characterization |

---

## 7. Glossary

| Term | Definition |
|------|-----------|
| **Calibration factor** | The multiplier `a` (or `α_r` / `τ_r / LC` ratio) mapping an observational attribution metric (LC) to an incremental causal quantity (Y or τ). Industry practice is usually: run one RCT, compute the ratio, apply it to future non-experimental campaigns. |
| **Last-click (LC)** | A conversion attribution rule: count a conversion if the most recent ad click occurred within a fixed window. Observable for every campaign. |
| **Conversion Lift (CL)** | Meta's RCT product for measuring ad incrementality. |
| **Scaled Lift** | A Meta scaled-sample lift test; can target advertisers who haven't run CL. |
| **Transportability** | The question of whether a relationship estimated in one setting (e.g., campaigns 1..T) generalizes to another (campaign T+1). Pearl & Bareinboim (2011). |
| **Value of Information (VoI)** | Expected gain in utility from acquiring additional information (running an RCT) vs. acting under current posterior. |
| **Vertical** | Industry category of an advertiser (e.g., retail, finance, travel). |
| **Post-determined feature** | A feature observable only after a campaign runs (PIE term). |

---

## 8. Open Questions (to resolve in `/interview-me`)

Mirror of `MEMORY.md` "Open Questions" — will migrate to §4 (Core Assumptions) and §1 (Research Questions) once answered.

- What is the advertiser's decision problem? (Budget allocation? Whether to run an RCT? Whether to keep running a campaign?)
- Single outcome `Y`, or multiple conversion funnels?
- Is `a` allowed to drift? If so, how — Gaussian random walk, structural break, regime-switching?
- What does the advertiser observe between RCTs? Just LC, or also other post-determined features?
- Does the advertiser have access to the platform's vertical prior, or only to their own history?
- What's the timescale? Campaigns days apart? Months? Years?
