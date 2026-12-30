# Saumyadeep Gain

**Architecture student at IIT Kharagpur · Product & building analytics**

I build tools that turn user behaviour, design constraints and data into explainable decisions. My work spans product experimentation, operational analytics and climate-responsive building research.

[Live portfolio](https://saumyadeep-gain.onrender.com/) · [LinkedIn](https://www.linkedin.com/in/saumyadeep-gain/) · [All projects](https://saumyadeep-gain.onrender.com/#work)

## Try the interactive demos

| Demo | What you can do | Evidence |
| --- | --- | --- |
| [Project Studio](https://saumyadeep-gain.onrender.com/studio.html) | Revise a drawing, triage deliveries, inspect meter forecasts, plan a checkout test, settle expenses or audit retrieval. | [Six browser demos](https://github.com/saumyadeepgain/feature-prioritization-engine/tree/main/studio) with prototypes, simulations and historical data |
| [OfferLab](https://saumyadeep-gain.onrender.com/offerlab.html) | Vary send cost and margin, compare targeting rules and export a campaign brief. | Historical randomized experiment with 32,000 held-out customers |
| [Cartscope](https://saumyadeep-gain.onrender.com/cartscope.html) | Inspect a checkout funnel, estimate experiment traffic and prepare a roadmap item. | Simulated product workflow |
| [Experiments](https://experiments-sgain.onrender.com/) | Explore experiment sizing, SRM, inference and fixed-horizon review. | Educational simulation; no automatic launch decision |
| [Funnel & retention](https://funnel-sgain.onrender.com/) | Explore device segmentation, cohorts and root-cause diagnostics. | Simulated GA4 events |
| [Roadmap optimizer](https://roadmap-sgain.onrender.com/) | Compare prioritization and capacity trade-offs. | Planning scenarios, not actual delivery guarantees |
| [Meterdesk](https://meterdesk-sgain.onrender.com/) | Compare hourly forecasts and export the largest errors. | Simulated meter demo; data stays in the browser |

Free-tier interactive services may take a moment to wake. All demonstrations are educational; do not enter confidential data.

## Selected implementation and research

| Repository | Implementation | Evidence boundary |
| --- | --- | --- |
| [Feature prioritization](https://github.com/saumyadeepgain/feature-prioritization-engine) | RICE, WSJF, constrained release planning; 120 generated oracle cases; accessible static interface. | Synthetic planning estimates |
| [A/B experimentation](https://github.com/saumyadeepgain/ab-test-statistical-analysis-simulator) | Fixed-horizon review, uncertainty intervals, allocation checks and guardrails; 43 tests and ten-tab AppTest. | Educational synthetic examples |
| [Funnel analytics](https://github.com/saumyadeepgain/funnel-retention-analysis) | Strict ordered event funnel, mature windows, cohort analysis; 18 synthetic checks. | Not measured incremental conversion lift |
| [Building load forecasting](https://github.com/saumyadeepgain/building-energy-forecasting) | Historical saved-output replay across 64,091 matched hours and 40 pseudonymous meter series: 43.5% lower pooled MAE than previous-hour baseline. | Not energy savings, raw-data retraining, or 40 independently verified buildings |
| [Retail segmentation & OfferLab](https://github.com/saumyadeepgain/rfm-customer-segmentation) | Cohort-safe RFM, repeat eligibility and grouped campaign scenario comparisons. | Synthetic temporal and historical aggregate evidence; no emails sent |
| [Retrieval evaluation](https://github.com/saumyadeepgain/agentic-rag-eval-pipeline) | 30-query comparison, 89 associated document IDs, common-representation BM25 recall@5 of 77.1% and missing-document diagnostics. | Retrieval metrics, not generated-answer accuracy; default main pipeline uses remote APIs |

### Offline evidence

- [Release scenario report](https://github.com/saumyadeepgain/feature-prioritization-engine/blob/main/web/release-review.html) — constrained planning; also available from the portfolio.
- [OfferLab](https://github.com/saumyadeepgain/rfm-customer-segmentation/blob/main/offerlab/OfferLab.html) — download and open locally to vary contact cost and inspect historical grouped scenarios.
- [Temporal RFM diagnostics](https://github.com/saumyadeepgain/rfm-customer-segmentation/blob/main/qa/example_output/rfm_time_audit.html) — synthetic cutoff-safe analysis.
- [Historical demand study](https://github.com/saumyadeepgain/building-energy-forecasting/blob/main/benchmark/historical_summary.html) — aggregate saved-output comparison, not an energy effectiveness claim.
- [Fixed-horizon review](https://github.com/saumyadeepgain/ab-test-statistical-analysis-simulator/tree/main/experiment_review) — optional evidence and implementation.

## Additional research code

- [Pronunciation-score evaluation](https://github.com/saumyadeepgain/accent-detection-gop): synthetic speaker-disjoint and coverage checks; real speech accuracy not validated, no identity or hiring claim.
- [MELD emotion research](https://github.com/saumyadeepgain/meld-emotion): exploratory archived metrics and coverage; no validated real-person inference.
- [Multimodal image captioning](https://github.com/saumyadeepgain/multimodal-image-captioning): bounded synthetic CPU engineering and metric tests; trained checkpoint quality unverified.
- [Deepfake detector](https://github.com/saumyadeepgain/deepfake-detector): scoped CPU synthetic testing and local-only model boundary; not a public inference service or authentication guarantee.

## Reproducibility and limitations

The repositories contain reviewed implementation and evidence. Check each README for fixture provenance, reproduction steps, tests and data or checkpoint restrictions. Implementation tests, simulated outputs and historical aggregates are distinct from production outcomes, real user adoption and externally validated model performance. Private work, unverified source material and projects pending release are intentionally not linked here.
