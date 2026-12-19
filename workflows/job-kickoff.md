# Job kickoff

> **Status: recipe.** Uses JobTread's standard workflow steps; build it on a test job first and check each step's options in your editor.

**The idea.** When a job is created, JobTread posts the kickoff checklist to
the job and pings the project manager. Nobody has to remember day one.

**Trigger:** Job created.

**Steps**

1. **Create Comment** on the job (`{{trigger.job.id}}`), internal only, pinned.
   Message, for example:
   ```
   Kickoff checklist
   - Signed contract and deposit received
   - Permit needed? Who's pulling it?
   - Selections due dates set
   - Schedule template applied
   - Customer intro message sent
   ```
2. **Create Notification** to the PM (or the office team): "New job
   {{trigger.job.name}}: kickoff checklist posted."

**Make it better**

- Add a **Filter** first so it only runs for real jobs (for example, skip
  jobs whose name starts with "TEST" or your warranty job type).
- Replace the checklist comment with a **Request Form Submission** if you
  use a kickoff form; answers then live on the job, not in a message.

**Avoid**

- Don't share the kickoff comment with the customer. Make a second, shared
  comment for the customer welcome instead.

**With JT Power Tools:** your AI can draft this workflow from a sentence and
an admin switches it on.
