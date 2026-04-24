# CLAUDE.MD — Calibrating the Calibration Factors

**Project:** Calibrating the Calibration Factors
**Authors:** Brett R. Gordon, Robert Moakler, Caio Waisman, Florian Zettelmeyer
**Lead:** Brett R. Gordon (<b-gordon@kellogg.northwestern.edu>)
**Institution:** Kellogg School of Management, Northwestern University
**Branch:** main
**Companion paper:** PIE (Gordon, Moakler, Zettelmeyer, 2026) — see `background_materials/main2026-04-01.tex`

---

## What This Project Is

A research paper that asks: **how should a single advertiser learn and apply their own calibration factor α** — the multiplier that converts last-click conversion counts (LC) into incremental lift (Y) via `Y = α·LC` — using only their own RCTs? PIE assumes a platform with thousands of RCTs; this paper studies the small-n advertiser problem, with a Bayesian-learning / decision-theoretic lens. See `.claude/rules/knowledge-base.md` for the research questions registry and notation.

---

## Core Principles

- **Plan first** — enter plan mode before non-trivial tasks; save plans to `quality_reports/plans/`.
- **Spec-then-plan** — for ambiguous or >3-file tasks, write a MUST/SHOULD/MAY spec in `quality_reports/specs/` before planning.
- **Verify after** — compile the paper / run the sim / check the output at the end of every task.
- **Paper is the authoritative artifact.** Simulations generate figures and tables that flow into the paper, not the other way around.
- **Quality gates** — 80 to commit, 90 for PR, 95 excellence. Nothing ships below 80.
- **[LEARN] tags** — when corrected, append `[LEARN:category] wrong → right` to `MEMORY.md`.
- **Rigor over speed.** Brett has been explicit: structured, precise, rigorous, even if slower.

---

## Folder Structure

```text
meta-pie4/
├── CLAUDE.md                    # This file
├── MEMORY.md                    # Project-specific [LEARN] entries
├── README.md                    # Project README
├── Bibliography_base.bib        # Shared BibTeX (paper + talks)
├── .claude/                     # Rules, skills, agents, hooks, personal memory
├── paper/                       # The manuscript (LaTeX, pdfLaTeX)
│   ├── paper.tex                # Main file
│   ├── preamble.tex             # Shared macros
│   └── sections/                # Section subfiles (as the paper grows)
├── talks/                       # Beamer decks for conferences/seminars (XeLaTeX)
├── scripts/
│   └── R/                       # Simulation + analysis code
│       ├── simulations/
│       ├── analysis/
│       └── utils/               # Shared helpers, ggplot theme
├── Figures/                     # Generated figures (PDF for paper, PNG/SVG for talks)
├── background_materials/        # PIE paper, proposal, reference materials
├── explorations/                # Sandbox for experimental work (fast-track workflow)
├── templates/                   # Session-log, spec, skill templates
└── quality_reports/             # Plans, specs, session logs, merge reports
```

---

## Commands

```bash
# Paper compile (pdfLaTeX)
cd paper && pdflatex -interaction=nonstopmode paper.tex
BIBINPUTS=..:$BIBINPUTS bibtex paper
pdflatex -interaction=nonstopmode paper.tex
pdflatex -interaction=nonstopmode paper.tex

# Talk deck compile (XeLaTeX, if Preambles/ exists)
cd talks && xelatex -interaction=nonstopmode deck.tex

# R simulations
Rscript scripts/R/simulations/<name>.R

# Quality score
python3 scripts/quality_score.py paper/paper.tex
```

---

## Quality Thresholds

| Score | Gate | Meaning |
|-------|------|---------|
| 80 | Commit | Good enough to save |
| 90 | PR | Ready for co-author / advisor review |
| 95 | Excellence | Submission-ready |

---

## Skills Quick Reference

**Research & writing:**

| Command | What it does |
|---------|--------------|
| `/interview-me [topic]` | Interactive interview to formalize a research idea |
| `/research-ideation [topic]` | Structured research questions + empirical strategies |
| `/lit-review [topic]` | Literature search + synthesis + gap identification |
| `/review-paper [file]` | Manuscript review (structure, econometrics, referee objections) |
| `/validate-bib` | Cross-reference citations vs. `Bibliography_base.bib` |
| `/proofread [file]` | Grammar / typo / overflow review (proposes, does not apply) |
| `/devils-advocate` | Challenge design decisions before committing |

**Analysis & code:**

| Command | What it does |
|---------|--------------|
| `/data-analysis [dataset]` | End-to-end R pipeline with publication-ready output |
| `/review-r [file]` | R code quality review (includes math-line exception) |
| `/compile-latex [file]` | 3-pass compile + bibtex |

**Talks (when building decks):**

| Command | What it does |
|---------|--------------|
| `/visual-audit [file]` | Beamer layout / overflow / font audit |
| `/slide-excellence [file]` | Multi-agent slide review |

**Workflow meta:**

| Command | What it does |
|---------|--------------|
| `/commit [msg]` | Stage, commit, PR, merge |
| `/learn [skill-name]` | Extract a discovery into a persistent skill |
| `/context-status` | Show session health + context usage |
| `/deep-audit` | Repository-wide consistency audit |

---

## Custom Macros (paper)

See `paper/preamble.tex` when it's written in Phase 5. Placeholder for now:

| Macro | Expansion | Use |
|-------|-----------|-----|
| `\lc` | `\text{LC}` | Last-click count |
| `\calib` | `\alpha` | Calibration factor |
| `\prior` | `\pi` | Prior |
| `\post` | `p(\cdot \mid \mathcal{D})` | Posterior |
| `\voi` | `\text{VoI}` | Value of information |

(Added as the paper is drafted; not yet in place.)

---

## Current Project State

| Artifact | Status | Next |
|----------|--------|------|
| Workflow configuration | **IN PROGRESS** (2026-04-24) | Finish five-phase adaptation |
| Research questions | Proposal bullets only | `/interview-me` + `/research-ideation` |
| Literature review | Not started | `/lit-review` on calibration factors, Bayesian ad measurement |
| Formal model | Not started | After ideation |
| Simulations | Not started | After model sketched |
| Paper draft | Not started | After model + first sims |
| Talks | Not planned | — |
