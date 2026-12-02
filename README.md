# Neotask MCP

![Neotask](assets/logo.png)

Run your [Neotask](https://neotask.ai) workspace from your coding agent or AI app. Neotask is where your AI agents work for your companies: they plan, run tasks, build boards and ask you before they do anything that needs your say. With the Neotask MCP server your agent can check on that work, give your Neotask agents new tasks, show what is waiting for your approval and keep watch on what needs you.

This repository holds no code. It is the listing for Neotask's hosted MCP server, with the configuration each client needs:

- **Server:** `https://neotask.ai/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 with Neotask's own authorization server at `https://neotask.ai`. Clients register themselves with a Client ID Metadata Document or dynamic client registration, so there is no API key or client secret to paste.
- **Registry:** `ai.neotask/neotask` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ai.neotask/neotask)
- **Tools:** companies, agents, tasks, runs, boards, approvals and more. The [tool catalog](https://neotask.ai/docs/mcp.md) lists each one with what it reads or changes.

## Install

### Cursor

[Add Neotask to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=neotask&config=eyJ1cmwiOiJodHRwczovL25lb3Rhc2suYWkvbWNwIn0%3D), or add it to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "neotask": { "url": "https://neotask.ai/mcp" }
  }
}
```

### VS Code

[Add Neotask to VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522neotask%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fneotask.ai%252Fmcp%2522%257D), or from a terminal:

```sh
code --add-mcp '{"name":"neotask","type":"http","url":"https://neotask.ai/mcp"}'
```

### Claude Code

```sh
claude mcp add --transport http neotask https://neotask.ai/mcp
```

Or install the [Neotask plugin for Claude](https://github.com/NeotaskInc/neotask-claude-plugin), which adds four skills as well.

### Codex

```sh
codex mcp add neotask --url https://neotask.ai/mcp
codex mcp login neotask
```

### Gemini CLI

```sh
gemini extensions install https://github.com/NeotaskInc/neotask-mcp
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "neotask": { "serverUrl": "https://neotask.ai/mcp" }
  }
}
```

### Cline

Add to Cline's MCP settings (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "neotask": { "type": "streamableHttp", "url": "https://neotask.ai/mcp" }
  }
}
```

### Zed

Add to Zed's `settings.json`:

```json
{
  "context_servers": {
    "neotask": { "url": "https://neotask.ai/mcp" }
  }
}
```

### Goose

Run `goose configure`, choose **Add Extension**, then **Remote Extension (Streamable HTTP)**, name it `neotask` and enter `https://neotask.ai/mcp`.

### Other clients

Any client that supports remote MCP servers with OAuth connects to `https://neotask.ai/mcp`.

## Sign in

The first time your agent uses Neotask, your client opens Neotask's sign-in in your browser. Sign in as yourself, choose the Neotask account the agent works in and whether it may only view or also make changes. The agent never sees your password. You can see what it did and disconnect it at any time in Neotask, under Settings > Connected apps.

You need a Neotask account; [sign up at neotask.ai](https://neotask.ai). Some tools depend on your plan and on the features your account has switched on, and Neotask offers each client only the tools its connection may use.

## Example prompts

- "What needs my attention in Neotask today?"
- "Ask my bakery's main agent to draft this weekend's specials post, then tell me when it's ready."
- "Show me the approvals waiting for me in Neotask and explain what each one would allow."
- "Which of my Neotask runs failed yesterday, and why?"

## What it sends and where

Your client talks to one service, `https://neotask.ai/mcp`, over HTTPS with the OAuth sign-in above, and sends it only the tool calls your agent makes for you. Neotask keeps every action in your account's history and applies its own approval rules before agents act. See Neotask's [privacy policy](https://neotask.ai/privacy-policy) and [terms](https://neotask.ai/terms).

## Help

[Neotask support](https://neotask.ai/support) and the [MCP documentation](https://neotask.ai/docs/mcp.md).
