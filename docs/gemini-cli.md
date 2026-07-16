# Gemini CLI setup

## Add the remote server

Gemini CLI supports Streamable HTTP directly:

```bash
gemini mcp add --scope project --transport http \
  tempo https://ba-dashboard.mattpm.ai/api/mcp
```

For a user-wide configuration, replace `--scope project` with `--scope user`.

If your account uses a bearer token, add it as a header:

```bash
read -s "TEMPO_MCP_TOKEN?Tempo MCP token: "; echo
export TEMPO_MCP_TOKEN

gemini mcp add --scope project --transport http \
  --header "Authorization: Bearer $TEMPO_MCP_TOKEN" \
  tempo https://ba-dashboard.mattpm.ai/api/mcp
```

## JSON alternative

Add this under `mcpServers` in `.gemini/settings.json` or `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "tempo": {
      "httpUrl": "https://ba-dashboard.mattpm.ai/api/mcp",
      "timeout": 30000
    }
  }
}
```

## Verify

Run `gemini mcp list`, then use `/mcp` in Gemini CLI. Keep tool confirmations enabled until you
understand the actions each tool can perform.

Official reference: [Gemini CLI MCP server documentation](https://geminicli.com/docs/tools/mcp-server/).
