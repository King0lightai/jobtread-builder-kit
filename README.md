# Builder Kit for JobTread

Free, open know-how for running a construction company on JobTread with AI.

This kit gives away the setup know-how that usually comes as paid
consulting: the skills, the reports, the automations and the setup advice. Copy any of it.
Change it to fit how you work. None of it needs JT Power Tools.

> Made by the team behind [JT Power Tools](https://jtpowertools.com). Not
> made or endorsed by JobTread. "JobTread" is JobTread's trademark.

## What's inside

| Folder | What you get | Use it when |
|---|---|---|
| [`skills/`](skills/) | Thirteen ready-made AI skills: estimating, change orders, bids, formulas, bill coding, month-end close, job closeout, data quality and more, plus how to organize skills for a whole company | You want Claude (or another AI) to do a recurring job the same way every time |
| [`pave-cookbook/`](pave-cookbook/) | Tested queries for JobTread's API (called Pave): work in progress (WIP), margin, money owed to you (AR) and by you (AP), stale jobs, overdue tasks, expiring Vendor insurance and more, plus the traps that cost us days | You want a report JobTread's screens don't give you |
| [`workflows/`](workflows/) | JobTread workflow recipes, each in plain English with build steps | You want JobTread to do something automatically |
| [`playbooks/`](playbooks/) | Recommended cost codes, job types, custom fields and templates for remodelers, home builders and specialty trades | You're setting up JobTread, or cleaning up a messy account |
| [`brain-starter/`](brain-starter/) | A folder structure and example files for writing down how your company works | You want your team and your AI to work from the same playbook |
| [`examples/`](examples/) | A sample UI tweak and a sample report page | You want to see what's possible |

## Start here

1. **Connect an AI to JobTread.** JobTread's own AI Connector works with
   everything in this kit. In Claude, add it from the connector directory and
   sign in. ([JT Power Tools](POWER-TOOLS.md) is the other option.)
2. **Pick one skill.** Copy its folder from `skills/` into your AI's skills
   (in Claude, upload the folder as a zip in your skills settings).
   Start with [`jobtread-query-basics`](skills/jobtread-query-basics/) and
   one job you do every week.
3. **Run one report.** Paste a query from the cookbook into a chat and ask
   your AI to run it and explain the result.
4. **Write one page of your brain.** Copy `brain-starter/`, open
   `03 Estimating/`, and write down how you really price a job.

## Where JT Power Tools fits

The kit teaches the method. [JT Power Tools](POWER-TOOLS.md) runs it for
you: a hosted connector with dozens of JobTread tools and safety rails, a browser
extension, a company brain your AI reads every time, company skills shared
with your whole team, and a Deep Dive that scores your setup and drafts the fixes. Each
folder ends with a short "With JT Power Tools" note so you can see the
difference.

## Contributing

Found a query that's wrong, or a trap we missed? Open an issue or a pull
request. The cookbook says when its queries were last tested; please keep that
line honest.

## License

MIT. See [LICENSE](LICENSE).
