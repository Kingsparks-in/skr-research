# Build roadmap

This is a sequence of proposed work, not a list of shipped features. Decisions on markets, data licensing, implementation language, and product scope remain open.

## Research foundation

- [x] Write initial notes on backtest integrity and cost sensitivity.
- [ ] Choose a first market, instrument, bar interval, and legally shareable sample dataset.
- [ ] Define a research-brief schema: hypothesis, signal availability, baseline, split, execution assumptions, and invalidation criteria.

## First reproducible experiment

- [ ] Implement a small reference backtest with explicit signal and fill timestamps.
- [ ] Add deterministic fixtures/tests for timing, fees, slippage, and missing data.
- [ ] Publish an example strategy alongside a naive baseline, including failed variants and limitations.

## Research desk

- [ ] Design a deck/report format that exposes data lineage, trial count, assumptions, and out-of-sample results.
- [ ] Make experiments repeatable from a versioned configuration and documented data access.
- [ ] Invite review of the research protocol before expanding to more markets or strategies.

A checked item means a document exists in this repository, not that an automated platform exists. The first implementation milestone is still open.
