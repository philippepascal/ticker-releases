# Ticker Use Cases

Ten representative use cases that demonstrate ticker's core features.

1. **Mortgage amortization** — Build a full amortization schedule from a single `pmt` formula and recursive `Balance[-1]` references. Derive cumulative interest, principal paid, and remaining balance at every tick.

2. **Stock technical analysis** — Import an OHLCV CSV and compute rolling moving averages, daily range, and momentum signals using column range references (`Close[t-5:t]`).

3. **Compound savings growth** — Model a monthly savings plan with FV-based compounding. Track the running portfolio value tick-by-tick using recursive references. Use a property formula to report the final balance.

4. **Rent-vs-buy break-even** — Full financial model comparing homeownership costs against renting over 30 years. A filtered sheet isolates the month where buying first becomes cheaper, using `filter(lt(diff, 0)).sourceTick[0:0]`.

5. **Portfolio P&L** — Import a JSON portfolio (shares × prices) and compute per-position gain/loss, portfolio weight, and total return. Use properties for aggregate totals across all positions.

6. **Temperature anomaly detection** — Import a time-series of sensor readings without headers. Compute a rolling average, then create a filtered sheet that surfaces only the ticks where the reading deviates by more than a threshold from the rolling mean.

7. **Monte Carlo savings projection** — Use `randfloat` to model variable annual returns. Build a recursive running balance that compounds at a randomly-varying rate each tick, then use `min`/`max`/`avg` property formulas to summarise the distribution at the final tick.

8. **Population growth model** — Model logistic or exponential growth with a single recursive formula (`Pop = mul(Pop[-1], growthRate)`). Set initial conditions via properties and observe how the population evolves.

9. **Multi-scenario loan comparison** — Use three sheets (conservative, moderate, aggressive interest rate assumptions) with identical column layouts. Properties on each sheet expose total interest paid, allowing side-by-side comparison.

10. **Headless batch processing** — Use a template project with a `_template_input_col` property to run ticker in headless mode (`-t`) over an input file and emit computed output properties as JSON for downstream tooling.
