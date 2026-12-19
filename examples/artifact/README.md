# Sample report page

`wip-report.html` is a one-file Work-in-progress report: totals across the
top, one row per open job, and over/under billing flagged when it's more than
10% of the contract. Open it in a browser to see it with sample data.

To use your own numbers, run
[`01-wip-open-jobs`](../../pave-cookbook/queries/01-wip-open-jobs.json) and
paste the jobs into the `JOBS` list at the bottom of the file. Or hand both
files to your AI: *"Run this query for my company and fill this page with the
result."*

Claude can publish a page like this as an artifact that your team opens from
a link.

## With JT Power Tools

The same page can read live JobTread data through your Power Tools connector
every time it opens, instead of a pasted snapshot.
