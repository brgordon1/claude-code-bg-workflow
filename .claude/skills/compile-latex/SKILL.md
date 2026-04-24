---
name: compile-latex
description: Compile a LaTeX source file (paper uses pdfLaTeX; talk deck uses XeLaTeX). 3-pass + bibtex.
argument-hint: "[path to .tex file, e.g., paper/paper.tex or talks/neurips2026.tex]"
allowed-tools: ["Read", "Bash", "Glob"]
---

# Compile LaTeX

Compile a LaTeX source file with full citation resolution (3 passes + bibtex).

## Engine Selection

- Files in `paper/`: use **pdfLaTeX** (the PIE paper's convention).
- Files in `talks/`: use **XeLaTeX** (Beamer deck with custom fonts).

## Steps

1. **Parse `$ARGUMENTS`** to extract the directory and filename (strip `.tex` if present).

2. **Compile with the appropriate engine:**

   **Paper (pdfLaTeX):**

   ```bash
   cd paper
   pdflatex -interaction=nonstopmode paper.tex
   BIBINPUTS=..:$BIBINPUTS bibtex paper
   pdflatex -interaction=nonstopmode paper.tex
   pdflatex -interaction=nonstopmode paper.tex
   ```

   **Talk deck (XeLaTeX):**

   ```bash
   cd talks
   xelatex -interaction=nonstopmode DECKNAME.tex
   BIBINPUTS=..:$BIBINPUTS bibtex DECKNAME
   xelatex -interaction=nonstopmode DECKNAME.tex
   xelatex -interaction=nonstopmode DECKNAME.tex
   ```

3. **Check the log for blocking issues:**
   - `! LaTeX Error` (must be zero)
   - `LaTeX Warning: Citation` (missing citation)
   - `LaTeX Warning: Reference` (missing `\ref`)
   - `Overfull \hbox (> 10.0pt)` (investigate each)

4. **Open the PDF** to confirm it renders:

   ```bash
   open paper/paper.pdf          # macOS
   # xdg-open paper/paper.pdf    # Linux
   ```

5. **Report:**
   - Compile success/failure
   - Citation warnings (count and keys)
   - Overfull hbox count
   - PDF page count

## Why 3 passes?

1. First pass: creates `.aux` with citation keys.
2. `bibtex`: reads `.aux`, generates `.bbl`.
3. Second pass: incorporates bibliography.
4. Third pass: resolves all cross-references with final page numbers.
