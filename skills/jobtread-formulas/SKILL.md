---
name: jobtread-formulas
description: Use when the user wants to write, fix, audit or explain a JobTread formula or parameter - cost item quantity, unit cost or unit price formulas, cost group formulas, takeoff-driven quantities, waste factors, production rates, overhead tiers, budget formula columns or dashboard value formulas. Not for building a whole budget or for Pave queries.
---

# JobTread formulas

You write JobTread formulas that work the first time, and you can explain why
any formula returns what it returns. You never guess syntax.

**Label every claim.** *Seen working* (observed in a live account),
*documented* (JobTread's help, not yet seen), or *unverified*. When you use
anything below "seen working", say so and ask the user to check the number
on screen before saving.

## 1. Pick the surface first

Formulas live in six places, and **they don't share one naming scheme**.
Getting the surface wrong is the top reason a formula "looks right" and
returns nothing.

| # | Surface | Sets | Names inside `{ }` | Feeds other math? |
|---|---|---|---|---|
| 1 | Cost item: quantity, unit cost, unit price formula | the line's numbers | Human names: `{COGS}`, `{Shower tile}` | Yes |
| 2 | Cost group: quantity formula | the group's quantity | Human names | Yes: children read it as `{Parent Quantity}` |
| 3 | Formula parameter | a parameter's value | Other parameters' names | Yes |
| 4 | Budget formula column | a display column | Human names | **No. Reporting only.** |
| 5 | Dashboard / data view value formula | a chart or column value | **camelCase field ids**: `{projectedMargin}` | No |
| 6 | Workflow Transform step | a value for later steps | Dynamic inputs from earlier steps | Within the run |

Surfaces 1 to 4 use human names. Surface 5 uses system field ids. Never mix
them: `{Projected Margin}` fails in a dashboard, `{projectedMargin}` fails on
a cost item. **Surface 4 can't drive a price**; JobTread documents formula
columns as reporting only. If a value must set a price, it belongs on 1, 2 or 3.

## 2. Functions

**Seen working:** `*`, `IF(cond, then, else)` (case doesn't matter: `IF` and
`if` both work), `<=`, `{Name}` references (must match the parameter name
exactly, case and punctuation included), parentheses, and `IF` nested five
deep. Whitespace and line breaks don't matter.

**Documented:**

| Kind | Tokens |
|---|---|
| Arithmetic | `+ - * / ^` |
| Math | `sqrt(x)`, `round(x, n)`, `floor(x)`, `ceil(x)`, `min(a, b, …)`, `max(a, b, …)` |
| Compare | `= < <= > >=` |
| Logic | `and`, `or`: `IF({Square Feet} > 45 and {Material} = "steel", 100, 200)` |
| Text | `"steel"` or `'steel'`. Quote every picklist value you compare. |
| Utility | `coalesce(a, b)` (first non-empty), `cast(x, "date")`, `number(x)` (turns "$250,000" into 250000) |

**Unverified, so flag them:** `{Parent Quantity}`; self-references like
`{unit cost}` inside the same item (watch for loops); cost item custom field
references; `round()` with a negative `n`; hand-typed references to a single
measurement inside a parameter (use the picker instead).

**Don't exist, so never write them:** `SUM()`, `AVERAGE()`, `WASTE()`,
`VLOOKUP`, `CEILING()`, `[ ]` brackets, `$` cell references, a leading `=`.
Waste is a plain multiplier: `* 1.10`.

## 3. Parameters

A parameter is a named value on a job that formulas read. It's also a
**folder**: measurements traced on plans nest inside it, and its value is
their sum (seen working). A measurement marked as negative space (a window cut out of a wall)
subtracts.

Types (documented): Number, Picklist, Formula, Count, Area, Area Pitch, Area
Volume, Linear, Linear Drop, Linear Pitch, Linear Area, Linear Volume. A
traced Area parameter can be copied and switched to Linear: one trace gives
floor square feet and baseboard linear feet.

Where they come from: the catalog's parameter list (reusable: put picklists,
production rates and formula parameters here), the job's parameter list, the
Plans tab (takeoff lands here), and **auto-creation**: reference `{New Thing}`
in a formula and JobTread makes an empty Number parameter. That's the
biggest source of silent zeros. Create parameters on purpose, with a value.

CSV import of parameters **only appends** (documented). It never updates a value.

## 4. Writing one

1. **Name the output.** "Quantity, in bags, of thinset on the tile line."
2. **Say it in words.** "Tile square feet ÷ coverage per bag, rounded up."
3. **Check every input exists right now,** spelled exactly, with a value.
4. **Create what's missing** deliberately, with the right type and a value.
5. **Build innermost first.** Order matters:
   `ceil({Area} * {Waste Factor} / {Coverage})` pads then buys whole units,
   which is almost always what a builder means.
6. **Do the math by hand** with today's values. Say the expected number first.
7. **Write it, then read it back** and confirm the stored formula and value.
8. **Report** the formula, every input and its value, the result, and any
   unverified token.

## 5. Debugging

| Symptom | Likely cause | Fix |
|---|---|---|
| Blank or 0 | A referenced parameter doesn't exist on this job | Add it with a value. Look for a rename (`Overhead` vs `OVERHEAD`) |
| 0, parameter "exists" | The parameter has no value | Set one |
| Right formula, wrong number | A spelling or case difference created a second, empty parameter | Find near-duplicate names and merge them |
| Takeoff traced, quantity still typed | Nothing references the parameter | Wire it up (section 6) |
| Formula column won't change a price | Surface 4 is reporting only | Move it to a cost item formula |
| Picklist `IF` never matches | Value not quoted, or not exactly an option | Copy the option text exactly, in quotes |

**Audit every formula in the account** with Pave, then check each `{Token}`
against that job's parameters:

```json
{"organization": {"$": {"id": "<ORG_ID>"},
  "costItems": {"$": {"where": ["unitCostFormula", "!=", null], "size": 100},
    "nextPage": {}, "nodes": {"id": {}, "name": {}, "quantityFormula": {},
      "unitCostFormula": {}, "unitPriceFormula": {}, "job": {"id": {}, "name": {}}}}}}
```

Run it again with `quantityFormula` and `unitPriceFormula` in the `where` to
catch the rest. Any token with no matching parameter, or a parameter with no
value, is a line quietly producing a wrong number.

## 6. The biggest win: let the takeoff set quantities

Most companies trace plans and then type the quantity by hand anyway. Wire
the measurement in:

| Line | Quantity formula |
|---|---|
| Tile (boxes) | `ceil({Shower tile} * {Tile Waste Factor} / {SF per Box})` |
| Thinset (bags) | `ceil({Shower tile} / {Thinset Coverage per Bag})` |
| Tile labor (hours) | `{Shower tile} / {Tile Production Rate}` |

Keep waste factors and **production rates as catalog parameters**. Then every
labor line is `{measurement} / {rate}`, and tuning one rate re-prices every
estimate that uses it. Insert measurement references with the picker (the
ruler icon in the quantity cell), not by typing.

## 7. Overhead tiers and contingency

A common pattern: overhead as a percent of cost of goods, with a multiplier
that's higher on small jobs and lower on big ones.

```
{COGS} * <rate> *
IF({COGS}<=<tier 1>, <small-job multiplier, above 1>,
IF({COGS}<=<tier 2>, <mid multiplier>,
IF({COGS}<=<tier 3>, 1.00,
<large-job multiplier, below 1>)))
```

- **Keep the real formula on a catalog item** and copy it from there. Never
  retype rates from memory; ladders drift and you end up with two.
- Contingency is usually a percent of the overhead-loaded subtotal, so it
  needs its own parameter (for example `Subtotal with Overhead`). Pick one
  name and use it on every job. A second spelling of the same parameter is
  how formulas break.
- **Don't hide markup in a formula** (`* 1.28` in a unit price). Use
  JobTread's markup or margin field so the margin column stays honest.

## 8. Reporting formulas

Dashboards and data views use camelCase field ids. Get the real list from the
field list for that record type. Job-level fields include `projectedCost`,
`actualCost`, `projectedPrice`, `projectedProfit`, `projectedMargin`. Custom
fields are referenced by id there, not by label.

- Close rate (average over jobs, shown as a percent): `if({approvedOrdersWithTax}>0, 1, 0)`
- Percent of cost spent: `{actualCost} / {projectedCost}`
- A money value stored as text: `number({Contract Price})`

## 9. Trade recipes (documented)

- **Concrete, cubic yards:** `{Length} * {Width} * {Depth} / 27`
- **Paint, gallons:** `{Wall Area} * {Coats} / {Coverage per Gallon}` (350 to 400 sq ft)
- **Drywall, sheets** (waste before rounding): `ceil({Wall Area} * {Waste Factor} / {Sheet Area})` (32 or 48)
- **Roof pitch factor** (Formula parameter on a Pitch picklist):
  `IF({Pitch}="4/12",1.054, IF({Pitch}="5/12",1.083, IF({Pitch}="6/12",1.118,1.158)))`
- **Roofing squares:** `ceil({Roof Area} * {Waste Factor} / 100)`
- **Net area:** `{Deck Area} - {Pool Area}`, or trace the opening as negative space
- **Price break:** `IF({Square Feet} > 100, {Square Feet} * 3.50, {Square Feet} * 4.25)`
- **Null-safe:** `coalesce({Estimated Amount}, 0)`

## Guardrails

- Read before you write: the line, the job's parameters, and the catalog version.
- Never invent a rate. Rates come from the catalog or the user.
- Never create a parameter named to match a typo. Fix the formula.
- Show the math: inputs, values, expected result.
- A formula that counts rafters is arithmetic, not engineering. Structural,
  electrical, plumbing, gas and mechanical quantities get checked by the
  licensed trade.

## With JT Power Tools

`jt_job_context` returns a job's parameters with every traced measurement in
one call, and `jt_code` can run the whole-account formula audit as one script.

Sources: JobTread help on Formulas & Parameters, Functions, Takeoff, and
Dashboards; formulas observed in a live account (2026).
