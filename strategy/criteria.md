# Job Search Scoring

Search-specific fit, reject, and priority rules live in `strategy/search-profiles/*.md`.

Use this file only for shared scoring mechanics that should not vary by profile.

Tracker table shapes and column rules live in `config/tracker-schema.md`. Do not
redefine tracker row formats here.

## Priority Labels

- **P1:** active vacancy, Hard Gate PASS, Fit ≥80.
- **P2:** active vacancy with Fit 65–79, or a required clarification before applying.
- **P3:** Fit <65 or DISQUALIFIED.

Always explain the concrete reason for the priority using the active profile.

## Match and Fit Rubric

The system returns two independent 0–100 indicators, with one owner for each:

1. `job-tracker:match` calculates **Match** — how well the current CV proves the requirements of this vacancy.
2. `job-tracker:fit` calculates **Fit** — how suitable the vacancy is for the candidate.

Do not collapse them into one score or calculate either indicator in the other skill. A strong vacancy can have a weak current CV Match, and a well-matched CV can still target a low-priority role.

### Hard Gates

Check before scoring:

- **PASS** — no profile reject rule or candidate hard constraint is violated.
- **DISQUALIFIED** — a reject rule or constraint is clearly violated; override the recommendation regardless of scores.
- **UNRESOLVED** — a candidate hard constraint applies but available sources do not verify it; calculate Fit, set Priority to P2, and do not recommend `apply now`.

### Match (`/100`)

Score only what is visible in the current CV:

- Core requirements and responsibilities: **70%**.
- Supporting requirements and differentiators: **20%**.
- CV visibility, ordering, and ATS-readable wording: **10%**.

Evidence multipliers for each applicable requirement:

- Direct: `1.0`.
- Reframed: `0.9`.
- Transferable: `0.6`.
- Needs confirmation: `0.4` and mark the interview risk.
- Absent: `0`.
- Contradicted: `0` and mark a truthfulness risk or hard gate.

Baseline requirements such as Git, REST, debugging, ordinary testing, or sign-in are normally not scored as separate Match points. They may affect ATS hygiene when genuinely relevant.

### Fit (`/100`)

Score the vacancy against the candidate:

- Role, profile, and core professional fit: **45%**.
- Seniority and scope: **20%**.
- Logistics and candidate constraints: **20%**.
- Growth and trajectory: **15%**.

Normalize over applicable evidence. Unknown information does not receive `3`, does not lower Fit, and does not increase Fit. Record it under `Unknowns` only when it requires a next action.

Company reputation, referral availability, competition, deadline, and tailoring effort are not Fit or Priority points. Use them only to choose the application route or next action.

### Unknowns and alternative evidence paths

`Unknown` means the source did not provide enough information and has no numeric effect. Check it further only when it can change a Hard Gate or the apply/skip decision:

1. Re-check the official vacancy or ATS page, then relevant saved company research.
2. If it remains unresolved, record one clarification question. Do not search compensation or reputation merely to score Fit.

Examples:

- Compensation missing: check ATS/API and official pages, then prepare a recruiter/referral question. If still unavailable, leave `Unknown` with no score penalty.
- Reputation not checked: run company research and record dated, sourced signals. If no reliable signal exists, leave `Not checked`; do not assign `3`.
- Location, work authorization, or timezone missing while it is a candidate constraint: mark Hard Gate `UNRESOLVED` and ask for clarification.

### Fit Score Bands

Profile-specific bands live in `strategy/search-profiles/*.md`. If absent, use:

- **Strong apply (≥80/100):** strong candidate-vacancy fit.
- **Apply (65–79/100):** viable candidate-vacancy fit.
- **Low ROI (<65/100):** weak candidate-vacancy fit; usually skip.

Adjust thresholds in the profile to match search strategy: a broader/aggressive search may lower the strong-apply bar; a selective/senior-only search may raise it.
