---
name: bid-follow-up
description: Use when bid requests to Vendors are out and not back yet, and the user wants to know which ones to chase and to draft the reminders. Works out each bid's stage against its due date, drafts one message per stage, and sends nothing without a yes.
---

# Bid follow-up

Bids that come back late hold up the estimate, and the estimate holds up the
sale. This skill does the chasing the way a good project coordinator does it
by hand: on a fixed rhythm, in a consistent voice, with the project manager
kept in the loop.

## Your rules

<!-- Replace with your own. -->
- Who sends: the coordinator, under their own name.
- Who's copied: the job's project manager.
- The cadence in Step 2 and the stale cutoff (**3 weeks**) are a starting
  point. Change them to yours.

## Step 1: Load open bids

Bid requests (`type: "bidRequest"`) with status `pending` (sent, not back) on
open jobs. Filter by type on the organization's documents and keep pages
small (about 20) if you also pull recipients, with due date, Vendor, primary contact and job. Drafts haven't been
sent, so leave them out.

## Step 2: Find each bid's stage

Days late = today minus `dueDate`, in calendar days. Get today from the
session, never from memory.

| Stage | When | Message |
|---|---|---|
| 1. Heads-up | 2 to 4 days before due (if it's due Monday or Tuesday, send it the Thursday or Friday before) | Friendly reminder |
| 2. Due tomorrow | 1 day before | Reminder |
| 3. Due today | the due date | Reminder |
| 4. Past due | 1 to 3 days late | Past-due note |
| 5. PM named | 4 to 6 days late | Past-due note that names the PM; add the Vendor to a call list |
| 6. A week late | 7+ days, once | Last message, then an internal note to the PM |

- **One message per stage per bid.** Skip a bid if someone already posted on
  its thread since that stage started.
- **Needs a reply, not a reminder:** if the Vendor posted last on the thread
  and nobody answered, list it for a person instead of chasing.
- **Bounced:** if the bid's email bounced, list it; a reminder won't arrive either.
- **Stale: list it, don't chase it.** 3+ weeks late, or the trade already looks
  awarded (another bid for the same scope is approved, or a purchase order
  exists for it). Turning down the other bidders is the PM's call.

## Step 3: Draft

Short, plain, first name, signed by the sender. For example:

| Stage | Draft |
|---|---|
| 1 | Hi {first name}, a heads-up that your price for {job} is due {weekday}. Shout if anything in the scope is unclear. {sender} |
| 2 | Hi {first name}, your price for {job} is due tomorrow. {sender} |
| 3 | Hi {first name}, today's the day for {job}. {sender} |
| 4 | Hi {first name}, your price for {job} was due {n} days ago. Can you get it to us this week? {sender} |
| 5 | Hi {first name}, we're still waiting on {job}, {n} days past due. Is something holding it up? {PM first name} needs it to finish the estimate. {sender} |
| 6 | Hi {first name}, last check-in on {job}. If we don't have it by Friday we'll price it another way. {sender} |

Ask once per run: "Anything to add this time, like a homeowner's deadline or
the holidays?" Add it to every message on that job. Every bid on the same job
at the same stage gets the same wording.

## Step 4: Show the plan, get a yes

One table per job: bid, Vendor, due date, days late, stage, the exact message.
Then the side lists: stale, and the call list (stage 5 and up). Say plainly
that each message goes to that Vendor and the PM, can't be unsent, and goes out
under the sender's name.

## Step 5: Send and report

Post each approved message on the bid's own message thread, shared with that
Vendor and the PM only, never with everyone who can see the document. Report
what went out, what was skipped and why, and the call list.

## With JT Power Tools

`jt_comment_write` posts on the bid's thread with exactly the people you pick,
and a scheduled run can hand the coordinator this table every morning.
