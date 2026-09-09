# Application Form

Field snapshot of one vacancy's application form. Structure is scouted by
`job-tracker:company`, values are prepared by `job-tracker:draft`, and
`job-tracker:apply` reads this file instead of scanning the form from scratch.

The file is `application-form.md`. Add a `-[role-slug]` suffix only when one company
needs a second form file — see `config/paths.md`.

This file is preparation material only. It is never evidence that an application was submitted.

## Form Snapshot

- Company:
- Role:
- Vacancy URL:
- Apply endpoint:
- ATS / form type: Ashby / Greenhouse / Lever / Workday / LinkedIn Easy Apply / company form / other
- Scouted:
- Prepared:
- Profile:
- Access notes: login required / iframe / multi-step wizard / none

## Fields

| Label | Type | Required | Value | Source |
|---|---|---|---|---|

- `Type`: text / textarea / email / phone / url / select / radio / checkbox / file / date.
- `Required`: yes / no.
- `Value`: the prepared answer, or empty until `job-tracker:draft` fills it.
- `Source`: `candidate` / `answers-bank` / `generated` / `upload` / `NEEDS INPUT` / `skip`.

Use `skip` for optional EEO / voluntary self-identification fields the candidate declines.
Use `NEEDS INPUT` when no answer can be derived from candidate files without the user.

For `select` and `radio` fields, record the available options in `## Notes` when the
chosen value is not self-explanatory.

## Uploads

| Field | File |
|---|---|

## Needs User Input

- One line per `NEEDS INPUT` field, with the exact question, so the user can resolve them in one pass.

## Notes

- Option lists, conditional fields that appear only after a given answer, wizard steps that were
  not reachable without an account, and anything the scout could not read.
