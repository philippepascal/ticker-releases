# Use Cases — Step-by-Step Walkthrough

This document walks through all ten use cases listed in `use_cases.md`. Each section covers setup, data entry, formulas, and what to observe.

---

## Setting properties

Every use case below sets sheet properties, so the mechanics are worth reading
once. There is no set-property command — properties are entered directly in the
property panel:

1. `:sp` shows the panel, and `Tab` moves focus into it.
2. `↑` / `↓` move between properties. The panel's last row is always empty.
3. On that empty bottom row, type the **key** and press `Tab` to cross to the
   value cell.
4. Type the **value** and press `Enter`, which commits it and drops to the next
   row — ready for the next property.

A value beginning with `=` is a formula: press `=` on the value cell to hand off
to the formula tree editor. To change an existing property, move to it and press
`Enter` (or just start typing) instead of using the bottom row.

Wherever this walkthrough shows a block of `key  value` pairs, enter each pair
that way. `:hp` puts the panel away when you are done.

---

## 1. Mortgage Amortization

**Demonstrates:** `pmt`, recursive `col[-1]` references, cumulative sums, property formulas.

### Setup

Launch ticker, then add a sheet named `Amortization`:

```
:as Amortization
```

Show the property panel with `:sp`, `Tab` into it, and set the sheet to 360
ticks (30 years × 12 months):

```
tickCount 360
```

On the panel's empty bottom row, add the loan parameters:

```
principal 400000
apr       0.065
nper      360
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

On the panel's empty bottom row, add two more — pressing `=` on the value cell
opens the formula tree editor:

```
totalInterest  =CumInterest
finalBalance   =Balance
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

Create a filtered sheet showing only the days the close broke above the MA.
`:f` opens the prompt panel and asks for the source sheet, then the condition —
which hands off to the formula tree editor:

```
:f
  sheet      Stocks
  condition  gt(Signal, 0)
```

A new sheet tab appears containing only the ticks where the signal fired.

### Property summary

```
avgRange =avg(Range[:])
maxClose =max(Close[:])
minClose =min(Close[:])
```

---

## 3. Compound Savings Growth

**Demonstrates:** Recursive running balance, `fv`-style compounding, property formulas, `fill`.

### Setup

```
:as Savings
```

On the property panel:

```
tickCount     240      ← 20 years of monthly ticks
monthlyDeposit 500
annualReturn  0.07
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
finalBalance =Balance
totalDeposited =mul(monthlyDeposit, tickCount)
totalGains =sum(Balance, neg(mul(monthlyDeposit, tickCount)))
```

### What to observe

- Increasing `annualReturn` from 0.07 to 0.10 immediately recalculates all 240 ticks.
- `totalGains` shows the compounding effect over time.
- Change `monthlyDeposit` to compare savings scenarios instantly.

---

## 4. Rent-vs-Buy Break-Even

**Demonstrates:** Complex multi-column financial model, filtered range in a property, column aggregators under period zoom.

An existing complete example ships with ticker:

```
testdata/projects/mortgageCalc.tic
```

Open it:

```bash
ticker testdata/projects/mortgageCalc.tic
```

### Model overview

The `Monthly Payments` sheet runs 361 monthly ticks — tick 0 holds the opening
position, ticks 1–360 the thirty years — and contains:

| Column        | What it tracks                                                   |
|---------------|------------------------------------------------------------------|
| `Payment`     | Fixed monthly mortgage payment (`=monthlyMortgage`, from `pmt`)  |
| `Balance`     | Remaining principal — `Balance[t-1]` less this month's `Principal` |
| `Interest`    | Interest portion of the payment — `Balance[t-1] × mortgageApr/12` |
| `Principal`   | Principal portion — `Payment` less `Interest`                    |
| `HouseValue`  | House value, appreciating at `inflationRate` each month           |
| `PropertyTax` | Monthly property tax — `houseCost × propertyTaxRate / 12`         |
| `Equity`      | Net position if you sold now: `HouseValue`, less commission, less `Balance`, less every payment and tax paid so far |
| `Rent`        | Equivalent rent, growing with inflation                          |
| `savings`     | The down payment, drawn down month by month to pay `Rent`         |
| `diff`        | `Equity - savings` — how far buying is ahead of renting           |

The two scenarios are deliberately symmetric. Buying spends the down payment on
the house and then pays the mortgage and the taxes; `Equity` is what that leaves
you holding. Renting keeps the down payment as cash and spends it on rent;
`savings` is what is left of it. `diff` is the gap between them.

### The aggregator row

Five columns — `Payment`, `Interest`, `Principal`, `PropertyTax` and `Rent` —
carry `sum` on the aggr row. These are the *flow* columns: money that moves in a
given month. The rest are *stock* columns — a balance, a value, a position —
that are only meaningful as of a moment.

That distinction is what the aggr row encodes, and it is what makes period zoom
readable. The sheet ships at `period 1` with `periodMultiplier` 12, so one press
of `>` collapses the schedule from months into years. On the yearly view the
five flow columns show the year's total, while `Balance`, `HouseValue`, `Equity`,
`savings` and `diff` show the value at the year's anchor month (`periodAnchor`
is 11, so its twelfth). `<` brings the months back.

### Break-even property

The `breakEvenMonth` property uses a filtered range to find the first tick where
`diff > 0` — the first month the buy scenario's net position overtakes the rent
scenario's:

```
=filter(gt(diff, 0)).sourceTick[0:0]
```

On the shipped file this resolves to **26**: month 26 is where buying pulls
ahead. Open the property panel with `:sp` and read the value to check your copy
agrees.

`filter(cond)` selects the ticks where `cond` is non-zero, and `.sourceTick`
takes their index in this sheet. `[0:0]` picks the first match. This is a
filtered *range* inside a property — it builds no sheet. (A filtered sheet is a
different thing, made with `:f`; see the moving-average sheet in use case 2.
There `sourceTick` is a real column of a real sheet, and `getting_started.md`
draws the distinction in full.)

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
totalValue =Value
```

Then add a column:

```
:ac Weight
=mul(div(Value, totalValue), 100)
```

### Property summary

```
totalCost     =Cost
totalValue    =Value
totalGainLoss =GainLoss
totalReturn   =mul(div(totalGainLoss, totalCost), 100)
```

### Filter to winners only

```
:f
  sheet      Portfolio
  condition  gt(GainLoss, 0)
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

The prompt panel asks for the path, the delimiter, whether there is a header
row, a time column, a tick resolution and a duplicate policy — answer `n` to
`header`, and leave the rest blank.

The interactive import has no column-names field, so a headerless file arrives
with the columns named `col_0`, `col_1`, `col_2`, `col_3`. Rename them on the
**name row**: press `↑` from tick 0 to walk up into the column header, type the
new name over it, and press `Enter`. Do that four times for `Index`, `SensorA`,
`SensorB` and `SensorC`. A name already taken by another column or by a
property is refused.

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
:f
  sheet      Temperatures
  condition  gt(Anomaly, 0)
```

This filtered sheet shows only the ticks where SensorA deviated more than 2 units from its rolling mean. Navigate the sheet to inspect anomalous readings across all sensors at those times.

### Properties

```
anomalyCount =count(Anomaly[:])
maxDeviation =max(DeviationA[:])
```

---

## 7. Monte Carlo Savings Projection

**Demonstrates:** `randfloat` (tick-seeded deterministic RNG), recursive running balance, property distribution summary.

### Setup

```
:as MonteCarlo
```

On the property panel:

```
tickCount     240     ← 20 years, monthly
monthlyDeposit 1000
minReturn     0.03    ← minimum annual return
maxReturn     0.12    ← maximum annual return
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
finalBalance    =Balance
totalDeposited  =mul(monthlyDeposit, tickCount)
totalGain       =sum(Balance, neg(totalDeposited))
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
```

On the property panel:

```
tickCount      100
initialPop     1000
growthRate     1.03    ← 3% per tick
carryingCap    50000   ← for logistic model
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
peakGrowth =max(LogisticPop[:])
finalPop   =LogisticPop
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
monthlyPayment =Payment
totalInterest  =CumInterest
totalPaid      =mul(Payment, tickCount)
```

### Compare

Switch between sheets with `]` / `[`. The property panel — `:sp` to show it — gives the summary for each scenario instantly.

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
   _template_input_col    Values
   _template_output_prop  result_min,result_max,result_avg
   _template_description  "Computes statistics over a column of numbers"
   ```
5. Save: `:w my_template`
6. Run headlessly:
   ```bash
   ticker -t my_template -i data.csv -j
   ```

The `-j` flag emits JSON output suitable for piping to `jq` or other tools.
