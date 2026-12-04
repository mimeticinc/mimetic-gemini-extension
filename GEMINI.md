# Mimetic

Mimetic's tools work on the sites the user's Mimetic account can access. The first tool call opens a browser sign-in (OAuth); no API key goes in chat.

- Start with `list_projects` to see the user's sites.
- No sites yet: `start_scan` audits a URL (about 20 to 30 minutes), then `list_audit_findings` once it finishes.
- For a site that already has data, `get_growth_overview` gives the summary: traffic, revenue, search and what changed.
- Findings are ranked by estimated cost; quote the estimate as directional, as Mimetic labels it.
- Connect tools return a link to a Mimetic page for sign-in; never ask the user to paste credentials.

Docs and the full tool catalog: https://trymimetic.com/docs/mcp
