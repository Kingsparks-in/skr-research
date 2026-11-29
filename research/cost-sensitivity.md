# Research note 02: Cost sensitivity as a test, not a footnote

**Status:** proposed experiment protocol. No prices, fills, or strategy returns have been computed here.

## Evidence we are using

QuantConnect's LEAN docs say that transaction-fee models are used in backtests to model fees incurred when orders fill.[2] The same documentation notes that a brokerage model may set the default fee model, so an experiment should not assume that a default represents the intended broker.[2] Its slippage documentation defines slippage as the difference between expected and actual fill prices; it also notes that volatility and delays can affect it.[3]

Those are descriptions of LEAN's modeling approach, not proof that a particular fee or slippage estimate is correct for our future platform.

## Proposed first test

Select one market and a small, properly licensed historical dataset. Run one simple, explicitly defined strategy and a naive baseline on the same dates. Freeze the signal rule before inspecting an evaluation window; record the number of variations attempted. These are planned steps, not completed work.

For each run, compare:

| Scenario | Fees | Slippage | Purpose |
| --- | --- | --- | --- |
| Gross | Zero | Zero | Show the idealized upper-bound simulation |
| Reference | Published, instrument-appropriate schedule | Explicit, documented assumption | Show the result under stated trading conditions |
| Stress | Higher than the reference assumption | Higher than the reference assumption | Check whether a finding depends on optimistic fills |

The table specifies **scenarios**, not estimated values or observed outcomes. The reference schedule and stress levels cannot be chosen responsibly until a market, order type, broker context, and data granularity have been selected. The research deck should show trade count and gross/net results for each scenario, with its source data, assumptions, and limitations. This is a design choice motivated by the documented impact of fees and slippage on simulation realism.[2][3]

## Failure conditions to disclose

- The result disappears under plausible fees or slippage.
- The strategy needs fills at prices that were not available when the signal was known.
- A single changed parameter reverses the conclusion.
- The dataset cannot be traced or legally shared for reproduction.

A failed test is still useful research. Publish the assumptions and failure rather than replacing the run with only the best-looking variant; iterative selection can inflate in-sample expectations.[1]

## Sources

[1] https://arxiv.org/abs/1902.01802 — How should you discount your backtest PnL?
[2] https://www.quantconnect.com/docs/v2/writing-algorithms/reality-modeling/transaction-fees/key-concepts — QuantConnect transaction fees
[3] https://www.quantconnect.com/docs/v2/writing-algorithms/reality-modeling/slippage/key-concepts — QuantConnect slippage
