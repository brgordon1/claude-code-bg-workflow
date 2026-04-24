# Project Memory — Calibrating the Calibration Factors

Corrections and learned facts that persist across sessions.
When Brett corrects something, append a `[LEARN:category]` entry below.

**Cadence:** Review and prune at end of each session. Keep under 200 lines so this stays in Claude's system prompt.

---

## Conventions

(seeded — will grow as we work)

[LEARN:notation] PIE paper notation is authoritative when concepts overlap: α_r (campaign average baseline), τ_r (ATE), Ȳ_tr (test-group mean), Ȳ_cr (control-group mean), LC (last-click count). Our paper's single-advertiser symbol for the calibration factor is `a` (lowercase) to avoid collision with PIE's α_r. When in doubt, consult `.claude/rules/knowledge-base.md`.

[LEARN:workflow] Brett wants structured, precise, rigorous work — even when slower. Spec-then-plan for any ambiguous or multi-file task; don't skip the spec to save time.

[LEARN:workflow] For the first few sessions Brett is learning the workflow. Pause at the end of each plan phase and summarize before continuing. Surface judgment calls so Brett can flag wrong ones.

[LEARN:visuals] Every figure must be publication-ready: Kellogg palette (primary `#4E2A84`), transparent background, caption + source note, no default ggplot grey. If it wouldn't pass a JMR referee, don't ship it.

[LEARN:bayesian] All Bayesian work states prior, likelihood, and posterior explicitly. Save posterior diagnostics (R̂, ESS, trace, PPC) as artifacts alongside the posterior draws. Report MC error with any posterior summary.

[LEARN:files] Paper is authoritative. Simulations feed into the paper (figures, tables) — never the other way around. Exploration code lives in `explorations/` until it's load-bearing and ≥80 quality, then graduates to `scripts/R/`.

---

## Resolved in the 2026-04-24 Interview

See `quality_reports/specs/2026-04-24_research_spec_calibration_factors.md` (DRAFT) for the full spec. Key resolutions:

[LEARN:project] **Decision problem is (c) RCT-or-not** (measurement choice), not budget allocation (no marginal-ROI data) or per-campaign go/no-go (no counterfactual prediction infrastructure). The `δ_t ∈ {0,1}` decision of whether to convert period-`t`'s campaign into an RCT is the core decision.

[LEARN:project] **Cost of an RCT ≈ minimum budget for a tight-enough estimate** — roughly $50K–$100K+, not just the control-group opportunity cost. Parametrize in concrete dollars with a sweep for robustness. Cost is constant across first, second, ... RCTs (organizational overhead fixed).

[LEARN:project] **`a` is advertiser-stable across campaigns and time** (starting assumption). Relax to campaign-heterogeneous with advertiser-stable *mean* (matches PIE's `G_τ` framing) as a robustness extension. Drift over time: explicitly deferred.

[LEARN:project] **Primary use of `a` is retrospective C-suite incrementality reporting.** Loss function = squared error of `τ̂^report = â · LC` vs. true `τ`. Extensions for program-ROAS threshold and segment/creative allocation share the same posterior machinery.

[LEARN:project] **Five benchmarks** evaluated on both MSE and PIE-§6-style decision-disagreement: (1) raw LC, (2) last-RCT frequentist plug-in, (3) own-RCTs Bayesian posterior, (4) own-RCTs + platform prior, (5) oracle RCT.

[LEARN:project] **Scaled Lift × Conversion Lift = main finding** (H4 in spec). Gap between CL-only calibration-factor distribution and full (CL + Scaled Lift) distribution characterizes CL self-selection and is directly relevant to whether platforms can build priors from CL alone. Not a side robustness.

[LEARN:project] **Two modeling sections:** one-shot (analytic VoI closed form under conjugate prior) and finite-horizon sequential (backward induction, optimal RCT schedule, diminishing-returns dynamic). Stationary infinite-horizon explicitly *not* useful here.

[LEARN:project] **Anticipated headline:** calibration factors are often good enough given RCT cost; rationalizes observed infrequent-RCT behavior rather than condemning it. Platform priors become the policy lever that matters for the advertisers outside the "good enough" zone.

## Still Open (from spec §"Open Questions")

1. Platform's role specification — (a) vertical-level mean+spread, (b) hierarchical conditional prior on advertiser observables, (c) full PIE-style campaign-level prediction. Claude's lean: (b). Most consequential remaining modeling choice.
2. Managerial tolerance threshold ("good enough") — 20% is a placeholder.
3. Whether loss-function extensions (program-ROAS, segment allocation) unify with Part A's decision model or stay as separate robustness sections.
4. Simulation DGP grounding — Meta-calibrated vs. stylized.
5. Target journal / timeline.
6. RCT cost parameterization — dollar sweep values.

These are blocking for Part A §A.1 only insofar as #1 is — a platform-prior specification is needed before formalizing the VoI closed form. #2–#6 can be resolved during Part A work.

---

## Workflow Patterns (from template, kept)

[LEARN:workflow] Requirements specification phase catches ambiguity before planning → reduces rework 30–50%. Use spec-then-plan for complex/ambiguous tasks (>1 hour or >3 files).

[LEARN:workflow] Plans, specs, and session logs must live on disk (not just in conversation) to survive compression and session boundaries. Quality reports only at merge time.

[LEARN:workflow] Context survival before compression: (1) Update MEMORY.md with [LEARN] entries, (2) Session log current (last 10 min), (3) Active plan saved, (4) Open questions documented. The pre-compact hook displays the checklist.
