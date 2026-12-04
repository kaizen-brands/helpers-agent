# Helpers / MyHelpers Agent Plugin & MCP Server

Official remote MCP server, Agent Plugin (`plugin.json`), Claude Code plugin, Cursor plugin, Gemini CLI extension, and `SKILL.md` for [Helpers.ph](https://helpers.ph) and [MyHelpers.co](https://myhelpers.co).

## Quick connect

### Claude Code
```bash
/plugin install helpers --marketplace kaizen-brands/helpers-agent
# or connect the remote MCP server directly:
claude mcp add --transport http helpers https://myhelpers.co/api/v1/public/mcp
```

### Agent Skills (`skills.sh`)
```bash
npx skills add kaizen-brands/helpers-agent
```

### Endpoints

| Surface | International (`myhelpers.co`) | Philippines (`helpers.ph`) | Auth |
| --- | --- | --- | --- |
| Public Discovery MCP | `https://myhelpers.co/api/v1/public/mcp` | `https://helpers.ph/api/v1/public/mcp` | None |
| Family Account MCP | `https://myhelpers.co/api/v1/family/mcp` | `https://helpers.ph/api/v1/family/mcp` | OAuth 2.1 / Bearer grant |
| MCP Server Card | `https://myhelpers.co/.well-known/mcp/server-card.json` | `https://helpers.ph/.well-known/mcp/server-card.json` | None |
| OpenAPI 3.1 | `https://myhelpers.co/api/v1/openapi.json` | `https://helpers.ph/api/v1/openapi.json` | None |

## Available public tools

- `search_helpers` — Search verified domestic helpers, nannies, yayas, cooks, cleaners, drivers, and caregivers (public allowlisted fields only).
- `get_helper_profile` — Read a helper's public profile and direct on-platform profile link.
- `estimate_kasambahay_salary` — Estimate monthly PHP market salary ranges clamped to the regional DOLE legal minimum.
- `search_hiring_guides` & `get_hiring_guide` — Search and read vetted family hiring and helper career guides.

## Human-to-human safety guarantee

AI assistants can search, shortlist, estimate salaries, and help draft messages—they never send messages to helpers, sign contracts, confirm hires, or complete payments. Every message a helper receives is sent directly by a person on [helpers.ph](https://helpers.ph) or [myhelpers.co](https://myhelpers.co).

## Docs & support

- Developer overview: https://myhelpers.co/developers/agents
- Privacy policy: https://myhelpers.co/privacy
- Contact: https://myhelpers.co/contact
