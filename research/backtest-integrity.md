# Research note 01: What would make a backtest worth inspecting?

**Scope:** literature and implementation-design review, not a new empirical study. No strategy was tested for this note, and no return or performance claim is made.

## The problem

A backtest is easy to over-interpret if researchers try many changes and present only the best historical outcome. Rej, Seager, and Bouchaud describe in-sample overfitting arising both from favorable market noise and from iterative attempts to improve a strategy after looking at its backtest.[1] For our desk, a polished equity curve should therefore never stand in for a record of the research process.

Execution assumptions matter too. QuantConnect's LEAN documentation models transaction fees in backtests to approximate costs incurred when orders fill.[2] Its slippage documentation defines the gap between expected and actual fill prices and explains that slippage models make simulations more realistic.[3] These documents describe another platform's design, not a validation of any SKR implementation.

## What this changes in our framework design

These are **proposed requirements**, derived from the sources above; none is implemented here yet.

1. **Log the research trail.** A run should record the strategy definition, data window, parameter set, baseline, and which trials preceded the selected result. Otherwise the reported winner conceals the search process suggested by the overfitting literature.[1]
2. **Keep an untouched evaluation window.** Specify the development/evaluation split before comparing variants; report both outcomes and label any reuse of the evaluation window as further development. This is our proposed precaution against the in-sample selection problem, not a claim that one split eliminates overfitting.[1]
3. **Expose execution costs.** Every result should state the fee model, slippage model, order timing, and fill rule. Show a gross result and at least one cost-sensitive result so readers can see what depends on execution assumptions.[2][3]
4. **Make the result auditable.** Attach data provenance, dataset dates, instrument and bar frequency, code/config version, rejected or failed runs, and limitations to each research deck. This is a design proposal, not an existing feature.

## Questions for the first experiment

- Which market and legally redistributable dataset should serve as the reference example?
- What information is available when a signal fires, and at what later timestamp can an order fill?
- How should we report parameter search breadth without burdening simple exploratory work?
- Which baseline and cost-sensitivity scenarios make a result easiest to challenge?

**Next step:** settle the first dataset and write a testable experiment specification before building a simulator. Until then, this note is a research agenda, not evidence of strategy performance.

## Sources

[1] https://arxiv.org/abs/1902.01802 — How should you discount your backtest PnL?
[2] https://www.quantconnect.com/docs/v2/writing-algorithms/reality-modeling/transaction-fees/key-concepts — QuantConnect transaction fees
[3] https://www.quantconnect.com/docs/v2/writing-algorithms/reality-modeling/slippage/key-concepts — QuantConnect slippage
