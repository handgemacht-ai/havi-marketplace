# HAVI Plugin Package

This package is shared by the public Claude Code and Codex marketplaces.

It is intentionally small. The marketplace package points local tools at the
HAVI MCP server on `http://localhost:8090/mcp`, includes a public setup runner,
and uses public `handgemacht-ai/havi-marketplace` releases for the local server
binary. Account connection should be completed from the signed-in HAVI dashboard
so users do not copy raw long-lived tokens.

The public package must stay safe to publish:

- no private `handgemacht-ai/havi` source URLs as install sources
- no raw auth tokens
- no internal credentials
- no Handgemacht-only setup instructions
