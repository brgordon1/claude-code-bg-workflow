---
paths:
  - "paper/**/*.tex"
  - "talks/**/*.tex"
  - "scripts/**/*.R"
  - "Figures/**/*.R"
---

# Quality Gates & Scoring Rubrics

## Thresholds

- **80/100 = Commit** — good enough to save
- **90/100 = PR** — ready for co-author / advisor review
- **95/100 = Excellence** — submission-ready

## Paper (.tex) — manuscript

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | pdfLaTeX compilation failure | -100 |
| Critical | Undefined citation (`??` in PDF) | -15 |
| Critical | Equation typo (wrong symbol, missing subscript) | -15 |
| Critical | Notation inconsistency with `knowledge-base.md` | -10 |
| Major | Overfull hbox > 10pt | -5 |
| Major | Missing assumption in a theorem/claim | -10 |
| Major | Claim about PIE paper not supported by it | -10 |
| Minor | Awkward phrasing flagged by proofreader | -1 per instance |
| Minor | Long lines (>100 chars) | -1 (EXCEPT documented math formulas) |

## Talk deck (.tex) — Beamer

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | XeLaTeX compilation failure | -100 |
| Critical | Text overflow past frame | -10 |
| Major | TikZ label overlap | -5 |
| Major | Font size reduction | -1 per slide |
| Major | `\pause`/overlay commands used | -5 (see `no-pause-beamer.md`) |

## R scripts (.R)

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | Syntax errors | -100 |
| Critical | Hardcoded absolute paths | -20 |
| Critical | Bayesian: posterior diagnostics not saved (when sampling) | -20 |
| Major | Missing `set.seed()` | -10 |
| Major | Prior not documented (Bayesian work) | -10 |
| Major | MC error not reported alongside posterior summary | -5 |
| Major | Figure missing `bg = "transparent"` or palette mismatch | -5 |
| Major | Packages loaded inside functions rather than top-of-file | -3 |

## Enforcement

- **Score < 80:** Block commit. List blocking issues.
- **Score < 90:** Allow commit, warn. List recommendations.
- Brett can override with justification logged in the session log.

## Quality Reports

Generated **only at merge time**. Use `templates/quality-report.md` for format. Save to `quality_reports/merges/YYYY-MM-DD_[branch-name].md`.

## Tolerance Thresholds (Simulation & analytic comparisons)

| Quantity | Tolerance | Rationale |
|----------|-----------|-----------|
| Analytic benchmark vs. sim (point estimate) | 1e-6 | Numerical precision; tighten only if B is very large |
| Posterior mean vs. analytic posterior (conjugate case) | 3 × MC SE | Standard tolerance for sanity-checking MCMC against closed form |
| Coverage rate | ±0.01 | Assumes B ≥ 2000 MC reps; tighten to ±0.005 with B ≥ 10000 |
| Standard errors | < 5% relative | Bootstrap / clustering variation |
| Posterior R̂ | < 1.01 | Standard convergence bar; flag any chain failing |
| Effective sample size | > 400 per chain (bulk and tail) | Per Vehtari et al. (2021) recommendation |
