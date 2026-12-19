# Organizing skills for a whole company

One skill is easy. Sixty skills across ten people is a system, and it needs a
shape. This is the shape that has worked for a small contractor running dozens of
skills across every seat.

## Three kinds of skill

| Kind | What it does | Example |
|---|---|---|
| **Atom** | One job, done well. Knows nothing about roles. | `daily-check-in`, `bid-follow-up`, `jobtread-formulas` |
| **Coach** (one per seat) | Teaches. Answers "how do I", "what's the standard", "am I on track". Routes to atoms and to your written process. Holds no process itself. | `pm-coach` |
| **Assistant** (one per seat) | Does. Takes "do it for me" and runs the right atoms in order. | `pm-assistant` |

The coach and assistant are thin. They know the seat (what a PM owns, decides
and hands off) and they route. The atoms carry the mechanics. So when the bid
process changes, you change one atom, and every seat that uses it changes
with it.

**Coach teaches, assistant performs.** When someone asking the coach says
"just do it", the coach hands them to the assistant, and back again when they
ask why.

## One bundle per seat

Package skills by **seat**, not by person: a PM bundle, an estimator bundle,
an office bundle, plus a **core** bundle everyone gets (process lookup, daily
check-in, how to use your tools). Each person installs core plus their seat.
A person who wears two hats installs two seats.

Keep one list per bundle (a JSON file naming its skills) so you can rebuild
the bundles from the skills folder in one step. Every skill ships in at least
one bundle; a skill in no bundle is dead.

## Keep them in git

Store skills unpacked (`skills/<name>/SKILL.md`), never as zip files, so a
change shows up as a readable diff. Then you can see who changed the change
order process, when, and why, and you can tell "fixed a typo" from "changed
the approval limit".

Pick one source of truth and say so in the README: either git is the master
and you upload from it, or the AI tool is the master and git is the record.
Two places that both claim to be current means neither gets trusted.

## Measure them

Have each skill log a start, the key decisions, and an end with a status
(success, partial, failed) and a one-line summary. A small logging tool your
AI can call is enough. After a month you'll know which skills people actually
run, which ones fail halfway, and which ones nobody has touched since you
wrote them. Retire the last kind.

## Bind skills to your written process

A skill says **how** (which fields, which query, what order). Your written
process (the brain) says **what and why** (the approval limit, the cadence).
When they disagree, the written process wins on policy and the skill wins on
mechanics, and the disagreement gets raised so a person fixes one of them.

## With JT Power Tools

Company skills live in your Power Tools account and reach every person's AI,
in Claude, ChatGPT or Cursor, from one library, and they can cite brain files
so a process change flags the skills that depend on it.
