---
name: slide-excellence
description: Multi-agent review of a Beamer talk deck (visual, proofreading, and TikZ/substance if relevant). Use before presenting.
argument-hint: "[path to talks/*.tex]"
allowed-tools: ["Read", "Grep", "Glob", "Write", "Task"]
context: fork
---

# Slide Excellence Review

Comprehensive multi-agent review of a talk deck. Agents analyze in parallel; results are synthesized.

## Steps

### 1. Identify the File

Parse `$ARGUMENTS` as a path under `talks/`. Confirm the file exists and is a `.tex`.

### 2. Run Review Agents in Parallel

**Agent 1: Visual Audit** (`slide-auditor`)

- Overflow, font consistency, box fatigue, spacing, image paths.
- Save: `quality_reports/[deck]_visual_audit_[YYYY-MM-DD].md`

**Agent 2: Proofreading** (`proofreader`)

- Grammar, typos, consistency (notation vs. `knowledge-base.md`), citations.
- Save: `quality_reports/[deck]_proofread_[YYYY-MM-DD].md`

**Agent 3: TikZ Review** (`tikz-reviewer`) — only if the deck contains TikZ

- Label overlaps, geometric accuracy, visual semantics.
- Save: `quality_reports/[deck]_tikz_review_[YYYY-MM-DD].md`

**Agent 4: Substance Review** (`domain-reviewer`) — optional, for technical talks

- Assumption sufficiency, derivation correctness, PIE-notation consistency.
- Save: `quality_reports/[deck]_substance_review_[YYYY-MM-DD].md`

### 3. Synthesize Combined Summary

```markdown
# Slide Excellence Review: [deck]

## Overall Quality Score: [EXCELLENT / GOOD / NEEDS WORK / POOR]

| Dimension | Critical | Medium | Low |
|-----------|----------|--------|-----|
| Visual / Layout | | | |
| Proofreading | | | |
| TikZ | | | |
| Substance | | | |

### Critical Issues (Immediate)

### Medium Issues (Next Revision)

### Recommended Next Steps
```

## Quality Score Rubric

| Score | Critical | Medium | Meaning |
|-------|----------|--------|---------|
| Excellent | 0–2 | 0–5 | Ready to present |
| Good | 3–5 | 6–15 | Minor refinements |
| Needs Work | 6–10 | 16–30 | Significant revision |
| Poor | 11+ | 31+ | Major restructuring |
