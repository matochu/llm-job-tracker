---
name: job-tracker:fit
description: "Scores how suitable a vacancy is for the candidate, records Fit and priority in the tracker, and identifies hard gates and diligence gaps."
argument-hint: "<company-or-vacancy> [vacancy-url-or-path-or-paste]"
---

Review a vacancy against the candidate.

Evaluate vacancy suitability, hard gates, priority, diligence, and logistics uncertainty. Persist the compact Fit result in the matching tracker row.

## Load Config

Before starting, read:

1. `candidate/candidate.md`
2. `config/settings.md`
3. `config/profile-resolution.md`, then the profile it resolves to
4. `config/language.md`
5. `config/paths.md`
6. `strategy/criteria.md` (especially `## Fit (/100)`, `## Hard Gates`, and `## Fit Score Bands`)
7. `config/tracker-schema.md`
8. `config/next-actions.md`
9. `strategy/application-routes.md`

Optionally, if the vacancy is already tracked, also read:
- the matching row in `data/tracker.md` (for resolved profile, status, and company context)
- `data/companies/[slug]/prep-notes.md` if it exists (company research and diligence evidence)

Absence of these optional files is fine — record affected items as `Unknown` or `Not checked` and leave their numeric contribution unset.

## Profile Resolution

Follow `config/profile-resolution.md`.

## Subagent Execution

Run the vacancy Fit review in a subagent when the current tool supports subagents.

When `job-tracker:run` needs multiple independent Fit reviews, run them as a batch of parallel subagents when the tool runtime supports it. Each subagent returns a read-only vacancy review for one vacancy/profile context; the main agent persists the tracker result. If parallel subagents are unavailable, process the batch sequentially and state that batching was unavailable.

Main agent responsibilities:

1. Resolve the company/vacancy source and profile context.
2. Spawn one subagent with the bounded task: score this vacancy against the candidate using the resolved profile and candidate constraints.
3. Give the subagent only the relevant candidate files, prep notes, URL/text, and Fit scoring requirements.
4. Have the subagent return the review; the main agent persists the compact Fit result in the matching tracker row.
5. Produce the final user-facing answer after persistence.

Subagent responsibilities:

- read the vacancy, candidate profile, resolved profile, company prep notes, and the Fit sections of `strategy/criteria.md`
- check Hard Gates (profile reject rules + candidate hard constraints) → PASS / DISQUALIFIED / UNRESOLVED
- calculate `Fit /100`
- keep Unknown, Not checked, and Not applicable as separate non-numeric states
- use only sourced external signals for Glassdoor, compensation, referrals, and reputation
- report any Hard Gate hit with the triggering rule or constraint
- score professional fit, seniority/scope, logistics/constraints, trajectory, risks, and required diligence questions
- return a concise structured review for the main agent to integrate and persist

If subagents are unavailable, perform the review in the main agent and state that subagent execution was unavailable.

If this skill is called by `job-tracker:run`, its output is an internal Fit result. The orchestrator must immediately update the matching tracker row with `Fit`, priority, the checked date, and a concise risk/next-step summary before continuing. CV work belongs to later `match`/`tailor` steps.

## Workflow

1. Resolve the company or vacancy from the first argument; use the second argument when supplied.
2. Read the vacancy from URL, file path, or pasted text.
3. Parse vacancy:
   - level and IC/management shape
   - must-have requirements
   - nice-to-haves
   - domain
   - top responsibilities
   - location/work mode
4. Hard Gates — before scoring, check:
   a. Profile reject rules from the resolved profile.
   b. Candidate hard constraints from `candidate/candidate.md` (work authorization, location/timezone, legal).
   Emit PASS / DISQUALIFIED / UNRESOLVED with the triggering rule or constraint.
   - DISQUALIFIED → record "Disqualified by rule: \<rule\>"; proceed to score for reference but override the verdict.
   - UNRESOLVED → record "UNRESOLVED: clarify \<constraint\>"; proceed to score normally but forbid "apply now" in the recommendation.
5. Score `Fit` only using the Fit rubric in `strategy/criteria.md` and apply the profile's `## Fit Score Bands`.
   - If Hard Gate is DISQUALIFIED, override verdict to "Disqualified by rule" regardless of numeric score.
   - If Hard Gate is UNRESOLVED, keep the band verdict but change the recommendation to "clarify \<constraint\> first."
   - Set Priority from the shared Fit bands and Hard Gate state. Use referral, competition, deadline, and tailoring effort only for the recommendation route.
6. Investigate an Unknown only when it can change a Hard Gate or the apply/skip decision. Check the official vacancy or ATS page and saved company research; if still unresolved, record one clarification question.
7. Choose the application route from `strategy/application-routes.md` after Fit and Hard Gates are resolved. Treat referral/contact availability and diligence only as route inputs, not as Fit points.
8. Persist the result when a matching tracker row exists:
   - use `node scripts/tracker.js set-field --field Fit --value "<score>/100" --date <today>`
   - use `node scripts/tracker.js set-field --field Priority --value "<P1|P2|P3>" --date <today>` when the table has a Priority column
   - use `set-field` for `Notes`, `Detail`, or `Next` only when that column exists; preserve the lifecycle `Status` cell and keep Fit narrative in review metadata
   - keep the persisted summary short: hard-gate state, top risk, and next action
   Persist only an existing unique tracker row. If none exists, report `Tracker persistence: skipped — no unique tracked vacancy`.
9. If matching prep notes exist, update only the `Application Plan` block with the route, reason, prerequisite, next action, fallback, and avoid-for-now guidance. Preserve company research and user notes.
10. If CV alignment work is useful, queue `job-tracker:match propose [company-or-vacancy]` only when the selected route permits CV work.

## Output

Reply in the configured assistant language using this structure:

```md
# Vacancy Fit Review — [Company / Role]

## Vacancy Snapshot

- Level / IC vs management:
- Must-have:
- Domain / mode:

## Hard Gates

- [PASS | DISQUALIFIED: \<rule or constraint\> | UNRESOLVED: \<constraint to clarify\>]

## Fit Score

- **Fit:** /100 — how suitable this vacancy is for the candidate.

**Priority:** [P1 | P2 | P3]
**Verdict:** [Strong apply | Apply | Low ROI / skip | Disqualified by rule]

*(For an UNRESOLVED Hard Gate, recommend clarification before applying. Unknown and Not checked remain separate from the Fit calculation.)*

## Fit Evidence

| Area | Evidence | Status | Fit impact | Rationale |
|---|---|---|---:|---|

## Clarifications

- List only questions that can change a Hard Gate or the apply/skip decision.

## Recommendation

- [apply now | run Match first | get referral first | clarify \<constraint\> first | research first | defer | skip]

## Application Route

- **Route:** [Referral first | Contact first | Email first | Direct ATS | Clarify first | Verify first | Defer]
- **Why:** ...
- **Prerequisite:** ...
- **Next action:** ...
- **Fallback:** ...
- **Avoid for now:** ...

## Risks

- ...

## Tracker Persistence

- Matching tracker row: [company / role / URL]
- Fit written: [yes / skipped — reason]
- Priority written: [yes / skipped — reason]
- Checked date written: [yes / skipped — reason]
- Compact risk / next step written: [yes / skipped — reason]

## Next Internal Step

- `job-tracker:match propose [company-or-vacancy]` when the role passes the Fit decision and CV alignment is worthwhile.

Active profile: <slug>

Next actions:

- context-specific `job-tracker:action` next actions from `config/next-actions.md`
```
