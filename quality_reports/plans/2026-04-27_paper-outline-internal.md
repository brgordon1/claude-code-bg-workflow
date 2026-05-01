# Paper Outline — Calibrating the Calibration Factors

**Status:** DRAFT — for Brett's reaction and edits
**Date:** 2026-04-27
**Purpose:** Internal-use roadmap for the rest of the paper, beyond the Introduction. Reflects the approved spec (D1–D8 + F1–F4) and the three-regime framing introduced in the Introduction draft.

---

## Section 1 — Introduction (drafted)

`paper/sections/01_introduction.tex`. ~2 pages, 5 paragraphs (problem → what we do → three regimes + theoretical/empirical preview → contribution + lit → roadmap).

---

## Section 2 — Decision-Theoretic Framework

**Goal:** Formalize the advertiser's RCT-or-not decision under Bayesian updating, derive the closed-form decision rule, and characterize comparative statics.

**Subsections:**

- **2.1 Setup.** Bayesian advertiser; calibration factor `α > 0`; observation equation `τ̂_t = τ_t + ε_t`, `ε_t ~ N(0, σ²(c))`; reuse mechanism `τ̂^report_t = â · LC_t` for non-RCT periods. State A1–A10 + A2' + A3' from the spec compactly.
- **2.2 Prior structure and the three regimes.** Define `α | Type A ~ π_A`, `α | Type B ~ π_B`, `α | Type C ~ π_C`. Type A: own-RCT-derived posterior (high precision after first RCT). Type B: noisy Scaled-Lift estimate (low precision). Type C: vertical-level platform prior (lowest precision). Map regime → prior `(m_0, s_0²)`.
- **2.3 One-shot decision (A.1).** Closed-form decision rule under Normal-Normal conjugacy. Key result: a proposition stating that the advertiser runs the RCT iff prior variance exceeds a threshold function of `(tolerance, c, baseline_conv_rate)`. Decision regions visualizable in `(s_0², tolerance, c)`-space. Sufficient-statistic reduction: posterior `(m_t, s_t²)` is the entire state.
- **2.4 Sequential decision (A.2).** Backward induction on `(m_t, s_t²)`. Diminishing-returns property (H2): demonstrate the value of the second RCT is bounded above by a factor of the first. How platform-prior informativeness shifts the optimal schedule.
- **2.5 Comparative statics by regime.** Compare optimal RCT-or-not decisions across Type A/B/C as a function of `(c, tolerance)`. Identify regions where: (i) Type A advertisers stop running additional RCTs, (ii) Type B advertisers should run their first own-RCT, (iii) Type C advertisers should/shouldn't.
- **2.6 Robustness / extensions** (light treatment): truncated-Normal prior; threshold-regret loss; segment-allocation loss; brief discussion of what changes.

**Deliverables:** 1–2 propositions; 2 figures (one-shot decision regions; sequential VoI by regime); ~6–8 pages.

---

## Section 3 — Data and Institutional Setting

**Goal:** Describe Meta CL and SL data, define the empirical estimator, document overlap and selection.

**Subsections:**

- **3.1 Meta Conversion Lift (CL).** Sample, advertiser self-selection, study-cell-outcome structure, advertiser/campaign metadata fields.
- **3.2 Meta Scaled Lift (SL).** Platform-run experiments, design implications for precision (per advertiser, lower power than CL by construction), how it differs from CL on selection.
- **3.3 Constructing single-RCT calibration factors.** `â_r = τ̂_r / LC_r` at the study-cell-outcome level; aggregation to advertiser-level `â_i`; how we handle multi-cell, multi-outcome studies.
- **3.4 Sample composition and overlap.** Distribution of CL and SL studies across verticals, advertiser sizes, regions. Diagnostics for the CL × SL common support assumption (F4: confirm conditioning observables `X` are pre-RCT-observable).
- **3.5 Three-regime population definitions.** Operationalize Type A/B/C from data: which advertisers fall into each regime, sample sizes, descriptive moments.

**Deliverables:** 1 sample-construction figure; 2 tables (sample summary; Type A/B/C population sizes); ~4–5 pages.

---

## Section 4 — Empirical Results

**Goal:** Estimate the distribution of calibration-factor accuracy and the value of additional RCTs by regime; document the selection gap.

**Subsections:**

- **4.1 Distribution of single-RCT calibration factors.** Pool `{â_r}` across CL studies. Show mean, dispersion, dispersion conditional on advertiser observables. (Descriptive — no decision-theoretic claims yet.)
- **4.2 Calibration-based reports vs. held-out RCTs.** For advertisers with ≥ 2 RCTs: train `â` on one, evaluate on the other. Report MSE and the share within tolerance bands `{5%, 10%, 20%, 50%}`. Headline result for H1.
- **4.3 Value of additional RCTs by regime.** Empirical VoI profile — MSE reduction from first/second/third own-RCT, by Type A/B/C. Headline result for H2 (diminishing returns) and H3 (platform-prior gain). Three-regime decomposition is the central empirical exhibit.
- **4.4 Selection analysis: CL-only vs. CL + SL.** Compare `{â}` distributions under propensity-reweighted CL vs. CL + SL. Document the selection gap (H4). Sensitivity bounds (Tan-Rosenbaum) for departures from conditional ignorability (F3).
- **4.5 Robustness.** Prior misspecification sensitivity (per F3); intercept term (A7 robustness); subsample stability across years and verticals.

**Deliverables:** 4–6 figures (accuracy distribution; tolerance-band acceptance rates; VoI by regime; selection-gap distribution; sensitivity bounds); 3–4 tables; ~10–12 pages.

---

## Section 5 — Decision Quality and Managerial Implications

**Goal:** Translate accuracy results into managerial decision-quality terms — what would advertisers actually decide differently?

**Subsections:**

- **5.1 Tolerance-band acceptance rates.** Share of calibration-based reports inside tolerance bands at managerial thresholds. (Operationalizes "good enough" empirically.)
- **5.2 Disagreement rates relative to held-out RCTs.** PIE-§6-style analysis adapted to advertiser-level: share of advertiser-period reports where the calibration-based report and the held-out RCT lead to different go/no-go conclusions on a managerial threshold (e.g., ROAS > target).
- **5.3 Cost-benefit of running a first own-RCT by regime.** Combine §4.3 VoI estimates with the decision-theoretic framework from §2: at what RCT cost `c` is it cost-justified for Type A vs. Type B vs. Type C advertisers?
- **5.4 Implications for platform measurement strategy.** Brief — given the three-regime evidence, when should the platform invite an advertiser to run a CL test, when should the platform rely on Scaled Lift coverage, and when is a vertical-level prior sufficient? (This is where the *reframing* of advertiser RCT infrequency could appear, **conditional on the empirical results supporting it.**)

**Deliverables:** 2 figures (disagreement rates; cost-benefit by regime); ~4–5 pages.

---

## Section 6 — Conclusion

**Goal:** Summarize findings, state the scope of the contribution, flag open questions and limitations.

**Subsections:**

- **6.1 Summary of findings.** Empirical, theoretical, three-regime.
- **6.2 Limitations.** Single platform; advertiser-level α stable assumption (A3); no characterization of actual (vs. optimal) advertiser behavior; deferred extensions (F1: credibility-weighted prior; F2: within-advertiser RCT campaign selection).
- **6.3 Implications for future work.** Multi-platform extensions; positive-vs-normative gap; campaign-level decision-making.

**~2 pages.**

---

## Appendices

- **A. Proofs** for §2 propositions.
- **B. Robustness tables.**
- **C. Data construction details** — variable definitions, multi-cell handling, vertical taxonomy.
- **D. Computational details** — backward-induction algorithm, simulation parameter sweeps.

---

## Open structural questions for Brett

1. **Section 2 length.** 6–8 pages might be heavy for a paper that is half empirical. Could collapse 2.5 (comparative statics) into 2.3/2.4 with a table; could push 2.6 to an appendix. Your call on theoretical density.
2. **Lit review placement.** PIE has a separate Section 2 ("Relationship to Existing Literature") even though the intro already positions the work. We currently fold lit into the intro's contribution paragraph. If you want a separate Related Work section, it would slot here as Section 2; the framework would shift to Section 3. Trade-off: separate section gives room for richer engagement with neighbors (Blattberg, Feit-Berman, Huang-Ascarza-Israeli, the surrogate / bandit literature) but adds 2–3 pages.
3. **Section 5 vs. §4.3 redundancy.** The cost-benefit-by-regime analysis in §5.3 is closely tied to the VoI analysis in §4.3. Could merge them into one expanded §4.3 ("Value of RCTs and decision implications") and have §5 focus only on disagreement rates and platform implications. Cleaner but loses some narrative separation between "what's in the data" and "what should advertisers do."
4. **Where the reframing claim lives.** Currently held back from the Introduction (per your direction — premature without results). Most natural homes are §5.4 (where the empirical evidence is in hand) and §6.1 (in the summary). Confirm we want it there and not in the contribution paragraph.
5. **Empirical placeholders.** §4 has 4–6 figures and 3–4 tables. Once you have a sense of the dataset's scale and which descriptive results you want to anchor, I can draft a placeholder figure-list with specific axes / units so the empirical pipeline has a concrete target.

---

*This document supersedes the spec's "Suggested Next Steps" §3 list. The spec's modeling/empirical commitments (D1–D8, F1–F4) flow into specific sections above.*
