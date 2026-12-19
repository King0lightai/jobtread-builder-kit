---
name: month-end-close
description: Use in the first days of a month when the user wants to close the previous month in JobTread - checking that bills, invoices and time are complete and coded, producing a WIP snapshot, and listing what blocks the close. Reads and reports; changes nothing without a yes.
---

# Month-end close

The goal: by the time the books close in your accounting system, JobTread
agrees with them. Work through the checklist in order and report a
pass/fix line for each.

## Your rules

<!-- Replace with your close calendar and owners. -->
- Close target: **5th business day** of the month.
- Bills: everything dated in the month is entered and coded by the **3rd**.
- Time: every field person's hours approved by the **2nd**.

## Checklist

1. **Draft documents in the month.** Draft Vendor bills and draft customer
   invoices with an `issueDate` in the month. Each one is either finished or
   deleted before close. Drafts don't count toward a job's actual cost.
2. **Bills without a cost code.** Bill lines whose `costCode` is null. List
   by Vendor and job (see the bill-coding skill to fix them).
3. **Time.** Hours per person per week for the month. Flag anyone with a
   missing week or a week over 60 hours.
4. **AR.** Open customer invoices with a balance, aged 0-30, 31-60, 61-90,
   90+ by `dueDate`.
5. **AP.** Open Vendor bills with a balance, soonest due first.
6. **WIP snapshot.** For each open job: contract (`projectedPrice`),
   budgeted cost (`projectedCost`), cost to date (`actualCost`), invoiced to
   date. Percent complete = cost to date ÷ budgeted cost. Earned = contract ×
   percent complete. Over/under billed = invoiced − earned. Flag any job more
   than 10% over or under. This is a cost-to-cost management view (no
   retainage, tax or loss provisions); your accountant's WIP schedule wins.
7. **Jobs to close.** Open jobs whose last task is done and whose final
   invoice is paid. Suggest closing them.

## Report

A one-line verdict (ready to close, or the number of blockers), the
checklist with pass/fix per line, then the WIP table. Save the WIP table: next
month's close compares against it.

## With JT Power Tools

`jt_financial_context` returns AR, AP and invoice forecasts in one call, and
`jt_data_view` builds the WIP table with your custom fields as columns.
