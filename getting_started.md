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

When you launch ticker the screen has four bands: a header row, the grid, a
summary row, and a footer key-hint bar.

```
┌───────────────────────────────────────────────────────────┐
│ MyProject │ Sheet1  Sheet2             ● myproject.tic    │  header
├───────────┬───────────┬───────────┬───────────────────────┤
│ tick      │ ColA      │ ColB      │ ColC                  │  grid
│           │ sum       │           │                       │   aggr row
│           │ fmt:usd   │           │                       │   fmt row
├───────────┼───────────┼───────────┼───────────────────────┤
│ 0         │ 1000      │ 0.065     │ =pmt(...)             │
│ 1         │ 997.32    │ 0.065     │ ...                   │
│ ...       │           │           │                       │
├───────────┴───────────┴───────────┴───────────────────────┤
│  ColC:0   361 ticks                   =pmt(...)   -632.07 │  summary
├───────────────────────────────────────────────────────────┤
│  ↑↓←→ navigate  Enter edit  = formula  : command  ? palette│ footer
└───────────────────────────────────────────────────────────┘
```

- **Header** — the project name, then one tab per visible sheet, the active
  tab drawn in reverse video, and right-aligned the
  name of the file `:w` writes to. Before your first save that reads `(new)`,
  and a `●` sits in front of the name whenever there are unsaved changes. Only
  the file name is shown, not the directory it sits in. For the keys that work
  right now, read the footer — `? palette` lists every command.
  If you have unsaved changes, the first `Ctrl+C` refuses and says so;
  press it again to quit anyway, or `:w` to save first.
- **Summary** — the cursor's address on the left, in the `Column:tick` form
  `:g` accepts, followed by the sheet's tick count; on the right the selected
  cell's content and its evaluated value. On a sheet whose `period` is greater
  than 1 the gutter shows a different tick number from the row index, so the
  address carries both — `Balance:3 (tick 12)` — and it is the first number
  that `:g Balance 3` takes you back to. On the column-name, aggregator or
  formatter row the address is the column name alone. When the property panel
  has focus no address is shown and the right side shows the selected
  `key: value` instead.
- **Footer** — the keys that mean something right now. Its contents change with
  the mode and with which pane has focus, so it always describes where you are.

There is no mode name on screen; the footer bar is what tells you what the
next keystroke will do.

### Modes

| Mode          | What you are doing                                       |
|---------------|----------------------------------------------------------|
| `Normal`      | Moving around the grid or the property panel             |
| `Editing`     | Typing a plain value into a cell                         |
| `Command`     | Typing a `:` command                                     |
| `Palette`     | The `?` command palette overlay is open                  |
| `Help`        | Reading the built-in help (`:h`)                         |
| `FormulaTree` | Building a formula in the tree editor (after `=`)        |
| `TreeCommand` | The tree command bar, opened with `:` during formula entry |
| `PropEditing` | Editing a property key or value in the property panel    |
| `CommandArgs` | Answering the prompt panel of `:g`, `:f` or `:i`         |

---

## Navigation

| Key              | Action                                  |
|------------------|-----------------------------------------|
| `↑ ↓ ← →`        | Move cursor one tick / column           |
| `Ctrl+↑ / Ctrl+↓`| Top / bottom of current column          |
| `Ctrl+← / Ctrl+→`| First / last column                     |
| `Home`           | Top of current column (tick 0)          |
| `End`            | Bottom of current column (last tick)    |
| `Ctrl+Home`      | First column                            |
| `Ctrl+End`       | Last column                             |
| `Page Up/Down`   | Scroll by a page of ticks               |
| `] / [`          | Next / previous sheet tab               |

There is no direct jump to a sheet — `]` and `[` step through the tabs.

---

## Editing Values

Move to a cell. Which key you press decides which editor opens and what it
starts with:

| Key            | What happens                                                |
|----------------|-------------------------------------------------------------|
| `Enter`        | Opens the editor keeping the cell's current content          |
| `'` or `"`     | Clears the cell and starts a **text** edit                   |
| `-` `.` `0-9`  | Clears the cell and starts a **number** edit with that character |
| Any letter     | Clears the cell and starts a **text** edit with that letter  |
| `=`            | Clears the cell and starts formula entry                     |
| `Delete`       | Clears the cell                                              |
| `Backspace`    | Clears the cell                                              |

The opening quote is a mode selector, not content: `'` starts a text edit with
an empty buffer, so a number typed after it is stored as text rather than as a
number.

While in edit mode:

| Key                | What happens                                          |
|--------------------|-------------------------------------------------------|
| `Enter`            | Commits the value and moves down one tick             |
| `↑ / ↓`            | Commits and moves up / down one tick                  |
| `Ctrl+← / Ctrl+→`  | Commits and moves one column left / right             |
| `← / →`            | Moves the text cursor within the buffer               |
| `Backspace`        | Deletes the character before the text cursor          |
| `Delete`           | Clears the whole buffer                               |
| `Esc` or `Ctrl+C`  | Cancels (original value restored)                     |

`←` and `→` are the only keys that move the text cursor inside a value, which
is why committing sideways takes the `Ctrl` chord. `Tab` does nothing here — it
belongs to the formula editor, where it completes names.

On an empty buffer `'`, `"` and `=` still choose the kind of edit: the quotes
switch between text and number entry, and `=` switches to formula entry. Once
anything has been typed they are ordinary characters.

---

## Entering Formulas

Press `=` to start a formula. You will enter the formula name first, and the
editor lists the names you can use right there under it:

```
  sum        mul        div        neg        abs        sqrt       pow
  pmt        pv         fv         min        max        avg        count
  sin        cos        tan        ln         exp        randint    randfloat
  fill       stop       gt         lt         gte        lte        +9 more
  Esc cancel  Enter commit  ←→↑↓ move  Tab complete  …
= _
```

Type the name of the formula (e.g., `sum`, `pmt`, `avg`) and press `Enter` to confirm it.
The list narrows to what you have typed as you go.

### Argument entry

After picking a formula, `Enter` parks the cursor on its first empty argument. Type the argument and press `Enter` again: ticker commits the whole formula as soon as it is complete, and moves to the next empty argument while it is not. The arrow keys move between arguments. For variadic formulas (`sum`, `mul`, `avg`, `count`, `min`, `max`) press `↓` from the last argument to reach the trailing slot and type another one there.

### The name list, and `Tab`

You never have to remember a name at all. The names the cell you are on can take
are listed under the editor from the moment `=` opens it, and the list narrows as
you type — so `f` leaves only the formulas beginning with `f`. `Tab` is the
shortcut that types for you as much of the name as the list agrees on:

| Key   | What it does                                                        |
|-------|---------------------------------------------------------------------|
| `Tab` | Completes the column or formula name being typed                    |

On a formula-name cell — the first cell of the editor, or any cell that already
holds a formula — the list is the formula names; so is any cell whose text starts
with `=`. In the `col` slot of a `filter` node it is the sheet's column names
plus `tick` and `sourceTick`, the two names that resolve only there. Everywhere
else it is the sheet's column names alone.

Matching ignores case and you get back the name as it is spelled in the sheet,
so `bal` `Tab` gives `Balance`. One match completes in full. Several extend what
you have typed as far as they all agree. A list too long for the rows it has ends
with a count of the ones it could not show. Nothing matching empties the list, and
`Tab` then leaves what you typed alone and says which catalogue it searched.

Only the trailing name is completed, so `filter(gt(di` `Tab` gives
`filter(gt(diff`. Inside an unclosed `[` — where you are writing a tick offset,
not a name — the list is empty and `Tab` says so and changes nothing. Completing
never commits the cell: the text reaches the formula when you move off the cell
or press `Enter`, just like anything else you type.

### Argument syntax

| Syntax                            | Meaning                                                  |
|-----------------------------------|----------------------------------------------------------|
| `42` / `3.14`                     | Number literal                                           |
| `true` / `false`                  | Boolean literal                                          |
| `t` / `tick` / `current`          | The current tick index (aliases of one another)          |
| `colname`                         | Value of `colname` at the current tick                   |
| `colname[t-1]` / `colname[tick-1]`| Value of `colname` at the previous tick                  |
| `colname[-1]`                     | Same — bare-sign shorthand for `colname[t-1]`            |
| `colname[t+2]` / `colname[+2]`    | Value of `colname` two ticks ahead                       |
| `colname[5]`                      | Value of `colname` at absolute tick 5                    |
| `colname[t]` / `colname[tick]` / `colname[current]` | Same as bare `colname` — current tick    |
| `colname[end]`                    | Value at the last tick of the sheet                      |
| `colname[last]`                   | Value at the formula's definition tick                   |
| `colname[p]`                      | Period-length range starting at the current tick         |
| `colname[t-p]` / `colname[tick-p]`| Tick one period earlier (clamped at 0)                   |
| `[t-1]` / `[tick-1]` / `[-1]`     | Same as the matching `<col>[…]` form (current column, cell editing only) |
| `[t+1]` / `[tick+1]` / `[+1]`     | Same as the matching `<col>[…]` form (current column, cell editing only) |
| `[N]`                             | Absolute tick N on the current column (cell editing only)|
| `colname[t-3:t]`                  | Range: column from tick t-3 to current tick              |
| `colname[0:9]`                    | Range: column from tick 0 to tick 9                      |
| `colname[:]`                      | Full column (shorthand for `colname[0:end]`)             |

### Nested formulas

If an argument slot is empty and you press `=`, you can enter a nested formula. A helper column appears to the right showing the inner formula. Filling the inner formula's last argument leads on to the enclosing formula's next slot.

### The tree command bar

Editing the shape of a formula you have already started — rather than its
text — is done from a one-key bar. Press `:` while entering a formula to open
it; inside an unclosed `[` the colon is taken as a range separator instead, so
`col[t-3:t]` still types normally.

| Key   | What it does                                     |
|-------|--------------------------------------------------|
| `w`   | Wraps the cursor's subtree in a new formula       |
| `u`   | Replaces the formula with its first argument      |
| `a`   | Inserts an empty argument after this one          |
| `r`   | Removes this argument                             |
| `Esc` | Closes the bar, leaving the tree untouched        |

`w` is how a finished `Balance[-1]` becomes `neg(Balance[-1])` without retyping
it, and `u` is how it goes back.

### Example: sum of two references

```
= sum Enter
  Balance[-1] ↓   ← down to sum's trailing slot, keeping the editor open
  Interest Enter  ← the formula is complete, so Enter commits it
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
| `grow`    | base, rate  | base + base × rate — shorthand for one-step compounding, e.g. `grow(Balance[-1], rate)` |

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
| `fv`    | rate, nper, pmt   | Future value                    |

### Aggregates

| Formula  | Args / syntax              | Description                        |
|----------|----------------------------|------------------------------------|
| `min`    | variadic / range           | Minimum                            |
| `max`    | variadic / range           | Maximum                            |
| `avg`    | variadic / range           | Arithmetic mean                    |
| `count`  | variadic / range           | Count of non-empty values          |
| `aggr`   | fn, expr                   | Fold `expr` over the display period using `fn` (`sum`, `avg`, `min`, `max`, `count`, `product`); passthrough when period = 1 |
| `filter` | `filter(cond).col[from:to]`| Range restricted to matching ticks |

In the `col` slot, write `tick` (or `t` / `current`) to get the matching tick's
*index* instead of a stored value: `filter(gt(diff, 0)).tick[0:0]` is the first
tick where `diff` is positive, and `count(filter(gt(diff, 0)).tick[0:end])` is
how many ticks match. `sourceTick` is accepted here too and means the same
thing — see [Filtered sheets](#filtered-sheets) for where the two differ.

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

Press `:` to enter command mode, then type letters. There is no menu to pick
from and no category to choose: **the letters accumulate**, and after each one
ticker tells you what the buffer means so far. Each letter either resolves the
buffer to a command outright or narrows it to a smaller set of commands — and a
buffer can be both at once, since `h` is a complete command (open help) while
also being the start of `ha`, `hc`, `hp` and `hs`.

A help block above the line you are typing shows what the buffer resolves to
now — its name, its argument and its full description on a row of its own — and
what each next letter would mean, one short word per letter, wrapped into as
many columns as the screen fits. If there is not room for every letter, the last
cell counts the ones left out (`+4 more`) rather than dropping them silently.

| Key         | In command mode                                              |
|-------------|--------------------------------------------------------------|
| `Enter`     | Executes the command; an unfinished or unknown buffer is rejected and stays open |
| `Backspace` | Deletes the last character, and leaves command mode on an empty buffer |
| `↑`         | Recalls the previous command executed this session, replacing the line |
| `↓`         | Recalls the next one; past the newest, restores the line you were typing |
| `Esc` or `Ctrl+C` | Cancels and returns to the grid                        |

Press `?` for the **command palette** — an overlay listing every command first
letter and the family it opens. Picking a letter there opens command mode with
that letter already typed, which is the easy way in when you do not remember a
name. It is also the way to reach `:2s`, since a digit typed on the grid starts
a number edit rather than a command.

Commands take their arguments in one of three shapes:

- **Inline** — one argument, the whole rest of the line after a space, so names
  may contain spaces: `:rs Monthly Payments`. Every inline argument is
  optional; without one the command prompts or acts on the current object.
- **Glued digit** — a single digit typed against the name with no space:
  `:mcr3`. Bare means 1.
- **Prompt panel** — `:g`, `:f` and `:i` take several arguments and ask for
  them one field at a time in a panel. They reject an inline argument, because
  sheet names and conditions contain spaces and could not be split positionally.
  In the panel, `Enter` confirms a field, `Ctrl+C` steps back one field, and
  `Esc` abandons the command.

  Above the row you type on, the panel explains the field you are on: what a
  blank entry means, and — where the field takes one of a known set — the values
  it accepts. The list is packed into as many columns as fit, and anything it
  cannot show is counted in a `+n more` cell rather than quietly left out. The
  panel is the same height however much you type, so nothing moves under you.

### Every command

#### List

| Command | Description          |
|---------|----------------------|
| `:ls`   | List hidden sheets   |
| `:lc`   | List hidden columns  |

#### Add

| Command          | Description                                                     |
|------------------|-----------------------------------------------------------------|
| `:as [name]`     | Add a sheet — a blank name defaults to the next free `Sheet{n}` |
| `:ac [name]`     | Add a column after the current one                              |
| `:at [n ticks]`  | Add n ticks above the current tick                              |

#### Duplicate

| Command | Description                 |
|---------|-----------------------------|
| `:2s`   | Duplicate the current sheet |

#### Delete

| Command | Description                |
|---------|----------------------------|
| `:ds`   | Delete the current sheet   |
| `:dc`   | Delete the current column  |
| `:dt`   | Delete the current tick    |

#### Rename

| Command       | Description               |
|---------------|---------------------------|
| `:rs [name]`  | Rename the current sheet — the name must be non-empty and unique |
| `:rp [name]`  | Rename the project        |

A sheet name must differ from every other sheet's name in the project, ignoring
case; `:rs` and `:as` both refuse an already-used name. `:rs` also refuses a
blank name and leaves the sheet as it was, whereas a blank `:as` creates the
sheet under the next free default name (`Sheet3` in a two-sheet project). `:2s`
and `:f` number their copies (`Foo (copy) 2`) rather than mint a duplicate.

A column is renamed by editing its name row — see **Column Attributes** below.

#### Hide and help

| Command              | Description                       |
|----------------------|-----------------------------------|
| `:h`                 | Open the help screen              |
| `:ha`                | Hide the column attribute rows    |
| `:hc [column name]`  | Hide the current or named column  |
| `:hp`                | Hide the property panel           |
| `:hs [sheet name]`   | Hide the current or named sheet   |

#### Show

| Command              | Description                       |
|----------------------|-----------------------------------|
| `:sa`                | Show the column attribute rows    |
| `:sc [column name]`  | Show a hidden column              |
| `:sp`                | Show the property panel           |
| `:ss [sheet name]`   | Show a hidden sheet               |

#### Move column

| Command    | Description                     |
|------------|---------------------------------|
| `:mcl[n]`  | Move the current column left    |
| `:mcr[n]`  | Move the current column right   |

#### Clear

| Command | Description                         |
|---------|-------------------------------------|
| `:c`    | Clear the current cell              |
| `:cc`   | Clear the current column            |
| `:cr`   | Clear the current tick row          |
| `:cs`   | Clear all tick data on the sheet    |

#### Convert

| Command | Description                                 |
|---------|---------------------------------------------|
| `:v`    | Convert the column's formulas to values     |

#### Goto, filter and import

These three open the prompt panel.

| Command | Description                                        | Fields                                  |
|---------|----------------------------------------------------|-----------------------------------------|
| `:g`    | Go to a cell, or find a term                        | `column` (or a term to find), `tick` (blank = find the term above) |
| `:f`    | Create a filtered sheet from a condition            | `sheet` (blank = the current sheet, or name one the panel lists), `condition` (hands off to the formula tree editor) |
| `:i`    | Import CSV, TSV or JSON as a new sheet              | `path`, `delim`, `header`, `time col`, `tick res`, `dupes` |

#### Project

| Command       | Description                                     |
|---------------|-------------------------------------------------|
| `:w [path]`   | Save the project — the path picks the format     |
| `:o [path]`   | Open a project                                   |
| `:q`          | Quit ticker — twice if there is unsaved work     |

#### Quitting with unsaved changes

Ticker never writes on its own, so quitting is deliberately a two-step gesture
once you have made a change that `:w` has not written. The first `Ctrl+C` or
`:q` refuses and says so in the status line; the next one quits and throws the
changes away. The two are interchangeable — a refused `Ctrl+C` is completed by
`:q`, and the other way round.

Anything else in between cancels the gesture, so the next quit warns again.
That includes moving the cursor, undoing, and running any other command. `:w`
in between is the point of the warning: once the save succeeds, quitting takes
a single press again.

#### The path prompts

`:w` and `:o` with no path, and the first field of `:i`, all open the prompt
panel on a `path` field. While you type it, the rows above the field show where the path
currently points, whether that directory exists, what the path leads to, and the
entries of that directory that match what you have typed so far — directories
with a trailing `/`. If more entries match than the rows can hold, the last cell
counts the ones that were not shown.

What the first row says depends on the command. `:w` reports what *would be
written* — the format the path saves as, whether or not anything is there yet.
`:o` and `:i` report what *is there*: `:o` names the project the matched entry
opens — a `.tic` file, a `.toml` file or a project directory — or says the file
is not one it can open; `:i` names the format the matched file would be read as,
JSON or delimited text. Either says `no such file` when nothing matches what you
typed.

`Tab` completes the field against the filesystem:

| What matches            | What `Tab` does                                  |
|-------------------------|--------------------------------------------------|
| Exactly one entry       | Completes it in full; a directory also gets its `/`, so the next `Tab` descends into it |
| Several entries         | Extends the field to the longest prefix they share |
| Nothing, or nothing more| Leaves the field as it is                        |

The prompt stays open either way. `Tab` in a field that is not a path does
nothing — the sheet name `:rs` asks for (which must be non-empty and unused by
any other sheet), for instance, and the other five fields
of `:i` (`delim`, `header`, `time col`, `tick res`, `dupes`), which are ordinary
text fields with no band of their own.

In all three commands a path that begins with `~` means your home directory, as
it does in a shell, so `:w ~/proj.tic` saves to `proj.tic` in your home directory
and the rows above the field name and list that directory. Only a leading `~` is
expanded: `~bob` names a directory called `~bob` rather than another user's home,
and a `~` anywhere else in a path is an ordinary character.

---

## The Property Panel

`:sp` shows the property panel on the right side of the screen, and `:hp` hides
it again.

Press `Tab` to move focus between the grid and the property panel. If the panel
is hidden, `Tab` reveals it and focuses it in one press; `Tab` never hides it
again, so `:hp` is what puts it away.

When the property panel is focused:

| Key              | Action                                             |
|------------------|----------------------------------------------------|
| `↑ / ↓`          | Previous / next property                           |
| `← / →`          | Select the key cell / the value cell               |
| `[ / ]`          | Previous / next sheet                              |
| `Enter` or any character | Edit the selected cell, starting with that character |
| `=`              | Start formula entry for the property               |
| `Ctrl+→` [edit]  | Commit and select that row's value cell            |
| `Delete` or `Backspace` | Delete the selected property (non-mandatory only) |
| `:`              | Enter command mode                                 |
| `Esc`            | Cancel edit                                        |

### Adding a property

There is no set-property command. The panel's last row is always empty: move
down to it and type a key. Committing the key with `Enter` creates the property
and crosses to the value cell so you can give it one; `Ctrl+→` does the same
from either cell. While editing a property,
`Enter` commits the value and moves to the next row, `←` and `→` move the text
cursor, and `Esc` cancels.

Property formulas are evaluated at tick 0 against the entire sheet. A bare column reference like `Balance` in a property formula means the full column range.

---

## Column Attributes

Below the column header are two more rows: the **aggr** row, holding the
column's aggregator, and the **fmt** row, holding its formatter. Together with
the name row itself they are the column's header rows.

They are shown by default. `:ha` hides the aggr and fmt rows, and `:sa` shows
them again. Pressing `↑` from tick 0 walks up into them; `Enter` edits a header
cell keeping its current value, and any other character replaces it.

Committing a header cell is how each attribute is set:

- **Name row** — commits a rename of the column. A name already used by another
  column or by a property is refused.
- **Aggr row** — sets the aggregator by name.
- **Fmt row** — sets the formatter by name; a blank name clears it.

A name that resolves to no known aggregator or formatter is refused, and the
row keeps the value it had.

### Aggregators

An aggregator folds all ticks within a display period into one value (used when `period > 1`).

| Name      | Description                       |
|-----------|-----------------------------------|
| `sum`     | Sum of ticks in the period        |
| `avg`     | Mean of ticks in the period       |
| `min`     | Minimum of ticks in the period    |
| `max`     | Maximum of ticks in the period    |
| `count`   | Count of non-empty ticks          |
| `product` | Product of ticks in the period    |

Set it on the aggr row, or use `aggr(fn, expr)` in a formula.

### Period Zoom

Press `>` to zoom out and `<` to zoom in. Each press multiplies or divides the sheet's `period` property by its `periodMultiplier`; `<` never takes `period` below 1. Because aggregators fold every tick in a display period into one row, zooming out is how you read a long sheet at a coarser grain.

On the bundled `mortgageCalc` example — 361 monthly ticks with `periodMultiplier` set to 12 — the pair is a monthly/yearly toggle: one press of `>` collapses the schedule into years, and `<` brings the months back.

### Formatters

A formatter maps numeric values to display strings (and parses them back on input).

| Name                | Display example             |
|---------------------|-----------------------------|
| `fmt:usd`           | `1234.56` → `$1,234.56`     |
| `fmt:eur`           | `1234.56` → `€1,234.56`     |
| `fmt:pct`           | `42.5` → `42.50%`           |
| `fmt:bool_yesno`    | `0` → `No`, `1` → `Yes`     |
| `fmt:bool_truefalse`| `0` → `False`, `1` → `True` |
| `fmt:midi_note`     | `60` → `C4`                 |

Set it by editing the formatter name on the fmt row; a blank name clears it.

Any hidden datasheet with `value` and `label` lookup columns can act as a
custom formatter — see the **Column header rows** topic in the in-app help
(`:h`) for the columns and properties it may carry.

---

## Undo / Redo

| Key      | Action       |
|----------|--------------|
| `Ctrl+Z` | Undo         |
| `Ctrl+Y` | Redo         |
| `Ctrl+C` | Quit ticker  |

Ticker keeps up to 50 undo snapshots. Undo history is cleared when you open a new project. Imports are not undoable.

---

## Filtered Sheets

A filtered sheet is a derived view of another sheet. It shows only the ticks from the source sheet where a formula condition is non-zero.

Create one with `:f`, which opens the prompt panel and asks two questions.

**Step one — the source sheet.** The panel states the rule and names the sheets
`:f` will take, so you do not have to cancel the command to go and look one up.
Hidden sheets are listed too, because `:f` accepts them; filtered sheets and the
built-in `fmt:` formatter sheets are not, because it does not.

```
  : f
  blank = the current sheet, or name one of these
  Monthly Payments  Rates  Prices
> sheet: _
```

**Step two — the condition.** Confirming the sheet name hands off to the formula
tree editor, which names what it is building and which sheet's ticks the
condition will select, on the row above the name list and its key bar:

```
  filter condition for 'Monthly Payments' — the ticks where this is true
  sum        mul        div        neg        abs        sqrt       pow
  pmt        pv         fv         min        max        avg        count
  sin        cos        tan        ln         exp        randint    randfloat
  fill       stop       gt         lt         gte        lte        +9 more
  Esc cancel  Enter commit  ←→↑↓ move  Tab complete  …
```

That first row stays up for the whole edit. `Esc` abandons it.

Example — show only the months where `diff` is negative: run `:f`, leave
`sheet` blank, and build `lt(diff, 0)` in the condition editor.

On a filtered sheet:

- `tickCount` is read-only (it is the number of ticks that passed the filter).
- The `filter` property holds the condition formula and can be edited to change the filter.
- A virtual column `sourceTick` gives the original tick index of each row in the source sheet.
- Columns from the source sheet are accessible by name.

`sourceTick` here is a real column of the filtered sheet, and it is *not* the
same as the filtered sheet's own tick index: rows `0, 1, 2` may carry
`sourceTick` values `5, 12, 40`. That is a different thing from `tick` inside a
`filter(…)` expression, which is an ordinary formula on an ordinary sheet and
always yields that sheet's own index. Inside `filter(…)` the two spellings are
interchangeable; on a filtered sheet they are not.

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
:w path/to/project.tic
```

`:w` picks the format from the path you give it:

| Path                    | Format                                             |
|-------------------------|----------------------------------------------------|
| `project.tic`           | Single-file `.tic` project                          |
| `project.toml`          | Single-file TOML project                            |
| `project.xlsx`          | Excel workbook — **export only**, cannot be reopened |
| `project_dir/`          | Multi-CSV project directory — `_project.csv` plus per-sheet files. The directory is created if it does not exist |
| `project_dir`           | The same: a path with no recognised extension is a multi-CSV project directory |

A path with no extension — or with one ticker does not recognise, such as
`notes.csv` — is saved as a multi-CSV project directory, created for you.
That is deliberate: a directory is the one format an extension cannot name,
and it means everything `:w` writes can be reopened by `:o`. `:w` with no path
at all re-saves to the path and format the project already has, and fails with
"no save path set" on a project that has never been saved. Everything but
`.xlsx` can be reopened later with `:o` or by passing the path as an argument.

A save that succeeds is what makes ticker consider your work written: quitting
goes back to a single `Ctrl+C` or `:q`. A save that fails changes nothing, so
the quit warning stays.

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

## Example Project

A ready-to-open mortgage model is included:

```bash
ticker mortgageCalc.tic
```

It models a 30-year mortgage with house appreciation and property tax, against the renting alternative — equivalent rent rising with inflation, paid out of the down payment — and a `breakEvenMonth` property that uses a filtered range to find the first month where buying pulls ahead of renting. A good starting point for exploring recursive formulas, property formulas, column aggregators and period zoom.

---

## Quick Reference Card

```
Navigation      ↑↓←→  Ctrl+↑↓  Ctrl+←/→  Home/End  Ctrl+Home/End  PgUp/Dn
Sheets          ] [                       (no direct jump — step the tabs)
Period zoom     < >
Edit            Enter keeps  '" text  -.0-9 number  letter text  = formula
                Delete / Backspace clear the cell
In edit         Enter down  Ctrl+→ right  Ctrl+← left  ←→ text cursor
Formula entry   = <name> Enter  then args Enter  (Enter commits, ↑↓←→ move)
                Tab completes the column or formula name being typed
Tree command    : then  w wrap  u unwrap  a add  r remove  Esc close
Col attributes  :ha hides / :sa shows the aggr and fmt rows (shown by default)
                edit the name, aggr or fmt row to rename, aggregate or format
Undo/Redo       Ctrl+Z / Ctrl+Y
Property panel  :sp show  :hp hide  Tab focus  ↑↓←→  Enter/=  Delete
                a key typed on the empty bottom row adds a property
Commands        :  then letters that accumulate    ?  command palette
Help            :h
Quit            :q  or  Ctrl+C   (twice, if there is unsaved work)
```
