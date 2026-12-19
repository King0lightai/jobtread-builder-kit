---
name: daily-check-in
description: Use when someone asks "what's on my plate", "what's slipping", "give me my day" or wants a daily or weekly check-in. Pulls their overdue and upcoming JobTread tasks (and email or calendar if connected) and sorts them into Slipping, Watch and Next today.
---

# Daily check-in

## Step 1: Who

Use the person's JobTread membership. If you can't tell who they are, ask once.

## Step 2: Pull, in parallel

- Their tasks past `endDate` and not done (`progress < 1`, not group rows).
- Their tasks due in the next 1 to 5 working days.
- If connected: unanswered email, today's calendar.

## Step 3: Sort

**Slipping** (past a line already):
- tasks past their end date
- internal email older than your reply standard with no answer
- anything your role's rules say is late (bids out 4+ days with no follow-up, for example)

**Watch** (about to tip):
- tasks due within 1 working day
- deadlines in the next 2 days

**Next today** (at most 3, in order):
1. a slipping item you can clear today
2. anything with a hard deadline today
3. the highest-impact upcoming item

Three, not ten. A long list is a list nobody starts.

## Step 4: Show it

```
Slipping (N)
- item: why it's late → job
Watch (N)
- item: when it tips
Next today
1. …
2. …
3. …
```

## Step 5: End with one offer

One concrete next step: "Want me to draft the follow-up to the electrician on
the Main St bid?" Not a menu.

## With JT Power Tools

`jt_schedule_context` returns a person's overdue and upcoming tasks across
every job in one call.
