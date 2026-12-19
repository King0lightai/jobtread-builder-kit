# Lead follow-up

> **Status: recipe.** Uses JobTread's standard workflow steps; build it on a test job first and check each step's options in your editor.

**The idea.** A new lead gets a call from a person within a day. If it
hasn't moved in 3 days, the owner hears about it.

**You need:** a way to tell a lead from a sold job, such as a job **Stage**
custom field with "Lead", or a lead job type.

**Trigger:** Job created.

**Steps**

1. **Filter:** Stage is "Lead".
2. **Create Notification** to the salesperson: "New lead: {{trigger.job.name}}.
   Call today."
3. **Delay** 3 days.
4. **Query** the job again (its Stage now) and **Filter**: Stage is still "Lead".
5. **Create Notification** to the owner: "{{trigger.job.name}} has been a
   lead for 3 days."

**Avoid**

- A delay step re-reads nothing on its own. Always query the record again
  after a delay, or you'll act on 3-day-old data.

**With JT Power Tools:** your AI can draft this workflow from a sentence and
an admin switches it on.
