---
name: bid-review-to-po
description: Use when a Vendor's bid has come back and the user wants it checked against the bid request and the job's budget before turning it into a purchase order - flags lines over budget, missing or extra scope, and allowance overruns, then creates the purchase order only after the PM approves.
---

# Bid review to purchase order

Review first, act second. The PM sees every finding before anything is
created.

## Your rules

<!-- Replace with your thresholds. -->
- **Clean:** the bid line is at or under budget. Savings are noted, never block.
- **Soft flag:** over budget by less than 3% *and* less than $300.
- **Hard flag:** anything else over budget. Blocks the PO.

## Step 1: Gather

1. The bid request: its lines, cost codes, descriptions, due date, Vendor.
2. The Vendor's response: the priced lines, plus any quote they attached.
3. The job's **budget lines** (not every cost item: filter
   `[["document", "id"], null]`) for the same cost codes.

## Step 2: Match by cost code, never by guesswork

- Match each bid line to budget lines with the **same cost code**. If the bid
  uses a parent code and the budget a child code (06.10 vs 06.10.01), match
  the children.
- Several budget lines on one code: match on quantity, otherwise ask the PM.
- **Bid lines with no cost code stop the review.** Ask for codes to be added.
  Matching on descriptions alone produces confident wrong answers.

## Step 3: Allowances

Look for allowance wording in the budget line's description: "Tile $20/sf
allowance", "$5,000 allowance for appliances", "Flooring allowance: $8/sf".
A per-unit allowance's total is the rate times the quantity.

A bid over an allowance is **not** a hard flag. It's an allowance overrun:
before the contract is signed, the budget line's cost moves to the bid; after
it's signed, it's a change order (see the change-orders skill).

## Step 4: Findings

| Finding | Meaning |
|---|---|
| Clean / soft / hard | Bid vs budget per line, using your rules |
| Allowance overrun | Bid over the allowance total |
| Missing from bid | In the budget, not in the Vendor's response |
| Extra in bid | In the response, not in the budget |
| Scope drift | The bid request's description no longer matches the budget line |

Show a summary (bid total, budget total, difference, counts per finding), the
findings table, and the actions available.

## Step 5: Actions, only on the PM's yes

1. **Create the purchase order** (a Vendor order) from the bid lines, on the
   same cost codes and budget lines. Only when there are no hard flags, or the
   PM overrides them in writing.
2. **Ask the Vendor a question** on the bid's thread.
3. **Move an allowance line's cost** to the bid amount. Change only the unit
   cost, re-read the line to confirm it saved, then re-run the review.
4. **Do nothing** and record why.

## With JT Power Tools

`jt_budget_compare` lines the bid up against the budget for you, and
`jt_document_write` creates the purchase order from the approved lines.
