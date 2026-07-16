# Claude Code setup

## OAuth (recommended)

From the project where you want Tempo available, run:

```bash
claude mcp add --scope project --transport http tempo \
  https://ba-dashboard.mattpm.ai/api/mcp
```

Start Claude Code, run `/mcp`, choose `tempo`, and complete authentication in the browser. Claude
Code securely stores and refreshes the OAuth credential.

Use `--scope user` instead of `--scope project` to make Tempo available in every project for the
current user.

## Bearer token

If your Tempo account provides a bearer token, keep it in your environment and add the header:

```bash
read -s "TEMPO_MCP_TOKEN?Tempo MCP token: "; echo
export TEMPO_MCP_TOKEN

claude mcp add --scope project --transport http \
  --header "Authorization: Bearer $TEMPO_MCP_TOKEN" \
  tempo https://ba-dashboard.mattpm.ai/api/mcp
```

Do not paste a token into a tracked file or shell-history command. The repository's
`.mcp.token.example.json` demonstrates environment expansion for a shared project config.

## Verify

```bash
claude mcp list
claude mcp get tempo
```

Inside Claude Code, `/mcp` should show `tempo` connected and list its tools. The shared skills are
under `skills/`; copy or install them using your normal Claude Code plugin workflow.

Official reference: [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp).
