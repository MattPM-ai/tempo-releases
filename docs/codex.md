# Codex setup

The Codex app, Codex CLI, and Codex IDE extension share the same MCP configuration on a machine.

## OAuth (recommended)

Add this to `~/.codex/config.toml`, or to `.codex/config.toml` in a trusted project:

```toml
[mcp_servers.tempo]
url = "https://ba-dashboard.mattpm.ai/api/mcp"
auth = "oauth"
```

Then authenticate and verify:

```bash
codex mcp login tempo
codex mcp list
```

Restart the Codex app or IDE extension after changing the file. You can also add a Streamable HTTP
server named `tempo` in **Settings → MCP servers**, using the same URL, then choose
**Authenticate**.

## Bearer token

Export the token in the environment that starts Codex:

```bash
read -s "TEMPO_MCP_TOKEN?Tempo MCP token: "; echo
export TEMPO_MCP_TOKEN
```

Configure Codex to read it without storing the secret in TOML:

```toml
[mcp_servers.tempo]
url = "https://ba-dashboard.mattpm.ai/api/mcp"
bearer_token_env_var = "TEMPO_MCP_TOKEN"
```

The included `.codex-plugin/plugin.json` packages the public Tempo skills and OAuth-safe MCP
definition for Codex plugin installations.

Official reference: [Codex MCP documentation](https://developers.openai.com/codex/mcp/).
