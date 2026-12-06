---
name: complementary-plugins
description: List and install plugins that complement kde-plasma: agent-browsers. Use on "what goes with this plugin", "related plugins".
---

# Complementary plugins

Plugins that split a job with `kde-plasma` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `agent-browsers` | `danielrosehill` | Give the agent its own browsers: a typed registry (local, LAN, VPS), on its own virtual desktop on KDE | https://github.com/danielrosehill/Agent-Browsers-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install agent-browsers@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- kde-plasma (its agent-workspace skills) gives the agent its own virtual desktop, agent-browsers puts the agent's browsers on it.
