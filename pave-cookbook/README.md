# Pave cookbook

Pave is JobTread's API. It's JSON, shaped a lot like GraphQL: you ask for
the fields you want, nested the way the data is nested. Every query here was
run against a real JobTread account on **2026-12-19** and returned what this
page says it returns.

## How to run one

**With an AI (easiest).** Connect JobTread's AI Connector to Claude, then
paste a query and say: *"Run this Pave query for my company. Swap in my
organization id, and explain the result in plain English."* The AI fills in
`<ORG_ID>` with [`11-find-org-id.json`](queries/11-find-org-id.json) first.

**By hand.** POST it to `https://api.jobtread.com/pave` with your grant key
at the root:

```bash
curl https://api.jobtread.com/pave -d '{"query": {"$": {"grantKey": "<YOUR_GRANT_KEY>"}, ...the query...}}'
```

Make a grant key in JobTread under your settings. Treat it like a password: it
can do anything your login can.

## The recipes

| File | Answers | Notes |
|---|---|---|
| [`01-wip-open-jobs`](queries/01-wip-open-jobs.json) | Every open job: contract value, budgeted cost, cost to date, invoiced to date | The WIP report. Over/under billing = invoiced minus (contract × cost to date ÷ budgeted cost). |
| [`02-budget-vs-actual-by-cost-code`](queries/02-budget-vs-actual-by-cost-code.json) | One job's budget next to its bills, per cost code | Read trap 1 first. |
| [`03-ar-open-invoices`](queries/03-ar-open-invoices.json) | Unpaid customer invoices, oldest due first | Age them yourself: today minus `dueDate`, in 30-day buckets. |
| [`04-ap-open-bills`](queries/04-ap-open-bills.json) | Unpaid Vendor bills, soonest due first | Vendor money lives in `cost`, not `price` (trap 2). |
| [`05-document-totals-by-type-and-status`](queries/05-document-totals-by-type-and-status.json) | Count and total of every document type and status | A one-call health check on your money pipeline. |
| [`06-overdue-tasks`](queries/06-overdue-tasks.json) | Unfinished tasks past their end date, on open jobs, with who's assigned | Swap in today's date. |
| [`07-stale-jobs`](queries/07-stale-jobs.json) | Open jobs with no daily log and no message in 30 days | Change what "activity" means by adding more `with` counts. |
| [`08-estimates-waiting-on-customer`](queries/08-estimates-waiting-on-customer.json) | Estimates and change orders sent a week ago or more and still not signed | Your follow-up list. |
| [`09-hours-by-person-by-week`](queries/09-hours-by-person-by-week.json) | Hours per person per ISO week | `minutes` ÷ 60. |
| [`10-vendor-coi-expiring`](queries/10-vendor-coi-expiring.json) | Vendors whose insurance certificate expires before a date | Needs a date custom field on Vendors. Put your field's exact name in. |
| [`11-find-org-id`](queries/11-find-org-id.json) | Your organization id | Run this first. |

## Traps

These cost us real days. Each one was checked against a live account.

1. **A job's `costItems` are not its budget.** They include every line on
   every document too: estimates, invoices, bills, purchase orders. On one
   test job the budget was 66 lines and $200,906; `costItems` returned 408
   lines and $625,438. Budget lines are the ones with no document:
   `"where": [["document", "id"], null]`.
2. **Customer money is `price`; Vendor money is `cost`.** On Vendor bills and
   orders, `priceWithTax` is 0. Use `cost` and `tax`.
3. **`actualCost` on a job = pending + approved Vendor bills, plus costed
   time.** Draft bills don't count, so a pending bill moves job cost the
   moment it's saved. `projectedCost` = the budget's cost. `projectedPrice` = the
   approved customer orders that are included in the budget, so it's empty
   until something is approved.
4. **Filters on a related record need the path form.**
   `[["document", "id"], null]` works. `["document", null]` is refused as
   "not queryable".
5. **Task `progress` runs 0 to 1, not 0 to 100.** Done is `1`. Use
   `["progress", "<", 1]` for unfinished. Leave out summary rows with
   `["isGroup", false]`.
6. **A job's `status` can be read but not filtered.** You can select it, but
   it's hidden from the schema and refused in `where` and `group`. Filter on
   `closedOn` (null = open) instead, or keep your own status in a custom field.
7. **Grouped results echo junk.** A `group` query puts each group in
   `withValues`, and each row also carries the fields you didn't aggregate as
   `null` plus one sample record id. Read only your `by` and `aggs` keys.
8. **`max(createdAt)` returns a record id, not a date.** To find "the last
   time something happened", sort descending with `size: 1` instead.
9. **Dates in `formatDatetime` are Postgres `to_char` tokens, in UTC.**
   `YYYY-MM-DD`, `IYYY-IW` (ISO week), `HH24:MI`. Setting a time zone at the
   root changed nothing when we tried it.
10. **Big nested queries fail with a 413.** The limit is roughly the outer
    page size times the inner page size. 100 jobs × 5 lines nested is fine;
    100 × 100 is not. Split it, or page the outer list.
11. **A page holds at most 100 rows.** Ask for `nextPage` and pass it back
    as `"page"` until it comes back `null`.
12. **Ask the schema before you guess a field.**
    `{"schema": {"$": {"path": "job", "search": "cost"}}}` lists every field
    on a job with "cost" in its name. Most failed queries are a field that
    doesn't exist on that type.

## With JT Power Tools

You don't write these by hand. `jt_financial_context` gives AR, AP and invoice
forecasts in one call; `jt_data_view` builds tables with your custom fields
as columns; `jt_captured_queries` hands your AI the exact queries JobTread's
own screens ran, so it starts from a query that works. Every read is
trimmed to fit, so a big answer doesn't fill the AI's memory.
