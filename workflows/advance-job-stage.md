# Advance the job stage

> **Status: tested shape.** The steps and export file come from a workflow saved in a live JobTread account (Dec 2026). Import it, set your own field and task names, then test it on a test job.

**The idea.** Keep a job "Stage" custom field (Sold, Pre-construction,
In production, Punch list, Closed out). When the task that ends a stage is
marked done, JobTread moves the job to the next stage. Your job list and
dashboards stay true without anyone touching them.

**You need:** a job custom field of type option, for example **Stage**, and
schedule tasks with predictable names ("Pre-con meeting", "Final walkthrough").

**Trigger:** Task updated.

**Steps**

1. **Filter:** the task is done: `{{trigger.task.progress}}` equals `1`.
2. **Filter** (inside the first): the task name contains "Final walkthrough".
3. **Update Job** `{{trigger.job.id}}`: set **Stage** to "Punch list".

Repeat steps 2 and 3 as siblings under step 1, one pair per stage-ending
task. One workflow covers the whole lifecycle.

**Avoid**

- The trigger fires on every task edit. If someone edits a done "Final
  walkthrough" task later, it fires again; add a filter that the job isn't
  already past that stage, or accept the re-set.
- Task progress is 0 to 1. "Done" is `1`, not `100`.
- Match on a word that only the stage-ending task uses. "Inspection" matches
  every inspection.

The export file [`advance-job-stage.export.json`](advance-job-stage.export.json)
is this recipe with one stage.
