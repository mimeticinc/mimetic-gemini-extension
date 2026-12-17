# Mimetic for Gemini CLI

Connects [Gemini CLI](https://github.com/google-gemini/gemini-cli) to [Mimetic](https://trymimetic.com): website audits that find what's costing a site sales (checkout, tracking and consent, SEO and AI-crawler access), ranked by cost, with fixes delivered as pull requests, plus the site's GA4, Search Console and ad data.

## Install

```bash
gemini extensions install https://github.com/mimeticinc/mimetic-gemini-extension
```

The first time Gemini uses a Mimetic tool it opens a browser to sign in to Mimetic (OAuth 2.1 with PKCE). Then ask things like:

- "Scan example.com and tell me what's costing it sales."
- "What changed in my traffic and revenue this week?"
- "Which tracking tags fire before consent on my store?"

It loads Mimetic's `diagnose` and `data` toolsets by default. See the [MCP docs](https://trymimetic.com/docs/mcp) for other toolsets and clients, and the [CLI](https://github.com/mimeticinc/mim-cli) for terminal use.

## License

MIT

## Also by Mimetic

- [Confs.ai](https://confs.ai/events/ai) — curated calendar of AI, tech, founder, and conference side events across 35 cities (also available via [MCP](https://confs.ai/agents)).
