# Changelog — WebArm24 Self-hosted

Each entry lists the image **build date**. Your license runs every image built on or before its `updates_until` ([04](04-license.md)). The entries also say whether `.env` changes or migrations are needed.

<!-- vendor: newest first. Template:
## X.Y.Z — YYYY-MM-DD (build date)
**Upgrade notes:** none | add `NEW_VAR=…` to .env | …
### New
### Fixed
### Security
-->

## 1.1.0 — 2026-12-03
**Upgrade notes:** no `.env` changes and no manual steps. **Check your weekday crons** (see Fixed): a numeric weekday field now follows standard cron numbering, so a schedule such as `0 17 * * 2,5` that used to fire on Wednesday and Saturday now fires on Tuesday and Friday.
### New
- Bring your own LLM API key: each user can save an Anthropic, OpenAI or OpenRouter key under **API keys**. Agent and `ai_agent` steps in that user's pipelines then use it instead of the server key. The AI assistants (pipeline builder, Python/JS generators, workflow assistant, debug chat) use a saved Anthropic or OpenAI key too, preferring the one for the server's `AI_PROVIDER`; without one they use the server key. Keys are encrypted with `USER_API_KEYS_ENCRYPTION_KEY`, or with `PIPELINE_FIELD_ENCRYPTION_KEY` when that is unset. They are write-only, and the UI shows only the last 4 characters.
- `BROWSER_AGENT_ENABLED`: set it to `false` to run without Chromium. Browserless steps keep working, and browser tools refuse with a clear message. The default is `true`, so nothing changes for you.
- `PIPELINE_FIELD_ENCRYPTION_KEY` accepts `NEW,OLD`: new values are encrypted with the first key, and values written under the old key stay readable.
- Admin: filter users and bulk-delete them; block sign-ups by email domain, including from a user's row.
- Optional sign-up protection: Cloudflare Turnstile (`TURNSTILE_SITE_KEY` / `TURNSTILE_SECRET_KEY`), per-IP limits and a minimum form-fill time. They stay off until you set them ([03](03-configuration.md)).
- Pipelines UI: weekday crons are described in words (for example "Tue, Fri 17:00 UTC").
### Fixed
- Cron weekdays now follow standard numbering (0 and 7 = Sunday) in pipelines, schedules, workflows and the AI builder. Before, numbers counted from Monday and `7` was rejected.
- Exact values for `"""{{x}}"""` literals in Python and JS steps.
### Security
- Python step sandbox: all Linux capabilities are dropped.
- The browser agent's `navigate` refuses `file://` URLs.
- Fixed XSS in the variable-hint pills, and the HTML escapers now escape quotes.
- Content-Security-Policy header in report-only mode (`CSP_MODE`). Violations appear in the admin page's CSP card.

## 1.0.0 — first release
**Upgrade notes:** first release.
### New
- Self-hosted edition of WebArm24:
  - pipelines, workflows, browser agents, `ai_agent` steps with skills and MCP servers;
  - the MCP endpoint for coding agents;
  - sandboxed Python steps with filtered egress and approved packages;
  - version history, data storage, schedules and webhooks.
- Offline Ed25519 license keys with seat limits and an update window. Optional weekly check-in for automatic key renewal.
- `webarmctl`: preflight, install, status, doctor, license, upgrade (drain + automatic rollback), rollback, backup, restore, smoke, support-bundle, all with `--json`.
- An agent-ready rollout runbook (`rollout/`) and Claude Code skills (`skills/`).
