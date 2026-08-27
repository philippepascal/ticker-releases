# What is Ticker?

Ticker is a tool for building **time-series models** in plain-text spreadsheets. It runs in a terminal or as a native Mac app. No cloud, no subscription, no account. Your data stays in files on your machine.

---

## What it does

Ticker lets you build grids where every row is a **tick** (a time step) and every column is a value or formula.

- **Import data** — load CSV, TSV, or JSON files directly into a sheet
- **Write formulas** — define how each column is computed: arithmetic, financial functions (`pmt`, `pv`, `fv`), statistics, logic, rolling windows
- **Reference other ticks** — a formula can look backwards or forwards: `Balance[-1]` is the balance one row above; `Close[t-4:t]` is a rolling 5-tick window
- **Build recursive models** — a column can depend on its own previous value, making it natural to model compounding, amortization, growth, or simulation
- **Aggregators** — each column can carry an aggregation function (`sum`, `avg`, `min`, `max`, `count`) shown as a footer row, so totals and averages are always visible without writing extra formulas
- **Formatters** — columns can display values with a built-in format: currency (`$`, `€`), percentage, boolean (`yes/no`, `true/false`), or MIDI note names
- **Properties as first-class formula results** — a sidebar holds key-value pairs where the value can be a formula that reduces an entire column to a single number (`=avg(Return[:])`, `=max(Balance[:])`, `=filter(gt(diff, 0)).sourceTick[0:0]`); this is how you surface summaries without cluttering the grid
- **Filter and slice** — create derived sheets that show only the rows matching a condition
- **Export** — save as a directory of CSVs, or export to `.xlsx`
- **Run headlessly** — use a saved project as a template to process input files and emit JSON results from the command line

---

## The interface

Ticker's interface is modal, inspired by Vim. You move between modes — moving through the grid, editing a value, building a formula, typing a command — instead of reaching for the mouse. Formula entry is guided step by step: press `=`, type the formula name, then enter each argument in sequence. No parentheses to type; the UI prompts you for each argument and assembles the expression for you.

Properties have their own panel — `:sp` shows it, `:hp` hides it, and `Tab` moves focus between it and the grid. Properties can hold plain values or formulas. A property formula runs against the full column, not a single cell — it is the natural place for a one-number summary of the sheet.

---

## How it differs from conventional spreadsheets

| | Ticker | Excel / Google Sheets |
|---|---|---|
| **Data model** | Every row is a tick; columns are typed variables | Arbitrary 2-D grid; cells are independent |
| **Formulas** | Defined once per column, propagate to all ticks | Copied cell by cell |
| **Cross-row references** | `col[-1]`, `col[t-4:t]` — relative to the current tick | `A1`, `$A$1` — by cell address |
| **Recursive columns** | First-class: `Balance[-1]` just works | Requires circular reference hack or VBA |
| **Column aggregators** | Per-column footer: `sum`, `avg`, `min`, `max`, `count` | Manual formula in a separate cell |
| **Column formatters** | Per-column: currency, percentage, boolean, etc. | Per-cell number format |
| **Properties** | Sidebar of named formula results; reduce whole columns to one value | No equivalent — requires a separate cell area |
| **Formula entry** | Guided, no parentheses — prompted argument by argument | Type the full expression manually |
| **Data format** | Plain-text CSV files in a directory | Binary `.xlsx` / proprietary cloud |
| **Import** | CSV, TSV, JSON — from command line or in-app | Via menus; limited CLI support |
| **Headless mode** | `ticker -t template -i data.csv -j` | Not available |
| **Version control** | `git diff` on CSV files — readable diffs | Binary diffs or cloud history |
| **Sharing / lock-in** | Any text editor can open the files | Tied to the application |
| **Cost** | Free, open source | Subscription or purchase |

---

## Bundled example

`mortgageCalc.tic` is a ready-to-open mortgage model included with each release. It runs a 30-year mortgage alongside the renting alternative — equivalent rent rising with inflation, paid out of the down payment you did not put into a house — and computes a `breakEvenMonth` property using a filtered range. Open it with `ticker mortgageCalc.tic` to explore recursive formulas, property formulas, column aggregators and period zoom in a realistic context.

---

## What Ticker is good for

- **Financial models** — loan amortization, savings projections, rent-vs-buy analysis, portfolio P&L
- **Time-series analysis** — rolling averages, anomaly detection, moving signals on imported data
- **Simulations** — Monte Carlo returns, population growth, any iterative process
- **Scripted pipelines** — use a saved project as a template to process data files programmatically
- **Any model where each row depends on the row before it**

---

## What Ticker is not

- Not a general-purpose spreadsheet — the grid is strictly time-ordered rows
- Not a database — no joins, no relations between sheets (beyond filtered views)
- Not a charting tool — no built-in graphs
- Not a collaborative tool — single-user, local files

---

## Pros and cons

**Pros**
- Plain-text storage — files are readable, diffable, and editable with any tool
- Recursive formulas work naturally without workarounds
- Rolling window references (`col[t-N:t]`) are concise and explicit
- Column aggregators and formatters reduce boilerplate
- Properties are a clean place for one-result summaries, separate from the grid
- Guided formula entry — no parentheses, no syntax to memorise
- Headless mode enables scripted pipelines
- No cloud dependency — works offline, no data leaves your machine
- Fast keyboard-driven interface; works over SSH

**Cons**
- Modal interface has a learning curve for users accustomed to GUI spreadsheets
- No charts or visualisations built in
- Strictly row-major — not suited for ad-hoc 2-D layouts
- Smaller formula library than Excel (no string functions, no date arithmetic)
- Import is read-only — imported data cannot be written back to the source file
