# Constitutional Governance — Calibrating the Calibration Factors

**Five articles. Non-negotiable unless formally amended.**

This file distinguishes project principles that are *settled* from preferences that remain flexible. When Brett asks to deviate from an article, respond: *"Is this an amendment (permanent change) or a one-time override (logged in session log)?"*

---

## Article I — Paper Is the Authoritative Artifact

The paper (`paper/paper.tex`) is the canonical record of every claim, notation choice, and result. Simulations and talks derive from it.

**Why it matters:** Prevents divergence between "what the paper says" and "what the code produced" and "what Brett said in a talk." Historically the source of countless referee embarrassments in empirical papers.

**Exceptions:**

- Exploratory code in `explorations/` does not feed the paper until it graduates to `scripts/R/`.
- A *talk* may simplify or reorder paper content, but may not introduce a new substantive claim.

---

## Article II — Plan-First Threshold

Enter plan mode for any task that is:

- multi-file (>3 files touched), OR
- ambiguous (more than one reasonable interpretation of the request), OR
- likely to exceed 1 hour of work.

For ambiguous tasks, write a MUST/SHOULD/MAY spec before planning.

**Why it matters:** The template's own data suggests spec-then-plan reduces rework 30–50%. For a theoretical paper with simulation support, mid-implementation pivots are costly.

**Exceptions:**

- Exploration folder (`explorations/`) is fast-track: no plan needed, research-value check only.
- Single-line fixes (typos, obvious bugs) skip planning.

---

## Article III — Quality Gate 80 / 90 / 95

Nothing commits below 80/100. PRs require 90. 95 is submission-ready. Scoring rubric: `quality-gates.md`.

**Why it matters:** Below-threshold work becomes technical debt that compounds. For a paper, small errors snowball into confusing revisions and referee doubt.

**Exceptions:**

- `explorations/` uses 60/100.
- Brett can override with a justification logged in the session log under "Design Decisions."

---

## Article IV — Reproducibility by Default

Every result the paper cites must be reproducible from a fresh R session via a committed script.

Concretely:

- `set.seed()` called once at the top of every stochastic script (YYYYMMDD format).
- All paths via `here::here()`; no absolute paths.
- Bayesian results save posterior draws + diagnostics (R̂, ESS, trace, PPC) as RDS alongside the summary number.
- Numbers cited in the paper are written as TeX fragments by the R script — never hand-typed into the paper.

**Why it matters:** If a co-author, a referee, or Brett-in-six-months can't re-run the pipeline, the paper isn't finished. Marketing/econ journals increasingly require this.

**Exceptions:** None. Even toy examples get a seed and a script.

---

## Article V — Separation of Theory, Simulation, and Talks

Three artifact zones, each with its own quality bar and its own orchestrator:

- `paper/` — theoretical development, lit placement, empirical claims. Reviewed by `/review-paper`, proofreader, domain-reviewer.
- `scripts/R/` — simulations and analysis. Reviewed by `/review-r`, simple research orchestrator (`orchestrator-research.md`).
- `talks/` — conference / seminar Beamer decks. Reviewed by `/visual-audit`, slide-auditor.

**Why it matters:** Different artifacts fail in different ways. A simulation review that flags "no pedagogical arc" is noise; a paper review that flags "missing `bg = transparent`" is a category error. Keeping the zones and review rules separate prevents this.

**Exceptions:**

- Shared content (figures, bibliography) crosses zones; Article I governs which copy is authoritative.

---

## Amendment Process

1. Brett proposes amendment in a session log with rationale.
2. Discuss what breaks, what improves, and whether it's truly permanent.
3. If approved, update this file and append a `[LEARN:governance]` entry to `MEMORY.md`.

## Flexible Preferences (Not Articles)

These can vary by task without amendment:

- Prior choice in Bayesian work (conjugate vs. weakly-informative vs. elicited).
- Simulation `B` (replications): 2,000 default, 10,000 for coverage claims.
- Theme choices in figures (palette variant, legend position).
- Commit cadence (per-task vs. per-phase).
- Review agent priority order.
