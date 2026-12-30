# Saumyadeep Gain

I study architecture at IIT Kharagpur and build tools for product and building analytics. I’m interested in how people move through spaces and digital products, where they get stuck, and how to measure whether a design change helps.

[Portfolio](https://saumyadeep-gain.onrender.com/) · [LinkedIn](https://www.linkedin.com/in/saumyadeep-gain/) · [All projects](https://saumyadeep-gain.onrender.com/#work)

## Recent projects

**[OfferLab · Campaign decisions](https://github.com/saumyadeepgain/rfm-customer-segmentation/tree/86940d4b8dcc5d14689230899380aedfe057e95d/offerlab)**  
Does choosing an email for each customer group beat sending everyone the same campaign? I used half of a 64,000-customer randomized experiment to learn a targeting rule and the other half to evaluate it. The simpler email led on estimated contribution, but the direct comparison was inconclusive. Change the contact cost and inspect the decision.

**[Project Studio · Six offline demos](https://github.com/saumyadeepgain/feature-prioritization-engine/tree/9ce44e83094bb672c9c5c9b304e73600d82a73e9/studio)**  
Start with Sitefold to see how changing an architectural drawing can reopen a delivery approval. Try Hisaab to settle a shared expense, or use DeliveryIQ to decide which orders deserve a manual review. The same file includes checkout experiments, electricity forecasts and search evaluation.

| Study | What I checked | What I learned |
| --- | --- | --- |
| [Demand across 40 meter series](https://github.com/saumyadeepgain/building-energy-forecasting/tree/1bb10698afeadcb56562dfc3159e92540dccaa12) | Historical saved-output replay across 64,091 matched observations (not necessarily 40 distinct physical sites) | The previous hour still won at two meters. |
| [Retrieval audit](https://github.com/saumyadeepgain/agentic-rag-eval-pipeline/tree/6a03ecb9b54717017b8b9039281b5a31323e20a6) | Traced missing documents for 30 questions across three domains | All five complete misses at rank five for word TF-IDF came from legal questions. |

The two HTML projects run locally after download; they are **not deployed public websites**. [Download OfferLab](https://github.com/saumyadeepgain/rfm-customer-segmentation/blob/86940d4b8dcc5d14689230899380aedfe057e95d/offerlab/OfferLab.html) or [download the aggregate-only Project Studio](https://github.com/saumyadeepgain/feature-prioritization-engine/blob/9ce44e83094bb672c9c5c9b304e73600d82a73e9/web/studio.html) (choose the raw file, then open locally). The two downloads were checked locally in Chromium at desktop and mobile sizes; they are separate from the hosted builds. Historical and simulated evidence is distinct; no customer impact, production adoption, or full accessibility certification is claimed.

## Two tools to try

**[Cartscope](https://saumyadeep-gain.onrender.com/cartscope.html)** · Select **Mobile** to see where shoppers leave checkout. Estimate the traffic needed for an A/B test, then turn the proposal into a roadmap item and export a decision brief. [Store walkthrough](https://github.com/saumyadeepgain/feature-prioritization-engine/blob/main/CARTSCOPE.md)

**[Meterdesk](https://meterdesk-sgain.onrender.com/)** · Compare three ways to forecast a building’s next hour of electricity demand. Change the forecast method to see which hours it misses most, then export those readings for investigation. [Forecasting study](https://github.com/saumyadeepgain/building-energy-forecasting)

The linked browser tools are hosted separately from the newer review branches above. Try the simulated examples or import your own CSV. The simulated examples avoid use of private customer data; review the app source before importing confidential records.

## Selected work

| Project | Question | Approach |
| --- | --- | --- |
| [Release planning](https://github.com/saumyadeepgain/feature-prioritization-engine) | Which features fit in 25 person-weeks? | RICE, WSJF, knapsack optimization |
| [Building demand](https://github.com/saumyadeepgain/building-energy-forecasting) | Can trained models beat yesterday’s same-hour reading? | Time-series backtesting, gradient boosting |
| [Checkout funnel](https://github.com/saumyadeepgain/funnel-retention-analysis) | Where does mobile conversion fall behind desktop? | DuckDB, event data, cohort analysis |
| [A/B experiments](https://github.com/saumyadeepgain/ab-test-statistical-analysis-simulator) | Should a game move its first gate from level 30 to 40? | Power, allocation checks, confidence intervals |
| [Retail segmentation](https://github.com/saumyadeepgain/rfm-customer-segmentation) | Which customers should enter a reminder experiment? | UCI Online Retail, RFM, K-means |
| [Retrieval evaluation](https://github.com/saumyadeepgain/agentic-rag-eval-pipeline) | Did search retrieve the evidence needed for an answer? | BM25, recall, ranking metrics |

**Hosted demos observed in the browser** · [Checkout and retention](https://funnel-sgain.onrender.com/) · [Experiment simulator](https://experiments-sgain.onrender.com/) · [Roadmap optimizer](https://roadmap-sgain.onrender.com/) (recovered after free-tier cold start; Cartscope is a static fallback). The portfolio, Cartscope, Meterdesk, funnel, experiment and roadmap interfaces opened and responded on existing deployed builds; the pinned review revisions below have not been verified as live deployments.

## Technical review branches · 30 December 2026

These are additive, reproducible **review branches**, separate from the live demos above. The original main branches are unchanged. The examples are synthetic except where the historical saved-output replay is explicitly identified. They do not claim customer impact, causal lift, production deployment or verified business value.

| Project | What was implemented and checked | Evidence boundary |
| --- | --- | --- |
| [Building demand](https://github.com/saumyadeepgain/building-energy-forecasting/tree/694e8873b9e3ef5b38c37143f4a0aa69937293db) | Historical saved-output replay: 64,091 holdout rows across 40 series; MAE 1.6045 → 0.9059 native units. | No raw-data retraining or savings claim. |
| [Retrieval evaluation](https://github.com/saumyadeepgain/agentic-rag-eval-pipeline/tree/b0d03a1ae07b2f43b7ee6259eda18fa5315bab48) | 30 queries, 89 documents; common representation BM25 Recall@5 77.1%, with alternative retrieval comparisons. | Retrieval evidence, not generated-answer quality. [CI](https://github.com/saumyadeepgain/agentic-rag-eval-pipeline/actions/runs/52611291034) |
| [Checkout funnel](https://github.com/saumyadeepgain/funnel-retention-analysis/tree/26842aee8592242a94717fe28d881e8b70b34026) | Strict ordered, same-session funnel with mature windows; 18 synthetic tests. | Not incremental conversion lift. |
| [Experiment analysis](https://github.com/saumyadeepgain/ab-test-statistical-analysis-simulator/tree/288fd8ed9538f09a79304806ce32a7864adb3db9) | Fixed-horizon decision tab with exact allocation checks, simultaneous bounds and adverse guardrails; 11 corrected contract tests. | Synthetic example; candidate for human review only. |
| [Release planning](https://github.com/saumyadeepgain/feature-prioritization-engine/tree/6a12a6b20594bfda18a716be11c560497fa1c5c2) | Exact constraint/scenario planner; 120 generated independent-oracle cases. Illustrative high guard: 91 points / 24.8 high-estimate weeks. | Planning estimates, not actual delivery. |
| [Retail segmentation](https://github.com/saumyadeepgain/rfm-customer-segmentation/tree/1c4dcb68bdc67bde1b6125a5172df3accf33b998) | Cutoff-safe baseline fit, mature new-invoice repeat and frozen-model transitions; 12 independent unit tests. | Synthetic time audit; original UCI metrics unchanged. |
| [Pronunciation-score evaluation](https://github.com/saumyadeepgain/accent-detection-gop/tree/b72a1ddb35391799cf61af2116ca9d616e1c29a4) | Speaker-disjoint split audit, failure accounting and paired-rating coverage; 11 new synthetic tests. | No real speech or identity inference; [CI](https://github.com/saumyadeepgain/accent-detection-gop/actions/runs/52648054560). |

### Review the newer offline companions

- [Static site and Cartscope review](https://github.com/saumyadeepgain/feature-prioritization-engine/tree/cc051eeb066b2197743bfdbdb017c9ccdc1a3fa1): corrected locally tested static UI.
- [Meterdesk review](https://github.com/saumyadeepgain/building-energy-forecasting/tree/1bb10698afeadcb56562dfc3159e92540dccaa12): benchmark and responsive browser checks, historical meter-series evidence only.
- [Retrieval audit review](https://github.com/saumyadeepgain/agentic-rag-eval-pipeline/tree/6a03ecb9b54717017b8b9039281b5a31323e20a6): corrected evidence and rank audit, not generated-answer quality; [CI](https://github.com/saumyadeepgain/agentic-rag-eval-pipeline/actions/runs/52647376614).

- [Release review HTML](https://github.com/saumyadeepgain/feature-prioritization-engine/blob/6a12a6b20594bfda18a716be11c560497fa1c5c2/web/release-review.html): download and open the generated scenario report locally.
- [Temporal RFM HTML](https://github.com/saumyadeepgain/rfm-customer-segmentation/blob/1c4dcb68bdc67bde1b6125a5172df3accf33b998/qa/example_output/rfm_time_audit.html): local aggregate diagnostic report.
- [Fixed-horizon experiment review](https://github.com/saumyadeepgain/ab-test-statistical-analysis-simulator/tree/288fd8ed9538f09a79304806ce32a7864adb3db9/experiment_review): run the optional tenth Streamlit tab from the review branch.

For each project, see its branch README for exact reproduction steps, fixture provenance, tests and limitations.

## Additional research code

- [Pronunciation scoring and speaker-disjoint evaluation](https://github.com/saumyadeepgain/accent-detection-gop/tree/b72a1ddb35391799cf61af2116ca9d616e1c29a4): offline synthetic engineering checks; real-speech accuracy and human-rating agreement remain unvalidated. No identity or employment-screening claim.
- [Selective emotion-classification research](https://github.com/saumyadeepgain/meld-emotion/tree/d2123e1a787efe01b1ed42dc579ece58828a8298): archived test metrics and confidence-coverage curve; exploratory threshold sweep, fine-tuned checkpoint absent.
- [Multimodal image captioning](https://github.com/saumyadeepgain/multimodal-image-captioning/tree/9a59488faa90d186515ca5ff0fc8e9c2ecdd4c37): synthetic CPU/inference engineering tests; no bundled trained Flickr8k checkpoint or held-out caption-quality scores.
- [Deepfake detector research](https://github.com/saumyadeepgain/deepfake-detector/tree/04cdec46951dccfbd23f6eee81c3b2f5e24ccdd5): CPU synthetic code-path tests; no bundled trained checkpoint, held-out classifier accuracy, or claim that an image can be authenticated.

These are research projects, not hosted inference services. See each repository for the intended reproduction and evidence limits. Reference-material forks are excluded from this software portfolio.
