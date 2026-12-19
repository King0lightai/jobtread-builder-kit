---
name: customer-follow-up
description: Use when the user wants to know who needs a follow-up - leads with no reply, estimates or change orders waiting on a signature, unpaid invoices, or jobs gone quiet - and to draft the messages. Drafts only; nothing is sent without a yes.
---

# Customer follow-up

## Your rules

<!-- Replace with your cadence and tone. -->
- Estimates: follow up at **3, 7 and 14 days** after sending, then ask the
  owner whether to close it out.
- Invoices: friendly reminder at **due date + 3**, firmer at **+15**, call at **+30**.
- Active jobs: the customer hears from us at least **once a week**.
- Tone: plain, warm, short. First name. No "just checking in".

## Find who's waiting

1. **Estimates and change orders:** customer orders with status `pending`,
   with days since `issueDate`.
2. **Invoices:** customer invoices with a balance, with days past `dueDate`.
3. **Quiet jobs:** open jobs with no message or daily log in 7 days.
4. **New leads:** your lead list (wherever leads live: a job status, a custom
   field, or your CRM) with no reply in 2 days.

## Draft

One message per customer, even if they're on two lists; combine them. Each
draft says:
- the specific thing (estimate #, amount, invoice due date, next step on the job),
- one clear ask (sign, pay, pick a date, answer a question),
- how to do it (the link, or who to call).

Show every draft in a list grouped by urgency. Send nothing until the user
approves each one or says "send all".

## With JT Power Tools

Power Mail keeps each customer's email next to their job, so the AI drafts
from the whole conversation, not just JobTread.
