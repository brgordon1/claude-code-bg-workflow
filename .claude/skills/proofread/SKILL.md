---
name: proofread
description: Run the proofreading protocol on paper or talk files. Checks grammar, typos, overflow, consistency, and academic writing quality. Produces a report without editing files.
argument-hint: "[filename, folder, or 'all']"
allowed-tools: ["Read", "Grep", "Glob", "Write", "Task"]
---

# Proofread Paper or Talk Files

Run the mandatory proofreading protocol. Produces a report of all issues found WITHOUT editing any source files.

## Steps

1. **Identify files to review:**
   - If `$ARGUMENTS` is a specific filename or path: review that file only
   - If `$ARGUMENTS` is `paper`: review everything in `paper/`
   - If `$ARGUMENTS` is `talks`: review everything in `talks/`
   - If `$ARGUMENTS` is `all`: review all `.tex` files in `paper/` and `talks/`

2. **For each file, launch the proofreader agent** that checks for:

   **GRAMMAR:** Subject-verb agreement, articles (a/an/the), prepositions, tense consistency
   **TYPOS:** Misspellings, search-and-replace artifacts, duplicated words
   **OVERFLOW:** Overfull hbox (LaTeX), margin violations
   **CONSISTENCY:** Citation format, notation vs. `.claude/rules/knowledge-base.md`, terminology
   **ACADEMIC QUALITY:** Informal language, missing words, awkward constructions

3. **Produce a detailed report** for each file listing every finding with:
   - Location (line number or section)
   - Current text (what's wrong)
   - Proposed fix (what it should be)
   - Category and severity

4. **Save each report** to `quality_reports/[filename]_proofread_[YYYY-MM-DD].md`.

5. **IMPORTANT: Do NOT edit any source files.**
   Only produce the report. Fixes are applied separately after user review (proofreading-protocol.md Phases 2 and 3).

6. **Present summary** to the user:
   - Total issues found per file
   - Breakdown by category
   - Most critical issues highlighted
