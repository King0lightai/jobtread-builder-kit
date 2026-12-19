# Stale estimate nudge

> **Status: recipe.** Uses JobTread's standard workflow steps; build it on a test job first and check each step's options in your editor.

**The idea.** Every morning, find estimates and change orders that have
waited a week for a signature, and tell the salesperson.

**Trigger:** Schedule, daily at 7 AM.

**Steps**

1. **Query** customer orders where status is `pending` and the issue date is
   7 or more days ago (the Pave query is
   [`08-estimates-waiting-on-customer`](../pave-cookbook/queries/08-estimates-waiting-on-customer.json)).
2. **Loop** over the results.
3. **Create Notification** to the salesperson for each: naming the
   document, the job and how long it has waited (pick these from the loop's
   fields in the editor).

**Avoid**

- Don't message the customer from this workflow. A nudge that a person sends
  converts better than one a robot sends. Pair this with the
  [customer-follow-up skill](../skills/customer-follow-up/SKILL.md) to draft
  the message.

**With JT Power Tools:** your AI can draft this workflow from a sentence and
an admin switches it on.
