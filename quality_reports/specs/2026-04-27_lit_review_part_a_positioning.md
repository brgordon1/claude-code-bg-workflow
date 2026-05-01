# Literature Review: Positioning "Calibrating the Calibration Factors"

**Date:** 2026-04-27
**Status:** DRAFT for Brett's review (verification pass complete)
**Lead:** Brett R. Gordon
**Companion paper:** PIE (Gordon, Moakler, Zettelmeyer 2026)
**Spec under review:** `quality_reports/specs/2026-04-24_research_spec_calibration_factors.md`

---

## Verification Pass — 2026-04-27

A second pass was run with WebSearch and WebFetch enabled to verify the standing-knowledge draft. Summary of changes:

### Confirmed and now `[VERIFY]`-free

The following entries were verified against publisher / journal / arXiv / SSRN sources and the BibTeX entries below have been updated:

- **Lewis & Rao 2015** (QJE 130(4): 1941–1973). Note: published title is **"The Unfavorable Economics of Measuring the Returns to Advertising"** — the working-paper title we had ("On the Near Impossibility…") was changed at acceptance. We need to cite the published title.
- **Feit & Berman 2019** (Marketing Science 38(6): 1038–1058). Confirmed exactly.
- **Allcott 2015** (QJE 130(3): 1117–1165). Confirmed exactly.
- **Gordon, Moakler & Zettelmeyer 2023** ("Close Enough?"; Marketing Science 42(4): 768–793) — was previously `lift2` with VERIFY flags.
- **Gordon, Zettelmeyer, Bhargava & Chapsky 2019** (MS 38(2): 193–225). Confirmed exactly.
- **Gordon, Jerath, Katona, Narayanan, Shin & Wilbur 2021** (Journal of Marketing 85(1): 7–25). Confirmed exactly.
- **Johnson 2023** ("Inferno"; J. Economics & Management Strategy 32(3): 469–490). Confirmed venue and pages.
- **Johnson, Lewis & Nubbemeyer 2017** ("Ghost Ads"; JMR 54(6): 867–884). Confirmed exactly.
- **Lewis & Reiley 2014** ("Online Ads and Offline Sales"; QME 12(3): 235–266). Confirmed.
- **Lewis, Reiley & Rao 2011** ("Here, There, and Everywhere"; WWW 2011 pp. 157–166). Note author order is **Reiley, Rao, Lewis** in the SSRN/conference version; verify Brett's preferred citation order.
- **Russo & Van Roy 2018** (Operations Research 66(1): 230–252). Confirmed.
- **Chick & Frazier 2012** (Management Science 58(3): 550–569). Confirmed.
- **Berman 2018** (Marketing Science 37(5): 771–792). Confirmed.
- **Vivalt 2020** (JEEA 18(6): 3045–3089). Confirmed.
- **Hotz, Imbens & Mortimer 2005** (J. Econometrics 125(1–2): 241–270). Confirmed.
- **Athey & Wager 2021** (Econometrica 89(1): 133–161). Confirmed.
- **DellaVigna & Pope 2018** (JPE 126(6): 2410–2456). Confirmed.
- **Andrews & Kasy 2019** (AER 109(8): 2766–2794). Confirmed.
- **Bareinboim & Pearl 2016** (PNAS 113(27): 7345–7352). Confirmed.
- **Imbens & Angrist 1994** (Econometrica 62(2): 467–475). Confirmed.
- **Heckman 1979** (Econometrica 47(1): 153–161). Standard reference.
- **Heckman & Vytlacil 2005** (Econometrica 73(3): 669–738). Standard reference.
- **Barajas, Akella, Holtan & Flores 2016** (Marketing Science 35(3): 465–483). Confirmed.

### Changed materially

- **Misra, Schwartz & Abernethy 2019** — *not* "Misra, Schwartz, and Abbring" as in v1. Third author is **Jacob Abernethy** (Georgia Tech, computer science), not Jaap Abbring. First author is **Kanishka Misra** (UC San Diego), distinct from Sanjog Misra (Chicago). Marketing Science 38(2): 226–252.
- **Hitsch, Misra & Zhang 2024** (QME 22(2): 115–168). The published version added **Walter Zhang** as third author and appeared in QME June 2024. The 2018 SSRN working paper had only Hitsch and Misra, so v1's "Hitsch-Misra 2018 working paper" claim was technically defensible but incorrect for the published version we should cite.
- **Pearl & Bareinboim** — multiple papers exist; the most useful single reference for our purposes is **Bareinboim & Pearl 2014** ("External Validity: From do-calculus to transportability across populations," *Statistical Science* 29(4): 579–595), which is the canonical journal-form statement. The 2011 AAAI paper (`r372`) introduced the formalism; the 2016 PNAS paper is the data-fusion summary. We should cite Bareinboim & Pearl (2014) as the primary transportability reference.
- **Surrogate Index (Athey, Chetty, Imbens, Kang)** — was NBER WP 2019; *Review of Economic Studies* accepted 2025 (advance article via DOI 10.1093/restud/rdaf087). Cite the published RES version.
- **Lewis & Wong "Incrementality Bidding & Attribution"** — verified as **2018, SSRN 3129350**, presented at KDD 2017; affiliation is **Netflix** (and now arXiv 2208.12809, 2022). Working paper, not peer-reviewed.
- **Amazon Ads Multi-Touch Attribution paper** — author list is **Lewis, Zettelmeyer, Gordon, Garib, Hermle, Perry, Romero, Schnaidt** (2025, arXiv 2508.08209). **Brett is a co-author** — flag this so the lit review's "industry deployments" framing acknowledges the personal involvement.

### Newly found and high-relevance (not in v1)

The standing-knowledge pass missed these. Each is added below in a "New citations found in verification pass" subsection.

- **Blattberg, Robert C. 1979.** "The Design of Advertising Experiments Using Statistical Decision Theory." *Journal of Marketing Research* 16(2): 191–202. — **The closest precedent for our paper that v1 missed entirely.** Bayesian decision theory applied directly to the design of advertising experiments. Forty-five years old, but a direct intellectual ancestor we must cite.
- **Schwartz, Bradlow & Fader 2017.** "Customer Acquisition via Display Advertising Using Multi-Armed Bandit Experiments." *Marketing Science* 36(4): 500–522. — Bandit-style ad-experimentation in marketing; a Thread-C VoI complement to Misra-Schwartz-Abernethy 2019.
- **Yang, Eckles, Dhillon & Aral 2024.** "Targeting for Long-Term Outcomes." *Management Science* (published 2023/2024 online). — Surrogate-outcome targeting in marketing experiments; relevant for the Part A "loss = downstream regret" extension.
- **Huang, Ascarza & Israeli 2024.** "Incrementality Representation Learning: Synergizing Past Experiments for Intervention Personalization." HBS Working Paper 24-076 / SSRN 4859809. — Pools past experiments to predict heterogeneous causal effects, awarded 2024 Rao ISMS dissertation prize. The closest *recent* methodological neighbor: pools experiments analogously to how the platform-prior step in our Part B pools cross-advertiser RCTs. Important to differentiate.
- **Robyn paper** — **Engelhardt, Wang, Pekka et al. 2024**, "Packaging Up Media Mix Modeling: An Introduction to Robyn's Open-Source Approach," arXiv 2403.14674. The actual academic paper for Robyn (rather than just the GitHub) — replaces the placeholder we had.
- **Kerman, Wang & Vaver 2017** ("Estimating Ad Effectiveness using Geo Experiments in a Time-Based Regression Framework"; Google Research). The TBR/geo-experiment paper that backs Google's calibration story; replaces the v1 placeholder for "Wang et al. geo experiments."
- **Gechter 2023** — "Generalizing the Results from Social Experiments: Theory and Evidence from India," *Journal of Business & Economic Statistics* 42(2). Confirmed venue.
- **Bareinboim & Pearl 2014** (Statistical Science 29(4): 579–595) — cleaner journal-form transportability reference than the 2011 AAAI paper.
- **Inference in Auctions / Waisman-Gordon 2025** — **could not verify a paper with this exact title**. The closest match is Bugni-Wang (arXiv 2311.09972, *not* Waisman-Gordon). PIE bibkey `WaismanGordon2025` may refer to a different working paper of Brett's. **FLAG: Brett to confirm exact title and venue, possibly substituting the Coey-Larsen-Sweeney-Waisman 2018 paper instead.**

### Still unverifiable (kept `[VERIFY]`)

- **Runge MMM** — `runge_mmm` bibkey from PIE. Could not locate a published paper by Runge specifically on MMM-with-lift-test calibration; the relevant practitioner literature is dense but the academic anchor is unclear. **Flag for Brett: was this a working paper that has since been retitled, or a paper outside our search results?**
- **Sapp et al. (Google TBR)** — could not find a paper authored "Sapp" on time-based regression. The actual authors of the Google TBR paper are **Kerman, Wang, and Vaver** — substituting that entry.
- **Coalition for Innovative Media Measurement (CIMM) / MASB / MMA priorities reports** — practitioner-side documents; not searched in detail because they're not academic citations and would only enter as `\citet{cimm2023report}`-style misc entries. Brett can drop these in directly when needed.

---

## Important caveat on sourcing (revised)

The bibliography file `Bibliography_base.bib` is currently empty (header only). The entries in the BibTeX appendix below have been verified against journal websites, NBER, SSRN, arXiv, and Google Scholar via WebSearch in the 2026-04-27 verification pass. Entries marked `[VERIFY]` could not be fully resolved and require Brett's input. All other entries are ready to commit.

The goal of this review is positioning, not exhaustive coverage. Each topic is structured as: (i) a curated short list of citations, (ii) a synthesis paragraph, (iii) the gap our paper fills, and (iv) the closest neighbors and how we differ. A consolidated BibTeX appendix is at the end.

---

## TOPIC 1 — Value of Information (VoI) in applied Bayesian ad measurement

### 1.1 Core citations

1. **Lewis, Randall A., and Justin M. Rao (2015).** "The Unfavorable Economics of Measuring the Returns to Advertising." *Quarterly Journal of Economics* 130 (4): 1941–1973. — The single most cited statement of the *power* problem in advertising RCTs: outcomes have an order of magnitude more variance than ad effects, so credibly estimating ROI requires sample sizes that are economically prohibitive for many advertisers. The de facto motivation for any "should I run this RCT" decision in our setting. (Note: the working-paper title — "On the Near Impossibility of Measuring the Returns to Advertising" — is what most readers remember; the published title is what we cite.)
2. **Gordon, Brett R., Florian Zettelmeyer, Neha Bhargava, and Dan Chapsky (2019).** "A Comparison of Approaches to Advertising Measurement: Evidence from Big Field Experiments at Facebook." *Marketing Science* 38 (2): 193–225. — Establishes the gap between observational/last-click estimates and RCT estimates at the platform that is *the* Meta data source for this paper. Reference benchmark we are implicitly arguing against in H1 (calibration may be "good enough" sometimes) and explicitly cite to motivate why advertisers face a calibration problem.
3. **Gordon, Brett R., Robert Moakler, and Florian Zettelmeyer (2023).** "Close Enough? A Large-Scale Exploration of Non-Experimental Approaches to Advertising Measurement." *Marketing Science* 42 (4): 768–793. — Direct predecessor paper from this team, showing that even sophisticated observational methods (DML, SPSM with deep features) fail to recover RCT-grade incrementality. Strengthens the motivation for our paper: if observational methods can't substitute for RCTs, then the only practical "RCT-light" option is calibration of an attributed metric, and the calibration factor `α` becomes the central object of inferential interest.
4. **Gordon, Brett R., Kinshuk Jerath, Zsolt Katona, Sridhar Narayanan, Jiwoong Shin, and Kenneth C. Wilbur (2021).** "Inefficiencies in Digital Advertising Markets." *Journal of Marketing* 85 (1): 7–25. — Review of digital ad measurement inefficiencies. Provides the framing that measurement is itself a market friction whose value is partly informational.
5. **Johnson, Garrett A. (2023).** "Inferno: A Guide to Field Experiments in Online Display Advertising." *Journal of Economics & Management Strategy* 32 (3): 469–490. — Recent review of advertising field experiments; canonical statement of the practical hurdles (cost, design, statistical power) advertisers face. Argues that running RCTs everywhere is not realistic — the empirical regularity our paper aims to *rationalize* rather than condemn.
6. **Johnson, Garrett A., Randall A. Lewis, and Elmar I. Nubbemeyer (2017).** "Ghost Ads: Improving the Economics of Measuring Online Ad Effectiveness." *Journal of Marketing Research* 54 (6): 867–884. — The foundational eligibility-based design that makes RCTs roughly 10x cheaper to run. Major recent advance on the *cost* side of our cost-benefit calculus; if ghost ads collapse `c`, the VoI calculation tilts toward "run more RCTs."
7. **Lewis, Randall A., and David H. Reiley (2014).** "Online Ads and Offline Sales: Measuring the Effect of Retail Advertising via a Controlled Experiment on Yahoo!" *Quantitative Marketing and Economics* 12 (3): 235–266. — Methodological precedent for the high-power, high-cost RCT that Lewis–Rao 2015 then critiques as economically infeasible at scale. Together, this pair defines the regime in which our paper operates.
8. **Reiley, David H., Justin M. Rao, and Randall A. Lewis (2011).** "Here, There, and Everywhere: Correlated Online Behaviors Can Lead to Overestimates of the Effects of Advertising." *Proceedings of WWW 2011* pp. 157–166. — Establishes the activity-bias problem that motivates calibration in the first place: last-click and similar attributed metrics systematically overstate causal lift because exposure correlates with online activity. This is the *reason* `α ≠ 1`.
9. **Raiffa, Howard, and Robert Schlaifer (1961).** *Applied Statistical Decision Theory.* Harvard Business School. — The canonical Bayesian-decision-theoretic formulation of "should I sample more?", complete with closed-form expected-value-of-sample-information (EVSI) under conjugate priors. Direct intellectual ancestor of Part A §A.1.
10. **Blattberg, Robert C. (1979).** "The Design of Advertising Experiments Using Statistical Decision Theory." *Journal of Marketing Research* 16 (2): 191–202. — **(Newly added in verification pass.)** Bayesian decision theory applied directly to advertising experiments — i.e., this is *the* foundational marketing-side precedent for the question we are asking. Forty-five years old, but the closest published thing to "should an advertiser run this RCT, given prior beliefs and cost?" at the time of writing. We must cite this prominently and explain how the modern data and the calibration-factor reuse mechanism (A3) change the answer.
11. **Chick, Stephen E., and Peter I. Frazier (2012).** "Sequential Sampling with Economics of Selection Procedures." *Management Science* 58 (3): 550–569. — Modern Bayesian sequential VoI in operations / decision analysis. Closer to ours in style than Raiffa–Schlaifer because it explicitly treats per-sample cost vs. expected loss reduction. Provides the technical scaffolding for §A.2 finite-horizon if we want to import a result rather than re-derive.
12. **Russo, Daniel J., and Benjamin Van Roy (2018).** "Learning to Optimize via Information-Directed Sampling." *Operations Research* 66 (1): 230–252. — Modern bandit / active-learning treatment of "when is another exploratory pull worth it." Bridges the marketing problem to the contemporary CS/ML active-learning toolkit.
13. **Misra, Kanishka, Eric M. Schwartz, and Jacob Abernethy (2019).** "Dynamic Online Pricing with Incomplete Information Using Multiarmed Bandit Experiments." *Marketing Science* 38 (2): 226–252. — Direct example in marketing of dynamic experimentation with cost-of-experimentation explicitly modeled. (Note: first author is *Kanishka* Misra — UC San Diego — not Sanjog Misra; third author is Jacob Abernethy — not Jaap Abbring.) The closest-in-spirit marketing-side bandit paper to ours, though the *decision* (price) is different from ours (incrementality estimate for a report).
14. **Schwartz, Eric M., Eric T. Bradlow, and Peter S. Fader (2017).** "Customer Acquisition via Display Advertising Using Multi-Armed Bandit Experiments." *Marketing Science* 36 (4): 500–522. — **(Newly added.)** Bandit-style ad experimentation deployed in a live field experiment at a retail bank. Methodologically adjacent: balances exploration-exploitation in display advertising under a budget. Differs from us in that the action is which ad to show next, not whether to elevate a campaign to RCT status.
15. **Hitsch, Günter J., Sanjog Misra, and Walter Zhang (2024).** "Heterogeneous Treatment Effects and Optimal Targeting Policy Evaluation." *Quantitative Marketing and Economics* 22 (2): 115–168. — Decision-theoretic evaluation of targeting policies using experimental data; relevant to our extension where the loss function is regret on a downstream action rather than squared error on the report.
16. **Yang, Jeremy, Dean Eckles, Paramveer Dhillon, and Sinan Aral (2024).** "Targeting for Long-Term Outcomes." *Management Science* (forthcoming/online 2023). — **(Newly added.)** Surrogate-outcome targeting in a churn-management field experiment. Relevant for the Part A program-ROAS extension where the loss is downstream regret on a long-run outcome rather than `α`-estimation error.
17. **Feit, Eleanor M., and Ron Berman (2019).** "Test & Roll: Profit-Maximizing A/B Tests." *Marketing Science* 38 (6): 1038–1058. — Asks "what's the optimal *size* of an A/B test, given that the test itself has profit consequences?" Structurally the closest published paper to our problem; the difference is that they hold "we will run the test" fixed and choose `n`, while we hold sample size roughly fixed (per-RCT cost lumpy) and choose whether to run at all. **Highest scoop-risk neighbor.**
18. **Huang, Ta-Wei, Eva Ascarza, and Ayelet Israeli (2024).** "Incrementality Representation Learning: Synergizing Past Experiments for Intervention Personalization." HBS Working Paper 24-076; SSRN 4859809. — **(Newly added.)** Pools past marketing experiments via representation learning to predict heterogeneous causal effects of interventions — analogous in spirit to the platform-prior construction step in our Part B. Awarded the 2024 Rao ISMS dissertation prize. **Second-highest scoop-risk neighbor**, especially for Part B's pooling/prior-construction methodology. We need to differentiate clearly.

### 1.2 Synthesis

Three threads anchor the VoI literature relevant to this paper. **Thread A** (Lewis, Rao, Reiley, Johnson, Gordon-Zettelmeyer-Bhargava-Chapsky, Gordon-Moakler-Zettelmeyer) documents the empirical fact that advertising RCTs are simultaneously the only credible measurement option *and* prohibitively expensive at the precision managers need; the literature stops at that diagnosis without giving the advertiser a normative decision rule for when to settle for less-than-RCT measurement. **Thread B** (Raiffa-Schlaifer; Chick-Frazier; Russo-Van Roy) supplies the formal apparatus — expected value of sample information, Bayesian sequential design, information-directed sampling — but lives almost entirely outside marketing. **Thread C** (Blattberg 1979; Feit-Berman; Misra-Schwartz-Abernethy; Schwartz-Bradlow-Fader; Hitsch-Misra-Zhang; Huang-Ascarza-Israeli) is the small set of marketing papers that *do* embed Bayesian decision-theoretic VoI machinery, but they treat the decision-with-experimentation as a unit — test-and-roll, bandit-bidding, or representation-learning over many past experiments — rather than asking the *binary* question of whether to experiment given that the alternative is a calibration-based report. The literature collectively assumes either (i) you will run the RCT and is concerned with its design (Thread A and Thread C's test-and-roll lineage), or (ii) you have the decision-theoretic machinery in hand without grounding it in advertiser practice (Thread B). Nobody in marketing has formalized the advertiser-perspective question Brett's spec poses: "given my prior (own and platform-supplied), my expected RCT cost, and my tolerance for managerial error, should I run an RCT *at all* this period?"

The verification pass strengthened this synthesis in one important way: **Blattberg (1979)** is the paper we should be measured against for whether the *core question* is novel. Blattberg framed advertising experiment design as a Bayesian decision problem over 45 years ago. Two things have changed since: (i) advertisers can no longer feasibly run a portfolio of internal RCTs at the volume Blattberg envisioned, because outcome variance has grown faster than ad-effect signal-to-noise (Lewis-Rao 2015); and (ii) platforms like Meta now possess thousands of cross-advertiser RCTs that could in principle inform an individual advertiser's prior — a structural data asymmetry that did not exist in 1979. Our paper is thus best positioned as Blattberg's question, posed in 2026's data regime.

### 1.3 Gap

The unfilled niche is the **single-advertiser Bayesian VoI for the RCT-or-not decision under a calibration-factor reporting regime**. Specifically:

- The advertiser's loss is squared error of the *retrospective report* `α̂·LC` against the unobserved counterfactual `τ`, not regret on a forward decision. This is a non-standard loss in the literature — it is the *measurement loss*, which managers actually care about because that's what the CFO asks about.
- The decision is binary (run / don't run) with a fixed lumpy cost `c`, not a continuous sample size choice.
- The prior is potentially informed by a *platform-supplied* hierarchical prior built on selection-corrected cross-advertiser data — an option Blattberg 1979 and Raiffa–Schlaifer never entertained because they assumed a single decision-maker with no platform.
- The diminishing-returns claim (H2: "second RCT is rarely worth it") is novel as a quantitative result for ad measurement.

### 1.4 Closest scoop risks and differentiation

- **Feit–Berman 2019 (Test & Roll).** Closest published paper structurally. Differs because (a) their loss is downstream rollout profit, not measurement error of a retrospective report; (b) they choose `n` inside one test, we choose run/skip across multiple periods; (c) we explicitly nest a platform prior. Differentiation language: "Test & Roll prescribes the optimal size *of* an experiment; we ask whether the experiment is worth running at all in a regime where the alternative is a calibrated last-click report."
- **Huang–Ascarza–Israeli 2024 (IRL).** Pools past experiments to predict heterogeneous causal effects via representation learning. Methodologically the closest *recent* paper to our platform-prior construction. Differs in (a) target — they predict downstream individual-level causal effects; we estimate the advertiser-level scalar `α`; (b) decision — they personalize interventions, we decide whether to run another RCT; (c) loss — they evaluate downstream policy regret; we evaluate measurement-error of a calibration report. We must cite IRL prominently and differentiate explicitly.
- **Blattberg 1979.** The 45-year-old precedent that asked the same conceptual question. Differs in (a) data regime — modern Meta-scale outcome variance changes the answer; (b) reuse mechanism — calibration-factor reuse across non-RCT periods is a 21st-century industry practice not contemplated in 1979; (c) platform priors — no equivalent existed pre-internet.
- **Misra–Schwartz–Abernethy 2019.** Bandit-style dynamic pricing with cost-of-experimentation. Differs because the action space is pricing (continuous, repeated) rather than reporting (one number per campaign). The decision-region characterization in their paper is technically suggestive for our §A.2 backward-induction step.
- **Schwartz–Bradlow–Fader 2017.** Bandit experimentation in display advertising. Different action space (which ad to show, not whether to elevate to RCT). Cite as another marketing-side precedent for adaptive experimentation, but lower scoop risk than Feit-Berman or IRL.
- **Johnson–Lewis–Nubbemeyer (Ghost Ads).** Reduces `c`, not the decision rule itself; *complementary* to our framework. Cite explicitly as the major exogenous shifter of the cost parameter we hold fixed.
- **PIE (Gordon-Moakler-Zettelmeyer 2026).** The companion paper. PIE is platform-perspective with `n` ≈ thousands of RCTs and predicts the next campaign; this paper is advertiser-perspective with `n` ≈ 0–3 own RCTs and decides whether to run another. PIE's R² ≈ 0.88 finding is irrelevant for an advertiser whose individual posterior variance is the binding constraint.

---

## TOPIC 2 — Calibration practice in ad measurement industry

### 2.1 Core citations

1. **Google (2024).** "The Modern Measurement Playbook." Available at `business.google.com/us/think/measurement/drive-business-goals-modern-measurement/`. — The canonical industry statement of the calibration-factor playbook (run an RCT, derive a multiplier, apply to non-experimental campaigns). Industry whitepaper, not peer-reviewed, but it is *the* statement of the practice we are studying.
2. **Lewis, Randall, Florian Zettelmeyer, Brett R. Gordon, Cristobal Garib, Johannes Hermle, Mike Perry, Henrique Romero, and German Schnaidt (2025).** "Amazon Ads Multi-Touch Attribution." arXiv:2508.08209. — Concrete example of an industry deployment that calibrates ML attribution models against RCT outcomes. **Brett is a co-author**, so we have direct knowledge of the Amazon implementation. Demonstrates that the calibration-factor logic generalizes beyond Google/Meta to other major platforms.
3. **Lewis, Randall A., and Jeffrey Wong (2018).** "Incrementality Bidding & Attribution." SSRN 3129350; also presented at KDD 2017. (Subsequently arXiv 2208.12809, 2022.) — Closest published treatment of the incrementality-vs-attribution gap with calibration-factor language; from the Netflix advertising team. Stops at the *bidding* layer — asks how to bid given a calibration factor, not whether to refine the factor itself.
4. **Engelhardt, Igor, et al. (2024).** "Packaging Up Media Mix Modeling: An Introduction to Robyn's Open-Source Approach." arXiv:2403.14674. — **(Replaces v1 placeholder.)** The actual academic write-up of Meta's open-source MMM tool, which supports calibration to lift tests via Bayesian priors on channel coefficients.
5. **Jin, Yuxue, Yueqing Wang, Yunting Sun, Dustin Chan, and Jim Koehler (2017).** "Bayesian Methods for Media Mix Modeling with Carryover and Shape Effects." Google Inc. Technical Report. — The core methodological reference for Google's `LightweightMMM` and the prior-over-channel-coefficient formalism. Directly comparable to our hierarchical-Bayesian platform-prior approach but at the channel rather than advertiser level.
6. **Kerman, Jouni, Peng Wang, and Jon Vaver (2017).** "Estimating Ad Effectiveness using Geo Experiments in a Time-Based Regression Framework." Google Research Tech Report. — **(Replaces v1's "Wang et al. geo experiments" placeholder.)** The Google TBR/geo-experiment paper that backs the calibration-on-non-RCT-measurement story.
7. **Berman, Ron (2018).** "Beyond the Last Touch: Attribution in Online Advertising." *Marketing Science* 37 (5): 771–792. — Game-theoretic treatment of multi-touch attribution; relevant because it formalizes *why* last-click is biased relative to causal effects, which is what the calibration factor is trying to correct.
8. **Abhishek, Vibhanshu, Peter S. Fader, and Kartik Hosanagar (2012).** "Media Exposure through the Funnel: A Model of Multi-Stage Attribution." SSRN 2158421. — Influential MTA paper using a hidden-Markov funnel model; calibrates against experimental ground truth where available. (Note: SSRN 2012 working paper; we should double-check the published venue if there is one.)
9. **Barajas, Joel, Ram Akella, Marius Holtan, and Aaron Flores (2016).** "Experimental Designs and Estimation for Online Display Advertising Attribution in Marketplaces." *Marketing Science* 35 (3): 465–483. — Industry-side methodological piece on combining experimental and observational variation to recover incrementality, structurally adjacent to calibration-factor logic.
10. **Coalition for Innovative Media Measurement (CIMM) and Marketing Accountability Standards Board (MASB).** [VERIFY] Industry guidelines on cross-platform measurement. — Practitioner-side documentation of how calibration is meant to function in attestation regimes. Brett to drop in specific reports as needed.
11. **Marketing Science Institute (MSI) priorities reports (2022–2024).** [VERIFY] — These priority lists explicitly elevate "calibrate digital metrics to causal estimates" as a top industry research priority, which is the practitioner mandate this paper answers.

### 2.2 Synthesis

The industry literature on calibration is **deep in practice and shallow in formal evidence**. Three observations:

First, the *practice itself* — multiplying a non-experimental volume metric by an RCT-derived factor — is well-documented in industry whitepapers from Google, Meta, and Amazon, and is recommended by trade bodies (MMA, CIMM, MASB), but **no peer-reviewed paper takes the calibration factor itself as the unit of analysis**. The closest peer-reviewed work (Berman 2018; Abhishek-Fader-Hosanagar; Barajas et al.) treats attribution-vs-incrementality as a model-specification question rather than as a calibration-multiplier estimation question. The verification pass searched specifically for any paper doing exactly this — "calibration factor `α` as the parameter of inferential interest" — and found none. This is a real gap.

Second, the *MMM-meets-RCT* literature (Robyn — now Engelhardt et al. 2024; LightweightMMM; Jin et al. 2017; the Google TBR/Kerman-Wang-Vaver 2017 lineage; the recent Huang-Ascarza-Israeli IRL paper) is the place where industry practice and formal Bayesian methodology actually meet: experiments enter as informative priors on channel coefficients in a Bayesian MMM, or as labels for a representation-learning pipeline. This is the closest published methodological cousin of our paper. The unit of analysis there is the channel coefficient in a budget-allocation MMM (or a per-user CATE) — not the per-campaign calibration factor `α` in a reporting regime — but the *Bayesian-update-with-experiments* logic is the same. We should cite this lineage prominently and clearly differentiate.

Third, the *empirical distribution of `α` across studies* — i.e., how big the attribution-incrementality gap actually is, by vertical and campaign type — is essentially an industry secret. Gordon-Zettelmeyer-Bhargava-Chapsky 2019, Gordon-Moakler-Zettelmeyer 2023, and the PIE paper's empirics are the only published quantifications I can recall, all at Meta. The empirical core of this paper (Part B) would be the most systematic public characterization of the calibration-factor distribution to date.

### 2.3 Gap

Three under-occupied positions:

- **No peer-reviewed paper treats the calibration factor `α` as the parameter of inferential interest.** The MMM literature treats channel-level coefficients; the attribution literature treats touchpoint-level credit; the lift literature treats the average treatment effect itself; the IRL literature treats individual-level CATEs. Our paper's framing — `α` as a stable, transportable, learnable advertiser-level scalar — is genuinely novel in formal treatment.
- **No empirical paper documents the dispersion of `α` across advertisers within a vertical** (which determines whether platform-supplied vertical-level priors are useful or useless). H4 in Brett's spec is exactly this empirical gap.
- **No formal treatment of the selection bias in the CL-only `α` distribution.** Tacitly, current industry practice treats the population of advertisers who run RCTs as representative of the population of advertisers who *don't* and might want to use a calibration factor.

### 2.4 Closest scoop risks and differentiation

- **Robyn / LightweightMMM / IRL.** Same methodological idea (experiments as priors on a coefficient or labels for a model) but a different coefficient (channel-level beta or individual-level CATE, not per-campaign `α`) and a different decision (budget allocation or personalization, not retrospective reporting per campaign). Our differentiation: "MMM and IRL calibration use experiments to anchor channel- or individual-level multipliers; we ask the dual question — when is a per-campaign calibration factor accurate enough that the *next* experiment isn't worth running?"
- **Berman 2018 / Abhishek et al. (MTA).** Different unit (touchpoint), different question (credit allocation), different machinery (game theory + Markov chains, not Bayesian VoI). Low overlap risk.
- **Lewis-Wong "Incrementality Bidding."** Closest in calibration-factor framing but stops at the *bidding* layer — asks how to bid given a calibration factor, not whether to refine the factor itself. Different downstream use of the same parameter.
- **Amazon MTA paper (Lewis et al. 2025).** Industry deployment that Brett is a co-author on. We *complement* it: Amazon MTA is the platform-side answer to "how do we apply PIE-style calibration in production"; this paper is the advertiser-side answer to "should I provide my own RCT to anchor that calibration."
- **Google 2024 Modern Measurement Playbook.** Industry whitepaper, not academic. We *are* the academic complement to this playbook. Cite explicitly as the practice we are evaluating.

---

## TOPIC 3 — Selection into experimentation

### 3.1 Core citations

1. **Heckman, James J. (1979).** "Sample Selection Bias as a Specification Error." *Econometrica* 47 (1): 153–161. — The canonical reference; needed to set up the formal selection-correction framework for H4.
2. **Heckman, James J., and Edward Vytlacil (2005).** "Structural Equations, Treatment Effects, and Econometric Policy Evaluation." *Econometrica* 73 (3): 669–738. — Provides the marginal-treatment-effect framework that we can adapt to "marginal advertiser-running-an-RCT effect."
3. **Waisman, Caio, and Brett R. Gordon (2025).** [VERIFY title and venue.] — Brett's own ongoing work, methodologically adjacent. **Verification pass note:** PIE bibkey `WaismanGordon2025` could not be matched to a public paper with an exact title; a closely related work by Coey, Larsen, Sweeney & Waisman (SSRN 3194742) on optimal online auctions exists but has different authorship. Brett to confirm which working paper this should reference.
4. **Allcott, Hunt (2015).** "Site Selection Bias in Program Evaluation." *Quarterly Journal of Economics* 130 (3): 1117–1165. — The intellectually closest paper outside marketing: documents that experimental sites in development economics are non-randomly selected, and quantifies how this distorts inferences about ATEs in the wider population. This is our analogue: CL-running advertisers play the role of "self-selecting experimental sites." Verification pass note: Allcott uses 111 Opower energy-conservation RCTs in 8.6M households across 101 sites — an unusually clean precedent for our CL-vs-Scaled-Lift contrast.
5. **Vivalt, Eva (2020).** "How Much Can We Generalize from Impact Evaluations?" *Journal of the European Economic Association* 18 (6): 3045–3089. — Companion to Allcott; meta-analyzes development-econ RCTs for cross-context heterogeneity. Provides the empirical methodology for asking "how much does the RCT-running population's `α` distribution differ from the broader population's?"
6. **Hotz, V. Joseph, Guido W. Imbens, and Julie H. Mortimer (2005).** "Predicting the Efficacy of Future Training Programs Using Past Experiences at Other Locations." *Journal of Econometrics* 125 (1–2): 241–270. — Methodologically the closest precedent: uses observed covariates to extrapolate experimental effects to new sites. Directly operationalizable as the platform-prior construction logic.
7. **Bareinboim, Elias, and Judea Pearl (2014).** "External Validity: From do-calculus to transportability across populations." *Statistical Science* 29 (4): 579–595. — **(Replaces v1's Pearl-Bareinboim 2011 AAAI ref.)** The journal-form statement of the transportability framework, more appropriate for paper citation than the AAAI conference paper.
8. **Pearl, Judea, and Elias Bareinboim (2011).** "Transportability of Causal and Statistical Relations: A Formal Approach." *Proc. AAAI* pp. 247–254. — The original formal statement; cite if we discuss the underlying machinery.
9. **Imbens, Guido W., and Joshua D. Angrist (1994).** "Identification and Estimation of Local Average Treatment Effects." *Econometrica* 62 (2): 467–475. — Standard LATE machinery; the population of advertisers running RCTs is essentially a complier population for the "would you run an RCT if your platform offered" instrument.
10. **DellaVigna, Stefano, and Devin Pope (2018).** "Predicting Experimental Results: Who Knows What?" *Journal of Political Economy* 126 (6): 2410–2456. — Tangential but relevant: practitioners' priors over experimental outcomes are systematically biased. Speaks to whether the "platform-supplied prior" we model is realistic — i.e., do advertisers actually use such priors well?
11. **Athey, Susan, and Stefan Wager (2021).** "Policy Learning with Observational Data." *Econometrica* 89 (1): 133–161. — Modern policy-learning framework with selection. Relevant if we want to position the H4 selection-correction as instance-by-instance optimal policy learning.
12. **Bareinboim, Elias, and Judea Pearl (2016).** "Causal Inference and the Data-Fusion Problem." *PNAS* 113 (27): 7345–7352. — Formal data-fusion framework for combining observational and experimental data across populations. Directly relevant to the CL × Scaled Lift fusion in Part B.
13. **Athey, Susan, Raj Chetty, Guido W. Imbens, and Hyunseung Kang (2025).** "The Surrogate Index: Combining Short-Term Proxies to Estimate Long-Term Treatment Effects More Rapidly and Precisely." *Review of Economic Studies* (advance article, DOI 10.1093/restud/rdaf087); originally NBER WP 26463 (2019). — Surrogate-outcome framework; uses the same "borrow strength across studies" logic that animates the platform-prior construction.
14. **Gechter, Michael (2024).** "Generalizing the Results from Social Experiments: Theory and Evidence from India." *Journal of Business & Economic Statistics* 42 (2). — Recent transportability paper that explicitly handles non-random site selection and is methodologically close to our advertiser-selection problem.
15. **Andrews, Isaiah, and Maximilian Kasy (2019).** "Identification of and Correction for Publication Bias." *American Economic Review* 109 (8): 2766–2794. — Adjacent: handles selection-into-being-reported, which is a sibling problem to selection-into-being-experimented-on.

### 3.2 Synthesis

The selection-into-experimentation literature has two distinct strands. **Strand A** (Allcott; Vivalt; Hotz-Imbens-Mortimer; Gechter) is the *development economics* tradition, which has been wrestling with site selection bias for two decades and has converged on a clean methodology: (i) characterize the selection process, (ii) use observable covariates to model both the selection equation and the outcome equation, (iii) reweight or use marginal-treatment-effect logic to recover the population effect. Allcott 2015 is the cleanest exemplar; Hotz-Imbens-Mortimer 2005 is the operational template for the *platform-prior* step. **Strand B** (Heckman; Heckman-Vytlacil; Athey-Wager; Bareinboim-Pearl) is the *econometric and computer-science* methodology behind Strand A, supplying tools for selection correction, transportability, and policy learning under selection.

In ad measurement specifically, **selection into experimentation has been almost entirely ignored**. Gordon-Zettelmeyer-Bhargava-Chapsky 2019 and Gordon-Moakler-Zettelmeyer 2023 are the closest published treatments, and even there the question is "do observational methods agree with the RCT we ran" rather than "is the population of advertisers who run RCTs representative of the population that doesn't." PIE itself acknowledges the question (CL advertisers are a self-selected subset) but does not formally correct for it because the platform-perspective objective doesn't require correction at the same level.

The novelty of this paper's H4 is not that selection bias exists — that's a 45-year-old observation — but that **the Conversion Lift × Scaled Lift data combination at Meta finally makes the correction tractable** in a setting where no academic study has had this fortunate data structure before. Scaled Lift's coverage of non-self-selecting advertisers is essentially the Allcott (2015) "all sites" benchmark for the advertising context. The advertiser-platform analogy to development RCTs is unusually clean: advertisers ↔ sites, RCT runners ↔ self-selecting sites, platform ↔ funder/researcher constructing transportability claims.

### 3.3 Gap

The unfilled niche is **a quantitative characterization of the selection bias in the cross-advertiser distribution of `α`** — and a corresponding correction methodology that platforms can apply when constructing priors for non-experimenting advertisers. Specifically:

- No prior paper in marketing has the data structure (CL + Scaled Lift) required to identify the selection bias non-parametrically. PIE has CL only.
- No paper has formalized the "platform-supplied prior" object for an *individual* advertiser's calibration-factor learning problem; the closest analogue is the meta-analytic prior in Bayesian MMM (Robyn, Jin et al.), which is at the channel level, not the advertiser-`α` level.
- The H3 + H4 combination — platform priors are the policy lever, but only if the priors are themselves selection-corrected — is novel in the ad measurement context.

### 3.4 Closest scoop risks and differentiation

- **Allcott 2015.** Methodologically closest precedent; cite this paper liberally and acknowledge that the H4 framing is "Allcott site-selection bias for the ad measurement context." Differentiation: ours is the advertising operationalization with a much larger covariate set (campaign metadata, vertical, region, ad-product features) and a continuous selection signal (CL participation).
- **Hotz-Imbens-Mortimer 2005.** Closest *operational* precedent; their construction of an extrapolated treatment effect using covariates is what the platform-prior step in our Part B effectively does. Differentiation: we treat the per-advertiser `α` as the parameter, not the average treatment effect; and we explicitly evaluate the resulting prior in a downstream Bayesian decision problem (Part A's VoI calculation).
- **PIE.** Unsurprisingly the closest ad-measurement paper, but the perspective is different (platform vs. advertiser) and PIE explicitly does not address selection. We extend PIE's empirical lineage with a selection-corrected variant.
- **Gechter 2024 and modern transportability work.** Methodologically adjacent; we apply rather than contribute to transportability methodology.

---

## Cross-cutting positioning

Three themes recur across all three topics and should structure the introduction:

1. **The advertiser is the missing decision-maker.** PIE is platform-perspective. Test & Roll is firm-perspective but pre-experiment. The development-econ selection literature is funder/researcher perspective. Blattberg 1979 is advertiser-perspective but pre-platform-data. The advertiser-faces-the-RCT-cost decision in 2026's data regime is a niche this paper genuinely owns.
2. **Calibration factors are the under-studied unit of analysis.** Channel-level coefficients (MMM) and touchpoint credit (MTA) and individual-level CATEs (IRL) have growing literatures; per-campaign calibration factors do not, despite being the modal operational object in industry practice.
3. **Meta's CL × Scaled Lift data structure is the rare resource that makes selection correction tractable.** We should not bury this — it is essentially why the paper is feasible at all.

---

## New citations found in verification pass

Summary of citations not present in the v1 standing-knowledge draft, listed with their role in the paper:

| Citation | Role |
| --- | --- |
| Blattberg 1979 (JMR) | **Direct intellectual ancestor** — Bayesian decision theory for ad experiments. Must cite prominently in §1 and synthesis. |
| Schwartz, Bradlow & Fader 2017 (MS) | Marketing-side bandit-experimentation precedent. Thread C VoI literature. |
| Yang, Eckles, Dhillon & Aral 2024 (MS) | Surrogate targeting; Part A program-ROAS extension precedent. |
| Huang, Ascarza & Israeli 2024 (HBS WP / SSRN) | **Closest recent methodological neighbor** — pools experiments via representation learning. Major scoop-risk for Part B prior construction. |
| Engelhardt et al. 2024 (Robyn, arXiv) | Replaces v1 Robyn placeholder with the actual academic paper. |
| Kerman, Wang & Vaver 2017 (Google TBR) | Replaces v1's vague "Wang et al. geo experiments" / "Sapp et al. TBR" placeholders. |
| Bareinboim & Pearl 2014 (Statistical Science) | Cleaner journal-form transportability ref than the 2011 AAAI paper. |
| Lewis et al. 2025 Amazon MTA (arXiv 2508.08209) | Verified that **Brett is a co-author**; positioning of "Amazon implementation" must reflect this. |
| Surrogate Index — published 2025 RES, not just NBER WP | Bib entry should cite the RES version. |

---

## Recommended additions to `Bibliography_base.bib`

The bibliography is currently empty (header only). All entries below have been verified in the 2026-04-27 verification pass except where noted `[VERIFY]`. Treat this as ready-to-commit except for the flagged items.

```bibtex
% =============================================================================
% Topic 1 — VoI and ad measurement
% =============================================================================

@article{LewisRao2015,
  author    = {Lewis, Randall A. and Rao, Justin M.},
  title     = {The Unfavorable Economics of Measuring the Returns to Advertising},
  journal   = {Quarterly Journal of Economics},
  year      = {2015},
  volume    = {130},
  number    = {4},
  pages     = {1941--1973}
}

@article{LewisReiley2014,
  author    = {Lewis, Randall A. and Reiley, David H.},
  title     = {Online Ads and Offline Sales: Measuring the Effect of Retail Advertising via a Controlled Experiment on {Yahoo!}},
  journal   = {Quantitative Marketing and Economics},
  year      = {2014},
  volume    = {12},
  number    = {3},
  pages     = {235--266}
}

@inproceedings{LewisRaoReiley2011,
  author    = {Reiley, David H. and Rao, Justin M. and Lewis, Randall A.},
  title     = {Here, There, and Everywhere: Correlated Online Behaviors Can Lead to Overestimates of the Effects of Advertising},
  booktitle = {Proceedings of the 20th International Conference on World Wide Web (WWW)},
  year      = {2011},
  pages     = {157--166},
  note      = {Author order in published proceedings is Reiley, Rao, Lewis; some references list Lewis first.}
}

@article{ghostads,
  author    = {Johnson, Garrett A. and Lewis, Randall A. and Nubbemeyer, Elmar I.},
  title     = {Ghost Ads: Improving the Economics of Measuring Online Ad Effectiveness},
  journal   = {Journal of Marketing Research},
  year      = {2017},
  volume    = {54},
  number    = {6},
  pages     = {867--884}
}

@article{lift1,
  author    = {Gordon, Brett R. and Zettelmeyer, Florian and Bhargava, Neha and Chapsky, Dan},
  title     = {A Comparison of Approaches to Advertising Measurement: Evidence from Big Field Experiments at {Facebook}},
  journal   = {Marketing Science},
  year      = {2019},
  volume    = {38},
  number    = {2},
  pages     = {193--225}
}

@article{lift2,
  author    = {Gordon, Brett R. and Moakler, Robert and Zettelmeyer, Florian},
  title     = {Close Enough? {A} Large-Scale Exploration of Non-Experimental Approaches to Advertising Measurement},
  journal   = {Marketing Science},
  year      = {2023},
  volume    = {42},
  number    = {4},
  pages     = {768--793}
}

@article{johnson2023,
  author    = {Johnson, Garrett A.},
  title     = {Inferno: A Guide to Field Experiments in Online Display Advertising},
  journal   = {Journal of Economics \& Management Strategy},
  year      = {2023},
  volume    = {32},
  number    = {3},
  pages     = {469--490}
}

@article{gordonIneffec2021,
  author    = {Gordon, Brett R. and Jerath, Kinshuk and Katona, Zsolt and Narayanan, Sridhar and Shin, Jiwoong and Wilbur, Kenneth C.},
  title     = {Inefficiencies in Digital Advertising Markets},
  journal   = {Journal of Marketing},
  year      = {2021},
  volume    = {85},
  number    = {1},
  pages     = {7--25}
}

@book{RaiffaSchlaifer1961,
  author    = {Raiffa, Howard and Schlaifer, Robert},
  title     = {Applied Statistical Decision Theory},
  publisher = {Harvard Business School},
  address   = {Boston},
  year      = {1961}
}

@article{Blattberg1979,
  author  = {Blattberg, Robert C.},
  title   = {The Design of Advertising Experiments Using Statistical Decision Theory},
  journal = {Journal of Marketing Research},
  year    = {1979},
  volume  = {16},
  number  = {2},
  pages   = {191--202}
}

@article{ChickFrazier2012,
  author    = {Chick, Stephen E. and Frazier, Peter I.},
  title     = {Sequential Sampling with Economics of Selection Procedures},
  journal   = {Management Science},
  year      = {2012},
  volume    = {58},
  number    = {3},
  pages     = {550--569}
}

@article{RussoVanRoy2018,
  author    = {Russo, Daniel J. and Van Roy, Benjamin},
  title     = {Learning to Optimize via Information-Directed Sampling},
  journal   = {Operations Research},
  year      = {2018},
  volume    = {66},
  number    = {1},
  pages     = {230--252}
}

@article{FeitBerman2019,
  author    = {Feit, Eleanor M. and Berman, Ron},
  title     = {Test \& {Roll}: Profit-Maximizing {A/B} Tests},
  journal   = {Marketing Science},
  year      = {2019},
  volume    = {38},
  number    = {6},
  pages     = {1038--1058}
}

@article{MisraSchwartzAbernethy2019,
  author    = {Misra, Kanishka and Schwartz, Eric M. and Abernethy, Jacob},
  title     = {Dynamic Online Pricing with Incomplete Information Using Multiarmed Bandit Experiments},
  journal   = {Marketing Science},
  year      = {2019},
  volume    = {38},
  number    = {2},
  pages     = {226--252}
}

@article{SchwartzBradlowFader2017,
  author  = {Schwartz, Eric M. and Bradlow, Eric T. and Fader, Peter S.},
  title   = {Customer Acquisition via Display Advertising Using Multi-Armed Bandit Experiments},
  journal = {Marketing Science},
  year    = {2017},
  volume  = {36},
  number  = {4},
  pages   = {500--522}
}

@article{HitschMisraZhang2024,
  author  = {Hitsch, G\"{u}nter J. and Misra, Sanjog and Zhang, Walter},
  title   = {Heterogeneous Treatment Effects and Optimal Targeting Policy Evaluation},
  journal = {Quantitative Marketing and Economics},
  year    = {2024},
  volume  = {22},
  number  = {2},
  pages   = {115--168}
}

@article{YangEcklesDhillonAral2024,
  author  = {Yang, Jeremy and Eckles, Dean and Dhillon, Paramveer and Aral, Sinan},
  title   = {Targeting for Long-Term Outcomes},
  journal = {Management Science},
  year    = {2024},
  note    = {Online first; final volume/issue/pages pending}
}

@techreport{HuangAscarzaIsraeli2024,
  author      = {Huang, Ta-Wei and Ascarza, Eva and Israeli, Ayelet},
  title       = {Incrementality Representation Learning: Synergizing Past Experiments for Intervention Personalization},
  institution = {Harvard Business School},
  type        = {Working Paper},
  number      = {24-076},
  year        = {2024},
  note        = {SSRN abstract 4859809}
}

% =============================================================================
% Topic 2 — Calibration practice
% =============================================================================

@misc{google2024playbook,
  author       = {{Google}},
  title        = {The Modern Measurement Playbook},
  year         = {2024},
  howpublished = {\url{https://business.google.com/us/think/measurement/drive-business-goals-modern-measurement/}},
  note         = {Accessed 2026}
}

@misc{lewis2025amazonadsmultitouchattribution,
  author = {Lewis, Randall and Zettelmeyer, Florian and Gordon, Brett R. and Garib, Cristobal and Hermle, Johannes and Perry, Mike and Romero, Henrique and Schnaidt, German},
  title  = {Amazon Ads Multi-Touch Attribution},
  year   = {2025},
  note   = {arXiv:2508.08209}
}

@misc{LewisWongIncrementality,
  author = {Lewis, Randall A. and Wong, Jeffrey},
  title  = {Incrementality Bidding \& Attribution},
  year   = {2018},
  note   = {SSRN 3129350; presented at KDD 2017 (Netflix). Subsequently arXiv:2208.12809 (2022).}
}

@misc{robyn_meta,
  author = {Engelhardt, Igor and others},
  title  = {Packaging Up Media Mix Modeling: An Introduction to {Robyn}'s Open-Source Approach},
  year   = {2024},
  note   = {arXiv:2403.14674. Companion documentation at \url{https://facebookexperimental.github.io/Robyn/}. VERIFY full author list.}
}

@techreport{Jin2017BayesianMMM,
  author      = {Jin, Yuxue and Wang, Yueqing and Sun, Yunting and Chan, Dustin and Koehler, Jim},
  title       = {Bayesian Methods for Media Mix Modeling with Carryover and Shape Effects},
  institution = {{Google Inc.}},
  year        = {2017}
}

@techreport{KermanWangVaver2017GeoTBR,
  author      = {Kerman, Jouni and Wang, Peng and Vaver, Jon},
  title       = {Estimating Ad Effectiveness using Geo Experiments in a Time-Based Regression Framework},
  institution = {{Google Research}},
  year        = {2017}
}

@article{Berman2018Attribution,
  author  = {Berman, Ron},
  title   = {Beyond the Last Touch: Attribution in Online Advertising},
  journal = {Marketing Science},
  year    = {2018},
  volume  = {37},
  number  = {5},
  pages   = {771--792}
}

@misc{AbhishekFaderHosanagar2012,
  author = {Abhishek, Vibhanshu and Fader, Peter S. and Hosanagar, Kartik},
  title  = {Media Exposure through the Funnel: A Model of Multi-Stage Attribution},
  year   = {2012},
  note   = {SSRN 2158421. VERIFY whether ever published in a peer-reviewed venue.}
}

@article{Barajas2016DisplayAttribution,
  author  = {Barajas, Joel and Akella, Ram and Holtan, Marius and Flores, Aaron},
  title   = {Experimental Designs and Estimation for Online Display Advertising Attribution in Marketplaces},
  journal = {Marketing Science},
  year    = {2016},
  volume  = {35},
  number  = {3},
  pages   = {465--483}
}

% =============================================================================
% Topic 3 — Selection into experimentation
% =============================================================================

@article{Heckman1979Selection,
  author  = {Heckman, James J.},
  title   = {Sample Selection Bias as a Specification Error},
  journal = {Econometrica},
  year    = {1979},
  volume  = {47},
  number  = {1},
  pages   = {153--161}
}

@article{HeckmanVytlacil2005,
  author  = {Heckman, James J. and Vytlacil, Edward},
  title   = {Structural Equations, Treatment Effects, and Econometric Policy Evaluation},
  journal = {Econometrica},
  year    = {2005},
  volume  = {73},
  number  = {3},
  pages   = {669--738}
}

@misc{WaismanGordon2025,
  author = {Waisman, Caio and Gordon, Brett R.},
  title  = {Inference in Auctions with Many Bidders Using Transactional Data},
  year   = {2025},
  note   = {VERIFY exact title and venue. Verification pass could not match a public paper with this exact title to Waisman \& Gordon as authors; PIE bibkey may need a different referent.}
}

@article{Allcott2015QJE,
  author  = {Allcott, Hunt},
  title   = {Site Selection Bias in Program Evaluation},
  journal = {Quarterly Journal of Economics},
  year    = {2015},
  volume  = {130},
  number  = {3},
  pages   = {1117--1165}
}

@article{Vivalt2020JEEA,
  author  = {Vivalt, Eva},
  title   = {How Much Can We Generalize from Impact Evaluations?},
  journal = {Journal of the European Economic Association},
  year    = {2020},
  volume  = {18},
  number  = {6},
  pages   = {3045--3089}
}

@article{HotzImbensMortimer2005JoE,
  author  = {Hotz, V. Joseph and Imbens, Guido W. and Mortimer, Julie H.},
  title   = {Predicting the Efficacy of Future Training Programs Using Past Experiences at Other Locations},
  journal = {Journal of Econometrics},
  year    = {2005},
  volume  = {125},
  number  = {1--2},
  pages   = {241--270}
}

@article{BareinboimPearl2014ExtValidity,
  author  = {Bareinboim, Elias and Pearl, Judea},
  title   = {External Validity: From Do-Calculus to Transportability Across Populations},
  journal = {Statistical Science},
  year    = {2014},
  volume  = {29},
  number  = {4},
  pages   = {579--595}
}

@inproceedings{PearlBareinboim2011,
  author    = {Pearl, Judea and Bareinboim, Elias},
  title     = {Transportability of Causal and Statistical Relations: A Formal Approach},
  booktitle = {Proceedings of the Twenty-Fifth {AAAI} Conference on Artificial Intelligence},
  year      = {2011},
  pages     = {247--254}
}

@article{ImbensAngrist94,
  author  = {Imbens, Guido W. and Angrist, Joshua D.},
  title   = {Identification and Estimation of Local Average Treatment Effects},
  journal = {Econometrica},
  year    = {1994},
  volume  = {62},
  number  = {2},
  pages   = {467--475}
}

@article{DellaVignaPope2018,
  author  = {DellaVigna, Stefano and Pope, Devin},
  title   = {Predicting Experimental Results: Who Knows What?},
  journal = {Journal of Political Economy},
  year    = {2018},
  volume  = {126},
  number  = {6},
  pages   = {2410--2456}
}

@article{AtheyWager2021PolicyLearning,
  author  = {Athey, Susan and Wager, Stefan},
  title   = {Policy Learning with Observational Data},
  journal = {Econometrica},
  year    = {2021},
  volume  = {89},
  number  = {1},
  pages   = {133--161}
}

@article{BareinboimPearl2016DataFusion,
  author  = {Bareinboim, Elias and Pearl, Judea},
  title   = {Causal Inference and the Data-Fusion Problem},
  journal = {Proceedings of the National Academy of Sciences},
  year    = {2016},
  volume  = {113},
  number  = {27},
  pages   = {7345--7352}
}

@article{AndrewsKasy2019PubBias,
  author  = {Andrews, Isaiah and Kasy, Maximilian},
  title   = {Identification of and Correction for Publication Bias},
  journal = {American Economic Review},
  year    = {2019},
  volume  = {109},
  number  = {8},
  pages   = {2766--2794}
}

@article{AtheyEtAl2025Surrogate,
  author  = {Athey, Susan and Chetty, Raj and Imbens, Guido W. and Kang, Hyunseung},
  title   = {The Surrogate Index: Combining Short-Term Proxies to Estimate Long-Term Treatment Effects More Rapidly and Precisely},
  journal = {Review of Economic Studies},
  year    = {2025},
  note    = {Advance article, DOI 10.1093/restud/rdaf087. Originally NBER Working Paper 26463 (2019).}
}

@article{Gechter2024JBES,
  author  = {Gechter, Michael},
  title   = {Generalizing the Results from Social Experiments: Theory and Evidence from {India}},
  journal = {Journal of Business \& Economic Statistics},
  year    = {2024},
  volume  = {42},
  number  = {2}
}
```

---

## Verification checklist (post-pass)

Items still requiring Brett's input before final commit to `Bibliography_base.bib`:

1. **`WaismanGordon2025`** — could not match the PIE bibkey to a public paper. Brett to confirm exact title/venue, or substitute the appropriate working paper.
2. **`runge_mmm`** — could not locate. Brett to confirm whether this is a published paper, a working paper, or should be replaced by the Engelhardt et al. 2024 Robyn paper.
3. **`AbhishekFaderHosanagar2012`** — verify whether there's a published version (we found only the 2012 SSRN working paper).
4. **`robyn_meta` / Engelhardt et al. 2024** — full author list on the arXiv paper not extracted; verify when adding to bib.
5. **Reiley-Rao-Lewis 2011 author order** — proceedings list as Reiley, Rao, Lewis; PIE cites as Lewis, Rao, Reiley. Confirm Brett's preferred order.
6. **CIMM/MASB/MMA reports** — Brett to drop in specific reports if cited.
7. **Yang et al. 2024 final pages** — verify when MS issue posts.

Once verified, run `/validate-bib` after the entries are added to confirm consistency.
