---
name: havi-setup
description: Guide a HAVI marketplace plugin user through account and workspace setup without exposing raw tokens.
---

# HAVI Setup

Use this skill when the user asks to set up HAVI from the marketplace plugin.

Keep the guidance short:

1. Ask the user to sign in to HAVI and open the dashboard setup card.
2. Tell them to confirm the intended workspace.
3. Run or describe the local connection check for the current client.
4. If the local client is not connected, send them back to the dashboard setup
   card or account sign-in.

Do not ask the user to paste a raw bearer token into chat. Do not point outside
users at the private HAVI source repository.
