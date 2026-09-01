---
name: job-tracker:gap
description: "Turns a missing or uncertain vacancy requirement into a factual learning plan, safe proof-of-work, evidence checklist, and truthful interview framing."
argument-hint: "<plan|update|verify|promote> <company-or-vacancy-or-topic> [item-id]"
---

# Gap Closure Planner

Close evidence gaps without converting learning intent into employment experience.

## Load Config

Read:

1. `candidate/candidate.md`
2. `config/settings.md`
3. `config/profile-resolution.md`, then the resolved profile
4. `config/language.md`
5. `config/paths.md`
6. `strategy/criteria.md`
7. `candidate/evidence/claims.md` when present
8. `candidate/evidence/backlog.md`
9. `candidate/stories.md`
10. `config/next-actions.md`

When the argument names a company or vacancy, also read the matching tracker row, vacancy source, `data/companies/[slug]/match.md`, `prep-notes.md`, and `resume.md` when present.

## Truth boundary

- A gap plan is not CV evidence.
- `Learning / POC` is confirmed non-employment work and must be labelled.
- A completed POC can become a `Personal Project` only after the artifact exists and the candidate explicitly confirms the wording.
- Nothing in this workflow can create or promote a past employment claim, employer, responsibility, metric, or outcome without factual confirmation.
- “I take responsibility” is an approval signal for wording, not permission to describe an intention as history.

## Modes

### plan

1. Resolve the target and extract the missing or uncertain requirement.
2. Compare it with confirmed candidate evidence and classify the current state as `Absent`, `Needs confirmation`, `Transferable`, or `Learning / POC`.
3. Propose the smallest useful plan:
   - target skill or concept;
   - why it matters for this role;
   - a bounded proof-of-work or study exercise;
   - evidence to collect, such as repository, demo, tests, notes, or certificate;
   - a truthful interview bridge answer;
   - CV eligibility: `Omit`, `Learning / POC`, or `Personal Project`.
4. Append a new item to `candidate/evidence/backlog.md` only when the target and wording are clear. Preserve existing items and assign the next unused `B###` ID.
5. If the target is a company, add the item to the company `match.md` Development Backlog section only as a linked plan, not as evidence.

### update

Use only user-confirmed progress. Update the matching `B###` item with status, artifact links, completed scope, or new evidence. Do not infer completion from a plan, a course title, or an unreviewed repository.

### verify

Read the listed artifact and backlog item. Return `PASS`, `WARN`, or `BLOCK` for the proposed CV eligibility:

- `PASS`: artifact and wording support a clearly labelled personal project or learning item;
- `WARN`: artifact exists but scope, authorship, date, or outcome needs clarification;
- `BLOCK`: the proposed wording would imply employment, production ownership, or unsupported results.

This mode is read-only unless the candidate separately confirms an update.

### promote

Require explicit candidate confirmation in the current conversation. Promote only the confirmed artifact and allowed wording to `candidate/evidence/claims.md` or the owning candidate source. Keep the scope as `Personal Project`, `Learning / POC`, or another explicitly confirmed non-employment scope. Route actual CV editing through `job-tracker:match` and `job-tracker:tailor`.

## Interview answer format

For a gap, provide a short answer in this shape:

> “I have not used [X] in production yet. My closest experience is [Y], where I worked on [confirmed transferable part]. I am closing the gap by [POC or study work]. I would describe my current level as [learning / familiar / personal-project experience], not production ownership.”

If a verified POC exists, replace the last two sentences with its factual scope and link. Never claim production ownership unless it is separately confirmed.

## Output

Include mode, target, current evidence state, gap closure options, backlog item ID/status, safe interview answer, CV eligibility, risks, `Active profile: <slug>`, and relevant `job-tracker:action` next actions from `config/next-actions.md`.
