# ZOOOP MCP server and agent plugin

Connect AI agents to [ZOOOP](https://zooop.ai) to make AI videos and images:
run one-click trend templates on your photos, or generate images and videos
from a prompt with top models. Uploads, cost estimates and task tracking are
included.

This repository holds the connection details for the hosted ZOOOP MCP server
and a small agent skill, packaged for several agent clients. No code runs
locally; your client talks to the server over HTTPS.

| | |
| --- | --- |
| Endpoint | `https://mcp.zooop.ai/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 (dynamic client registration, PKCE) |
| Registry name | `ai.zooop/mcp` in the [official MCP Registry](https://registry.modelcontextprotocol.io) |
| Docs | [zooop.ai/api-docs#mcp](https://zooop.ai/api-docs#mcp) |

## How sign-in works

On the first tool call your client opens zooop.ai/connect in the browser. You
sign in, choose whose credits the connection uses (personal or team), which
project results are saved to and a daily credit limit, then click **Allow**.
The connection is listed under API keys in your ZOOOP account and can be
disconnected there at any time. No API key is pasted into your agent.

Generations spend credits from the connected account. The agent can price a
run with `estimate_cost` before starting it, and failed generations are
refunded.

## Install

### Claude Code

```bash
claude mcp add --transport http zooop https://mcp.zooop.ai/mcp
```

Or install it as a plugin (MCP server plus the skill):

```text
/plugin marketplace add zooopai/zooop-mcp
/plugin install zooop@zooop
```

### Gemini CLI

```bash
gemini extensions install https://github.com/zooopai/zooop-mcp
```

### Kiro

Open the Powers panel, choose **Add Custom Power → Import power from GitHub**
and enter `https://github.com/zooopai/zooop-mcp`.

### VS Code (GitHub Copilot)

```bash
code --add-mcp '{"name":"zooop","type":"http","url":"https://mcp.zooop.ai/mcp"}'
```

### Cursor and other MCP clients

Add a remote (Streamable HTTP) server with the URL
`https://mcp.zooop.ai/mcp`. For clients configured with JSON:

```json
{
  "mcpServers": {
    "zooop": { "url": "https://mcp.zooop.ai/mcp" }
  }
}
```

## Tools

| Tool | What it does |
| --- | --- |
| `search_templates` | Find ready-made image and video templates by keyword |
| `get_template` | Show a template's inputs and typical credit cost |
| `list_models` | List image and video models and their inputs |
| `estimate_cost` | Price a run without spending anything |
| `upload_media` | Copy a photo, video or audio file into ZOOOP storage |
| `run_template` | Make an image or video with a template |
| `generate_image` | Generate or edit an image with a chosen model |
| `generate_video` | Generate a video (text-to-video, image-to-video and more) |
| `get_task` | Status and result URLs of a generation |
| `list_tasks` | Generations this connection started |
| `cancel_task` | Cancel an unfinished generation (refunded) |
| `get_account` | Credit balance and the connection's daily limit |

## Example prompts

- "Turn my dog's photo into a Christmas video."
- "Find a fun video template for a photo of me and my friends."
- "Make an image of a cozy winter cabin at sunset, then animate it."

## What is in this repository

| Path | Used by |
| --- | --- |
| `.mcp.json`, `.claude-plugin/` | Claude Code plugin and marketplace, VS Code agent plugins |
| `plugin.json`, `mcp.json` | [Agent Plugins](https://agent-plugins.org) format (Kiro powers) |
| `gemini-extension.json` | Gemini CLI extension |
| `.antigravity-plugin/`, `mcp_config.json` | Antigravity plugin |
| `skills/zooop/SKILL.md` | The agent skill shared by all of the above |
| `server.json` | MCP Registry entry |

To call the REST API directly instead of MCP, see the
[API docs](https://zooop.ai/api-docs), the [ZOOOP CLI](https://zooop.ai/cli)
or the API-key based skill in
[zooopai/skill-zooop](https://github.com/zooopai/skill-zooop).

## Links

- [Privacy policy](https://zooop.ai/privacy-policy)
- [Terms of service](https://zooop.ai/terms-of-service)
- Support: support@zooop.ai

## License

MIT
