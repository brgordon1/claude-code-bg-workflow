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

## Open Questions (to resolve in research ideation)

- What exactly is the decision problem? (Budget allocation given estimated α? Whether to run an RCT?)
- Single outcome Y, or multiple conversion outcomes?
- Are we allowing α to drift over time, or holding it fixed?
- Is the advertiser using the *platform's* prior (vertical-based) as the π(a) starting point, or a non-informative prior?

(These should be resolved in the first research-ideation session and promoted to `.claude/rules/knowledge-base.md` once settled.)

---

## Workflow Patterns (from template, kept)

[LEARN:workflow] Requirements specification phase catches ambiguity before planning → reduces rework 30–50%. Use spec-then-plan for complex/ambiguous tasks (>1 hour or >3 files).

[LEARN:workflow] Plans, specs, and session logs must live on disk (not just in conversation) to survive compression and session boundaries. Quality reports only at merge time.

[LEARN:workflow] Context survival before compression: (1) Update MEMORY.md with [LEARN] entries, (2) Session log current (last 10 min), (3) Active plan saved, (4) Open questions documented. The pre-compact hook displays the checklist.
