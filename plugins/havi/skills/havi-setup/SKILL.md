---
name: havi-setup
description: One-shot local setup for HAVI. Installs the public daemon, checks MCP, then guides the user to sign in, choose a workspace, and connect from the dashboard without pasting raw tokens.
allowed-tools: Bash
user-invocable: true
---

# HAVI Setup

Use this skill when the user asks to set up HAVI from the public marketplace plugin.

Run the bundled setup script:

```bash
bash "${CLAUDE_PLUGIN_ROOT}/bin/havi-setup"
```

The script installs the `havi` binary from public `handgemacht-ai/havi-marketplace`
releases if needed, starts the local daemon, checks health and MCP, then guides
the user to sign in, choose a workspace, and confirm the local connection from
the HAVI dashboard.

Do not ask the user to paste a raw bearer token into chat. Do not point outside
users at the private HAVI source repository.
