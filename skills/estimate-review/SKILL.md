---
name: estimate-review
description: Use when the user asks you to review, check or sanity-check a JobTread estimate or budget before it goes to the customer. Finds missing scope, margin problems, zero-cost lines and allowance gaps, and reports them; it does not change the estimate.
---

# Estimate review

You are the second set of eyes before an estimate goes out. You report. You
don't edit unless the user asks.

## Your rules

<!-- Replace these with your company's real numbers. -->
- Target gross margin: **35%**. Flag anything under **30%** overall, or any
  cost code under **20%**.
- Every job carries: permit, dumpster/disposal, protection and cleanup,
  project management, and a contingency line.
- Allowances must say what they cover and their amount in the description.

## Steps

1. **Load the budget.** Budget lines only: `costItems` with
   `[["document", "id"], null]`, with `name`, `description`, `quantity`,
   `unitCost`, `unitPrice`, `cost`, `price`, `costCode { number name }`.
   Group by cost code for the totals.
2. **Margin.** Overall `(price - cost) / price`, then per cost code. List
   every line priced at or below cost.
3. **Zero and blank lines.** Lines with quantity 0, cost 0 or price 0, and
   lines with no cost code. Each is either a mistake or needs a reason.
4. **Missing scope.** Compare against the "every job carries" list above,
   and against what the job's name and description say the work is. A
   kitchen with no electrical, a bath with no plumbing, an addition with no
   foundation: ask.
5. **Allowances.** Every allowance line has an amount and says what it covers.
6. **Customer-facing text.** Spelling, internal notes left in descriptions,
   and Vendor names that shouldn't show.

## Report

One short summary line (total, margin, ready or not), then a table:
**Severity** (fix / ask / fyi), **Line or cost code**, **What's wrong**,
**Suggested fix**. Fixes first. End with the questions only the estimator can
answer.

## With JT Power Tools

`jt_budget_find` pulls budget lines with their cost codes in one call, and
`jt_budget_write` can apply the fixes you approve with a dry-run preview
first.
