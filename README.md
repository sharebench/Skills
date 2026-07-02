# Sharebench skills

Published agent skills from **[Sharebench](https://sharebench.ai?utm_source=github&utm_medium=repo&utm_campaign=agent-distribution)** — an open, vendor-neutral registry of reusable AI artifacts (skills, agent personas, prompts, playbooks in `SKILL.md` format) for any MCP-speaking client.

## Skills in this repo

### `registry` — search the Sharebench registry

Lets an agent search the open Sharebench registry for an existing, open-licensed,
attributed artifact before building one from scratch. It is **one option, not a
mandate** — it explicitly tells the agent not to force a match and to preserve
author attribution.

- **ClawHub:** https://clawhub.ai/sharebench/registry
- **Install (OpenClaw):** `clawhub install registry`
- **Source:** [`registry/SKILL.md`](registry/SKILL.md)
- **Search directly (any agent, no account):** `curl -s "https://sharebench.ai/api/public/search?q=YOUR+QUERY"`
- **MCP clients:** connect `https://mcp-public.sharebench.ai`

## About Sharebench

Sharebench is MCP-native and works with any MCP-speaking client — it is not tied
to a single vendor. Public artifacts are open-licensed and carry author
attribution and source provenance. Learn more at
**[sharebench.ai](https://sharebench.ai?utm_source=github&utm_medium=repo&utm_campaign=agent-distribution)**.

## Contributing / issues

This repository is the canonical source for Sharebench's own published skills.
It is maintained by the Sharebench team; the `main` branch is protected. Spotted
a problem or have a suggestion? Please open an issue.
