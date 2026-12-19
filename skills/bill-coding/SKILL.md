---
name: bill-coding
description: Use when Vendor bills in JobTread need a job, a cost code or a budget line - coding new bills, fixing uncoded ones, or checking a bill against the purchase order. Proposes the coding and waits for a yes before saving.
---

# Bill coding

## Your rules

<!-- Replace with your own. -->
- Bills over **$2,500** need a matching purchase order (Vendor order).
- A bill more than **10%** over its purchase order goes to the PM, not
  straight to approval.
- Overhead bills (fuel, office, tools) go on the overhead job, not a client job.

## For each bill

1. **Read it.** Vendor, bill number, date, due date, total, and each line's
   description and amount. If it came as a PDF or photo, read every line;
   don't summarize.
2. **Find the job.** In order: a job name, number or address on the bill; the
   Vendor's open purchase orders; the jobs the Vendor worked on this month
   (tasks or daily logs). If two jobs fit, ask.
3. **Find the cost code.** Match each line to the job's **budget lines** for
   that Vendor's trade. Prefer the budget line the purchase order used. If
   nothing fits, say so; don't park it in "Miscellaneous".
4. **Check against the purchase order.** Same Vendor, same job, open
   balance. Report the difference in dollars and percent.
5. **Check for a duplicate.** Same Vendor and bill number, or same Vendor,
   amount and date within 7 days.

## Report

A table per bill: line, amount, job, cost code, budget line, confidence
(sure / likely / guess), and any flag (no PO, over PO, possible duplicate).
Save nothing until the user says yes. Then save it as a **pending** bill,
never approved; approval is a person's call. A pending bill already counts in
the job's cost to date, so say which job totals will move before you save.

## With JT Power Tools

The Bills Inbox gives your company an email address for bills. Bills that
Vendors send there wait in one queue for a person to approve, and
`jt_bills_context` lets your AI read and code them.
