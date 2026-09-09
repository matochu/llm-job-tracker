# Start Here

This is a sanitized starter workspace for a new candidate.

1. Fill `candidate/candidate.md` with real candidate facts.
2. Put the base CV in `candidate/cv/cv-base.md`.
3. Adjust `strategy/search-profiles/default.md` for the target search strategy.
4. Review `config/settings.md`.
5. Run:

```bash
node scripts/check-deps.js
```

Then, in your LLM chat (not the terminal), invoke the skill:

```text
/job-tracker:setup
```

Once configured, `/job-tracker:status` is your home base for deciding what to do next. It shows the saved Application Plan when a role has a route or prerequisite. Use `/job-tracker:run` to start an autonomous pass.
