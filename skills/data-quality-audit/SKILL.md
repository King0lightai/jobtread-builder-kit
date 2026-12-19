---
name: data-quality-audit
description: Use when the user wants a JobTread data-quality audit - missing job fields, inconsistent names, placeholder assignees left on live jobs, untagged files, incomplete Vendor records - scored into a weekly health number with a fix list per owner. Flags by default; fixes only the kinds of change the user has approved.
---

# Data-quality audit

Bad data makes every report, dashboard and AI answer wrong in a way nobody
notices. This audit finds it on a schedule and turns it into one number and a
fix list per person.

## Your rules

<!-- Replace with your standards. -->
- Job names follow: `Smith Kitchen 2026-014` (customer, project type, year and number).
- Required job fields by stage: Sold needs PM, Designer and Lead source; In
  production also needs Supervisor and Start date.
- Placeholder assignees (an "Unassigned" person) are fine before pre-construction,
  not after.
- Vendors need: trade, W-9, email, phone, insurance expiry.

## The checks

| Area | Finds | Fixable automatically? |
|---|---|---|
| Job fields | Required fields missing for the job's stage, or values that contradict the stage | No: flag to the job's owner |
| People | Misspelled names in people fields, two people in a one-person field, people who've left | Spelling only, from an approved list |
| Staffing | Open schedule tasks (not To-Dos) still on placeholder assignees past the stage where they should be real | No |
| Files | Files missing a type tag, files in old folders | Tags only, if approved |
| Vendors | Missing trade, W-9, email, phone; insurance expired or expiring | No |
| Naming | Job, customer and location names off the standard | Renames, if approved |

## How a run goes

1. **Read once.** Pull open jobs, their custom fields, people, tasks, files and
   Vendors into one snapshot, so every check reads the same data.
2. **Run each check.** Each one writes findings in the same shape: record,
   check, severity (critical / fix / fyi), owner, suggested fix.
3. **Fix only what's approved, with a cap.** Default to a preview. In an
   approved run, cap writes (say 50 per area), **re-read each record before
   writing it**, and skip it if it changed since the snapshot. Live data wins.
4. **Score.** Each area 0 to 100 = share of records that pass, weighted by
   severity. The overall score is a weighted average. Compare with last week.
5. **Route.** One list per owner: the PM gets their jobs' gaps, the office gets
   Vendor gaps.
6. **Report.** On the first run, save the scores as the baseline every later
   run compares against.
7. **Summary.** Overall score and change, critical count, fixes made, top 3
   issues, and each owner's list.

## Guardrails

- Report facts from the data, never guesses about people.
- Never mark something fixed until the write is confirmed.
- One area failing doesn't stop the others; mark it "not run".
- When your written standard and the data disagree, raise it with whoever owns
  the standard. Don't quietly change either one.

## With JT Power Tools

Deep Dive scores the account's setup, and `jt_code` can run the whole audit as
one script that previews every fix before it's applied.
