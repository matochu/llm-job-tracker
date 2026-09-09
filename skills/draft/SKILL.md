---
name: job-tracker:draft
description: "Prepares recruiter, engineering-manager, founder, or referral manual message drafts in company prep notes, and prepares application form answers in the vacancy application form file. The user reviews and sends them manually outside the skill."
argument-hint: "<company-slug-or-name> [contact-name-or-role]"
---

Prepare manual message drafts and application form answers. This skill never sends messages, connection requests, emails, LinkedIn messages, or applications, and never enters a value into a live form. The user is the only one who writes/sends messages; prepared form answers exist as a local document for the user to review before `job-tracker:apply` is run.

## Load Config

Before starting, read:

1. `candidate/candidate.md`
2. `candidate/application-answers.md` (if present)
3. `config/settings.md`
4. `config/profile-resolution.md`, then the profile it resolves to
5. `config/language.md`
6. `config/paths.md`
7. `style/outreach-style.md`
8. `config/next-actions.md`
9. `strategy/application-routes.md`

## Profile Resolution

Follow `config/profile-resolution.md`.

## Workflow

1. Resolve the company slug/name.
2. Read `data/companies/[slug]/prep-notes.md`.
3. Identify the target role, strongest contacts, existing `Application Plan`, mutual connections, application strategy, and resolved profile positioning angle. Follow the selected route; do not invent a stronger relationship or bypass its prerequisite. Where available, reuse standing phrasing from `candidate/application-answers.md` (filtered by resolved profile: `Profile == resolved` or `all`, specific wins) for elements like short bio or positioning statement. Company-specific content ("why this company", role-specific framing) is always generated fresh.
3a. Check `prep-notes.md`, `candidate/` files, and the current conversation for a confirmed personal-motivation fact (real product use, specific known company detail, genuine stated interest). Use it as the message opener only when confirmed this way. If none is found, skip the motivation opener and open from the ask instead — do not invent one.
4. For every variant, record a short non-message `Opener basis` note: the confirmed fact and source, or `none — opened from the ask`. This is an audit aid, not text to send.
5. Route the ask by relationship strength: recruiter and cold hiring-manager/VP messages ask only for process direction; employee contacts ask for team context first; a confirmed warm referrer may receive one soft direct referral ask. Use a VP only when they are tied to the role/team or are a warm contact.
6. Select only a contact with a verified direct LinkedIn profile for a new LinkedIn draft. If no such contact exists, do not create a recipient-specific draft; state that no verified LinkedIn contact is available.
7. Draft message variants for relevant recipient types:
   - recruiter / talent acquisition
   - engineering manager / tech lead
   - employee referral / 2nd-degree contact
   - founder / leadership, when appropriate
8. Use the configured document language and outreach tone.
9. Add or update the configured manual-message-drafts section in prep notes. Prefer `### Manual Message Drafts` for new files; preserve an existing localized heading if the file already uses one.
9a. Prepare application form answers for every `data/companies/[slug]/application-form-*.md` file that has unfilled fields. This is the same kind of work as a message draft: text prepared locally for the user to review, never entered into a form and never submitted.
   - Fill `Value` and `Source` for each field, and set `Prepared` in `## Form Snapshot` to the current date.
   - `candidate` — the fact comes from `candidate/candidate.md` (name, contacts, links, location).
   - `answers-bank` — the answer comes from `candidate/application-answers.md`, filtered by the resolved profile (`Profile == resolved` or `all`; a profile-specific row wins). Match on `Field key` where present, on the field label otherwise.
   - `generated` — company- or role-specific content such as "why this company" or role-specific framing, written fresh from prep notes and the vacancy, consistent with `candidate/candidate.md`.
   - `upload` — a file from `data/companies/[slug]/`; record it in `## Uploads`. If the expected CV or PDF does not exist yet, say so instead of naming a file that is not there.
   - `skip` — optional EEO / voluntary self-identification fields, with `Decline to self-identify` as the value where the form offers it.
   - `NEEDS INPUT` — anything that cannot be derived without the user, including unresolved salary, visa, relocation, or availability specifics. Restate each one as an exact question under `## Needs User Input`.
   - Never invent experience, metrics, dates, authorization status, or availability to avoid a `NEEDS INPUT`. An unanswered field is the correct outcome when the fact does not exist in candidate files.
   - Preserve any value the user already edited by hand; refresh only empty fields unless the user asks for a rewrite.
   - Skip silently when the company has no application form file — that is `job-tracker:company`'s step, not this one.
10. Treat the prep-notes update as the primary deliverable. Do not only print messages in chat when a prep-notes file exists.
11. Do not send messages, click send buttons, submit applications, or create connection requests.
12. Do not mark outreach as sent unless the user explicitly says they sent it outside the tool and asks to update status.

## Enforcement

This skill is the required path for producing or updating `### Manual Message Drafts`, and for filling `Value` / `Source` in `data/companies/[slug]/application-form-*.md`.

Do not bypass `job-tracker:draft` by writing manual message drafts directly from `job-tracker:company`, `job-tracker:run`, or general context. Having contacts or draft text already in context is not a valid reason to skip this skill.

Manual message drafts are prep material only. They must never be represented as sent, submitted, applied, connected, or contacted by the agent.

If this skill is called by `job-tracker:run`, its output is an internal draft-preparation result for the orchestrator. Follow-up CV, fit, PDF, verification, or tracker work must be added to the `job-tracker:run` internal action queue when inputs are available, not treated as user-facing stop points. Report `Run progress` and the exact `Next internal step:` instead of ending with only the draft summary.

Example inside `job-tracker:run`:

```md
Run progress:
- `/job-tracker:draft ExampleCo` done; manual message drafts prepared, not sent.

Next internal step: `/job-tracker:tailor ExampleCo`

Active profile: ai
```

## Output

Reply in the configured assistant language and include:

- prep-notes path and manual-message-drafts section updated
- application form files prepared, with filled-field and `NEEDS INPUT` counts per vacancy
- the exact questions from `## Needs User Input`, so the user can answer them without opening the file
- best first contact
- missing info the user may need before manually writing/sending
- manual user actions, when relevant, without shortcut letters
- when called by `job-tracker:run` and runnable internal work remains, `Run progress` plus `Next internal step` instead of a user-facing stop
- footer with `Active profile: <slug>` and context-specific `job-tracker:action` next actions using `config/next-actions.md`
