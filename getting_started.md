# Getting Started with Ticker

Ticker is a terminal-based spreadsheet built around the idea of **ticks** — discrete time steps. Every row is a tick; every column is a variable that can hold a value or a formula. Formulas can reference other ticks using relative offsets, making it natural to model time series, financial schedules, simulations, and iterative processes.

---

## Installation

```bash
git clone https://github.com/philippepascal/ticker
cd ticker
cargo build --release
./target/release/ticker
```

---

## Core Concepts

### Ticks

A sheet has a fixed number of ticks set by the `tickCount` property (default: 100). Think of ticks as rows. Tick 0 is the first row.

### Columns

Each column holds one value per tick. Columns can contain:

- **Numbers** — `42`, `3.14`
- **Text** — anything that doesn't parse as a number or bool
- **Booleans** — `true` / `false`
- **Formulas** — start with `=`

### Formulas

Formulas describe how to compute a value from other values. A formula in column `B` at tick 5 might say "take column `A` at the previous tick" — ticker evaluates this for every tick automatically.

### Properties

Each sheet has a set of key-value properties. Mandatory ones are `tickCount` and `tickRes`. You can add your own, and they can hold formula values too. Properties are great for storing parameters (interest rate, initial value) and for reporting summaries (total interest paid, final balance).

---

## The Interface

When you launch ticker you see a grid. The status bar at the bottom shows the current cell address, mode, and value.

```
┌── header ─────────────────────────────────────────────────┐
│  Sheet tabs: [Sheet1]  [Sheet2]                           │
├───────────┬───────────┬───────────┬───────────────────────┤
│ tick      │ ColA      │ ColB      │ ColC                  │
├───────────┼───────────┼───────────┼───────────────────────┤
│ 0         │ 1000      │ 0.065     │ =pmt(...)             │
│ 1         │ 997.32    │ 0.065     │ ...                   │
│ ...       │           │           │                       │
├───────────┴───────────┴───────────┴───────────────────────┤
│  Normal  │  ColA[0]  │  1000                              │
└───────────────────────────────────────────────────────────┘
```

### Modes

| Mode       | What you are doing                                      |
|------------|---------------------------------------------------------|
| Normal     | Moving around the grid                                  |
| Editing    | Typing a plain value into a cell                        |
| FormulaName| Typing a formula name after `=`                         |
| FormulaArgs| Entering formula arguments one by one                   |
| Command    | Typing a `:` command                                    |
| Help       | Reading the built-in help (`:h`)                        |

The current mode is shown in the status bar.

---

## Navigation

| Key              | Action                                  |
|------------------|-----------------------------------------|
| `↑ ↓ ← →`        | Move cursor one tick / column           |
| `Ctrl+← / Ctrl+→`| Jump to first / last column             |
| `Home / End`     | First / last column in current row      |
| `Ctrl+Home`      | Top of current column (tick 0)          |
| `Ctrl+End`       | Bottom of current column (last tick)    |
| `Page Up/Down`   | Scroll by a page of ticks               |
| `] / [`          | Next / previous sheet tab               |
| `:1` … `:9`      | Jump directly to sheet N                |

---

## Editing Values

Move to a cell and:

| Key          | What happens                                              |
|--------------|-----------------------------------------------------------|
| Any character| Starts editing and replaces the cell with what you type   |
| `Enter`      | Opens edit mode (clears the cell first)                   |
| `F2`         | Opens edit mode keeping the current value in the buffer   |
| `Delete`     | Clears the cell                                           |
| `Esc`        | Cancels without saving                                    |

While in edit mode:

| Key          | What happens                                              |
|--------------|-----------------------------------------------------------|
| `Enter`      | Saves the value and moves down                            |
| `↑ / ↓`      | Saves and moves up / down                                 |
| `Backspace`  | Deletes the last character                                |
| `Delete`     | Clears the whole buffer                                   |
| `Esc`        | Cancels (original value restored)                         |

---

## Entering Formulas

Press `=` to start a formula. You will enter the formula name first.

```
=
```

Type the name of the formula (e.g., `sum`, `pmt`, `avg`) and press `Enter` to confirm it.

### Argument entry

After picking a formula, ticker prompts you for each argument in sequence. Enter each argument and press `Enter` to move to the next. For variadic formulas (`sum`, `mul`, `avg`, `count`, `min`, `max`) press `Enter` on an empty argument to finish.

### Argument syntax

| Syntax             | Meaning                                                  |
|--------------------|----------------------------------------------------------|
| `42` / `3.14`      | Number literal                                           |
| `true` / `false`   | Boolean literal                                          |
| `t` or `tick`      | The current tick index                                   |
| `colname`          | Value of `colname` at the current tick                   |
| `colname[-1]`      | Value of `colname` at the previous tick                  |
| `colname[+2]`      | Value of `colname` two ticks ahead                       |
| `colname[5]`       | Value of `colname` at absolute tick 5                    |
| `[-1]`             | Shorthand — prepends the current column name             |
| `colname[t-3:t]`   | Range: column from tick t-3 to current tick              |
| `colname[0:9]`     | Range: column from tick 0 to tick 9                      |

### Nested formulas

If an argument slot is empty and you press `=`, you can enter a nested formula. A helper column appears to the right showing the inner formula. When the inner formula is complete it collapses back into the outer argument slot.

### Example: sum of two references

```
= sum Enter
  Balance[-1] Enter
  Interest Enter
  Enter          ← empty arg finishes variadic sum
```

Result: `=sum(Balance[-1], Interest)`

---

## Formula Reference

### Arithmetic

| Formula   | Args        | Description                     |
|-----------|-------------|---------------------------------|
| `sum`     | variadic    | Sum                             |
| `mul`     | variadic    | Product                         |
| `div`     | num, den    | Division                        |
| `neg`     | x           | Negation (−x)                   |
| `abs`     | x           | Absolute value                  |
| `sqrt`    | x           | Square root                     |
| `pow`     | base, exp   | base ^ exp                      |

### Logic

| Formula   | Args     | Returns          |
|-----------|----------|------------------|
| `gt`      | a, b     | 1 if a > b       |
| `lt`      | a, b     | 1 if a < b       |
| `gte`     | a, b     | 1 if a ≥ b       |
| `lte`     | a, b     | 1 if a ≤ b       |
| `eq`      | a, b     | 1 if a = b       |
| `neq`     | a, b     | 1 if a ≠ b       |
| `and`     | a, b     | 1 if both ≠ 0    |
| `or`      | a, b     | 1 if either ≠ 0  |
| `not`     | x        | 0→1, non-zero→0  |

### Financial

| Formula | Args              | Description                     |
|---------|-------------------|---------------------------------|
| `pmt`   | rate, nper, pv    | Periodic loan payment           |
| `pv`    | rate, nper, pmt   | Present value                   |
| `fv`    | rate, nper, pmt, pv | Future value                 |

### Aggregates

| Formula  | Args / syntax              | Description                        |
|----------|----------------------------|------------------------------------|
| `min`    | variadic / range           | Minimum                            |
| `max`    | variadic / range           | Maximum                            |
| `avg`    | variadic / range           | Arithmetic mean                    |
| `count`  | variadic / range           | Count of non-empty values          |
| `filter` | `filter(cond).col[from:to]`| Range restricted to matching ticks |

### Trigonometry

`sin`, `cos`, `tan` (radians), `ln` (natural log), `exp` (e^x).

### Control

| Formula | Description                                                   |
|---------|---------------------------------------------------------------|
| `fill`  | Evaluates the inner expression at the definition tick only; subsequent ticks re-use that snapshot value. |
| `stop`  | Returns `None`, blocking formula propagation.                 |

### Random (seeded by tick)

| Formula      | Args       | Description                    |
|--------------|------------|--------------------------------|
| `randint`    | min, max   | Integer in [min, max]          |
| `randfloat`  | min, max   | Float in [min, max)            |

The seed is derived from the tick index, so results are deterministic and reproducible.

---

## Sheet Commands

All commands start with `:`. Press `:` to enter command mode. Press `P`, `S`, `C`, or `R` to filter the command list by category.

### Project

| Command        | Description                                      |
|----------------|--------------------------------------------------|
| `:w <path>`    | Save project to a directory                      |
| `:o <path>`    | Open a project directory                         |
| `:i`           | Import a CSV/TSV/JSON file interactively         |
| `:rp <name>`   | Rename the project                               |
| `:q`           | Quit                                             |
| `:h`           | Open in-app help                                 |

### Sheets

| Command               | Description                                         |
|-----------------------|-----------------------------------------------------|
| `:as [name]`          | Add a new sheet                                     |
| `:rs <name>`          | Rename the current sheet                            |
| `:ds`                 | Delete the current sheet                            |
| `:filter [src] <cond>`| Create a filtered sheet from `src` (or current)    |

### Columns

| Command        | Description                                           |
|----------------|-------------------------------------------------------|
| `:ac [name]`   | Add a column                                          |
| `:rc <name>`   | Rename current column                                 |
| `:dc`          | Delete current column                                 |
| `:cv`          | Convert all formulas in current column to plain values|
| `:ml / :mr`    | Move column left / right                              |
| `:cc`          | Clear all cells in column                             |
| `:g <col> <t>` | Go to column `col`, tick `t`                          |
| `:hc`          | Hide current column                                   |
| `:sh <name>`   | Show a hidden column                                  |
| `:lh`          | List all hidden columns                               |

### Properties

| Command             | Description                       |
|---------------------|-----------------------------------|
| `:sp <key> <value>` | Set or add a property             |
| `:dp <key>`         | Delete a user-defined property    |

---

## The Property Panel

Press `p` to show or hide the property panel on the right side of the screen.

Press `Tab` to move focus between the grid and the property panel.

When the property panel is focused:

| Key              | Action                                             |
|------------------|----------------------------------------------------|
| `↑ / ↓`          | Navigate properties                                |
| `[ / ]`          | Previous / next sheet                              |
| `Enter` / char   | Start editing the selected property                |
| `=`              | Start a formula for the selected property          |
| `Delete`         | Delete the selected property (non-mandatory only)  |
| `Esc`            | Cancel edit                                        |

Property formulas are evaluated at tick 0 against the entire sheet. A bare column reference like `Balance` in a property formula means the full column range.

---

## Undo / Redo

| Key      | Action |
|----------|--------|
| `Ctrl+Z` | Undo   |
| `Ctrl+Y` | Redo   |

Ticker keeps up to 50 undo snapshots. Undo history is cleared when you open a new project. Imports are not undoable.

---

## Filtered Sheets

A filtered sheet is a derived view of another sheet. It shows only the ticks from the source sheet where a formula condition is non-zero.

Create one with:

```
:filter [source] <condition>
```

Example — show only the months where `diff` is negative:

```
:filter lt(diff, 0)
```

On a filtered sheet:

- `tickCount` is read-only (it is the number of ticks that passed the filter).
- The `filter` property holds the condition formula and can be edited to change the filter.
- A virtual column `sourceTick` gives the original tick index of each row in the source sheet.
- Columns from the source sheet are accessible by name.

---

## Importing Data

### Interactive

```
:i
```

Ticker walks you through selecting a file and optional import settings.

### CLI

```bash
ticker -f data.csv
ticker -f data.csv --no-header --col-names A,B,C
ticker -f data.tsv --delimiter $'\t'
ticker -f records.json
ticker -f data.csv --cols 0,2,4 --col-names Date,Open,Close
ticker -f data.csv --skip 2 --max-rows 100
```

### Opening a saved project

```bash
ticker my_project_dir
```

Or from inside the TUI:

```
:o my_project_dir
```

---

## Saving

```
:w path/to/directory
```

Ticker saves the project as a set of CSV files in the given directory. The project can be reopened later with `:o` or by passing the directory as an argument.

---

## Headless / Template Mode

For scripted use, ticker can run without a TUI:

```bash
ticker -t template_dir -i input_data.csv -j
```

- `-t` specifies a template project directory.
- `-i` provides input data (one value per row; stdin if omitted).
- `-j` emits output properties as JSON.
- `-p key1,key2` selects which output properties to print.

See `use_cases_walkthrough.md`, use case 10, for how to build your own template.

---

## Quick Reference Card

```
Navigation      ↑↓←→  Ctrl+←/→  Home/End  Ctrl+Home/End  PgUp/Dn
Sheets          ] [   :1…:9
Edit            any char = Enter F2 Delete Backspace
Formula entry   = <name> Enter  then args Enter  (empty Enter = finish variadic)
Undo/Redo       Ctrl+Z / Ctrl+Y
Property panel  p  Tab  ↑↓  Enter/=  Delete
Commands        :  (then P/S/C/R to filter)
Help            :h
Quit            :q
```
