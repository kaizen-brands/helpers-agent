# Helpers agent plugin

This repository packages the remote MCP connection for agent clients.
Start with [README.md](README.md) for installation and connection examples.
The [skill](skills/helpers/SKILL.md) explains tool selection and inputs.

## Package layout

- `plugin.json` defines the base plugin identity.
- `.claude-plugin/` contains Claude packaging and the marketplace entry.
- `.cursor-plugin/` contains the Cursor manifest.
- `gemini-extension.json` configures Gemini.
- `server.json` describes the remote server.
- `glama.json` declares directory maintainers.

## Tool behavior

- Keep public helper search separate from family account tools.
- The international site uses myhelpers.co and the Philippine site uses helpers.ph.
- Public requests use the public MCP route.
- Family operations require the scoped family grant.
- Use synthetic profiles for tests and examples.
- Verify each example uses the correct market and currency.

## Verification

Read the [manifest checks](.github/workflows/ci.yml) before changing release metadata.
Keep the name and version consistent across clients.
Check both hidden and visible MCP connection files when a route changes.
Validate JSON using the Node assertions in the workflow.
Confirm the packaged skill and icon exist in a clean checkout.
