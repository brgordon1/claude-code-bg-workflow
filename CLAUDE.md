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

**As of 2026-04-27.**

| Artifact | Status | Next |
|----------|--------|------|
| Workflow configuration | DONE (commit `3c519fb`, PR #1 merged) | — |
| Research spec | **APPROVED 2026-04-27** at `quality_reports/specs/2026-04-24_research_spec_calibration_factors.md` (Codex adversarial review absorbed; D1–D8 + F1–F4 all resolved) | Propagate to `.claude/rules/knowledge-base.md` §1, §3, §4. Then begin Part A §A.1 closed-form derivation. |
| Research questions | 4 RQs with hypotheses H1–H4 formalized + sharpened | Propagate to `.claude/rules/knowledge-base.md` §1 |
| Literature review | **VERIFIED 2026-04-27** at `quality_reports/specs/2026-04-27_lit_review_part_a_positioning.md` (web tools enabled; 23 entries verified, 5 high-relevance new citations added incl. Blattberg 1979 ancestor + Huang-Ascarza-Israeli 2024 secondary scoop risk; 3 entries remain unverifiable) | Brett to decide on `WaismanGordon2025` PIE-cited bibkey (no public match found). Then ready to commit confirmed entries to `Bibliography_base.bib` when paper drafting begins. |
| Formal model (Part A §A.1) | Spec-ready (Normal-Normal, Bayes risk + tolerance band, precision-cost frontier specified) | Closed-form derivation of decision regions in `(s_0², tolerance, c)`-space |
| Simulations | Not started | Sanity-check the A.1 closed-form |
| Empirical (Part B) | Not started | After Meta data access confirmed; first task = descriptive distribution of single-RCT `â` in CL sample, with CL × Scaled-Lift overlap diagnostics |
| Paper draft | Not started | After Part A §A.1 |
| Talks | Not planned | — |

## Resumption Guide (if starting a fresh session)

Read in this order:

1. `CLAUDE.md` (this file) — project identity + current state.
2. `MEMORY.md` — resolved [LEARN] entries.
3. `quality_reports/specs/2026-04-24_research_spec_calibration_factors.md` — **the authoritative research spec**. Everything about the paper's scope, hypotheses, decision problem, and benchmarks is here.
4. `.claude/rules/knowledge-base.md` — notation registry (note: §1 research-questions registry and §4 assumptions are slightly pre-interview; spec supersedes until propagated).
5. `quality_reports/plans/snappy-rolling-pnueli.md` — the config-adaptation plan (historical reference).

Key decisions from the 2026-04-24 interview are reflected in the spec; don't re-litigate them unless Brett raises them. Six open questions remain, listed in spec §"Open Questions."
