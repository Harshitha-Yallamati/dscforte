# DSCForge 2027

AP DSC School Assistant and PGT prep portal: official past papers as timed exams, topic-wise questions, mocks, formulae, time table.

- `index.html`: the whole app (static page). Progress stays in the visitor's browser.
- `api/ai.js`: Vercel function for Claude calls. Set `ANTHROPIC_API_KEY` in the Vercel project's environment variables. Optional daily limits via `AI_DAILY_LIMIT` (default 40 per visitor); per-site limits need `SUPABASE_URL` and `SUPABASE_ANON_KEY` with a `bump_ai_usage_ip` function.
