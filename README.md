# Tempo releases and agent integrations

This is Tempo's public distribution repository. It contains:

- signed and Apple-notarized macOS release artifacts;
- Tauri updater metadata and signatures;
- reusable Tempo assessment skills; and
- MCP setup examples for Claude Code, Codex, Gemini CLI, and other clients.

It does **not** contain the proprietary Tempo desktop application source code. GitHub's automatic
"Source code" archives for releases contain only this repository's public documentation and
integration files.

## Install Tempo for macOS

Download the newest macOS asset from [Releases](https://github.com/MattPM-ai/tempo-releases/releases/latest).
The application is signed with a Developer ID certificate and notarized by Apple.

Tempo checks this repository's `latest.json` release asset for signed updates. Updater packages are
verified by the public key compiled into the application before installation.

## Tempo MCP

Production endpoint:

```text
https://ba-dashboard.mattpm.ai/api/mcp
```

The endpoint uses Streamable HTTP. OAuth is the recommended authentication method because clients
store and refresh credentials themselves. A bearer-token example is also included for deployments
or accounts that provide one. Never commit an access token.

| Client | Setup guide |
|---|---|
| Claude Code | [`docs/claude-code.md`](docs/claude-code.md) |
| Codex app, CLI, and IDE extension | [`docs/codex.md`](docs/codex.md) |
| Gemini CLI | [`docs/gemini-cli.md`](docs/gemini-cli.md) |
| Other MCP clients | [`docs/other-mcp-clients.md`](docs/other-mcp-clients.md) |

## Skills

The `skills/` directory contains Markdown-only workflows:

- `assess` — produce an evidence-cited assessment for an engineer or team;
- `how-am-i-doing` — produce a private, constructive self-review; and
- `score-task` — score one task or session against the shared rubric.

The skills contain no executable application code. They treat transcript content as untrusted data,
respect the visibility enforced by Tempo, and separate retrieved facts from model judgement.

This repository includes manifests for both Claude Code (`.claude-plugin/plugin.json`) and Codex
(`.codex-plugin/plugin.json`). The root `.mcp.json` intentionally contains no credential.

## Security

- Do not commit MCP tokens, Apple certificates, `.p8` keys, `.p12` files, or updater private keys.
- Release updater signatures are generated offline; only the public verification key is embedded in
  the application.
- Report a suspected credential or proprietary-source exposure privately to the repository owner.
