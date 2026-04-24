---
paths:
  - "scripts/**/*.R"
  - "Figures/**/*.R"
  - "explorations/**/*.R"
---

# R Code Standards

**Standard:** Senior Principal Data Engineer + PhD researcher quality.

---

## 1. Reproducibility

- `set.seed()` called ONCE at the top of every stochastic script (YYYYMMDD format, e.g., `set.seed(20260424)`).
- All packages loaded at top via `library()` (not `require()`).
- All paths relative; use `here::here()` — never absolute.
- `dir.create(path, recursive = TRUE, showWarnings = FALSE)` before writing outputs.
- Session info saved alongside outputs when a result will be cited (`saveRDS(sessionInfo(), "output/session.rds")`).

## 2. Function Design

- `snake_case` naming, verb-noun pattern.
- Roxygen-style documentation for any function used in more than one script.
- Default parameters, no magic numbers.
- Named return values (lists or tibbles).

## 3. Domain Correctness — ad measurement & Bayesian

- **Calibration factor α (or `a` for single-advertiser version):** when fitting `Y = a · LC`, decide and document up front whether this is (i) a fixed-effects regression with known LC, (ii) a Bayesian posterior over `a` with prior `π(a)`, or (iii) a point estimate from a single RCT. The three are not interchangeable.
- **Last-click counts (LC):** are integer counts. Regressions on LC in log-space silently drop zero-conversion campaigns — flag and justify every time.
- **Campaign-level variance:** when pooling multiple campaigns, distinguish between within-campaign sampling variance (shrinks with campaign size) and between-campaign heterogeneity (does not). Failing to separate these is the classic meta-analysis error.
- **Bayesian updating with sequential RCTs:** if RCT t+1 is run *after* decisions were made using posterior from RCT 1..t, those decisions induce selection that breaks naive sequential updating. Flag this explicitly.
- **PIE notation:** when referring to concepts that PIE defines (α_r, τ_r, Ȳ_tr, etc.), use PIE's exact symbols. Our distinct symbols (`a`, `LC_t`, `π(a)`, etc.) are registered in `knowledge-base.md`.

## 4. Visual Identity — Kellogg / Northwestern

```r
# --- Kellogg palette ---
kellogg_purple  <- "#4E2A84"   # Primary
kellogg_gold    <- "#B6ACD1"   # Secondary / accent (soft)
accent_gray     <- "#525252"
positive_green  <- "#15803d"
negative_red    <- "#b91c1c"
```

### Custom Theme

```r
theme_kellogg <- function(base_size = 12) {
  theme_minimal(base_size = base_size) +
    theme(
      plot.title       = element_text(face = "bold", color = kellogg_purple),
      plot.subtitle    = element_text(color = accent_gray),
      plot.caption     = element_text(color = accent_gray, size = rel(0.85), hjust = 0),
      legend.position  = "bottom",
      panel.background = element_rect(fill = "transparent", color = NA),
      plot.background  = element_rect(fill = "transparent", color = NA)
    )
}
```

### Figure Dimensions

- **Paper figures:** `ggsave(..., width = 6.5, height = 4, units = "in", bg = "transparent", device = cairo_pdf)` (matches PIE paper `\textwidth = 6.5in`).
- **Talk figures:** `ggsave(..., width = 10, height = 5, units = "in", bg = "transparent")`.

Always save as PDF for the paper (vector). PNG only for web / README previews.

## 5. RDS Data Pattern

Heavy computation saves RDS; the paper and figures load pre-computed data:

```r
saveRDS(result, here::here("output", "descriptive_name.rds"))
```

If a number from an RDS is cited in the paper, also write a TeX fragment the paper can `\input{}`:

```r
writeLines(
  sprintf("\\newcommand{\\postmeanA}{%0.3f}", mean(posterior_a)),
  here::here("paper", "fragments", "post_mean_a.tex")
)
```

## 6. Common Pitfalls

| Pitfall | Impact | Prevention |
|---------|--------|------------|
| Missing `bg = "transparent"` | White box in paper PDF | Always include in every `ggsave()` |
| Hardcoded absolute paths | Breaks on co-author's machine | Use `here::here()` |
| `require()` silently succeeds if package missing | Silent failure downstream | Use `library()`; fails fast |
| `rstan` / `brms` default priors on scale parameters | Bias in small samples | Always specify `prior =` explicitly; document in `knowledge-base.md` |
| Dropping zero-count rows before log-transforming | Biased regression | Model as count (Poisson/NB) or add offset; don't drop |
| Running one chain only | No R̂ diagnostic possible | Always `chains = 4` minimum |
| Reporting posterior mean without MC SE | Overstates precision | Always show `mean ± MC-SE` or at least ESS |

## 7. Line Length & Mathematical Exceptions

**Standard:** lines ≤ 100 characters.

**Exception:** mathematical formulas may exceed 100 chars **if** (i) breaking harms readability (e.g., influence functions, Bayesian update formulas, matrix ops), AND (ii) an inline comment explains the math, AND (iii) the line is in a numerically intensive section.

Long lines in non-math code: minor penalty (−1 to −2 per line).
Long lines in documented math sections: no penalty.

## 8. Code Quality Checklist

```text
[ ] library() at top; no require()
[ ] set.seed() once at top (YYYYMMDD)
[ ] All paths via here::here()
[ ] Functions documented with Roxygen
[ ] Figures: transparent bg, Kellogg palette, explicit width/height
[ ] RDS saved for every computed object cited later
[ ] Bayesian: prior documented, diagnostics saved, MC SE reported
[ ] Comments explain WHY not WHAT
```
