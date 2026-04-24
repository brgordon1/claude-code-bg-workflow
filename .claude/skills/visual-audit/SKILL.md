---
name: visual-audit
description: Visual layout audit of a Beamer talk deck — overflow, font consistency, box fatigue, TikZ label issues, spacing. Use before giving a talk.
argument-hint: "[path to talks/*.tex]"
allowed-tools: ["Read", "Grep", "Glob", "Write", "Task"]
---

# Visual Audit of a Talk Deck

Audit a Beamer talk deck for visual layout issues.

## Steps

1. **Read the talk file** specified in `$ARGUMENTS` (typically `talks/<name>.tex`).

2. **Compile with XeLaTeX** and capture the log:

   ```bash
   cd talks && xelatex -interaction=nonstopmode $DECK.tex
   ```

   Grep for `Overfull \hbox`, `Overfull \vbox`, font warnings.

3. **Launch the `slide-auditor` agent** to audit every slide for:
   - **OVERFLOW:** Content exceeding frame boundaries; text running off the bottom; tables or equations too wide.
   - **FONT CONSISTENCY:** Inline `\footnotesize` / `\tiny` overuse; inconsistent sizes across similar frames.
   - **BOX FATIGUE:** 2+ colored boxes (`keybox`, `highlightbox`, etc.) on one frame; decorative boxes used for transitional remarks.
   - **SPACING:** Missing `\vspace{-Xem}` adjustments; list blank-line consolidation; `fig-align` on plots.
   - **TIKZ:** Label overlaps, off-frame labels, low-contrast colors (use `tikz-reviewer` agent too if TikZ-heavy).
   - **OVERLAY COMMANDS:** `\pause`, `\only`, `\uncover`, `\onslide` — **forbidden** by `no-pause-beamer.md`.

4. **Produce a report** organized by slide with severity and specific fix recommendations.

5. **Save report** to `quality_reports/[deckname]_visual_audit_[YYYY-MM-DD].md`.

## Spacing-first Fix Priority

1. Reduce vertical spacing with `\vspace{-Xem}`.
2. Consolidate lists (remove blank lines between items).
3. Move displayed equations inline where possible.
4. Reduce image/TikZ scale.
5. **Last resort:** font reduction (never below `\footnotesize`).

## Report Format

```markdown
### Frame: "[Title]" (page N)

- **Issue:** [description]
- **Severity:** High / Medium / Low
- **Recommendation:** [specific fix following spacing-first priority]
```
