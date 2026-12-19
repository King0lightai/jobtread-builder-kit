---
name: template-cleanup
description: Use when the user wants to audit or tidy JobTread setup - duplicate or unused cost codes, a messy catalog, stale budget or schedule templates, or custom fields nobody fills in. Produces a cleanup plan; deletes nothing without a yes per item.
---

# Template and setup cleanup

Setup drifts. Every one-off cost code and copied template makes the next
estimate slower and the reports less true. This skill finds the drift and
proposes a fix list; a person approves each delete.

## Audit

1. **Cost codes.** List them with number and name. Flag duplicates and near
   duplicates ("Electrical" vs "Electric"), codes out of number order, and
   codes no budget line used in the last 12 months.
2. **Catalog.** Cost items with no cost code, no unit or a zero cost; the
   same item at two prices; items unused for 12 months.
3. **Templates.** Budget, schedule and document templates: flag near
   duplicates ("Kitchen v2 FINAL"), templates nobody has used in 12 months,
   and templates whose cost codes no longer exist.
4. **Custom fields.** For each field, what share of records have a value.
   Under 20% filled means nobody uses it: merge it or remove it.
5. **Workflows.** Inactive ones, test ones, and ones whose last runs failed.

## Plan

Group fixes into **merge**, **rename**, **archive** and **delete**. For each,
say what uses the item now and what happens to those records. Merge before
delete: moving lines to the surviving code keeps your history.

Order: rename first (nothing breaks), then merge, then archive, then delete.
One approval per delete. Never delete a cost code, custom field or template
in bulk.

## With JT Power Tools

Deep Dive reads your whole account, scores your setup out of 100, and shows
what to fix first.
