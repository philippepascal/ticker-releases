# Use Cases — Step-by-Step Walkthrough

This document walks through all ten use cases listed in `use_cases.md`. Each section covers setup, data entry, formulas, and what to observe.

---

## 1. Mortgage Amortization

**Demonstrates:** `pmt`, recursive `col[-1]` references, cumulative sums, property formulas.

### Setup

Launch ticker, then add a sheet named `Amortization`:

```
:as Amortization
```

Set the sheet to 360 ticks (30 years × 12 months):

```
:sp tickCount 360
```

Add properties for the loan parameters:

```
:sp principal 400000
:sp apr       0.065
:sp nper      360
```

### Columns

Add six columns (`:ac <name>` for each):

| Column      | Tick 0 formula                          | Tick 1 formula (propagates)                     |
|-------------|------------------------------------------|-------------------------------------------------|
| Payment     | `=pmt(div(apr,12), nper, principal)`    | *(leave empty — same value every tick via fill)* |
| Balance     | `=principal`                             | `=sum(mul(Balance[-1], sum(1, div(apr,12))), neg(Payment))` |
| Interest    | `=mul(Balance[-1], div(apr,12))`        | *(same formula, propagates)*                    |
| Principal   | `=sum(Payment, neg(Interest))`           | *(same formula, propagates)*                    |
| CumInterest | `=Interest`                              | `=sum(CumInterest[-1], Interest)`               |
| CumPrincipal| `=Principal`                             | `=sum(CumPrincipal[-1], Principal)`             |

For `Payment`, use `fill` so the value is locked to tick 0 and never recomputed:

```
=fill(pmt(div(apr,12), nper, principal))
```

### Property formulas

Open the property panel (`p`), navigate to a new property slot, and set:

```
:sp totalInterest  =CumInterest
:sp finalBalance   =Balance
```

Ticker evaluates property formulas at the last tick by default (tick = `tickCount - 1`). `totalInterest` reports the full interest paid over the life of the loan.

### What to observe

- Balance decreases to near zero by tick 359.
- CumInterest rises steeply early when the balance is high.
- Changing `apr` or `principal` instantly re-evaluates the entire sheet.

---

## 2. Stock Technical Analysis

**Demonstrates:** CSV import, rolling window ranges (`col[t-N:t]`), min/max over range.

### Data file

```
ticker-cl/examples/stock_prices.csv
```

Contains 21 trading days of OHLCV data (Date, Open, High, Low, Close, Volume).

### Import

```bash
ticker -f ticker-cl/examples/stock_prices.csv
```

Or from inside the TUI:

```
:i
```

Follow the prompts to select the file. The importer auto-detects the CSV header, creating columns: `Date`, `Open`, `High`, `Low`, `Close`, `Volume`.

### Add derived columns

After import, add the following columns:

**Daily range** (how wide the day was):

```
:ac Range
```

At tick 0, enter:

```
=sum(High, neg(Low))
```

This propagates to all ticks automatically.

**5-day moving average of Close:**

```
:ac MA5
```

At tick 0, enter (it returns `None` until there are 5 ticks of history, which is expected):

```
=avg(Close[t-4:t])
```

**5-day high (resistance level):**

```
:ac High5
=max(High[t-4:t])
```

**5-day low (support level):**

```
:ac Low5
=min(Low[t-4:t])
```

**Signal — close above 5-day MA:**

```
:ac Signal
=gt(Close, MA5)
```

Returns 1 when Close > MA5, 0 otherwise.

### Filter to signal days

Create a filtered sheet showing only the days the close broke above the MA:

```
:filter Stocks gt(Signal, 0)
```

A new sheet tab appears containing only the ticks where the signal fired.

### Property summary

```
:sp avgRange =avg(Range[:])
:sp maxClose =max(Close[:])
:sp minClose =min(Close[:])
```

---

## 3. Compound Savings Growth

**Demonstrates:** Recursive running balance, `fv`-style compounding, property formulas, `fill`.

### Setup

```
:as Savings
:sp tickCount     240      ← 20 years of monthly ticks
:sp monthlyDeposit 500
:sp annualReturn  0.07
```

### Columns

**MonthlyRate** (constant — use `fill` to lock it):

```
:ac MonthlyRate
=fill(div(annualReturn, 12))
```

**Deposit** (constant monthly contribution):

```
:ac Deposit
=fill(monthlyDeposit)
```

**Balance** — this is the core recursive formula:

- Tick 0:  `=Deposit`
- Tick 1:  `=sum(mul(Balance[-1], sum(1, MonthlyRate)), Deposit)`

The tick 1 formula propagates forward, compounding each prior balance and adding the monthly deposit.

### Properties

```
:sp finalBalance =Balance
:sp totalDeposited =mul(monthlyDeposit, tickCount)
:sp totalGains =sum(Balance, neg(mul(monthlyDeposit, tickCount)))
```

### What to observe

- Increasing `annualReturn` from 0.07 to 0.10 immediately recalculates all 240 ticks.
- `totalGains` shows the compounding effect over time.
- Change `monthlyDeposit` to compare savings scenarios instantly.

---

## 4. Rent-vs-Buy Break-Even

**Demonstrates:** Complex multi-column financial model, filtered sheet, `sourceTick` property.

An existing complete example lives at:

```
ticker-core/tests/mortgageCalc/
```

Open it:

```bash
ticker ticker-core/tests/mortgageCalc
```

### Model overview

The `Monthly Payments` sheet contains:

| Column        | What it tracks                                      |
|---------------|-----------------------------------------------------|
| `Payment`     | Fixed monthly mortgage payment (`pmt`)              |
| `Balance`     | Remaining principal each month                      |
| `Interest`    | Interest portion of payment                         |
| `Principal`   | Principal portion of payment                        |
| `Equity`      | `houseCost - Balance`                               |
| `CumInterest` | Cumulative interest paid                            |
| `Rent`        | Equivalent rent, growing with inflation             |
| `CumRent`     | Cumulative rent paid                                |
| `savings`     | Down-payment invested and compounding               |
| `NetAdvantage`| `CumRent - CumInterest - taxes` (positive = buying wins) |
| `houseResale` | Estimated house value growing with inflation        |
| `diff`        | `savings - CumRent - houseResale + Balance + CumInterest` |

### Break-even property

The `breakEvenMonth` property uses a filtered range to find the first tick where `diff < 0` (buying becomes cheaper):

```
=filter(lt(diff, 0)).sourceTick[0:0]
```

`sourceTick` is a virtual column on filtered sheets that holds the original tick index. `[0:0]` picks the first matching tick (the zeroth result of the filter).

### Experiment

- Change `mortgageApr` (e.g., from `0.065` to `0.04`) and watch `breakEvenMonth` update.
- Change `equivalentRent` to see how rent level affects the break-even point.
- Navigate to the `breakEvenMonth` value in the property panel — it shows the month number directly.

---

## 5. Portfolio P&L

**Demonstrates:** JSON import, per-row calculations, property aggregates.

### Data file

```
ticker-cl/examples/portfolio.json
```

Contains 10 stock positions: `symbol`, `shares`, `purchase_price`, `current_price`.

### Import

```bash
ticker -f ticker-cl/examples/portfolio.json
```

Each JSON object becomes one tick. Ticker creates columns: `symbol`, `shares`, `purchase_price`, `current_price`.

### Add derived columns

**Cost basis:**

```
:ac Cost
=mul(shares, purchase_price)
```

**Current value:**

```
:ac Value
=mul(shares, current_price)
```

**Gain / Loss in dollars:**

```
:ac GainLoss
=sum(Value, neg(Cost))
```

**Return percentage:**

```
:ac ReturnPct
=mul(div(GainLoss, Cost), 100)
```

**Portfolio weight (requires total — computed as a property first, then referenced):**

```
:sp totalValue =Value
```

Then add a column:

```
:ac Weight
=mul(div(Value, totalValue), 100)
```

### Property summary

```
:sp totalCost     =Cost
:sp totalValue    =Value
:sp totalGainLoss =GainLoss
:sp totalReturn   =mul(div(totalGainLoss, totalCost), 100)
```

### Filter to winners only

```
:filter Portfolio gt(GainLoss, 0)
```

The filtered sheet shows only profitable positions.

---

## 6. Temperature Anomaly Detection

**Demonstrates:** TSV import without headers, column renaming, rolling average, filtered sheet for outliers.

### Data file

```
ticker-cl/examples/temperatures.tsv
```

Tab-separated, no header row. Four columns: index, sensor A, sensor B, sensor C.

### Import

```bash
ticker -f ticker-cl/examples/temperatures.tsv --no-header --col-names Index,SensorA,SensorB,SensorC
```

Or interactively:

```
:i
```

At the "Column names" prompt, enter: `Index,SensorA,SensorB,SensorC`.

### Add anomaly detection

**5-tick rolling average of SensorA:**

```
:ac AvgA
=avg(SensorA[t-4:t])
```

**Deviation from rolling average:**

```
:ac DeviationA
=abs(sum(SensorA, neg(AvgA)))
```

**Threshold (fill so it is a constant):**

```
:ac Threshold
=fill(2.0)
```

**Anomaly flag:**

```
:ac Anomaly
=gt(DeviationA, Threshold)
```

### Create an anomaly sheet

```
:filter Temperatures gt(Anomaly, 0)
```

This filtered sheet shows only the ticks where SensorA deviated more than 2 units from its rolling mean. Navigate the sheet to inspect anomalous readings across all sensors at those times.

### Properties

```
:sp anomalyCount =count(Anomaly[:])
:sp maxDeviation =max(DeviationA[:])
```

---

## 7. Monte Carlo Savings Projection

**Demonstrates:** `randfloat` (tick-seeded deterministic RNG), recursive running balance, property distribution summary.

### Setup

```
:as MonteCarlo
:sp tickCount     240     ← 20 years, monthly
:sp monthlyDeposit 1000
:sp minReturn     0.03    ← minimum annual return
:sp maxReturn     0.12    ← maximum annual return
```

### Columns

**RandomRate** — a different random monthly rate at every tick, seeded by the tick number so the simulation is reproducible:

```
:ac RandomRate
=div(randfloat(minReturn, maxReturn), 12)
```

**Balance** — recursive compounding with the variable rate:

- Tick 0: `=monthlyDeposit`
- Tick 1: `=sum(mul(Balance[-1], sum(1, RandomRate)), monthlyDeposit)`

### Properties

```
:sp finalBalance    =Balance
:sp totalDeposited  =mul(monthlyDeposit, tickCount)
:sp totalGain       =sum(Balance, neg(totalDeposited))
```

### What to observe

- The balance path varies each simulation. To get a different path, change the `tickCount` (which shifts all tick seeds) or add a `seed` offset property and include it in the `randfloat` call.
- Compare across multiple sheets (see use case 9) to see a distribution of outcomes.

---

## 8. Population Growth Model

**Demonstrates:** Recursive formulas, properties as parameters, exponential vs. logistic growth.

### Setup

```
:as Population
:sp tickCount      100
:sp initialPop     1000
:sp growthRate     1.03    ← 3% per tick
:sp carryingCap    50000   ← for logistic model
```

### Exponential growth

Add a single column `Pop`:

- Tick 0: `=initialPop`
- Tick 1: `=mul(Pop[-1], growthRate)`

Watch the population grow exponentially. At tick 99 the value is `initialPop × growthRate^99`.

### Logistic growth (extend the model)

Add a column `LogisticPop`:

- Tick 0: `=initialPop`
- Tick 1: `=sum(LogisticPop[-1], mul(growthRate, LogisticPop[-1], sum(1, neg(div(LogisticPop[-1], carryingCap)))))`

The population now levels off as it approaches `carryingCap`.

### Properties

```
:sp peakGrowth =max(LogisticPop[:])
:sp finalPop   =LogisticPop
```

### Experiment

- Reduce `growthRate` to 1.01 (1% growth). The logistic model stabilises faster.
- Increase `carryingCap` to see the population continue growing further.

---

## 9. Multi-Scenario Loan Comparison

**Demonstrates:** Multiple sheets, shared column structure, per-sheet properties, side-by-side comparison.

### Create three sheets

```
:as Conservative    ← low-rate scenario
:as Moderate        ← mid-rate scenario
:as Aggressive      ← high-rate scenario
```

### On each sheet, set parameters

Navigate to each sheet (`]` / `[`) and set properties:

| Sheet        | `tickCount` | `principal` | `apr`  |
|--------------|-------------|-------------|--------|
| Conservative | 360         | 400000      | 0.040  |
| Moderate     | 360         | 400000      | 0.065  |
| Aggressive   | 360         | 400000      | 0.090  |

### Same column structure on all sheets

For each sheet, add these columns:

**Payment** (fill — constant throughout the loan):

```
=fill(pmt(div(apr,12), tickCount, principal))
```

**Balance:**

- Tick 0: `=principal`
- Tick 1: `=sum(mul(Balance[-1], sum(1, div(apr,12))), neg(Payment))`

**CumInterest:**

- Tick 0: `=mul(Balance[-1], div(apr,12))`
- Tick 1: `=sum(CumInterest[-1], mul(Balance[-1], div(apr,12)))`

### Per-sheet summary properties

```
:sp monthlyPayment =Payment
:sp totalInterest  =CumInterest
:sp totalPaid      =mul(Payment, tickCount)
```

### Compare

Switch between sheets with `]` / `[`. The property panel (press `p`) shows the summary for each scenario instantly.

Example results:

| Scenario     | Monthly Payment | Total Interest |
|--------------|-----------------|----------------|
| Conservative | ~$1,910         | ~$288K         |
| Moderate     | ~$2,528         | ~$510K         |
| Aggressive   | ~$3,219         | ~$759K         |

---

## 10. Headless Batch Processing

**Demonstrates:** Template mode, `_template_input_col`, `_template_output_prop`, headless `-t` flag.

### What templates do

A template project is a saved ticker project where certain properties mark it as a headless processor:

- `_template_input_col` — the column that receives the input data (one value per tick)
- `_template_output_prop` — comma-separated property keys to emit as output

When you run `ticker -t <template_dir> -i <input_file>`, ticker loads the input into the designated column, evaluates all formulas, and prints the output properties.

### Existing templates

Three ready-to-use templates live in `ticker-cl/templates/`:

**Statistics** — computes min, max, avg, count over an input column:

```bash
echo -e "3\n7\n2\n9\n4" | ticker -t ticker-cl/templates/statistics
# Output: result_min=2, result_max=9, result_avg=5, result_count=5
```

```bash
ticker -t ticker-cl/templates/statistics -i ticker-cl/examples/stock_prices.csv -j
# Outputs JSON: {"result_min":..., "result_max":..., "result_avg":..., "result_count":...}
```

**Max finder:**

```bash
ticker -t ticker-cl/templates/max_finder -i mydata.csv -p result
```

**Mortgage summary** — computes total paid, payment count, average payment from a payment series:

```bash
ticker -t ticker-cl/templates/mortgage_summary -i ticker-cl/examples/mortgage_payments.csv -p total_paid,avg_payment -j
```

### Building a custom template

1. Create a project with the columns and formulas you need.
2. Load your data into an input column.
3. Add property formulas for the values you want to report.
4. Add the template marker properties:
   ```
   :sp _template_input_col    Values
   :sp _template_output_prop  result_min,result_max,result_avg
   :sp _template_description  "Computes statistics over a column of numbers"
   ```
5. Save: `:w my_template`
6. Run headlessly:
   ```bash
   ticker -t my_template -i data.csv -j
   ```

The `-j` flag emits JSON output suitable for piping to `jq` or other tools.
