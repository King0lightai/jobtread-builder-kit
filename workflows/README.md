# Workflow recipes

JobTread workflows run on their own: something happens (a trigger), and
JobTread does a list of steps (actions). Each recipe here has the plain-
English idea, the steps to build it in JobTread's workflow editor, and the
mistakes to avoid.

**Before you start** (as we found it in December 2026; JobTread changes things)

- Only admins can build workflows. Build and test each one on a test job.
- JobTread limits how many workflows a company can have active. Spend them on
  the ones that save the most time.
- Steps run from a queue: in our tests, 15 to 30 seconds passed between the
  trigger and the action.
- An email trigger gives each workflow its own inbound address. There's no
  "send email" action; to reach the team use **Create Notification**, and to
  reach a customer use a message (comment) shared with them, or a form request.

Step names below follow the workflow editor's menu; if yours reads
differently, pick the closest match. Each recipe says whether its steps come from a workflow saved in a live account (**tested shape**) or
it's built from JobTread's standard steps (**recipe**).

| Recipe | Trigger | What it saves |
|---|---|---|
| [Job kickoff](job-kickoff.md) | A job is created | The first-day checklist nobody remembers |
| [Advance the job stage](advance-job-stage.md) | A task is marked done | Updating the job's stage by hand |
| [Bills from email](bills-from-email.md) | An email arrives | Downloading and re-uploading Vendor bills |
| [Lead follow-up](lead-follow-up.md) | A lead job is created | Leads that go cold because nobody called |
| [Stale estimate nudge](stale-estimate-nudge.md) | Daily schedule | Estimates that sit unsigned |

## Export files

JobTread can export a workflow to a file and import it into another company.
[`advance-job-stage.export.json`](advance-job-stage.export.json) shows the
shape, taken from a working workflow. Two things to know:

- Custom fields travel by name: `custom:job:Stage` inside the file. Other
  ids (a person, a task type) don't travel, so check every step after import.
- **Webhook steps export their header secrets in plain text.** Never share an
  export that has a webhook step until you've removed the secret.

## With JT Power Tools

Your AI can read every workflow and its recent runs (`jt_workflow_context`),
explain one in plain English, and draft new ones for an admin to switch on.
The extension shows each workflow as a flowchart inside the editor.
