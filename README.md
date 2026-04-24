# Calibrating the Calibration Factors

**Authors:** Brett R. Gordon, Robert Moakler, Caio Waisman, Florian Zettelmeyer
**Status:** Early-stage research (2026-04)
**Companion paper:** *Predicted Incrementality by Experimentation (PIE)* — Gordon, Moakler, Zettelmeyer (2026).

---

## Project

Most advertisers run RCTs only intermittently. Between experiments, they rely on last-click attribution metrics. A common industry practice is to derive a **calibration factor** α — the ratio of a causal measure (from an RCT) to a last-click metric for the same campaign — and apply that multiplier to future, non-experimental campaigns to approximate incremental outcomes.

PIE (our companion paper) studies this from the *platform's* perspective: with thousands of RCTs, one can learn a flexible mapping from campaign features to causal effects. This paper takes the *single advertiser's* perspective: if you only have your own RCTs, how well can the calibration-factor approach work? When should you run your next RCT? How does a Bayesian decision-maker allocate between running RCTs and trusting learned α?

The four starting research questions (from the Meta–Kellogg proposal):

1. How consistently do calibration factors perform relative to raw last-click metrics?
2. Under what conditions can a calibration factor be transported across campaigns and over time? What are the guardrails?
3. When should an advertiser run a (first, or additional) RCT to refine α?
4. How does access to platform-supplied vertical-level priors change the above?

These will be refined in the first research-ideation session.

---

## Repository Layout

```text
paper/                  Manuscript (LaTeX, pdfLaTeX)
talks/                  Beamer decks for conferences/seminars (XeLaTeX)
scripts/R/              Simulation + analysis code
  ├── simulations/
  ├── analysis/
  └── utils/
Figures/                Generated figures
background_materials/   PIE paper, proposal, reference materials
explorations/           Sandbox for experimental work
quality_reports/        Plans, specs, session logs
templates/              Session-log, spec, skill templates
Bibliography_base.bib   Shared BibTeX
.claude/                Workflow configuration (rules, skills, agents)
CLAUDE.md               Workflow entry point for Claude Code
MEMORY.md               Cross-session learnings
```

---

## Building

### Paper (pdfLaTeX)

```bash
cd paper
pdflatex -interaction=nonstopmode paper.tex
BIBINPUTS=..:$BIBINPUTS bibtex paper
pdflatex -interaction=nonstopmode paper.tex
pdflatex -interaction=nonstopmode paper.tex
```

### Simulations

```bash
Rscript scripts/R/simulations/<script>.R
```

All R scripts set seed at the top (`set.seed(YYYYMMDD)`), use relative paths via `here::here()`, and follow conventions in `.claude/rules/r-code-conventions.md`.

---

## Workflow

This repo uses a structured Claude Code workflow forked from [pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow), adapted for a research-paper project. Key principles:

- **Plan first** for non-trivial tasks (saved to `quality_reports/plans/`).
- **Spec-then-plan** for ambiguous or multi-file tasks (saved to `quality_reports/specs/`).
- **Verify after** every task (compile, run, check output).
- **Paper is authoritative** — simulations feed the paper, not the other way around.
- **80/90/95 quality gates** — nothing commits below 80.

See `CLAUDE.md` for the workflow entry point and `.claude/WORKFLOW_QUICK_REF.md` for the day-to-day cheat sheet.

---

## License

MIT License. See `LICENSE`.
