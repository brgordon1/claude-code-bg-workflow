---
paths:
  - "paper/**"
  - "talks/**"
  - "scripts/**"
  - "Figures/**"
---

# Task Completion Verification Protocol

**At the end of EVERY task, verify the output works.** Non-negotiable.

## For the paper (`paper/paper.tex`)

1. Compile:
   ```bash
   cd paper && pdflatex -interaction=nonstopmode paper.tex
   BIBINPUTS=..:$BIBINPUTS bibtex paper
   pdflatex -interaction=nonstopmode paper.tex
   pdflatex -interaction=nonstopmode paper.tex
   ```
2. Grep the log for blocking issues:
   - `! LaTeX Error` — must be zero
   - `LaTeX Warning: Citation` — must be zero (missing citation)
   - `LaTeX Warning: Reference` — must be zero (missing `\ref`)
   - `Overfull \hbox (> 10.0pt)` — investigate each
3. Open the PDF and sanity-check the first rendered page plus any section(s) touched.
4. Report: pages rendered, issues found, what was verified.

## For a talk deck (`talks/*.tex`)

1. Compile with XeLaTeX (three passes + bibtex).
2. Check for overfull hboxes, overfull vboxes, font warnings.
3. Open the PDF to confirm slides render.

## For R scripts (`scripts/R/**`)

1. Run from a fresh session: `Rscript scripts/R/path/to/script.R`. No manual environment setup.
2. Verify output files exist and have non-zero size (RDS, PDF figures, TeX-fragment files).
3. For Bayesian / MCMC scripts: confirm diagnostics were saved (R̂, ESS, trace plots). Flag any chain failing R̂ < 1.01 or ESS > 400.
4. Spot-check a headline number against an analytic benchmark or prior run.

## For figures (`Figures/**`)

1. Open the PDF — must open in the default viewer without warnings.
2. Read 1–2 figures' source scripts to confirm they use the Kellogg palette, `bg = "transparent"`, explicit dimensions, and a caption-ready title.

## Verification Checklist

```text
[ ] Compile / run succeeded
[ ] No blocking errors in log / stderr
[ ] Output file(s) exist and are the right size
[ ] Opened / inspected to confirm visual correctness
[ ] Reported results to Brett
```

## Common pitfalls (ours)

| Pitfall | Mitigation |
|---------|-----------|
| Paper compiles but citation is undefined (`[??]` in PDF) | Always do the full 3-pass + bibtex cycle; grep the log for "Citation" warnings |
| Figure updated but paper still shows old version | Clean build: `rm paper/paper.pdf paper/*.aux` then recompile |
| Simulation number in paper doesn't match latest RDS | Always regenerate the TeX fragment (or `\input{...}` shortcut) from the RDS; never hard-code |
| Script runs interactively but fails under `Rscript` | Always test with `Rscript` before declaring done |
