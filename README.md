# Saumyadeep Gain

I study architecture at IIT Kharagpur and build tools for product and building analytics. I’m interested in how people move through spaces and digital products, where they get stuck, and how to measure whether a design change helps.

[Portfolio](https://saumyadeep-gain.onrender.com/) · [LinkedIn](https://www.linkedin.com/in/saumyadeep-gain/) · [All projects](https://saumyadeep-gain.onrender.com/#work)

## Recent projects

**[OfferLab · Campaign decisions](https://github.com/saumyadeepgain/rfm-customer-segmentation/tree/859926445aa96f8a2aebadbad81985ea6df9408a/offerlab)**  
Does choosing an email for each customer group beat sending everyone the same campaign? I used half of a 64,000-customer randomized experiment to learn a targeting rule and the other half to evaluate it. The simpler email led on estimated contribution, but the direct comparison was inconclusive. Change the contact cost and inspect the decision.

**[Project Studio · Six offline demos](https://github.com/saumyadeepgain/feature-prioritization-engine/tree/4045b08931a6c04962f2628570ccca02ed7f5374/studio)**  
Start with Sitefold to see how changing an architectural drawing can reopen a delivery approval. Try Hisaab to settle a shared expense, or use DeliveryIQ to decide which orders deserve a manual review. The same file includes checkout experiments, electricity forecasts and search evaluation.

| Study | What I checked | What I learned |
| --- | --- | --- |
| [Demand across 40 buildings](https://github.com/saumyadeepgain/building-energy-forecasting/tree/7937ed45461322415bf7757d42d1de03b2bf57ba#monitoring-hourly-demand-across-40-real-buildings) | Compared one-hour forecasts over 64,091 matched observations | The previous hour still won at two meters. |
| [Retrieval audit](https://github.com/saumyadeepgain/agentic-rag-eval-pipeline/tree/00dfbf95c9d4c0bfbb9fe8700d50d77d27f62021#which-questions-lose-evidence) | Traced missing documents for 30 questions across three domains | All five complete misses at rank five for word TF-IDF came from legal questions. |

The two HTML projects run locally after download. The case studies use historical or simulated data and include reproducible checks.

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
