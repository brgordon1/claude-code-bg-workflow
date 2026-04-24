## Meta-Kellogg Proposal: Calibrating the Calibration Factors

Brett Gordon, Robert Moakler, Caio Waisman, and Florian Zettelmeyer

RCTs are the accepted standard for measuring incremental ad effects, yet most advertisers run them only intermittently. For day-to-day measurement, advertisers often rely on attribution metrics (e.g., a count of conversions within a time window post-ad click) that are available for every campaign. A common practice is to derive a *calibration factor*—the ratio of a causal measure (e.g., from a user- or geo-level experiment) to a last-click attributed metric for the same campaign—and then to apply that multiplier to future, non-experimental campaigns to approximate incremental outcomes (for example, see Google, 2024). However, this approach inherently assumes a degree of stability and transportability in the calibration factor across different campaigns and time periods. Moreover, despite being a common approach, we are unaware of any evidence as to its accuracy.

This practice raises several questions:

1. How consistently do calibration factors perform relative to using the last-click metrics themselves?  
2. Under what conditions can calibration factors be transported to other campaigns? Similarly, what are some guardrails around which advertisers should be cautioned against applying calibration factors?  
3. When should an advertiser run a first or second RCT to obtain (or refine) such a calibration factor versus relying on attribution metrics?  
4. How do the above assessments change if the platform provides vertical-specific calibration factors as priors or starting points, when an advertiser lacks their own calibration factor?

**Relevance for Meta:**

A frequent objection to any ad experiment (including Conversion Lift) is the perception that it provides a one-time snapshot (e.g., a Q1 study may be irrelevant to a campaign in Q2). Advertiser-level calibration factors convert episodic Lift results into a reusable decision tool. As advertisers accumulate a small portfolio of studies, they learn portable, advertiser-specific multipliers that yield calibrated, incrementality-anchored readouts between experiments. Calibration work might also demystify “insignificant” results by clarifying expected power, indicating when significance is (not) achievable, and guiding test design and sequencing. Providing more guidance on how and when to apply calibration factors could increase confidence in measurement, encourage Lift adoption, and improve budget allocation on Meta between experiments.

Despite the prevalence of this practice, we think this would be the first formal analysis of calibration factors, and as such advertisers would likely appreciate such thought leadership.

**Data Requirements:**

1. We request a large sample of Conversion Lift tests at Meta. The data should be at the \<study, cell, outcome event type\> level (or similar) including both incremental estimates from Lift and non-Lift based attribution metrics with a range of time windows. We would like to append meta data columns that provide descriptive information about the campaigns and advertisers (e.g., advertiser size, vertical, region, study length, targeting strategies, ad optimizations, reach, number of ads; but omitting any advertiser-identify related information).  
2. We request a large sample of Scaled Lift tests at Meta (including outcome and meta data similar to that of Lift tests described above). This would allow us to estimate calibration factors for advertisers who had not yet run Conversion Lift tests, which will help us quantify the potential benefits for these advertisers of running Conversion Lift tests. This will help us to address the fact that there is selection into Conversion Lift tests by advertisers. 

**References**

Google (2024), “The Modern Measurement Playbook,” [https://business.google.com/us/think/measurement/drive-business-goals-modern-measurement/](https://business.google.com/us/think/measurement/drive-business-goals-modern-measurement/)