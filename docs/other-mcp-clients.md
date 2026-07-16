# Other MCP clients

Tempo exposes a remote Streamable HTTP MCP endpoint:

```text
https://ba-dashboard.mattpm.ai/api/mcp
```

For clients with OAuth support, configure the URL without a static authorization header and start
the client's MCP authentication flow. Tempo advertises the protected-resource metadata needed for
OAuth discovery.

For bearer-token clients, configure:

```text
Authorization: Bearer <your Tempo token>
```

Store the token in the client's credential store or an environment variable, never in this public
repository. The generic `.mcp.json` and `.mcp.token.example.json` files show the two forms.

After connecting, verify that the client completes MCP initialization and lists Tempo tools. A
plain browser `GET` is not a valid health check for a POST-based Streamable HTTP MCP endpoint.
