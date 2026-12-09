# Weft tasks — an Agent Skill

Teaches any AI agent to turn a vague request into a task that can actually be
finished and verified, put it on your [Weft](https://letsweft.com/?utm_source=github-weft-tasks&utm_medium=repo&utm_campaign=evergreen) board, and
close it on a named artifact instead of a claim.

Works for the work a founder actually has — a landing page, an investor update,
a pricing change, a contractor, an errand — not only code.

## Install

**Claude Code and Claude Cowork.** Install Weft from the plugin directory, or add
this repository as a marketplace by following Claude Code's own guide:
[Discover and install plugins](https://code.claude.com/docs/en/discover-plugins).
In Claude Code 2.1.275 or later it is one line:

```
/plugin install weft --marketplace AndreiFinogeev/weft-tasks
```

That installs both halves: the skill, and the Weft MCP server it writes to. On
first use a browser window opens to sign in.

**Cursor, Kiro, GitHub Copilot, Codex, Amp and other clients.** The repository is
also an [Agent Plugins 1.0](https://agent-plugins.org) package (`plugin.json` and
`mcp.json` at the root), and the skill alone lives in `skills/weft-tasks/` in the
[Agent Skill](https://agentskills.io) format. Install it from each client's plugin
browser, or follow the per-client steps at
[letsweft.com/integrations](https://letsweft.com/integrations?utm_source=github-weft-tasks&utm_medium=repo&utm_campaign=evergreen).

**There is nothing to invoke.** The agent reads the skill's description in every
session (~316 tokens) and loads the rest only when it applies. Say "add a task
for the new landing page" and it will ask at most three questions — often none —
and write a card with an acceptance checklist.

## Pair it with the board

The skill is useful on its own, and better with the board connected. Add Weft's
hosted MCP server so tasks land where you can see them:

```
https://letsweft.com/api/mcp
```

Streamable HTTP, OAuth 2.1 — a browser window opens on first use. Clients
without OAuth can use a personal access token (Settings → Access tokens).
Per-client instructions: [letsweft.com/integrations](https://letsweft.com/integrations?utm_source=github-weft-tasks&utm_medium=repo&utm_campaign=evergreen).
A free account takes a minute: [letsweft.com/sign-up](https://letsweft.com/sign-up?utm_source=github-weft-tasks&utm_medium=repo&utm_campaign=evergreen).

In chat apps that show interactive cards (MCP Apps), the server also answers
"what's on my plate?" and "show my board" with cards right in the conversation:
your open work, and the board with a full-screen view. Terminal clients such as
Claude Code get the same answers as text.

Board mechanics — columns, sprints, projects, quota, trash — come from the MCP
server itself, so this skill never restates them and cannot drift out of sync
with them.

## What's inside

| Path | What it is |
|---|---|
| `plugin.json` | Agent Plugins 1.0 manifest — what Kiro, Copilot and the OpenAI plugin directory read |
| `.cursor-plugin/plugin.json` | Cursor Marketplace manifest — adds the logo, which the Agent Plugins format has no field for |
| `mcp.json` | The Weft MCP server, in the Agent Plugins format |
| `assets/` | Icons, light and dark |
| `.claude-plugin/plugin.json` | Plugin manifest — what `claude plugin install` reads |
| `.claude-plugin/marketplace.json` | Makes this repo installable directly, with no separate marketplace |
| `.mcp.json` | Ships the Weft MCP server with the plugin, in Claude Code's format |
| `skills/weft-tasks/SKILL.md` | The skill. Name and description are always in context; the body loads only when it triggers |
| `skills/weft-tasks/mcp.json` | The Weft MCP server in Amp's skill format — `amp skill add` connects it with the skill |
| `skills/weft-tasks/references/examples.md` | Loaded only if the agent opens it — worked non-code examples |
| `evals/` | Runnable behaviour tests (`claude plugin eval`), and a readable statement of what the skill is supposed to do |

## Support

- Docs: [letsweft.com/docs](https://letsweft.com/docs?utm_source=github-weft-tasks&utm_medium=repo&utm_campaign=evergreen)
- Email: support@letsweft.com
- Privacy: [letsweft.com/privacy](https://letsweft.com/privacy?utm_source=github-weft-tasks&utm_medium=repo&utm_campaign=evergreen)
