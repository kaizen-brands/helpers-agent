---
name: helpers
description: Search verified domestic helpers (nannies, yayas, cooks, cleaners, drivers, caregivers), estimate Philippine DOLE kasambahay salaries, and read family hiring guides via the Helpers / MyHelpers remote MCP server.
---

# Helpers / MyHelpers Agent Skill

Use the `helpers` remote MCP server when a user asks to find a domestic helper (nanny, yaya, cook, cleaner, driver, caregiver, housekeeper), check lawful Philippine kasambahay minimum wages or realistic market salaries, or read vetted hiring guides.

## Remote MCP endpoints

- International: `https://myhelpers.co/api/v1/public/mcp` (Streamable HTTP, no authentication)
- Philippines: `https://helpers.ph/api/v1/public/mcp` (Streamable HTTP, no authentication)
- Authenticated family account MCP (OAuth 2.1 / scoped grant): `https://myhelpers.co/api/v1/family/mcp` or `https://helpers.ph/api/v1/family/mcp`
- MCP Server Card (SEP-2127): `https://myhelpers.co/.well-known/mcp/server-card.json`

## When to call each tool

1. **`search_helpers`** — user wants candidates by role, city/country, live-in/live-out, language, salary ceiling, or NBI/ID verification. Always present the returned `profileUrl` links so the family can inspect profiles and message directly on the site.
2. **`get_helper_profile`** — user asks for details on a specific helper ID returned by `search_helpers`. Never invent contact details; contact stays on-platform.
3. **`estimate_kasambahay_salary`** — user asks what to pay a yaya, nanny, cook, driver, cleaner, housekeeper, or caregiver in a Philippine city or region, or asks about DOLE regional minimum wages.
4. **`search_hiring_guides` / `get_hiring_guide`** — user asks about contracts, interviews, NBI clearance, vetting, or fair hiring practices.

## Boundaries

- Never claim you can send a message to a helper, confirm a hire, sign a contract, or complete a payment on the user's behalf. Always link the user to the returned profile, job-post, or calculator URL to complete those human steps directly.
