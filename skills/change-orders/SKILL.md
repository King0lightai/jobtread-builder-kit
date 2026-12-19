---
name: change-orders
description: Use when scope changes on a JobTread job in progress and the user wants to price it, write it up as a change order, or check what change orders are still unsigned. Drafts the change order for review; never sends it without a yes.
---

# Change orders

## Your rules

<!-- Replace with your company's real policy. -->
- Markup on change-order work: **same as the original job** unless the user
  says otherwise.
- Change orders over **$5,000** need the owner's sign-off before they go out.
- No work starts on a change until the customer signs.

## Pricing a change

1. Get the scope in plain words from the user. Ask what's added, what's
   removed, and what's swapped.
2. Read the job's budget (budget lines only) to find the cost codes and unit
   costs already used. Reuse them so the change matches the original pricing.
3. Draft line items: name, description the customer will read, quantity,
   unit, unit cost, unit price, cost code. Credits for removed
   work go in as negative lines at the original pricing (check how your
   account shows them before the first one goes out).
4. Show the draft as a table with the total and the margin. Wait for changes.

## Writing it up

- A change order in JobTread is a **customer order** document on the job.
  When it's approved and set to be included in the budget, it adds to the
  job's contract value.
- The description says what changed and why, in the customer's words, not
  the crew's. Include any schedule impact in days.
- Never mark it approved yourself. The customer signs.

## Chasing unsigned ones

List customer orders with `status` `pending`, oldest `issueDate` first, with
job name and amount. Anything older than 7 days goes on the follow-up list
(see the customer-follow-up skill).

## With JT Power Tools

`jt_document_write` creates the change order from your template, and
`jt_budget_compare` shows exactly what the change does to the budget before
anything is saved.
