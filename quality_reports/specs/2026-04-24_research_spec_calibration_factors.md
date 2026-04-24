# Research Specification: Calibrating the Calibration Factors

**Date:** 2026-04-24
**Status:** DRAFT — awaiting Brett's approval
**Lead:** Brett R. Gordon (Kellogg) — with Robert Moakler (Meta), Caio Waisman, Florian Zettelmeyer (Kellogg + NBER)
**Companion paper:** PIE (Gordon, Moakler, Zettelmeyer, 2026), `background_materials/main2026-04-01.tex`

---

## Research Question

When is a single advertiser's calibration factor `a` (the multiplier relating last-click count LC to incremental lift τ) accurate enough that running an additional RCT is not justified given its $50K–$100K cost — and how does access to platform-supplied priors, estimated from a properly selection-corrected mix of Conversion Lift and Scaled Lift tests, change that calculus?

## Motivation

**The advertiser's problem.** Most advertisers run RCTs only intermittently. Between RCTs, they rely on last-click attribution or a one-time calibration factor derived from a single prior RCT. The industry's standard advice is "run more RCTs" — but each RCT requires a campaign budget large enough ($50K–$100K+, depending on baseline conversion rate) to produce a tight enough estimate to inform managerial decisions. For many advertisers, that hurdle is prohibitive.

**The PIE contrast.** PIE (the companion paper) shows that a platform with thousands of RCTs can achieve R² = 0.88 predicting campaign incrementality. But a single advertiser faces a qualitatively different regime: they have at most a handful of their own RCTs, posterior variance (not point prediction) is the binding constraint, and the platform's aggregate evidence doesn't transfer cleanly to their specific campaigns without careful treatment of transportability and selection.

**The headline finding we anticipate.** We suspect that for a material share of advertisers, calibration-factor-based reports are already within managerial tolerance of oracle RCT estimates — and that, given RCT cost, running additional RCTs is *not* cost-justified. If true, this reframes the ad-measurement literature's frustration ("why don't advertisers run RCTs more?") as a rational response to the cost structure rather than a bias to be corrected. It also identifies the policy lever that matters: for advertisers outside the "good enough" zone — typically those with few or zero own-RCTs, or atypical campaigns — *platform-supplied priors* (properly selection-corrected) are the intervention that moves measurement quality at scale, not more individual-advertiser RCTs.

**Why now.** Meta is uniquely positioned with both Conversion Lift (advertiser-run) and Scaled Lift (platform-run, covering non-self-selected advertisers) datasets. Together they make the selection correction *tractable* — neither dataset alone would.

---

## Hypotheses

| ID | Prediction | Direction |
|----|-----------|-----------|
| H1 | Calibration-factor-based retrospective incrementality reports are within managerial tolerance (e.g., ±20%) of the oracle RCT estimate for a substantial share of advertisers | Supported |
| H2 | Expected VoI of the second RCT is << VoI of the first; for most advertisers at typical RCT costs, the second RCT is not cost-justified | Sharp diminishing returns |
| H3 | Platform-supplied priors (from a selection-corrected CL + Scaled Lift mix) reduce MSE of calibration-based reports for advertisers with few or zero own-RCTs; gain diminishes with each own-RCT but remains material for atypical campaigns | Monotone in prior-to-data informativeness ratio |
| H4 | The distribution of calibration factors derived from CL-running advertisers differs systematically from the full (CL + Scaled Lift) distribution — i.e., CL self-selection biases any platform prior built from CL alone | Non-zero, economically meaningful gap |

---

## Empirical + Decision-Theoretic Strategy

The paper has two modeling sections and an empirical core, per Brett's direction that center of gravity is a mix of empirical and decision-theoretic.

### Part A — Decision-theoretic model

**Primitive:** Bayesian advertiser with prior `π(a)` (uninformative, or platform-supplied), who runs campaigns and periodically decides whether to convert a given campaign into an RCT (`δ_t ∈ {0, 1}`).

**Per-period setup:**

- At each period `t`, the advertiser observes LC_t (always). If `δ_t = 1`, they pay RCT cost `c` (calibrated in concrete dollars) and observe τ̂_t, then Bayes-update the posterior on `a`.
- They produce a retrospective incrementality report for the period: `τ̂_t^report = â_t · LC_t`, where `â_t` is the posterior mean (or whatever summary the advertiser uses).
- Loss: `L_t = (τ̂_t^report − τ_t)²` — squared error of the reported incrementality vs. the true (unobserved) effect. Simple primary loss; extensions below.

**Section A.1: One-shot.** Advertiser has prior (uninformative or platform-supplied), faces one upcoming campaign, decides `δ ∈ {0, 1}`. Characterize analytically (under conjugate prior) the VoI of the RCT as a function of (prior precision, platform-prior quality, managerial tolerance, RCT cost). Deliver: a closed-form or quasi-closed-form expression for the RCT-or-not decision rule.

**Section A.2: Finite-horizon sequential.** `T` campaigns; the advertiser chooses the sequence (`δ_1, ..., δ_T`) to minimize total expected loss + Σ `δ_t · c`. Characterize:

- Optimal RCT schedule under different prior strengths (ours, platform's).
- Diminishing-returns phenomenon (H2).
- How platform-prior informativeness shifts the optimal schedule.

Likely solved via backward induction on a low-dimensional posterior state (Gamma-Poisson or Normal-Normal conjugate; simple enough to visualize decision regions).

**Extensions (if space / time):** Replace the retrospective-report loss with:

- **Program-ROAS threshold:** loss = expected regret from channel-level go/no-go based on `â` × aggregate LC.
- **Segment allocation:** loss = expected regret from ranking segments by `â · LC_segment`.

Both map to the same posterior machinery; main change is the loss function.

### Part B — Empirical estimation with Meta data

**Data:**

- **Meta Conversion Lift (CL):** RCTs run at advertisers' request. Self-selected.
- **Meta Scaled Lift:** Platform-run lift tests covering non-self-selected advertisers. Breaks the CL selection problem.
- Both at `<study, cell, outcome event, window>` level, with campaign and advertiser metadata (size, vertical, region, study length, targeting strategy, ad optimizations, reach, ad count).
- **Outcome:** incremental conversions (or per-dollar).

**Estimands:**

1. **Distribution of single-RCT-derived calibration factors** `{â_r}` across advertisers / campaigns. Mean, dispersion, and how dispersion varies with advertiser and campaign observables.
2. **Error distribution of calibration-based reports against held-out RCTs** (oracle). For each advertiser with ≥ 2 RCTs, train `â` on one and evaluate on the other.
3. **Disagreement rate** on program-level go/no-go decisions (PIE §6 spirit, adapted to advertiser-level).
4. **Empirical VoI profile:** MSE reduction from adding the first / second / third own-RCT, by advertiser type.
5. **Selection gap (H4):** compare `{â_r}` estimated from CL-only vs. CL + Scaled Lift jointly, conditional on the same advertiser observables.

**Methods:**

- Hierarchical Bayesian: partial pooling across advertisers within verticals; produces a platform-informed prior as a byproduct.
- Cross-validation within and across advertisers to simulate the "drop one RCT, predict it" scenario.
- For the selection analysis: compare CL-only estimates to CL + Scaled Lift estimates at matched observables (e.g., propensity-score reweighting on the CL selection model).

### Benchmark comparisons

Every calibration-based report `â · LC` is evaluated against five benchmarks — both on MSE and on decision-quality disagreement:

| # | Benchmark | Role |
|---|-----------|------|
| 1 | Raw LC alone (no calibration, `a = 1` in effect) | Industry default / floor |
| 2 | Last-RCT frequentist plug-in | Standard current-practice reference |
| 3 | Own-RCTs Bayesian posterior mean | Our model (no platform prior) |
| 4 | Own-RCTs + platform prior (Bayesian posterior mean with informative π) | Our model (with platform prior) — key policy lever |
| 5 | Oracle RCT (true current-campaign τ̂) | Upper-bound reference / first-best |

PIE-style platform prediction could be added as a sixth benchmark if the PIE model is trained on the same underlying sample; noted as a cross-paper robustness check rather than a primary comparison.

---

## Core Assumptions (working)

Refined from `.claude/rules/knowledge-base.md` §4 based on this interview:

| # | Assumption | Notes |
|---|-----------|-------|
| A1 | SUTVA, no spillover across campaigns | Standard |
| A2 | Perfect compliance within RCTs (or use PIE §2.3-style imperfect-compliance correction in Part B) | |
| A3 | Advertiser-level `a` is stable across campaigns and time | **Starting case.** Relax to campaign-heterogeneous with advertiser-stable mean as robustness. Drift over time: deferred. |
| A4 | LC observable every period | Always true in practice |
| A5 | Platform-supplied prior is known to the advertiser (RQ4) | Needs specification — see Open Q1 |
| A6 | RCT scheduling `δ_t` is exogenous to the posterior | Simplest case. Relax or defend in robustness per `bayesian-simulation-standards.md` §6. |
| A7 | Linear-through-origin: `Y = a · LC + η`, `E[η] = 0` | Industry practice. Check robustness to intercept term. |
| A8 | RCT cost `c` is constant across first / second / ... RCTs (organizational overhead fixed) | Per Brett's clarification |
| A9 | Loss function = squared error of retrospective report `τ̂^report = â · LC` vs. true `τ` | Primary. Extensions for program-ROAS and segment allocation share the posterior machinery. |

---

## Expected Results (Predictions — to be verified empirically)

- **H1 (accuracy):** A material share of advertisers (order-of-magnitude guess: 30–60% depending on tolerance threshold) show calibration-based reports within ±20% of oracle.
- **H2 (diminishing VoI):** VoI of second RCT ≤ 50% of VoI of first; at `c ≥ $50K`, second RCT is not cost-justified for advertisers with moderate-or-better first-RCT precision.
- **H3 (platform prior helps):** MSE reduction of 20–40% for zero-own-RCT advertisers; drops sharply with first own-RCT; remains material for atypical-campaign subgroups and new advertisers.
- **H4 (selection gap):** Non-trivial distributional difference between CL-only and full-sample `â` distributions — specifically, CL-runners likely skew toward advertisers with higher `|a|` or higher dispersion (self-selected into measurement because they have more uncertainty or more at stake). Economically meaningful implication for how platforms should *build* priors.

---

## Contribution (ranked by distinctiveness)

1. **Advertiser-centric VoI framework** — formal cost-benefit of running an RCT from the *individual advertiser's* perspective. Rationalizes observed RCT infrequency rather than normatively condemning it. No prior paper (to our knowledge) does this.
2. **Selection-corrected platform priors using CL × Scaled Lift** — the selection gap (H4) is a concrete guardrail for how platforms should construct cross-advertiser priors. Directly policy-relevant for Meta's measurement product roadmap.
3. **First systematic empirical characterization** of the distribution of calibration-factor accuracy across advertisers, verticals, and campaign types.

The paper is distinctively advertiser-facing in a way PIE is not — PIE is for platforms; this is for practitioners and for platforms thinking about how to help practitioners.

---

## Scope Boundaries

**In scope:**

- Advertiser-level calibration factor decisions.
- VoI / cost-benefit of RCTs.
- Platform-supplied priors as a policy lever.
- Selection analysis (CL vs. Scaled Lift).
- One-shot and finite-horizon sequential decision problems.
- Two-loss-function structure: retrospective report (primary), program-ROAS + segment allocation (extensions).

**Out of scope (explicitly):**

- Optimal RCT design (experiment design literature, separate).
- Platform-optimal RCT allocation (that's PIE).
- Campaign-level go/no-go decisions (we don't have counterfactual prediction infrastructure for not-yet-run campaigns).
- Budget allocation at the campaign level (no marginal-ROI estimates in the data).
- Drift of `a` over time (deferred).
- Strategic or adversarial behavior (straightforward Bayesian advertiser, not a game).
- Stationary infinite-horizon setup.

---

## Open Questions (blocking next-session work)

1. **Platform's role — what exactly does the platform provide?** (Most consequential remaining modeling choice for Part A §A.1–A.2 and for the empirical prior specification in Part B.) Candidates, from simplest to richest:
   - (a) Vertical-level mean + spread: "Retail advertisers: `a` ~ N(μ_retail, σ²_retail)."
   - (b) Conditional prior: `a | advertiser observables` (hierarchical Bayesian regression on the CL + Scaled Lift data).
   - (c) Full PIE-style campaign-level prediction reusing PIE's feature set.
   - My lean: start with (b) — richer than (a) and tractable, but doesn't require PIE's full machinery. (a) as a simplification comparison. (c) as a robustness / cross-paper reference.
2. **Managerial tolerance threshold for "good enough."** Twenty percent is my placeholder — is that what advertisers actually use? This is both a simulation parameter and a value for characterizing H1 empirically.
3. **Loss function extension mechanics.** If we add program-ROAS and segment allocation, do we want a unified loss in Part A's decision model, or keep them as separate robustness sections?
4. **Simulation DGP grounding in Part A.** Calibrate simulation moments to Meta data summary stats, or use a stylized DGP that captures the qualitative features?
5. **Target journal / timeline.** Informs scope control and the prioritization of extensions. (Management Science? Marketing Science? QME? *JMR*?)
6. **RCT cost parameterization.** Exact dollar figures — `$10K / $25K / $50K / $100K / $250K` parameter sweep? Function of baseline conversion rate, or just a scalar?

---

## Suggested Next Steps (upon approval)

1. **Immediate:** Update `.claude/rules/knowledge-base.md` §1 (research questions), §3 (notation — add `c`, `δ_t`, `π(a)` role for platform), and §4 (assumptions A1–A9) to match this spec. Update `MEMORY.md` with new `[LEARN]` entries.
2. **First modeling task:** Part A §A.1 one-shot analytic derivation — set up the conjugate prior case and derive the RCT-or-not decision rule in closed form. Simulation sanity check.
3. **First empirical task (if Meta data access ready):** Descriptive — distribution of single-RCT `â` in the CL sample. Set up the data pipeline.
4. **Parallel:** `/lit-review` on (a) VoI in applied Bayesian econometrics, (b) ad measurement + calibration industry practice (beyond Google 2024), (c) selection into experimentation.

---

## Approval

- [ ] Brett Gordon approved: [Date]
- [ ] Open Question 1 (platform's role) resolved before Part A formalization: [Date]

---

*Generated by `/interview-me Calibrating the Calibration Factors` session on 2026-04-24. Interview transcript context in session log: `quality_reports/session_logs/2026-04-24_initial-config-adaptation.md` (this interview was a follow-on to the config-adaptation session).*
