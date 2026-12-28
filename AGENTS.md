# Worb plugin

For whoever changes this repo. To use the plugin, read `README.md`.

**This repo is public.** Never add secrets, names or data of customers, project ids, internal notes or security findings, here or in a commit message.

| Path | What it is |
| --- | --- |
| `skills/` | One folder per skill, with its `SKILL.md`. The same files serve Claude Code, Cursor and Antigravity |
| `.claude-plugin/`, `.cursor-plugin/`, `.antigravity-plugin/` | The manifest of each app |
| `.mcp.json`, `mcp.json`, `mcp_config.json` | How each app reaches the MCP server. Only its public address and client id |
| `README.md` | What it can do, and how to install it in each app |

- The tools live in the MCP server, not here. A skill names only tools that the published server has.
- When a skill changes, change its line in `README.md` and the version in the three manifests together.
- The skills speak Spanish to the person. Before creating, changing or deleting something, they show it and wait for a yes.
- Work on a branch. Never push to `main`: people install from it.
