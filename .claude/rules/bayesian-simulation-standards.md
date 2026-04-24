---
paths:
  - "scripts/**/*.R"
  - "explorations/**/*.R"
---

# Bayesian Simulation Standards

**Every Bayesian computation states its prior, likelihood, and posterior. Every MCMC run saves diagnostics.**

This rule expands on `r-code-conventions.md` §3 and `quality-gates.md` for the specific case of Bayesian work — which will dominate this project.

---

## 1. Prior Elicitation

Every prior is one of:

- **Conjugate and analytic** — document the closed form, not just the distribution name (e.g., "Gamma(α=2, β=1) on `a` ⇒ posterior is Gamma(α + Σ Y_t, β + Σ LC_t) under a Poisson likelihood").
- **Weakly-informative default** — cite the reference for the default (Gelman et al. 2008 for Cauchy(0, 2.5); Stan's "Prior Choice Recommendations" wiki for others).
- **Elicited from Brett or a PIE empirical summary** — document where the elicitation came from and save the elicitation rationale as a comment in the script.

**Never:** accept an rstan / brms default silently. Name it in the script, even if it's the default.

## 2. Likelihood Documentation

At the top of every Bayesian script, a comment states:

```r
# Model:
#   Y_t ~ Poisson(lambda_t)
#   lambda_t = a * LC_t
#   a ~ Gamma(alpha, beta)
#
# Closed-form posterior (Poisson-Gamma conjugate):
#   a | Y_{1:T}, LC_{1:T} ~ Gamma(alpha + sum(Y_t), beta + sum(LC_t))
```

If the likelihood is non-standard, cite the reference that justifies it.

## 3. MCMC Diagnostics (When Not Analytic)

When fitting via Stan / brms / cmdstanr, save ALL of:

- `R̂` for every parameter (block commit if any > 1.01).
- Bulk and tail `ESS` (block commit if any < 400 per chain).
- Trace plots for every top-level parameter (`bayesplot::mcmc_trace`).
- Posterior predictive checks (`bayesplot::ppc_dens_overlay` or `pp_check`).
- A summary of divergences, max tree depth hits, E-BFMI warnings.

Save as RDS + PDF in `output/diagnostics/` alongside the posterior draws. Never cite a posterior summary in the paper until diagnostics pass.

## 4. MC Error Reporting

Every posterior summary carries its Monte Carlo standard error:

```r
posterior_summary <- tibble(
  param   = "a",
  mean    = mean(draws_a),
  mc_se   = sd(draws_a) / sqrt(ess_bulk(draws_a)),
  q025    = quantile(draws_a, 0.025),
  q975    = quantile(draws_a, 0.975)
)
```

The MC SE goes into the paper's table footnote / caption, not just the script.

## 5. Conjugate Sanity Checks

Any time there's a conjugate analytic posterior available, run the MCMC AND the analytic and confirm they agree within 3 MC SEs on the posterior mean. Save the comparison in the diagnostics folder. This catches prior typos and likelihood misspecifications before they propagate into the paper.

## 6. Sequential / Sequential-Decision Subtlety

If the simulation mimics an advertiser running sequential RCTs with decisions between them:

- Posterior after RCT *t* must be conditioned on the *decision rule* that led to RCT *t+1* being run. Naive sequential updates are biased when RCT scheduling depends on the current posterior.
- Document the decision rule explicitly and model it in the likelihood (or state why the naive update is justified in your DGP).
- Cite the bandit / sequential-experiment literature if leaning on that machinery.

This is the single most common place a Bayesian-decision simulation goes subtly wrong.

## 7. Config Files for Big Sims

Large simulations get a config file:

```r
config <- list(
  seed         = 20260424,
  n_reps       = 10000,
  advertiser_n = 1000,
  lc_dgp       = "poisson_heterogeneous",
  a_truth_dist = list(name = "lognormal", meanlog = -1, sdlog = 0.5),
  prior        = list(name = "gamma", shape = 2, rate = 1)
)
saveRDS(config, here::here("output", sprintf("config_%s.rds", Sys.Date())))
```

The config is saved alongside the results so the run is fully reconstructible.

## 8. Checklist

```text
[ ] Prior named and (if not conjugate) justified
[ ] Likelihood written in a top-of-script comment
[ ] Conjugate closed form derived and cited when it exists
[ ] MCMC: R̂ < 1.01, ESS > 400/chain for all reported params
[ ] Posterior predictive checks saved as PDFs
[ ] MC SE reported alongside every posterior summary
[ ] Config saved as RDS alongside results
[ ] If sequential decisions drive RCT scheduling: decision rule modeled or explicitly defended
```
