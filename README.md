# QualiTaTi for AI agents

Run **AI-moderated interviews, conversational surveys and qualitative analysis** on [QualiTaTi](https://qualitati.com) from Claude Code, Codex, OpenCode, Cursor, Claude Desktop, Antigravity or any MCP client.

One hosted [MCP](https://modelcontextprotocol.io) server does the work; this repo packages it as an installable plugin for the tools that have plugin systems and documents the one-line config for the rest. The plugin adds three skills that teach the agent QualiTaTi's workflows (setting up an interview study, building a survey, reading results) and two slash commands.

## Prerequisites

A QualiTaTi account; the free tier is fine. There is no API key to copy: the first time your client connects, a QualiTaTi page opens in your browser and asks you to approve access (OAuth 2.1 with dynamic client registration). The connection then uses your own plan, quotas and billing.

A client that cannot sign in through OAuth can send a personal API key instead (qualitati.com, Profile, API keys): add the header `Authorization: Bearer YOUR_API_KEY` to its config, with your key in place of `YOUR_API_KEY`.

## Install

### Claude Code

```
/plugin marketplace add lanceyuu/qualitati-agent-plugins
/plugin install qualitati@qualitati-agent-plugins
```

You get the `qualitati` MCP server, the skills, and `/qualitati:new-study` and `/qualitati:results`. Then run `/mcp`, choose the QualiTaTi server and **Authenticate**. Without the plugin, the server alone:

```
claude mcp add --transport http qualitati https://api.qualitati.com/mcp
```

### Claude (claude.ai and Claude Desktop)

QualiTaTi is in Claude's connector directory: https://claude.ai/directory/qualitati

### Codex CLI / app

```
codex plugin marketplace add lanceyuu/qualitati-agent-plugins
codex plugin add qualitati@qualitati-agent-plugins
codex mcp login qualitati
```

Or configure the server directly in `~/.codex/config.toml`, then run `codex mcp login qualitati`:

```toml
[mcp_servers.qualitati]
url = "https://api.qualitati.com/mcp"
```

### OpenCode

```json
{
  "mcp": {
    "qualitati": {
      "type": "remote",
      "url": "https://api.qualitati.com/mcp",
      "enabled": true
    }
  }
}
```

### Cursor

`.cursor/mcp.json` (or use the **Add to Cursor** button on https://qualitati.com/developers):

```json
{
  "mcpServers": {
    "qualitati": {
      "url": "https://api.qualitati.com/mcp"
    }
  }
}
```

### Antigravity

Add the server to Antigravity's MCP config (`~/.gemini/config/mcp_config.json`):

```json
{
  "mcpServers": {
    "qualitati": {
      "serverUrl": "https://api.qualitati.com/mcp"
    }
  }
}
```

Then click **Authenticate** next to `qualitati` and approve the QualiTaTi page (OAuth, no API key). If Antigravity asks for a code, paste the one its sign-in page shows into **Paste auth code** and press **Submit**. This repo is also an Antigravity plugin: `.antigravity-plugin/plugin.json` plus `mcp_config.json`.

### MCP Registry

Listed as `io.github.lanceyuu/qualitati` on the official [MCP Registry](https://registry.modelcontextprotocol.io) (`server.json` in this repo), so registry-aware clients and directories find it without any of the above. It declares no header: clients sign in through OAuth.

## What the agent can do

| Tool | What it does |
|---|---|
| `project_list`, `project_get`, `project_create`, `project_share` | find or set up an interview study and get the participant link |
| `project_interviews`, `interview_get`, `interview_import` | see completion status, read full transcripts, import external transcripts |
| `analysis_run`, `analysis_results`, `analysis_summary`, `analysis_digest` | run and read quality + coding analysis, digests, counts |
| `survey_create`, `survey_add_question`, `survey_publish` | build a conversational survey and publish it |

A human participant still conducts the interview via the share link; the agent sets studies up and reads the results.

## Repo layout

One plugin, two package layouts, shared skills:

```
.claude-plugin/marketplace.json     Claude Code marketplace (this repo, plugin source "./")
.claude-plugin/plugin.json          Claude Code plugin manifest
.claude-plugin/icon.png             Claude directory icon
.agents/plugins/marketplace.json    Codex marketplace (this repo, plugin path "./")
.codex-plugin/plugin.json           Codex plugin manifest (mcpServers -> ./mcp.json)
plugin.json  mcp.json               Codex / Agent Plugins (Open Plugins) manifest + MCP config
.mcp.json                           Claude Code MCP config
.antigravity-plugin/plugin.json     Antigravity plugin manifest
mcp_config.json                     Antigravity MCP config (serverUrl, OAuth sign-in)
skills/  commands/  assets/         shared
server.json                         MCP Registry entry
```
The repo root *is* the plugin (the Open Plugins layout cursor.directory scans), and the two marketplace files let Claude Code and Codex install it from the same repo.

## License

MIT. QualiTaTi is a product of QualiTaTi (contact@qualitati.com).
