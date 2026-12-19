# Setup playbooks

How to set up JobTread so estimates are fast, reports are true, and your AI
can find things. One playbook per kind of company:

- [Remodeler](remodeler.md): kitchens, baths, basements, additions, design-build
- [Home builder](home-builder.md): custom and spec homes
- [Specialty trade](specialty-trade.md): electrical, plumbing, HVAC, painting,
  flooring, concrete and the other trades

Pool, outdoor living, roofing and commercial companies: start from the
closest playbook and use the [notes at the bottom](#other-kinds-of-company).

## Six rules that apply to everyone

1. **Cost codes are for reports, not for estimating detail.** 20 to 40 codes.
   If you'd never want a report line for it, it's a cost item, not a code.
2. **Number codes in hundreds** (0100, 0200 …) so they sort in build order
   and you can slot a new one in between (0150) without renumbering.
3. **Every catalog item has a cost code, a unit, and a cost.** An item
   without a code drops out of every report.
4. **One template per kind of job, not per customer.** "Kitchen remodel", not
   "Smith kitchen copy (2)". Templates are where your margin lives.
5. **A custom field earns its place.** If nobody fills it in on 8 jobs out of
   10, delete it. Use option fields, not free text, for anything you'll
   filter on.
6. **Job stage lives in one field.** Pick one place for "where is this job"
   (an option custom field works well, because a job's built-in status can't
   be filtered in the API) and make every report read from it.

## Other kinds of company

| Company | Start from | Add |
|---|---|---|
| Pool builder | Home builder | Codes for excavation, steel, plumbing, gunite or shotcrete, tile and coping, plaster, equipment, startup. Job types by pool type. A "Service handoff" stage at the end. |
| Outdoor living | Specialty trade | Codes for demo, grading, base, pavers or decking, walls, lighting, plantings, irrigation. A "Season" custom field if weather drives your schedule. |
| Roofing and restoration | Specialty trade | Custom fields for insurance carrier, claim number, adjuster and deductible. A supplement stage. Codes for tear-off, decking, underlayment, roofing, flashing, gutters. |
| Commercial | Home builder | Codes for general conditions, mobilization, bonds and retainage. Pay application and lien-waiver document templates. Submittal and RFI tasks. |

## With JT Power Tools

Deep Dive reads your account, works out which kind of company you are from
your jobs, cost codes and templates, and scores your setup out of 100 across
documents, follow-ups, roles, catalog and dashboards, pointing at the records
behind each finding. Then it drafts the first pages of your company brain.
