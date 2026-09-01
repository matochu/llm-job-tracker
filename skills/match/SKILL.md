---
name: job-tracker:match
description: 'Proposes, applies, promotes, and checks signal-first CV improvements for a target vacancy without inventing experience.'
argument-hint: '<propose|apply|promote|check> <company-or-match> [vacancy-url-or-path]'
---

# Match Optimizer

Use this skill when a CV needs stronger evidence of the vacancy's core requirements, but the goal is to show the main fit rather than mirror every sentence of the vacancy.

Evaluate how well the current CV proves the vacancy requirements. Save the requirement-to-evidence review in `match.md` and use approved proposals for CV changes. Read the existing tracker Fit as context.

## Truth boundary

- Never add technology, responsibility, metric, employer, project, domain, or outcome to past employment unless candidate files or the user confirm it.
- Never reject a vacancy automatically because an exact keyword or nice-to-have is missing.
- Evidence statuses: Direct, Reframed, Transferable, Learning / POC, Needs confirmation, Absent, Contradicted.
- Direct is sourced evidence. Reframed changes wording without changing facts. Transferable stays labelled. Learning / POC is confirmed non-employment evidence and must be labelled.
- Absent or Contradicted evidence is never presented as prior experience. If asked to fabricate, decline only that representation and immediately offer safe alternatives: transferable framing, a learning/POC plan, a personal-project route, and a truthful interview answer.

## Gap closure protocol

When a Core or Supporting requirement is `Absent`, `Contradicted`, or high-risk `Needs confirmation`, do not stop at a refusal:

1. Keep the CV decision explicit: `Omit`, `Confirm`, or `Learning / POC`. Never add it to past employment from a plan alone.
2. Propose a gap-closure option through `job-tracker:gap plan <company-or-vacancy-or-topic>` with a concrete learning target, small proof-of-work, evidence checklist, and interview framing.
3. If the candidate already has adjacent evidence, provide a labelled `Transferable` answer alongside the gap plan.
4. Mark the item as CV-eligible only after the evidence exists and the candidate confirms the wording. A completed non-employment item may be a `Personal Project`; it never becomes employment evidence automatically.

## Load config

Read the standard candidate, profile, language, path, criteria Match section, style, story, answer-bank, and next-action files. When present, also read candidate/evidence/claims.md, candidate/evidence/backlog.md, company prep notes, company resume, and the matching tracker row. Use the tracker row's Fit and priority as read-only context while producing the Match review. Treat clear user statements and answers in the current conversation as candidate evidence, but persist them only through the confirmation gates below.

## Signal-first requirement policy

Classify every vacancy requirement before deciding whether it belongs in the CV:

- Core: central responsibility, key architecture, primary stack, seniority signal, or real differentiator. Surface with Highlight.
- Supporting: useful adjacent capability that strengthens the core fit. Surface with Highlight or Compress.
- Baseline: ordinary engineering expectation such as basic auth flows, Git, debugging, REST, testing, or Agile. Usually Compress or Omit.
- Noise: generic wording, repeated synonyms, or low-signal boilerplate. Omit.

Surface decisions are Highlight, Compress, Omit, or Confirm. Use a small set of strong bullets that covers the core responsibilities and differentiators.

Baseline details such as sign-in or sign-up usually belong in compressed wording or Skills; surface them as employment bullets when authentication, identity, SSO, permissions, or security is central to the role. Include an exact ATS term once in Skills when it is genuinely relevant.

Rank requirements by responsibility centrality, seniority/scope, repetition, differentiating value, hard-gate relevance, and evidence strength. Optimize for core-fit coverage, not raw keyword count.

## propose

Propose mode writes the Match review only. CV changes happen later through the approved `apply` and `tailor` workflow.

1. Resolve the company and vacancy source.
2. Extract core responsibilities, must-haves, nice-to-haves, domain, screening questions, and repeated terms. Use the existing tracker Fit as context while this mode focuses on CV evidence.
3. Deduplicate related requirements and build a matrix with Requirement, Type, Signal tier, Evidence status, Claim IDs, Sources, Surface decision, Safe wording, and Interview risk.
4. Propose the smallest high-value edits to summary, skill order, selected bullets, projects, and story alignment. Prefer existing factual bullets; use vacancy wording only when it improves a real core-fit signal.
5. Mark each proposal safe, confirm, learning, or do not add. A gap is not an automatic reject unless a configured hard gate applies.
6. For each material gap, include a compact Gap Closure Option: transferable framing, `job-tracker:gap plan`, safe proof-of-work, evidence required, and a truthful interview answer.
7. Add a Promotion candidates section for factual claims that may be reusable beyond this company. Mark each candidate Global, Profile-specific, Company-specific, or Do Not promote.
8. Add a Candidate source update candidates section when the plan or user answers reveal a confirmed fact that is missing from a canonical candidate file. Keep these updates as candidates until the owning confirmation workflow applies them.
9. Write `data/companies/[slug]/match.md` and preserve existing notes. Keep the Fit reference linked to the tracker row rather than duplicating it in this file.

## apply

Use after explicit approval of the plan or proposal IDs in the current conversation. Apply safe and user-confirmed proposals, respecting Omit and Compress decisions; keep learning, Absent, Contradicted, and do-not-add evidence labelled and out of employment claims. Update the company resume through `job-tracker:tailor`, then run `job-tracker:match check`. Use the preceding tracker Fit result for vacancy priority. Queue `job-tracker:pdf` only after the Match check passes and the Fit decision allows application work.

## promote

Use only after explicit user confirmation of the selected Promotion candidates in the current conversation.

1. Read the latest company match.md and list the selected claim IDs.
2. Promote only confirmed factual claims with a source, context, status, allowed wording, forbidden wording, scope, source plan, and last-confirmed date.
3. Before writing, scan the current conversation, confirmation answers, plan, prep notes, and existing candidate files for newly confirmed, non-company-specific facts that should also live in a canonical candidate file. Do not treat a vacancy phrase, agent inference, or unconfirmed answer as a fact.
4. Present a separate Candidate source update review with stable Update IDs. For each item include target file and section, normalized fact, evidence/source, scope, and why it matters. Use these targets:
   - candidate/candidate.md: identity, real skills, strengths, constraints, or other stable profile facts.
   - candidate/stories.md: reusable factual STAR story; hand off to job-tracker:stories when a story entry is needed.
   - strategy/search-profiles/<profile>.md: confirmed profile-specific positioning, fit signals, or search emphasis; use the profile workflow when profile configuration must change.
   - candidate/evidence/backlog.md: learning, POC, or proof-of-work items; never present these as employment evidence.
   - candidate/application-answers.md: only a user-confirmed reusable answer; do not append application history unless a confirmed application supplies it.
5. Ask which Update IDs the user wants added. Apply candidate-source changes after explicit confirmation; until then, keep each item as a proposal or Needs confirmation.
6. Apply approved updates through the owning skill when one exists, or as a narrow, source-linked edit when no dedicated skill owns the file. Then write promoted claims with Source file + section pointing to the canonical update.
7. Write them to candidate/evidence/claims.md. Create that file from templates/evidence-claims-template.md only when the user explicitly requested promotion.
8. Do not promote vacancy-specific wording, unsupported exact technologies, learning targets, speculative metrics, or claims marked Company-specific unless the user explicitly keeps them company-scoped.
9. Mark both promotion and candidate-source update statuses in the plan and leave links to each promoted Claim ID and applied Update ID. Future plans must load the evidence vault and may reuse confirmed claims without repeating the same question.

## check

The check mode is read-only: inspect ATS extraction risk, headings, one-column reading order, ordinary text, body-text contacts, readable dates, PDF text layer, style, signal-first coverage, exact and related matches, and unsupported claims.

Return PASS, WARN, or BLOCK with exact file and section references. Missing nice-to-haves and omitted baseline details are WARN or preparation work. Hard Gate status comes from the Fit result; this check reports Match status.

## Output

Reply in the configured language; proposed CV wording is English. Include mode, target, Match recommendation, tracker Fit reference if available, core-fit coverage, Signal Strategy, evidence coverage, plan or check path, safe improvements, Gap Closure Options, Promotion candidates, questions, risks, backlog, Active profile, and next actions from config/next-actions.md using job-tracker:action commands.

When called from job-tracker:run, report internal progress and the next internal step. Keep `propose`, `apply`, and `promote` as explicit modes.
