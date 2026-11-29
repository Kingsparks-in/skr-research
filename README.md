# SKR Research

A research builder's workspace for a **trading research desk**: a place to frame strategy ideas, test them against historical data, and show the assumptions behind each result. The long-term goal is an open framework that other researchers can use and extend.

**Where it stands:** This repository currently contains the research direction and project documentation—not a working backtest engine or a finished platform. We're publishing the thinking as we build.

## What we're working toward

1. **Research brief:** define the market, instrument, timeframe, hypothesis, and conditions that would disprove it.
2. **Data and simulation:** record data provenance and timestamps; specify signal timing, order timing, fills, fees, and slippage.
3. **Evaluation:** compare a strategy with a simple baseline, separate development from out-of-sample evaluation, and report sensitivity to costs and parameters.
4. **Research deck:** present the method, results, failures, and limitations in a format another person can inspect and reproduce.

These are design goals, not implemented features. Our research notes examine [backtest integrity](research/backtest-integrity.md) and a proposed [cost-sensitivity test](research/cost-sensitivity.md). They turn published findings into questions and requirements for the framework—not claims of completed experiments. The [build roadmap](ROADMAP.md) tracks what remains to be done.

## For contributors

If you're interested in strategy research or building the tools behind it, start with [CONTRIBUTING.md](CONTRIBUTING.md). We especially welcome feedback on the research workflow and reproducibility requirements. Verified external contributions, if any, are tracked in [CONTRIBUTIONS.md](CONTRIBUTIONS.md).

## Boundaries

Historical backtests are not predictions or trading recommendations. No live-trading capability or verified strategy performance is claimed here. Do not use this repository as investment advice.

