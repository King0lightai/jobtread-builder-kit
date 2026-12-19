---
name: jobtread-query-basics
description: Use whenever you read JobTread data through a JobTread connector, before writing any Pave query. Covers finding the organization id, checking field names, paging, the budget-vs-document trap, and never changing data without a yes.
---

# Reading JobTread safely

## First call

Find the organization id once per conversation:
`{"currentGrant": {"organization": {"id": {}, "name": {}}}}`.
Say the company name back so the user knows which account you're in.

## Before every query

1. **Check field names.** Run
   `{"schema": {"$": {"path": "<type>", "search": "<word>"}}}` for any field
   you haven't used in this conversation. Never guess one.
2. **Ask only for what you need.** A few fields, at most one or two nested
   lists. A `413` means the query is too big: split it, don't retry it.
3. **Page.** A list returns at most 100 rows. Ask for `nextPage` and keep
   going until it's `null`, or say you stopped early.
4. **Count with Pave, not by hand.** Use `count`, `sum` and `group` instead of
   pulling every row and adding.

## Traps to remember

- A job's `costItems` include every document's lines. The **budget** is
  `costItems` where `[["document", "id"], null]`.
- Customer documents carry money in `price`/`priceWithTax`. Vendor bills and
  orders carry it in `cost`/`tax`.
- Filters on a related record need the path form: `[["job", "closedOn"], null]`.
- Task `progress` is 0 to 1. Unfinished is `["progress", "<", 1]`.
- Open jobs: `["closedOn", null]`. A job's `status` can't be filtered.

## Changes

- Reading is free. **Every change needs the user's yes first**: say exactly
  what will change (record, field, old value, new value) and wait.
- Never send anything to a customer or Vendor without showing the final text.
- Never invent a number, date, price or name. If the data doesn't have it, say so.

## With JT Power Tools

Use `jt_search` to find records by name and the `*_context` tools before
raw queries; they answer most questions in one call. Writes go through the
`*_write` tools, which preview first and ask before deleting.
