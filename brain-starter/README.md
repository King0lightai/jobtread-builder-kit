# Brain starter

A company brain is a folder of short, plain files that say how your company
actually works: how you price, who approves what, what you say to a
customer when a job slips. Your team reads it. Your AI reads it before it
answers. When they disagree, you fix the file, and everyone's fixed.

## The rules

- **One file per question someone asks.** "How do we price a change order?"
  is a file. "Estimating" is a folder.
- **Write it the way you'd say it** to a new hire on their first day. Short
  sentences. Real numbers.
- **Say who owns it.** Each file starts with an owner and the date it was
  last checked.
- **Wrong beats empty.** Write down what you do today, even if you don't like
  it. Fixing a written process is easy; fixing a secret one isn't.

## The folders

```
01 Who we are/            what we build, for whom, and what we won't do
02 Selling/               leads, site visits, proposals, follow-up
03 Estimating/            pricing, markup, allowances, templates
04 Change orders/         when, how priced, who signs
05 Scheduling/            templates, delays, customer updates
06 Roles & seats/         who does what, who approves what
07 Vendors & purchasing/  picking, paying and holding Vendors to standard
08 Jobsite & safety/      site rules, protection, cleanup, safety
09 Billing & collections/ deposits, draws, invoices, chasing money
10 Warranty & closeout/   punch lists, final walk, warranty calls
11 Vocabulary/            the words we use and what they mean
```

Add the folders for your kind of company from the [playbooks](../playbooks/)
(for example *Design & selections* for a remodeler).

## An afternoon plan

1. **30 min:** `01 Who we are/about-us.md` and `11 Vocabulary/words.md`.
2. **60 min:** `03 Estimating/` and `04 Change orders/`: the files your AI
   needs most.
3. **30 min:** `06 Roles & seats/approvals.md`: who can say yes to what.
4. **30 min:** walk your PM through it and fix what they say is wrong.

Every file here is an example for a made-up company, Example Remodeling Co..
Replace it with yours.

## Using it with an AI

- **Claude Projects:** upload the folder as project knowledge.
- **Claude Code:** keep it in the repo and point `CLAUDE.md` at it.
- **Any AI:** paste the relevant file into the chat before you ask.

## With JT Power Tools

The brain lives in your Power Tools account, next to your JobTread data.
Every person's AI searches it before answering, cites the file it used, and
proposes a change when it learns something the brain doesn't say. A person
approves each change. Deep Dive drafts your first version from your JobTread
account.
