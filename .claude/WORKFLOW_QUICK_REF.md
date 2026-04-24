# Workflow Quick Reference — Calibrating the Calibration Factors

**Model:** Contractor (Brett directs, Claude orchestrates). First few sessions: more check-ins.

---

## The Loop

```text
Brett's instruction
    ↓
[SPEC]  (if ambiguous or >3 files) — MUST/SHOULD/MAY with clarity status
    ↓
[PLAN]  (if non-trivial) — saved to quality_reports/plans/
    ↓  Brett approves
[EXECUTE] Implement → verify → review → fix → score
    ↓
[REPORT] Summary of what changed and what's next
    ↓
Repeat
```

---

## I Ask Brett When

- **Design forks:** "Option A vs. Option B — which?" (use AskUserQuestion)
- **Spec ambiguity:** "Proposal says X. Interpretation Y or Z?"
- **Scope creep:** "While I'm here, refactor W too, or stay focused?"
- **Modeling choices that have consequences:** "Conjugate Gamma-Poisson vs. flexible Stan model — which?"
- **Citations I can't verify:** "Is this the right cite for this claim?"

## I Just Execute When

- Code fix is obvious (bug, pattern application, typo)
- Verification (compile, `Rscript`, tolerance, tests)
- Documentation and session logs
- Figures that follow the established theme
- Quality-gate fixes below the commit threshold

---

## Quality Gates (No Exceptions)

| Score | Action |
|-------|--------|
| ≥ 80 | Ready to commit |
| 80–89 | Commit allowed, warnings listed |
| < 80 | Block; fix blocking issues first |

Override requires Brett's explicit justification logged in the session log.

---

## Non-Negotiables

- **Rigor first.** Better to take an extra iteration than ship something hand-wavy. Specifically: every modeling assumption stated explicitly, every derivation either shown or cited, every empirical claim backed by a simulation or data.
- **Publication-ready visuals** — every figure. Transparent backgrounds, Kellogg palette (see below), no default ggplot grey panels, no axis-label truncation, captions with source/sample note. If it wouldn't pass a JMR referee, don't ship it.
- **`set.seed()` once at top** of every stochastic R script, YYYYMMDD format (e.g., `set.seed(20260424)`).
- **Relative paths.** `here::here()` in R; TeX-relative paths in LaTeX. Never absolute.
- **Bayesian discipline.** Prior, likelihood, and posterior always stated; posterior diagnostics (R̂, ESS, trace, posterior predictive checks) saved as artifacts; MC error reported alongside any posterior summary.
- **Tolerance thresholds for simulations:** point estimates within 1e-6 of analytical benchmark where one exists; coverage rates ±0.01 (document B). Flag near-misses, don't paper over them.
- **PIE-paper notation consistency.** When our notation overlaps with PIE (α, τ, Y, LC), use the same symbols unless we have a principled reason to differ — then document the deviation in `knowledge-base.md`.

## Kellogg / Northwestern Palette

```r
kellogg_purple  <- "#4E2A84"   # Primary
kellogg_gold    <- "#B6ACD1"   # Secondary / accent
accent_gray     <- "#525252"
positive_green  <- "#15803d"
negative_red    <- "#b91c1c"
```

---

## Preferences

- **Visual:** Publication-ready, Kellogg palette, transparent backgrounds. Every figure needs a caption and note.
- **Reporting:** Concise bullets by default. Detail on request. Show decisions Brett should weigh in on.
- **Session logs:** Always (post-plan, incremental, end-of-session). Current within 10 minutes.
- **Replication (of PIE-paper moments before extending):** When replicating, match to tolerance in `r-code-conventions.md`. Flag near-misses; don't proceed to extensions until match is clean.
- **Check-ins:** More frequent in the first few sessions while Brett is learning the workflow. After each plan phase, pause and summarize before continuing.

---

## Exploration Mode (Fast-Track)

For speculative work (testing a prior spec, sketching a new decision rule):

- Work in `explorations/<project>/`
- 60/100 quality threshold (vs. 80 for production)
- No plan needed — just a research-value check (≤ 2 min)
- See `.claude/rules/exploration-fast-track.md`

Promote to `scripts/R/` when quality ≥ 80 and results are load-bearing for the paper.

---

## First-Session Check-in Protocol

For the next ~3 sessions, I will:
1. Pause at the end of each major phase of a plan and summarize.
2. Surface any judgment call I made, so Brett can flag if it's wrong.
3. Ask an AskUserQuestion when a fork is material (not for every micro-decision).
4. Run `/context-status` proactively when context crosses 60%, so we can `/clear` or compress deliberately rather than auto-compressing mid-task.

---

## Next Step

Brett provides task → I spec/plan if needed → Brett approves → I execute → Brett reviews summary. Loop.
