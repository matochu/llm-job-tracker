# Application Routes

Use this playbook after the role is verified and Fit / Hard Gates are known. The route is a decision about sequence and channel, not a promise that an application or message was sent.

## Route Order

Choose the first route that is supported by current evidence:

1. **Verify first** — the role or application link is not confirmed at the company or ATS source.
2. **Clarify first** — location, work authorization, employment model, language, compensation, or another hard gate is unresolved.
3. **Referral first** — a confirmed warm contact can introduce the candidate or advise on the role.
4. **Contact first** — a verified recruiter, hiring manager, or employee can provide process or team context.
5. **Email first** — the official vacancy or company page gives a relevant hiring email.
6. **Direct ATS** — the official application form is available and there is no stronger contact route.
7. **Defer** — the role is closed, low ROI, or intentionally paused.

Do not use a numeric Fit score to skip an unresolved Hard Gate. A high Fit with an unresolved gate still needs clarification first.

## Official Application Source

The ATS board is not automatically the preferred place to apply. For every target role, resolve the application source in this order:

1. Open the company's official careers page and find the exact role.
2. Follow the company's own `Apply` button or application link.
3. Prefer a company-hosted application form when one exists.
4. Use Ashby, Greenhouse, Lever, or another ATS when the company page links to that ATS, embeds it, or does not provide another official application form.

The company careers page is the source of truth when its role status, title, or application link disagrees with an ATS board. If the company page points to a different requisition, stop and reconcile the URLs before applying. Never submit the same role through both the company form and the ATS.

In an `Application Plan`, `Target` is the official role/source-of-truth page and `Apply endpoint` is the exact form or endpoint reached through the company's own flow. They may be the same URL, a company-domain form, or a company-linked ATS URL.

## Contact Asks

- **Warm referrer:** one soft referral or introduction ask.
- **Recruiter / Talent:** ask for process direction and eligibility clarification.
- **Hiring manager / VP:** ask for role or process direction when they are tied to the team or role.
- **Employee:** ask for team context first; do not assume they can refer.

## Route Rules

- Use the official role link in every plan. A LinkedIn listing alone is not an application source.
- Keep one active route per vacancy. Do not run a parallel ATS application while a referral or contact-first route is active unless the candidate explicitly overrides it.
- The first action must be the cheapest action that can remove the current uncertainty.
- A manual message is prepared by `job-tracker:draft`; the candidate writes and sends it outside the tool.
- An ATS form is prepared by `job-tracker:apply`; submission still requires the existing explicit confirmation gate.

## Fallbacks

- Referral first → contact first or direct ATS after the agreed waiting point.
- Contact first → direct ATS when the contact confirms there is no special route.
- Email first → direct ATS if no reply after the tracked follow-up point.
- Clarify first → return to the original route once the hard gate is resolved.
- Verify first → create a route only after the official source is confirmed.

## Application Plan Shape

Company prep notes should contain one short plan for each target role:

```md
## Application Plan

- **Route:** Referral first / Contact first / Email first / Direct ATS / Clarify first / Verify first / Defer
- **Target:** [role](official-link)
- **Apply endpoint:** company form or ATS URL reached from the company's official Apply flow
- **Why:** factual reason for this route
- **Contact / channel:** verified person, official email, or ATS
- **Prerequisite:** what must happen first
- **Next action:** one concrete action
- **Fallback:** what happens if this route does not work
- **Avoid for now:** parallel or premature actions
```
