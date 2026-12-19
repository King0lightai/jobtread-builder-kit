---
name: job-closeout
description: Use when a job is finishing and the user wants to close it out in JobTread - final financials, timeline against the baseline, labor by cost code, a readiness checklist, and a one-page closeout summary. Reports; it never approves bills or checks off tasks.
---

# Job closeout

## Step 1: Financials (one job query)

Trust JobTread's own job totals rather than adding up bills yourself:

| You want | Read |
|---|---|
| Revenue | `projectedPrice` (approved customer orders in the budget) |
| Cost to date | `actualCost` (pending and approved bills, costed time, and any other costs JobTread rolls in) |
| Profit and margin | `projectedPrice − actualCost`, then ÷ revenue |
| Cost to complete | `projectedCost − actualCost` (about $0 on a finished job) |
| Internal labor | `timeEntries { sum { $: "cost" } }` |

Never use the sum of the job's `costItems` as its budget: it includes every
document's lines.

If cost to date looks low, the usual cause is unapproved time or bills not
entered yet. Say so; don't report a flattering margin.

## Step 2: Money in

Group the job's documents by type and status. Collected = `amountPaid` on
approved customer invoices. Remaining = revenue − collected. Change orders =
approved customer orders other than the original contract: count and net total.

## Step 3: Timeline against the baseline

If the job has start and end markers set, read them:
`startTask { baselineStartDate startDate }`, `endTask { baselineEndDate endDate }`.

- Planned days = baseline end − baseline start. Actual days = actual end − actual start.
- **Add the days that approved change orders bought.** A job over its baseline
  but inside baseline plus change-order days is on plan. (Write the schedule
  impact into each change order's description so you can add it up.)

## Step 4: Labor by cost code

Time cost grouped by cost code against the budget's labor lines on the same
codes. Call out the biggest overrun.

## Step 5: Readiness checklist

| Check | Passes when |
|---|---|
| Time approved | No unapproved time entries on the job |
| No draft bills | 0 Vendor bills in draft |
| No pending bills | 0 Vendor bills pending |
| Budget final | Cost to complete about $0 |
| No open tasks | No unfinished schedule tasks past their end date |
| Markers set | Start and end markers both set |
| Fields complete | The job's required custom fields are filled in |
| Lessons captured | The team's closeout feedback is on the job |

Show each as pass, watch or fail with the specific finding ("3 pending
bills"). **Never approve a bill or check off a task yourself.**

## Step 6: Summary

One page: financials, change orders, timeline, labor table, feedback, and the
checklist. If no team feedback was recorded, say so, and label anything you
pull from daily logs as "summarized from logs", not as the team's words.

## With JT Power Tools

`jt_job_context` and `jt_financial_context` return the job's totals, documents
and timeline in two calls, and the summary can be saved to the job's files.
