# Saumyadeep Gain

I study architecture at IIT Kharagpur and build tools for product and building analytics. I’m interested in how people move through spaces and digital products, where they get stuck, and how to measure whether a design change helps.

[Portfolio](https://saumyadeep-gain.onrender.com/) · [LinkedIn](https://www.linkedin.com/in/saumyadeep-gain/) · [All projects](https://saumyadeep-gain.onrender.com/#work)

## Two tools to try

**[Cartscope](https://saumyadeep-gain.onrender.com/cartscope.html)** · Select **Mobile** to see where shoppers leave checkout. Estimate the traffic needed for an A/B test, then turn the proposal into a roadmap item and export a decision brief. [Store walkthrough](https://github.com/saumyadeepgain/feature-prioritization-engine/blob/main/CARTSCOPE.md)

**[Meterdesk](https://meterdesk-sgain.onrender.com/)** · Compare three ways to forecast a building’s next hour of electricity demand. Change the forecast method to see which hours it misses most, then export those readings for investigation. [Forecasting study](https://github.com/saumyadeepgain/building-energy-forecasting)

Both tools run in the browser. Try the simulated examples or import your own CSV. Your readings and store counts stay in the current tab.

## Selected work

| Project | Question | Approach |
| --- | --- | --- |
| [Release planning](https://github.com/saumyadeepgain/feature-prioritization-engine) | Which features fit in 25 person-weeks? | RICE, WSJF, knapsack optimization |
| [Building demand](https://github.com/saumyadeepgain/building-energy-forecasting) | Can trained models beat yesterday’s same-hour reading? | Time-series backtesting, gradient boosting |
| [Checkout funnel](https://github.com/saumyadeepgain/funnel-retention-analysis) | Where does mobile conversion fall behind desktop? | DuckDB, event data, cohort analysis |
| [A/B experiments](https://github.com/saumyadeepgain/ab-test-statistical-analysis-simulator) | Should a game move its first gate from level 30 to 40? | Power, allocation checks, confidence intervals |
| [Retail segmentation](https://github.com/saumyadeepgain/rfm-customer-segmentation) | Which customers should enter a reminder experiment? | UCI Online Retail, RFM, K-means |
| [Retrieval evaluation](https://github.com/saumyadeepgain/agentic-rag-eval-pipeline) | Did search retrieve the evidence needed for an answer? | BM25, recall, ranking metrics |

**Interactive Python demos** · [Roadmap optimizer](https://roadmap-sgain.onrender.com/) · [Checkout and retention](https://funnel-sgain.onrender.com/) · [Experiment simulator](https://experiments-sgain.onrender.com/)

## Technical review branches · 30 December 2026

These are additive, reproducible **review branches**, separate from the live demos above. The original main branches are unchanged. The examples are synthetic except where the historical saved-output replay is explicitly identified. They do not claim customer impact, causal lift, production deployment or verified business value.

| Project | What was implemented and checked | Evidence boundary |
| --- | --- | --- |
| [Building demand](https://github.com/saumyadeepgain/building-energy-forecasting/tree/portfolio/refinement-2026-12-30) | Historical saved-output replay: 64,091 holdout rows across 40 series; MAE 1.6045 → 0.9059 native units. | No raw-data retraining or savings claim. |
| [Retrieval evaluation](https://github.com/saumyadeepgain/agentic-rag-eval-pipeline/tree/portfolio/refinement-2026-12-30) | 30 queries, 89 documents; common representation BM25 Recall@5 77.1%, with alternative retrieval comparisons. | Retrieval evidence, not generated-answer quality. [CI](https://github.com/saumyadeepgain/agentic-rag-eval-pipeline/actions/runs/52611291034) |
| [Checkout funnel](https://github.com/saumyadeepgain/funnel-retention-analysis/tree/portfolio/refinement-2026-12-30) | Strict ordered, same-session funnel with mature windows; 18 synthetic tests. | Not incremental conversion lift. |
| [Experiment analysis](https://github.com/saumyadeepgain/ab-test-statistical-analysis-simulator/tree/portfolio/refinement-2026-12-30) | Fixed-horizon decision tab with exact allocation checks, simultaneous bounds and adverse guardrails; 37 tests. | Synthetic example; candidate for human review only. |
| [Release planning](https://github.com/saumyadeepgain/feature-prioritization-engine/tree/portfolio/refinement-2026-12-30) | Exact constraint/scenario planner; 120 generated independent-oracle cases. Illustrative high guard: 91 points / 24.8 high-estimate weeks. | Planning estimates, not actual delivery. |
| [Retail segmentation](https://github.com/saumyadeepgain/rfm-customer-segmentation/tree/portfolio/refinement-2026-12-30) | Cutoff-safe baseline fit, mature new-invoice repeat and frozen-model transitions; 14 tests. | Synthetic time audit; original UCI metrics unchanged. |
| [Pronunciation-score evaluation](https://github.com/saumyadeepgain/accent-detection-gop/tree/portfolio/refinement-2026-12-30) | Speaker-disjoint split audit, failure accounting and paired-rating coverage; 11 new synthetic tests. | No real speech or identity inference; [CI](https://github.com/saumyadeepgain/accent-detection-gop/actions/runs/52638460035). |

### Review the newer offline companions

- [Release review HTML](https://github.com/saumyadeepgain/feature-prioritization-engine/blob/portfolio/refinement-2026-12-30/web/release-review.html): download and open the generated scenario report locally.
- [Temporal RFM HTML](https://github.com/saumyadeepgain/rfm-customer-segmentation/blob/portfolio/refinement-2026-12-30/qa/example_output/rfm_time_audit.html): local aggregate diagnostic report.
- [Fixed-horizon experiment review](https://github.com/saumyadeepgain/ab-test-statistical-analysis-simulator/tree/portfolio/refinement-2026-12-30/experiment_review): run the optional tenth Streamlit tab from the review branch.

For each project, see its branch README for exact reproduction steps, fixture provenance, tests and limitations.
