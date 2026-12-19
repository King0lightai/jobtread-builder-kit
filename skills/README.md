# Skill pack

A skill is a short set of instructions your AI reads before it does a job,
so it does that job the same way every time. Each folder here is one skill:
a `SKILL.md` file with a name, a one-line "use when", and the steps.

They work with **JobTread's AI Connector** (one `query` tool that runs Pave)
and with **JT Power Tools** (named `jt_*` tools). Where the two differ, the
skill says so.

Thirteen skills. Several started life as a real remodeler's daily tools,
with everything company-specific taken out.

| Skill | Use when |
|---|---|
| [`jobtread-query-basics`](jobtread-query-basics/SKILL.md) | Any time the AI reads JobTread. Install this one first. |
| [`estimate-review`](estimate-review/SKILL.md) | Before an estimate goes to a customer |
| [`change-orders`](change-orders/SKILL.md) | Scope changes on a job in progress |
| [`month-end-close`](month-end-close/SKILL.md) | The first week of every month |
| [`bill-coding`](bill-coding/SKILL.md) | Vendor bills need a job and cost code |
| [`template-cleanup`](template-cleanup/SKILL.md) | Your cost codes, catalog or templates have drifted |
| [`customer-follow-up`](customer-follow-up/SKILL.md) | Leads, estimates and invoices are waiting on a customer |
| [`jobtread-formulas`](jobtread-formulas/SKILL.md) | Writing, fixing or auditing formulas and parameters; wiring takeoffs into quantities |
| [`bid-follow-up`](bid-follow-up/SKILL.md) | Bid requests are out and Vendors are late |
| [`bid-review-to-po`](bid-review-to-po/SKILL.md) | A bid came back; check it against the budget, then make the purchase order |
| [`job-closeout`](job-closeout/SKILL.md) | A job is finishing: final numbers, timeline, closeout checklist |
| [`daily-check-in`](daily-check-in/SKILL.md) | "What's on my plate today?" |
| [`data-quality-audit`](data-quality-audit/SKILL.md) | A weekly health score for your JobTread data, with a fix list per person |

Running more than a handful? Read [Organizing skills for a whole
company](COMPANY-SKILLS.md): atoms, coaches and assistants, one bundle per
seat, and measuring which skills people actually use.

## Install

- **Claude:** zip the skill's folder and upload it in your skills settings.
  Claude reads the `description` line to decide when to use it.
- **Claude Code:** copy the folder into `.claude/skills/`.
- **Other AIs:** paste the `SKILL.md` text into the assistant's instructions
  or a project.

## Make them yours

These are starting points. The fastest win is the line in each skill that
says **Your rules**: replace it with how your company actually does it (your
markup, your approval limits, who signs off). A skill with your real numbers
in it beats a generic one every time.

## With JT Power Tools

Company skills live in your Power Tools account, so every person's AI gets
the same version, in Claude, ChatGPT or Cursor. They can cite your company
brain, so when your process changes in one place the skill follows it.
