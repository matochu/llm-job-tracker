# Contextual Next Actions

Use this file to build compact, context-dependent action menus at the end of job-search workflow replies.

## Core Rule

Next actions are generated for the current result. They are not a static global menu.

The "wait for user choice" rule applies to normal user-facing skill outputs. It does not apply to internal child-skill steps inside `job-tracker:run`. During `job-tracker:run`, child-skill next actions are advisory for the orchestrator; `job-tracker:run` should continue until the run plan is complete or a hard blocker appears.

For `job-tracker:run`, `Next actions` must not include work that `job-tracker:run` can still perform internally. If the action is in the `job-tracker:run` workflow and required inputs are available, it belongs to `Next internal step` or the internal action queue, not `Next actions`.

If `job-tracker:run` pauses while unfinished and the latest Session Report says `Can continue automatically: yes`, show exactly one user-facing next action:

```md
Active profile: ai

Next actions (reply with a letter, e.g. `n`):
`n`. Continue Run (Recommended) — resume `/job-tracker:run` from the latest Session Report and execute the next internal step
```

Do not list child skills such as `job-tracker:company`, `job-tracker:draft`, `job-tracker:tailor`, `job-tracker:fit`, `job-tracker:match`, `job-tracker:stories`, or `job-tracker:pdf` in that resumable pause footer. The user chose the run plan; the child step belongs in `Run plan`, `Resume point`, or `Next internal step`.

Reviewer outputs inside `job-tracker:run` should make continuation explicit without using user-facing `Next actions`:

```md
Verdict: pass
Continue: yes
Next internal step: `/job-tracker:company ExampleCo`
Active profile: ai
```

`Next actions` are agent actions only: preparation, analysis, verification, drafting, generation, PDF export, tracker updates, or another `job-tracker:*` workflow the user can ask the agent to run.

Manual work the user must do outside the agent belongs in a separate `Manual user actions` section. Manual user actions include writing/sending LinkedIn messages or emails, clicking send/connect buttons, replying to recruiters, or manually checking private UI state.

Exception: `job-tracker:apply` may submit an ATS/job application only after explicit user confirmation in the same run. Until that confirmation exists, application submission remains a manual user action.

Do not assign shortcut letters to `Manual user actions`. They are reminders/checklist items, not commands.

## Presenting Next Actions

When a skill run ends and hands control back to the user (i.e. not an internal `job-tracker:run` child-skill step, see `## Core Rule` above), present the `Next actions` list as follows:

- Print `Active profile: <slug>` and any `Manual user actions` section as plain text first — those are not selectable and must not become `AskUserQuestion` options.
- Always print the same footer as plain Markdown too: a `Next actions (reply with a letter, e.g. \`r\`, or combine several e.g. \`r+d\`):` header, followed by one line per action with the shortcut letter as its own code span, a period, then the label and command — for example `` `r`. Company Research — `/job-tracker:company Acme` `` (no brackets, no leading dash — see `## Footer Format`). The backticks make the exact reply token stand out visually in any Markdown renderer. Letters come from `## Shortcut Generation`. This is the baseline output every runtime (Claude Code, Codex, or any other host) can render and that a user can reply to by typing a letter or free text — see `## Action Handling`.
- If the `AskUserQuestion` tool is available in the current session, also call it in the same turn: one question (`header` such as `"Next actions"`), listing the same actions as options in the same priority order. Each option `label` is the short action name (e.g. `"Company Research"`); `description` is the underlying `job-tracker:action` command and what it changes. Put the `Recommended` action first and note it in the option's `description`.
- If `AskUserQuestion` is not available (not listed among the current session's tools) or the call fails for any reason, rely on the plain-text footer alone — do not fail the skill run or retry the tool call.
- Do not call `AskUserQuestion` when `Next actions: No immediate next action` — there is nothing to choose.
- Internal child-skill next actions inside `job-tracker:run` stay plain text only; they are advisory for the orchestrator, not a user decision point, and must never trigger `AskUserQuestion`.

## Action Handling

A user reply can arrive as an `AskUserQuestion` selection, a typed shortcut letter, or free text naming the action. In every case, map it to the action shown in the most recently printed `Next actions`.

- **Freshness**: a shortcut/action is valid only for the reply that immediately follows it. If anything else was printed after that footer (a new footer, a new skill's output), the old shortcut is stale — do not search backward through earlier footers to reinterpret it. Treat a reply that no longer matches any current footer as a new request instead.
- **Source of truth under ambiguity**: if the conversation contains a recent `AskUserQuestion` tool result, prefer it over prose footers as the record of what was offered and chosen — a structured tool result survives context handling more reliably than plain Markdown text.
- **Confirm before acting on free text**: when the action is recognized from typed/free text rather than a direct `AskUserQuestion` selection, state the matched action in one short line before running it (e.g. "Розумію: r. Company Research для Acme — запускаю"), so the user can correct a misread before anything runs or mutates state.
- **Ambiguous or no match**: when the reply doesn't clearly match any action in the current footer and isn't obviously a new unrelated request, don't guess — re-show the same short list of options and ask which one, rather than picking silently.
- **Multiple shortcuts in one reply**: treat `c+f`, `c f`, `c, f`, or `cf` as "run both actions", in the order the letters appear (matching the footer's own top-to-bottom order if the reply order is ambiguous), not as an unmatched/ambiguous reply.

## Selection Rules

- Always include the active profile before the action list, using `Active profile: <slug>`.
- Show 2-4 actions, ordered by practical priority. `AskUserQuestion` accepts at most 4 options per question, so this list must never exceed 4.
- Generate shortcuts dynamically for the actions shown.
- Use letters close to the action meaning, preferring the first distinct meaningful letter.
- Avoid duplicate shortcuts within the same footer. If two actions want the same letter, choose the next recognizable letter.
- Do not include actions that are already done or irrelevant.
- If an action would run another job-search workflow, use the `job-tracker:action` command form.
- Every workflow action in `Next actions` must include an explicit `job-tracker:*` command.
- Do not include manual LinkedIn/email/application/user-side work in `Next actions`.
- Do not show legacy raw skill commands such as `find-jobs`, `company-research`, `tailor-cv`, or `write-outreach` in user-facing next actions.
- If an action mutates tracker/prep-notes, say what will change.
- Do not run the next action until the user chooses it.
- If the next action is obvious, mark it as `Recommended`.
- If no action is useful, output `Next actions: No immediate next action`.
- When several companies need the same `job-tracker:action`, group them into one action instead of listing repeated single-company actions. Example: `` `c`. CV ExampleCo, ExampleCo, ExampleCo — run job-tracker:tailor for each listed company ``.
- List items use a code-span letter, a period, then the label and command (e.g. `` `c`. CV — command ``) — no brackets, no leading dash, see `## Footer Format`. The reply-format hint lives in the `Next actions (...)` header line itself, not as a separate trailing line.

## Shortcut Hints

These are preferred hints, not a fixed menu. The agent may create other shortcuts when context makes them clearer.

| Preferred key | Action | Meaning |
|---|---|---|
| `n` | run / continue run | Run `job-tracker:run [profile?] [target]`, or resume the latest unfinished `job-tracker:run` when the run is paused-resumable |
| `s` | search | Run `job-tracker:find` |
| `i` | import | Run `job-tracker:import <url>` |
| `h` | health | Run `job-tracker:health` |
| `v` | verify | Run `job-tracker:verify` |
| `u` | profile | Run `job-tracker:profile status` or `job-tracker:profile use [slug]` |
| `r` | company | Run `job-tracker:company [company]` |
| `d` | draft | Prepare and save manual message drafts with `job-tracker:draft [company]` |
| `c` | tailor | Run `job-tracker:tailor [company]` |
| `e` | match | Propose, apply, or check evidence-based CV improvements with `job-tracker:match` |
| `g` | gap | Build or update a learning/POC plan with `job-tracker:gap` |
| `p` | pdf | Run `job-tracker:pdf [resume.md]` |
| `f` | fit | Run `job-tracker:fit [company-or-vacancy]` and persist Fit |
| `y` | stories | Run `job-tracker:stories [company-or-topic]` |
| `a` | apply | Run `job-tracker:apply [company-or-url]` |
| `l` | checklist | Prepare a manual application checklist |
| `m` | message | Prepare or refine a manual message draft |
| `t` | update | Update tracker/prep-notes status |
| `o` | defer | Move to monitoring / defer |
| `x` | archive | Archive / mark closed / skip |
| `q` | questions | List questions to clarify before action |

## Shortcut Generation

When building the footer:

1. List the concrete actions first.
2. Pick one lowercase shortcut per action.
3. Prefer meaningful letters:
   - `r` for research
   - `d` for draft/message drafting
   - `y` for stories
   - `c` for CV
   - `p` for PDF
   - `f` for fit review
   - `a` for application form prep/apply
   - `l` for checklist
   - `v` for verify
   - `o` for defer
   - `x` for archive/skip
   - `q` for questions
4. Resolve conflicts locally. Example: if both `CV` and `Clarify` appear, use `` `c`. CV `` and `` `q`. Questions `` or `` `l`. Clarify ``.
5. Never reserve a shortcut for an action that is not shown.

## Footer Format

```md
Manual user actions:
- Acme — use the saved draft in `data/companies/acme/prep-notes.md` and write the recruiter manually.

Active profile: frontend

Next actions (reply with a letter, e.g. `r`, or combine several e.g. `r+d`):
`r`. Company Research (Recommended) — `/job-tracker:company Acme`
`d`. Draft Messages — prepare and save drafts with `/job-tracker:draft Acme`
`o`. Defer — move Acme to Monitoring
```

## Per-Skill Menus

### job-tracker:import

Use when a lead was added (decision: added):

- Research the company immediately with `job-tracker:company [company]` (Recommended).
- Review fit against the vacancy with `job-tracker:fit`.
- Import another URL with `job-tracker:import <url>`.

Use when the lead was rejected, dead, or duplicate:

- Import a different URL.
- Search broadly with `job-tracker:find`.
- Return to pipeline overview with `job-tracker:status`.

Use when blocked (login required):

- Log in to the required site, then re-run `job-tracker:import <url>`.

### job-tracker:find

Use when new leads were found:

- Continue the full preparation path with `job-tracker:run`.
- Research strongest Raw Pipeline companies without prep notes.
- Verify when sources were partial/skipped or leads are uncertain.
- Search only for a narrowed follow-up query.
- Defer weak leads that should move to monitoring instead of research.

If no new leads were found:

- Search with different filters.
- Verify current pipeline.
- Ask questions to adjust criteria/sources.

### job-tracker:verify

Use:

- Archive closed/dead roles not yet moved.
- Defer active but weak-fit roles.
- Research active roles without prep notes.
- Prepare manual message drafts for active roles with contacts.
- Tailor CV for active roles that are ready but lack tailored CV.

### job-tracker:company

Use:

- Prepare manual message drafts when useful contacts exist but `### Manual Message Drafts` is missing.
- Tailor CV when the role is active and fit is P1/P2.
- Defer when role/company is weak or no role exists.
- Archive when role is closed or excluded.
- Ask questions when key info is missing.

### job-tracker:draft

Use:

- Refine message variant or tone.
- Save/update manual message drafts in prep notes.
- Tailor CV if a tailored CV should be prepared before manual outreach.
- Export PDF if a PDF should be prepared before manual outreach.
- Prepare application checklist if direct application is the next step.
- Prepare ATS application with `job-tracker:apply` when the CV/PDF are ready and the user wants browser-assisted form filling.

Do not offer to send messages. `job-tracker:draft` prepares and saves manual message drafts in prep notes; the user writes/sends manually outside the skill. Do not mark outreach as sent unless the user explicitly says they sent it outside the tool and asks to update status.

If manual drafts are already prepared, list the user's send/write step under `Manual user actions`, not `Next actions`.

### job-tracker:tailor

Use:

- Create or update the company-specific CV from the vacancy, profile, prep notes, and approved match changes.
- Run `job-tracker:match check` after tailoring. `job-tracker:fit` should already have recorded the vacancy Fit before CV work; run it first when no Fit result exists.
- Export PDF when the tailored CV passes the checks.

### job-tracker:match

Use:

- `propose` to rank vacancy requirements by Core, Supporting, Baseline, or Noise and write a signal-first match review.
- `apply` to apply only approved match changes.
- `promote` to review explicitly confirmed reusable claims and propose related candidate-source updates before writing global evidence.
- `check` to audit ATS extraction, signal coverage, and unsupported claims.

Do not mirror every vacancy sentence in the CV. Baseline details are usually compressed or omitted unless central to the role.

When a material requirement is absent, offer `job-tracker:gap plan` as a concrete learning, proof-of-work, and interview-preparation path. Do not stop at a generic fabrication refusal.

### job-tracker:gap

Use:

- `plan` to turn a vacancy or topic gap into a backlog item with a safe proof-of-work, evidence checklist, CV eligibility, and truthful interview framing.
- `update` to record candidate-confirmed progress or evidence without upgrading it to employment experience.
- `verify` to review whether the artifact supports the proposed personal-project wording.
- `promote` only after explicit candidate confirmation of the completed artifact and wording; promote it as a personal project or reusable evidence, never as past employment.

### job-tracker:fit

Use:

- Record the numeric Fit and priority in the matching tracker row.
- Run `job-tracker:match propose` when the vacancy Fit justifies CV alignment work.
- Prepare manual message drafts if referral/contact path should happen before applying.
- Ask questions for unresolved vacancy risks.

### job-tracker:pdf

Use:

- Prepare application checklist if PDF is ready.
- Prepare ATS application with `job-tracker:apply` if the user wants the form scouted or filled.
- Prepare a manual message draft that references the PDF.
- Review fit if the CV has not been reviewed against the vacancy.
- Update tracker/prep notes to mark CV/PDF ready.

### job-tracker:status

Use:

- Run a full pass with `job-tracker:run` when there are fresh leads or ready active roles.
- Research Raw Pipeline companies without prep notes.
- Prepare manual message drafts for active roles with contacts but no draft section.
- Tailor CV for active roles without tailored CV.
- Export PDF for tailored CVs without final PDF.
- Group repeated same-type follow-ups into one action when several active roles need the same `job-tracker:action`.
- Prepare application checklist for roles with CV/PDF ready and no application.
- Prepare ATS applications with `job-tracker:apply` for roles that have CV/PDF ready and a direct application path.
- Map interview stories for roles that are interview-ready or have specific story gaps.
- Verify stale roles or unclear status.
- Run `job-tracker:health` when tracker/files look inconsistent or there are suspected orphan artifacts.
- Defer weak-fit active roles.
- Archive closed/dead roles.
- Review profile settings with `job-tracker:profile status` if active profile or tracker profiles look inconsistent.

### job-tracker:profile

Use:

- Validate profile settings after changing profiles.
- Switch active profile when the user asks to change search strategy.
- Add a new profile when a distinct search strategy is needed.
- Remove a profile only when it is not active and not used in `data/tracker.md`.
- Run `job-tracker:status` after switching active profile.

### job-tracker:health

Use:

- Fix tracker/profile/company artifact issues that were reported.
- Run `job-tracker:status` after fixes to return to pipeline prioritization.
- Run `job-tracker:setup` if health issues are caused by missing base configuration.
- Run `job-tracker:verify` when health issues involve stale or unclear vacancy status.

### job-tracker:apply

Use:

- Run `job-tracker:fit` first if the role has not been reviewed.
- Run `job-tracker:pdf` first if the final PDF is missing.
- Update tracker/prep notes after successful submission or saved draft state.
- Return to `job-tracker:status` after application prep/submission.

Do not suggest sending LinkedIn messages, emails, or connection requests through `job-tracker:apply`.

### job-tracker:run

Use:

- For `paused-resumable`, show only `` `n`. Continue Run (Recommended) ``.
- Include the compact run plan and resume point before the `` `n`. `` action, so the user sees where the run stopped.
- Clarify unresolved decisions listed in the run summary only when the run is `blocked` or `done`.
- Continue with the highest-priority blocked or skipped company after the user chooses only when the run is `blocked` or `done`.
- Put user-side writing/sending from saved message drafts under `Manual user actions`, without shortcuts.
- Prepare manual application checklist when CV/PDF/message drafts are available.
- Map interview stories with `job-tracker:stories` after fit review when the run exposes important interview gaps.
- Run another pass with a different profile or narrowed target.
- Group repeated same-type follow-ups into one action when several companies still need the same `job-tracker:action`.
