---
name: job-tracker:company
description: "Researches one target company for the configured job-search profile: active jobs, ATS, tech stack, referral contacts, outreach strategy, and prep notes."
argument-hint: "<company-name-or-slug>"
---

Research one target company for the configured candidate.

## Load Config

Before starting, read:

1. `candidate/candidate.md`
2. `config/settings.md`
3. `config/profile-resolution.md`, then the profile it resolves to
4. `config/language.md`
5. `config/paths.md`
6. `strategy/criteria.md`
7. `config/tracker-schema.md`
8. `style/outreach-style.md`
9. `config/next-actions.md`
10. `config/source-registry.md`
11. `config/browser-patterns.md`
12. `strategy/application-routes.md`

## Profile Resolution

Follow `config/profile-resolution.md`.

## Workflow

1. Resolve the company name and slug.
2. Find the company careers page and ATS.
3. Verify active roles against the resolved profile's fit, reject, work-mode, and priority rules.
4. Search for referral contacts using a local-first approach:
   a. **Local network check first:** read and normalize all network sources from `data/network/` and any legacy `docs/*referrals*.md` / `docs/*network*.md` (see `strategy/sources.md` — Network Sources). Match contacts against the target company (case-insensitive, suffix-tolerant). Collect any matches as **candidates** for the People/Referrals section, noting their source file. Skip silently if no network sources exist.
   b. **Browser-required contact scan:** use `config/source-registry.md` `## Browser-Required Sources` and each source's `Required access` policy. For LinkedIn contact research, open LinkedIn through the configured browser MCP access path to supplement local contacts, verify current roles, and find mutual connections. If authentication is required, open the source in browser MCP and wait for the user to log in manually. Do not use API calls, WebFetch, curl, Chrome DevTools-only checks, or plain web search as a fallback for browser-required contacts.
      - Do not rely only on the company page's "People you may know" / "People also viewed" widget for 1st-degree contacts. That widget structurally excludes people you are already connected to — it only surfaces 2nd/3rd-degree suggestions, no matter how many times it's reloaded.
      - Run a separate LinkedIn People Search filtered to `Connections: 1st` with the company name in keywords/current-company filter. This is the only reliable way to surface existing 1st-degree connections at the target company.
      - For every LinkedIn contact considered for priority or a draft, open the person's direct profile before recording them. Verify identity, current company, current role, and any visible location, degree, and mutuals. Save a normalized direct URL as `https://www.linkedin.com/in/.../`.
      - Never put a search-result URL, company/People page, post URL, `/pub/dir/` URL, or guessed profile URL in the `LinkedIn` column. If the direct profile cannot be verified, do not record that person as a contact; it cannot be a primary referral contact or draft recipient.
   c. Record only verified contacts, with Name, Current role, Company, Location, direct LinkedIn profile, Degree / mutuals, Source + verified date, and Priority. Unknown visible fields may be `—`.
   d. Prioritize verified contacts with mutual connections and people matching the configured referral strategy. Do not send connection requests during research.
   e. Write/update `## People / Referrals` during step 7 (prep notes update) — not before research is complete. Mark locally-sourced contacts in `Source + verified` (e.g. `local: connections.csv — 2026-08-08`).
5. Build company summary:
   - product, industry, scale, stage/funding, business model, HQ/remote policy
   - Glassdoor or reputation signal if available
6. Extract tech stack from job descriptions, company docs, engineer profiles, or public sources.
7. Create or update `data/companies/[slug]/prep-notes.md`.
   - Read `strategy/application-routes.md` and add or refresh a short `## Application Plan` for each target role.
   - Keep the plan role-specific and include the official role link, route, reason, prerequisite, one next action, fallback, and any premature action to avoid.
   - If Fit or a hard-gate decision is not available yet, use `Route: pending Fit` and make `job-tracker:fit` the next action instead of guessing.
7a. Scout the application form for each target role whose `Apply endpoint` was resolved, and record its structure in `data/companies/[slug]/application-form.md` using `templates/application-form-template.md`.
   - One file per vacancy, named plainly `application-form.md` while the company has only this one form file. Do not add a role suffix to disambiguate a file from nothing — how many roles the company has in the tracker does not matter.
   - Only when a **second** form file is actually being scouted for the same company, name each file `application-form-[role-slug].md`, deriving `[role-slug]` from the role title (lowercase, hyphenated, punctuation and location suffixes dropped). At that moment, rename the existing bare `application-form.md` to its own role suffix and update every reference to it.
   - Open the `Apply endpoint` with browser MCP and follow `config/browser-patterns.md`. If the form needs login, open it and wait for the user to authenticate manually; do not create an account.
   - Record every visible field: personal/contact, resume/CV upload, cover letter, work authorization and visa questions, salary expectations, custom screening questions, EEO / voluntary disclosure, and required checkboxes or acknowledgements.
   - Leave `Value` and `Source` empty. This step captures structure only; `job-tracker:draft` prepares the answers.
   - Fill the `## Form Snapshot` header, including the scout date and resolved profile, and note anything unreadable in `## Notes`.
   - Never type into a field, upload a file, advance a wizard step, or click submit/apply. Reading the form is the whole scope.
   - Skip this step, with a one-line reason in the output, when the route is `Defer`, when no `Apply endpoint` is resolved yet, or when the form cannot be reached without an account.
   - If the file already exists, refresh the `## Fields` table and snapshot date but preserve any `Value`, `Source`, and `## Needs User Input` content already prepared, unless the live form no longer has that field.
8. Update tracker if the company should move from Raw Pipeline to active pipeline, monitoring, or archive.
9. If useful recruiter, engineering, founder, or referral contacts were found, run `job-tracker:draft [company]` after prep notes are saved so manual message drafts are prepared in the same prep-notes file.
   - `job-tracker:draft` must only prepare drafts and update `### Manual Message Drafts`.
   - Do not send messages, connection requests, emails, LinkedIn messages, or applications.
   - If the current tool cannot run another skill in the same turn, make `job-tracker:draft [company]` the first recommended next action.
10. Before finishing, confirm every recorded contact has a direct profile URL verified during this run. Do not create or retain a draft naming an unverified person.

If this skill is called by `job-tracker:run`, its output is an internal company-prep result for the orchestrator. Do not use a user-facing `Next actions` footer for runnable `job-tracker:run` work. Report `Run progress` and the exact `Next internal step:` instead, such as `job-tracker:draft [company]`, `job-tracker:tailor [company]`, or a tracker update.

## Enforcement

This skill is the required path for producing company research and prep-note research sections. Do not bypass it by writing `data/companies/*/prep-notes.md` research sections directly from context.

Having company, role, ATS, or contact data already in context is not a valid reason to skip `job-tracker:company`.

When useful contacts exist, the `job-tracker:draft [company]` step is mandatory after prep notes are saved. If another skill cannot run in the same turn, do not write manual message drafts yourself; make `job-tracker:draft [company]` the first next action.

## Prep Notes Template

Use this structure unless an existing file already has a compatible format:

```md
# Prep Notes — [Company]

## Company Summary

- **What they do:** ...
- **Industry:** ...
- **Scale:** ...
- **Stage:** ...
- **Glassdoor / reputation:** ...
- **Business model:** ...
- **HQ / Remote:** ...

## Tech Stack

### Frontend

- **Core:** ...

### Backend / Infra

- ...

## Vacancy Snapshot

- **Careers page:** ...
- **Job board:** ...
- **Verified:** YYYY-MM-DD
- **Priority:** ...

### Active Jobs

| Role | Location | Link | Notes |
|---|---|---|---|

## People / Referrals

| Name | Current role | Company | Location | LinkedIn | Degree / mutuals | Source + verified | Priority |
|---|---|---|---|---|---|---|---|

## Outreach Strategy

1. ...

- Outreach status: **not started**

## Questions To Clarify

- ...
```

## Output

Reply in the configured assistant language and include:

- company and ATS
- relevant active roles
- best contacts
- tracker/prep-notes changes
- application form files scouted, with field count per vacancy, or the reason each was skipped
- whether manual message drafts were prepared via `job-tracker:draft`
- footer with `Active profile: <slug>` and context-specific `job-tracker:action` next actions using `config/next-actions.md`
