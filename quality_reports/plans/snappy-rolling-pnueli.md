# Plan: Adapt Workflow Template for "Calibrating the Calibration Factors"

**Date:** 2026-04-24
**Status:** DRAFT — awaiting user approval
**Estimated scope:** ~20 files touched, ~1–2 hours of autonomous work after approval

---

## Context

This repo was forked from `pedrohcgs/claude-code-my-workflow`, which is opinionated toward **PhD lecture-course production** (Beamer → Quarto → GitHub Pages). Brett is starting a **research paper** titled *"Calibrating the Calibration Factors"* — a companion / counterpoint to the PIE paper. Where PIE assumes a platform has thousands of RCTs, this paper asks how a **single advertiser** with only their own RCTs should learn and apply calibration factors (α) that map last-click counts to incremental lift, likely through a Bayesian-learning and decision-theoretic lens.

**Why the template needs real adaptation, not a find-and-replace:**

1. **Wrong artifacts.** The template assumes lectures; we need a LaTeX paper, R simulations, and occasional Beamer talks — not numbered lectures deployed to GitHub Pages.
2. **Wrong orchestrator fit.** The default multi-round slide-review loop is overkill for simulation scripts and premature for draft paper sections. The simpler research orchestrator (`orchestrator-research.md`) already exists and should become the default.
3. **Empty knowledge base.** The notation registry, symbol table, and anti-pattern list are template placeholders. With a paper this theoretically heavy, a populated knowledge base prevents notation drift and is the single biggest quality lever.
4. **Template-dev baggage.** `guide/`, the meta template README, the meta-governance rule, and MEMORY.md entries about "template forking" are irrelevant for a working paper and just burn context.

The fork's plan-first workflow, quality gates, R conventions, session logging, and paper review skills (`/review-paper`, `/lit-review`, `/research-ideation`, `/interview-me`, `/review-r`, `/data-analysis`) are all **genuinely useful** and stay.

---

## Requirements Specification

### Objective

Reshape the repo so that opening a fresh Claude session on any future task produces plans, file layouts, and review agents that match a theoretical + simulation-heavy marketing paper — **not** a PhD course deck.

### MUST Have (Non-Negotiable)

- [ ] **M1** `CLAUDE.md` reflects the project: name, institution (Kellogg / Northwestern), paper-oriented folder structure, realistic "Current State" table, no lecture tables.
- [ ] **M2** Folder structure restructured for a paper: `paper/`, `talks/`, `scripts/R/`, `Figures/`, `background_materials/` kept. `Quarto/`, `docs/`, `guide/`, `master_supporting_docs/`, and the empty `Slides/`/`Preambles/`/`Figures/` scaffolding removed or consolidated. No orphan references to removed folders in any config.
- [ ] **M3** `knowledge-base-template.md` (renamed to `knowledge-base.md`) populated with **notation from the PIE paper** (α, τ, Y_tr, Y_cr, LC, ε, etc.) and the **new concepts specific to this paper** (single-advertiser α̂, prior/posterior over α, decision rule, value of information of one more RCT).
- [ ] **M4** `constitutional-governance.md` created in `.claude/rules/` with 5 articles fitting this project (paper is authoritative artifact; plan-first threshold; 80/90/95 quality gates; reproducibility via `set.seed` + clean paper compile; separation of theory/sim/talk code).
- [ ] **M5** Lecture/Quarto-specific rules removed: `beamer-quarto-sync.md`, `single-source-of-truth.md` (replaced), `verification-protocol.md` (rewritten for paper+R, not slides), `no-pause-beamer.md` kept for talks.
- [ ] **M6** Lecture/Quarto-specific skills removed: `/deploy`, `/qa-quarto`, `/translate-to-quarto`, `/create-lecture`, `/pedagogy-review`. CLAUDE.md Skills table updated.
- [ ] **M7** Lecture/Quarto-specific agents removed: `beamer-translator`, `quarto-critic`, `quarto-fixer`, `pedagogy-reviewer`. `domain-reviewer` re-written for **causal ad measurement + Bayesian decision theory**.
- [ ] **M8** `WORKFLOW_QUICK_REF.md` populated with Brett's non-negotiables: rigor over speed, publication-ready visuals, Kellogg palette, Bayesian/decision-theoretic correctness, set.seed conventions.
- [ ] **M9** MEMORY.md cleared of template-authoring entries and seeded with project-specific [LEARN] entries. Personal-memory file initiated at `.claude/state/personal-memory.md` with user-profile learnings (role, preferences).
- [ ] **M10** README.md replaced with a project-specific README (title, one-paragraph description, folder map, how to compile paper / run sims). The template's fork-promotion README is archived.
- [ ] **M11** `.claude/settings.json` allow-list pruned of `quarto render` and irrelevant entries.
- [ ] **M12** Everything still works: no path-scoped rule points to a deleted folder; no skill references a deleted agent; no CLAUDE.md link is broken.

### SHOULD Have (Preferred)

- [ ] **S1** `r-code-conventions.md` updated with Northwestern / Kellogg palette (primary purple `#4E2A84`) and ad-measurement / Bayesian-specific pitfalls (e.g., "don't silently drop zero-conversion campaigns from log-space regressions; `rstan`/`brms` prior choice for α", etc.).
- [ ] **S2** A new rule `bayesian-simulation-standards.md` (path-scoped to `scripts/R/**`) codifying: prior elicitation must be documented, posterior diagnostics (R̂, ESS, trace) saved as artifacts, MC error reported for all estimates, every sim has a seed and a config file.
- [ ] **S3** `quality-gates.md` gets tolerance thresholds tuned for Bayesian MC work (posterior means within MC-error bounds, coverage ± 0.01 with explicit B).
- [ ] **S4** PIE paper (`main2026-04-01.tex`) stays in `background_materials/` as the canonical reference source, but the key modeling equations and notation get **extracted** into the knowledge base so Claude doesn't have to re-read the 100+ KB TeX every session.
- [ ] **S5** `templates/` pruned of slide-only templates; `skill-template.md` and `requirements-spec.md` retained.

### MAY Have (Optional, If Time)

- [ ] **O1** An `explorations/` scaffold with one README describing the first planned sandbox ("bayesian-prior-sensitivity") so the folder isn't empty when we start iterating.
- [ ] **O2** A `paper/` skeleton with `paper.tex`, a custom preamble inheriting from PIE's style, and a `sections/` subfolder placeholder.
- [ ] **O3** A minimal `scripts/R/utils/theme_kellogg.R` with the custom ggplot theme so we don't reinvent it on the first figure.
- [ ] **O4** A `.claude/hooks/` review — the existing hooks (notify, protect-files, pre-compact, post-compact-restore, context-monitor, verify-reminder, log-reminder) likely all still work; I'll audit them and note any that referenced deleted paths.

### Clarity Status

| Aspect | Status | Notes |
|--------|--------|-------|
| Project title in CLAUDE.md | **CLEAR** | "Calibrating the Calibration Factors" (short: "Calibration Factors") |
| Institution | **CLEAR** | Kellogg School of Management, Northwestern University — pulled from user email + PIE paper authorship |
| Artifacts produced | **CLEAR** | Paper (LaTeX) + R/simulations + occasional talks (confirmed) |
| Folder restructuring | **CLEAR** | Restructure for a paper project (confirmed) |
| First substantive task after adaptation | **CLEAR** | `/research-ideation` + `/interview-me` to formalize research questions (confirmed) |
| Bibliography source | **ASSUMED** | Start with empty `Bibliography_base.bib` and grow as we cite. If Brett has a Zotero library export, we drop it in. |
| Paper compiles with XeLaTeX or pdfLaTeX? | **ASSUMED** | PIE paper uses vanilla LaTeX (`\documentclass[11pt]{article}`). I'll assume pdfLaTeX for the paper, XeLaTeX for talk decks (Beamer template uses XeLaTeX). |
| Keep or delete `master_supporting_docs/` | **ASSUMED** | Consolidate into `background_materials/` — same purpose, user already seeded the latter. |
| Keep or delete `guide/` and template README | **ASSUMED** | Remove. This is no longer a template-for-others; it's Brett's working paper repo. Template-dev meta-governance rule also retired. |
| "Just do it" threshold for first few sessions | **ASSUMED** | More check-ins, as Brett requested. I'll surface intermediate steps in the session log and pause for confirmation at each of the five phases below. |

### Success Criteria

1. `grep -r "LectureN\|Lecture01\|Lecture02\|qa-quarto\|translate-to-quarto" CLAUDE.md .claude/` returns **zero hits** for this-project files (hits inside background_materials/ PIE paper don't count).
2. Every path in `.claude/rules/*.md` `paths:` frontmatter resolves to a folder that exists.
3. Every skill referenced in CLAUDE.md's Skills table exists in `.claude/skills/`.
4. Every agent referenced in any skill exists in `.claude/agents/`.
5. MEMORY.md is empty or contains only project-specific, non-template entries.
6. I can answer "what's this project about?" from CLAUDE.md + MEMORY.md + knowledge-base alone, without reading background_materials.
7. Fresh simulated session: Brett says "run a pilot simulation of an advertiser learning α over 3 RCTs" → Claude reads path-scoped `scripts/R/**` rules (r-code-conventions, orchestrator-research, bayesian-simulation-standards if added, knowledge-base) and produces a working script without asking "what notation should I use?"

---

## Approach

I'll execute in **five phases**. For the first session, I'll pause at the end of each phase and show you what changed before continuing — this is the "more check-ins while you learn the workflow" mode you asked for.

### Phase 1 — Project identity & CLAUDE.md

Files touched: `CLAUDE.md`, `.claude/WORKFLOW_QUICK_REF.md`, `MEMORY.md`, `.claude/state/personal-memory.md` (new), `README.md` (replacement).

Fill placeholders, write project-specific content, clear template-dev memory, seed personal memory with user profile (role: senior marketing/econometrics researcher at Kellogg; preferences: structured + rigorous + publication-ready; collaboration mode: contractor with frequent check-ins early on).

### Phase 2 — Folder restructure

Remove: `Quarto/`, `docs/`, `guide/`, `Preambles/` (recreate if Phase 5 needs it), `Slides/` (migrated to `talks/` if any content exists — currently empty), `master_supporting_docs/` (merged into `background_materials/`).

Create: `paper/`, `talks/` (empty scaffold), `scripts/R/` (empty scaffold).

Keep: `Figures/`, `Bibliography_base.bib`, `background_materials/`, `explorations/`, `templates/`, `quality_reports/`.

### Phase 3 — Rules, skills, agents pruning and rewriting

**Rules removed:** `beamer-quarto-sync.md`, `meta-governance.md` (the template dual-nature rule — no longer applies).

**Rules rewritten:** `single-source-of-truth.md` (paper is authoritative, not Beamer), `verification-protocol.md` (paper compile + sim reproducibility, not slide deploy), `knowledge-base-template.md` → `knowledge-base.md` (populated, renamed).

**Rules kept as-is:** `plan-first-workflow.md`, `orchestrator-protocol.md`, `orchestrator-research.md`, `session-logging.md`, `quality-gates.md` (minor tuning), `r-code-conventions.md` (palette + pitfalls added), `replication-protocol.md` (still useful for replicating PIE's moments before extending), `tikz-visual-quality.md`, `no-pause-beamer.md`, `pdf-processing.md`, `proofreading-protocol.md`, `exploration-folder-protocol.md`, `exploration-fast-track.md`.

**Rules added:** `constitutional-governance.md` (5 articles, per M4), optionally `bayesian-simulation-standards.md` (per S2).

**Skills removed:** `/deploy`, `/qa-quarto`, `/translate-to-quarto`, `/create-lecture`, `/pedagogy-review`, `/extract-tikz` (likely — can re-add if we build complex TikZ figures).

**Skills kept:** `/compile-latex`, `/proofread`, `/visual-audit`, `/review-r`, `/slide-excellence`, `/validate-bib`, `/devils-advocate`, `/commit`, `/lit-review`, `/research-ideation`, `/interview-me`, `/review-paper`, `/data-analysis`, `/learn`, `/context-status`, `/deep-advocate`, `/deep-audit`.

**Agents removed:** `beamer-translator`, `quarto-critic`, `quarto-fixer`, `pedagogy-reviewer`.

**Agents rewritten:** `domain-reviewer` — becomes a **causal ad measurement + Bayesian decision theory reviewer**, with five review lenses (derivation correctness for Bayesian updates; assumption sufficiency for identification of α; decision-theoretic coherence; consistency with PIE paper notation; external validity / transportability claims).

**Agents kept:** `proofreader`, `r-reviewer`, `tikz-reviewer`, `slide-auditor`, `verifier`.

### Phase 4 — Knowledge base population (the highest-leverage piece)

Extract from the PIE paper (`background_materials/main2026-04-01.tex`):

- **Notation registry:** α_r, τ_r, τ̂_r, Ȳ_tr, Ȳ_cr, N_tr, N_cr, ε_tr, ε_cr, Z_i^r, D_i^r, G_τ, G_α, R, 𝓡, f(·;θ), and the PIE paper's definition of calibration factor footnote.
- **Symbol reference** with meanings and where each was introduced.
- **New notation for our paper** (first pass, to be refined with /interview-me): a (single-advertiser calibration factor), LC_t (last-click count in period t), Y_t (realized lift in period t when an RCT is run), π(a) (prior), p(a | data_t) (posterior), U(a, LC, decision) (value function), VoI (value of one more RCT).
- **Research questions registry** mapping the four proposal questions to working labels.
- **Connection table**: which PIE-paper objects correspond to which single-advertiser objects — this prevents accidental notation collision.

### Phase 5 — Settings, hooks audit, verification

- Prune `.claude/settings.json` allow-list: remove `quarto render *`, anything else tied to removed skills.
- Audit the 7 hooks; ensure none reference deleted paths. (Hooks currently reference `$CLAUDE_PROJECT_DIR` and internal script logic — likely clean, but worth verifying.)
- Run the success-criteria checks (M12 / success criteria 1–6).
- Save a session log to `quality_reports/session_logs/2026-04-24_initial-config-adaptation.md`.

---

## Critical files (reference list)

| File | Action |
|------|--------|
| `CLAUDE.md` | Rewrite |
| `MEMORY.md` | Clear + reseed |
| `README.md` | Rewrite |
| `.claude/WORKFLOW_QUICK_REF.md` | Fill in |
| `.claude/settings.json` | Prune allow-list |
| `.claude/rules/knowledge-base-template.md` | Rename → `knowledge-base.md`, populate |
| `.claude/rules/constitutional-governance.md` | Create |
| `.claude/rules/single-source-of-truth.md` | Rewrite |
| `.claude/rules/verification-protocol.md` | Rewrite |
| `.claude/rules/r-code-conventions.md` | Add palette + Bayesian pitfalls |
| `.claude/rules/beamer-quarto-sync.md` | Delete |
| `.claude/rules/meta-governance.md` | Delete |
| `.claude/rules/bayesian-simulation-standards.md` | Create (SHOULD) |
| `.claude/agents/domain-reviewer.md` | Rewrite for ad measurement + Bayesian |
| `.claude/agents/{beamer-translator,quarto-critic,quarto-fixer,pedagogy-reviewer}.md` | Delete |
| `.claude/skills/{deploy,qa-quarto,translate-to-quarto,create-lecture,pedagogy-review,extract-tikz}/` | Delete |
| `.claude/state/personal-memory.md` | Create, seed with user profile |
| `Quarto/`, `docs/`, `guide/`, `Preambles/`, `master_supporting_docs/`, `Slides/` | Delete |
| `paper/`, `talks/`, `scripts/R/` | Create scaffolds |
| `templates/` | Prune slide-only templates |

---

## Verification

After Phase 5, I'll run these checks and report results:

1. `find .claude -name '*.md' -exec grep -l 'Quarto\|Lecture0\|qa-quarto\|beamer-quarto-sync' {} \;` — expect empty.
2. For each file in `.claude/rules/*.md` with `paths:` frontmatter, verify the path pattern matches at least one existing folder (or intentionally points to a not-yet-created one like `paper/`).
3. `ls .claude/skills/` vs CLAUDE.md Skills table — 1:1 match.
4. `ls .claude/agents/` vs every `subagent_type` reference across skills — 1:1 match.
5. Dry-run mental test: "If a fresh Claude session opens and the user says _'draft section 2 of the paper on Bayesian learning of α'_, does the CLAUDE.md + path-scoped rules for `paper/**` guide it correctly?" — walk through and fix gaps.
6. Simulated "first task" rehearsal: "If the user runs `/research-ideation`, does it produce useful output given the current knowledge base?"

---

## Open questions (none block this plan)

All three forks are resolved from your earlier answers. Two ASSUMED items I want to flag:

- I'm consolidating `master_supporting_docs/` into `background_materials/` (same purpose, and you already seeded the latter with the PIE paper + proposal). If you want them separate, say so before Phase 2.
- I'm retiring the template's `guide/` folder and fork-promotion README. If you'd prefer to keep them for reference (they document the workflow philosophy — good reading), I'll move them to `background_materials/template_docs/` instead of deleting. Default: retire.

---

## Next steps after this plan is executed

Per your answer, the first substantive task is **research ideation**: use `/interview-me` + `/research-ideation` to turn the proposal's four questions into testable hypotheses and a research strategy. That session will produce the first entries in the knowledge base's *research questions registry* and set up the structure for subsequent simulation / modeling work.
