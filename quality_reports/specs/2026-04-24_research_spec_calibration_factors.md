# Research Specification: Calibrating the Calibration Factors

**Date:** 2026-04-24 (revised 2026-04-27 after Codex adversarial review)
**Status:** **APPROVED 2026-04-27** — eight key forks resolved (D1–D8); four follow-on items tracked (see "Follow-on Items")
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
| H4 | Among Meta-eligible campaigns satisfying CL × Scaled-Lift overlap conditions, the distribution of `a` derived from CL-running advertisers differs systematically from the full (CL + Scaled Lift) distribution — i.e., CL self-selection biases any platform prior built from CL alone | Non-zero, economically meaningful gap |

---

## Empirical + Decision-Theoretic Strategy

The paper has two modeling sections and an empirical core, per Brett's direction that center of gravity is a mix of empirical and decision-theoretic.

### Part A — Decision-theoretic model

**Primitive:** Bayesian advertiser with prior `π(a)` (uninformative, or platform-supplied), who runs campaigns and periodically decides whether to convert a given campaign into an RCT (`δ_t ∈ {0, 1}`).

**Per-period setup:**

- At each period `t`, the advertiser observes LC_t (always). If `δ_t = 1`, they pay RCT cost `c` and observe `τ̂_t`, then Bayes-update the posterior on `a`.
- **Observation / signal model.** The RCT delivers a noisy unbiased estimate of the current campaign's incremental lift: `τ̂_t = τ_t + ε_t`, with `ε_t ∼ N(0, σ²(c))`. Non-RCT periods provide LC_t but contribute no information to the posterior on `a`; α-updating happens only through RCT signals.
- **Precision-cost frontier.** RCT cost `c` and signal precision are linked in reduced form: `σ²(c) ∝ baseline_conversion_rate / c` (more spend → tighter τ̂). Cost is swept over `c ∈ {$10K, $25K, $50K, $100K, $250K}`.
- **Reuse mechanism.** The advertiser's posterior summary `â_t = E[a | history_t]` is applied across non-RCT periods until the next RCT — formalizing assumption A3 (advertiser-stable `a`). For non-RCT period `t+k`, the report is `τ̂^report_{t+k} = â_t · LC_{t+k}`.
- **Retrospective report.** In any period: `τ̂_t^report = â_t · LC_t`.
- **Loss.** `L_t = (τ̂_t^report − τ_t)²`. The advertiser cannot evaluate realized loss in real time (`τ_t` is unobserved without an RCT); the decision rule operates on **Bayes risk** — expected MSE under the posterior predictive — combined with a managerial **tolerance band**: run an RCT in period `t` iff `P_{posterior}(|â_t · LC_t − τ_t| < tolerance · LC_t) < acceptance_threshold`. Tolerance is swept over `{5%, 10%, 20%, 50%}`.

**Prior family.** Normal-Normal conjugacy throughout: prior `a ∼ N(m_0, s_0²)` calibrated so that the prior 95% interval lies strictly above zero (negative `a` is ruled out at the population level — see A2'). Posterior is `a | τ̂_1:t ∼ N(m_t, s_t²)` with conjugate updates from the RCT signal model. Sufficient statistics `(m_t, s_t²)` are the entire posterior state, which makes A.2 tractable.

**Section A.1: One-shot.** Advertiser has prior (uninformative or platform-supplied), faces one upcoming campaign, decides `δ ∈ {0, 1}`. Under Normal-Normal conjugacy with positivity-calibrated prior, characterize analytically the VoI of the RCT as a function of (prior precision `1/s_0²`, platform-prior quality, managerial tolerance, RCT cost via the precision frontier `σ²(c)`). The decision rule minimizes Bayes risk under the tolerance-band acceptance criterion. Deliver: a closed-form (or quasi-closed-form) expression for the RCT-or-not decision rule, with decision regions visualizable in `(s_0², tolerance, c)`-space.

**Section A.2: Finite-horizon sequential.** `T` campaigns; the advertiser chooses the sequence (`δ_1, ..., δ_T`) to minimize total expected loss + `Σ δ_t · c`. Solved via backward induction on the two-dimensional sufficient-statistic state `(m_t, s_t²)`. Characterize:

- Optimal RCT schedule under different prior strengths (ours, platform's).
- Diminishing-returns phenomenon (H2).
- How platform-prior informativeness shifts the optimal schedule.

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
- For the selection analysis: compare CL-only estimates to CL + Scaled Lift estimates under conditional ignorability + overlap on observed `X` (size, vertical, region, targeting strategy, optimization, reach, ad count). Identification of the platform-prior population distribution `p(a | X)` is nonparametric under these conditions; without an exclusion restriction, departures from conditional ignorability require parametric latent-selection or sensitivity analysis. Primary specification: propensity-score reweighting on the CL self-selection model. Robustness: Tan-Rosenbaum-style sensitivity bounds, and characterize the Scaled Lift sample's own platform-selection mechanism (which campaigns Meta chose to test, and whether that selection is conditionally ignorable given `X`) — the spec assumes Scaled Lift selection is at-most-as-restrictive as CL on `X` and unconfounded with `a` given `X`; this is a defensible-but-testable maintained assumption.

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
| A2' | `a > 0` at the population level (cannibalization ruled out) | Allows Normal-Normal prior with strictly positive 95% interval. Truncation-at-zero as robustness if a referee pushes. |
| A3 | Advertiser-level `a` is stable across campaigns and time | **Load-bearing** — the reuse mechanism (applying `â_t` across non-RCT periods) depends on it. Relax in A3' as robustness. Drift over time: deferred. |
| A3' | Robustness relaxation: `a` varies by campaign type within advertiser, with advertiser-level mean stable | Hierarchical structure; reopens "which campaign to RCT first" question. Empirical exploration in Part B. |
| A4 | LC observable every period | Always true in practice |
| A5 | Platform-supplied prior is known to the advertiser (RQ4) | **Resolved (D3):** vertical-level (a) for Part A theory; conditional Bayesian regression `a \| X` (b) for Part B empirics; PIE-style (c) as cross-paper benchmark only. |
| A6 | RCT scheduling `δ_t` is exogenous to the posterior | Simplest case. Relax or defend in robustness per `bayesian-simulation-standards.md` §6. |
| A7 | Linear-through-origin: `Y = a · LC + η`, `E[η] = 0` | Industry practice. Check robustness to intercept term. Zero-LC view-through cases handled by separate robustness specification (not the primary model). |
| A8 | RCT cost `c` is constant across first / second / ... RCTs (organizational overhead fixed) | Per Brett's clarification |
| A9 | Loss function = squared error of retrospective report `τ̂^report = â · LC` vs. true `τ`, evaluated as **Bayes risk** under tolerance band | Primary. Threshold-regret and segment-allocation losses kept as separate robustness sections (D4). |
| A10 | Precision-cost frontier: `σ²(c) ∝ baseline_conversion_rate / c` | Reduced form. Cost swept over `{$10K, $25K, $50K, $100K, $250K}`. |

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

**Normative / positive disclosure.** The model is normative: it characterizes the RCT decision an optimal Bayesian advertiser *would* make. The "rationalize observed RCT infrequency" claim in §Motivation is a *prediction* of the normative model under typical advertiser cost structures — not a positive claim that real advertisers update Bayes-rationally. Empirical comparison of observed vs. optimal RCT-running behavior is a natural follow-on, deferred to future work.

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

## Decisions Locked (2026-04-27)

Following the 2026-04-27 Codex adversarial review and Brett's resolutions:

| ID | Decision | Source |
|----|---------|--------|
| D1 | **A.1 RCT purpose:** dual role — (i) measure THIS campaign's `τ` directly, (ii) update posterior on `a` reused across non-RCT periods until the next RCT. A3 is load-bearing for (ii). | Brett 2026-04-27 |
| D2 | **Prior family:** Normal-Normal, with prior calibrated so 95% interval lies strictly above zero. Negative `a` ruled out at the population level (A2'). | Brett 2026-04-27 |
| D3 | **Platform prior (was OQ1):** vertical-level mean+spread (a) for Part A theory; conditional Bayesian regression `a \| X` (b) for Part B empirics; PIE-style (c) as cross-paper benchmark only. | Codex review + Brett 2026-04-27 |
| D4 | **Loss frame (was OQ3):** MSE primary, evaluated as Bayes risk under tolerance band. Decision rule: run RCT iff `P_{posterior}(\|â · LC − τ\| < tolerance · LC) < acceptance_threshold`. Threshold-regret + program-ROAS + segment-allocation extensions kept as separate robustness sections. | Brett 2026-04-27 |
| D5 | **Tolerance sweep (was OQ2):** `{5%, 10%, 20%, 50%}` — no single point estimate. | Brett 2026-04-27 |
| D6 | **RCT cost (was OQ6):** `c ∈ {$10K, $25K, $50K, $100K, $250K}` with reduced-form precision frontier `σ²(c) ∝ baseline_conversion_rate / c`. | Brett 2026-04-27 |
| D7 | **Sim DGP (was OQ4):** hybrid — stylized DGP for Part A propositions, calibrated to Meta moments for Part B numerical illustrations. | Brett 2026-04-27 |
| D8 | **Target journal (was OQ5):** Marketing Science as primary target; QME / Management Science as alternates if methodology core deepens (e.g., new identification result on selection-corrected priors). | Brett 2026-04-27 |

## Follow-on Items (resolved 2026-04-27)

| # | Item | Disposition |
|---|------|-------------|
| F1 | **Credibility-weighted platform prior** — should the advertiser also learn how much to trust the platform's prior (meta-Bayesian / hierarchical credibility)? | **Deferred to future work.** Not a v2 priority. The core model assumes the platform prior is taken at face value (A5). Note this as a limitation in the paper's discussion section; revisit only if a referee specifically requests. |
| F2 | **Within-advertiser RCT campaign selection** — once A3' (campaign heterogeneity) is on the table, *which* campaign to test first matters. | **Scoped extension.** Reconsider after A.1 closed-form clarifies the marginal value of within-advertiser variance; structure as an optional Part A §A.3 if the result has bite. |
| F3 | **Prior misspecification sensitivity (MUST).** A5 + conditional ignorability in the selection correction require correct prior specification. | **Add to Part B as a MUST robustness subsection.** Tan-Rosenbaum-style sensitivity bounds for the selection assumption + prior-likelihood conflict diagnostics (e.g., posterior PPC, prior-data agreement statistics). Depth of Part A's prior-robustness treatment to be calibrated after A.1 closed-form. |
| F4 | **Cold-start prior assignment ex ante (MUST).** H3 promises help to zero-own-RCT advertisers via the conditional prior. The conditioning observables `X` must be pre-RCT-observable. | **Verify `X` pre-RCT-observability when the data pipeline is set up.** Any post-determined features (study-level outcomes, mid-experiment metadata) are inadmissible for cold-start use. Document the admissible `X` set explicitly in Part B's data section; reject any feature not in advertiser/campaign metadata available at decision time. |

---

## Suggested Next Steps (upon approval)

1. **Immediate:** Update `.claude/rules/knowledge-base.md` §1 (research questions), §3 (notation — add `c`, `δ_t`, `π(a)` role for platform, signal noise `σ²(c)`, sufficient stats `(m_t, s_t²)`), and §4 (assumptions A1–A10 + A2', A3') to match this spec. Update `MEMORY.md` with new `[LEARN]` entries.
2. **First modeling task — Part A §A.1.** Under Normal-Normal conjugacy with positivity-calibrated prior, derive the closed-form RCT-or-not decision rule under the Bayes-risk + tolerance-band acceptance criterion. Inputs: prior `(m_0, s_0²)`, vertical-level platform prior `(m^pl_v, s^{pl,2}_v)`, RCT cost `c` mapped to `σ²(c)`, tolerance ∈ {5%, 10%, 20%, 50%}. Output: decision regions in `(s_0², tolerance, c)`-space. Simulation sanity check on the closed-form. (Codex's "sufficient-statistic reduction" extension lives here naturally.)
3. **In parallel — `/lit-review`** on (a) VoI in applied Bayesian ad measurement and value-of-experimentation, (b) calibration industry practice beyond Google 2024 + PIE, (c) selection into experimentation. Lit-review running 2026-04-27. [Output: `quality_reports/specs/2026-04-27_lit_review_part_a_positioning.md`.]
4. **First empirical task (when Meta data access ready):** Descriptive — distribution of single-RCT `â` in the CL sample, then in the CL + Scaled Lift sample with overlap diagnostics. Set up the data pipeline.
5. **After A.1 closed-form:** Part A §A.2 finite-horizon sequential — backward induction on `(m_t, s_t²)`. Quantify diminishing-returns (H2). Decide whether to bring in the credibility-weighted prior extension (Open Q1).

---

## Approval

- [x] Brett Gordon approved: 2026-04-27
- [x] Open Question 1 (platform's role) resolved before Part A formalization: 2026-04-27 (split (a) theory / (b) empirics / (c) benchmark — see D3)
- [x] D5–D8 confirmed: 2026-04-27
- [x] Follow-on items F1–F4 resolved (deferred / scoped / MUST-add / MUST-verify): 2026-04-27

---

*Generated by `/interview-me Calibrating the Calibration Factors` session on 2026-04-24. Interview transcript context in session log: `quality_reports/session_logs/2026-04-24_initial-config-adaptation.md` (this interview was a follow-on to the config-adaptation session).*
