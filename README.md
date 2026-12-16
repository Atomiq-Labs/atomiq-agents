# Atomiq for Claude Code and Codex

This repository is a plugin marketplace with one plugin, `atomiq`. Atomiq is an AI spreadsheet: its agent builds and edits real workbooks and calculates every formula. The plugin adds two things to Claude Code or Codex:

- The Atomiq skill. It tells the agent when to use Atomiq and how to use the `atomiq` command-line tool.
- The Atomiq MCP server, with Atomiq's own sign-in application for each client.

The plugin uses Atomiq production (`https://mcp.tryatomiq.com/v1`) and Atomiq's own sign-in applications for Claude Code and Codex.

## Install

Claude Code (version 2.1.292 or later):

```sh
claude plugin install atomiq --marketplace Atomiq-Labs/atomiq-agents
```

With an older Claude Code, run `claude plugin marketplace add Atomiq-Labs/atomiq-agents`, then `claude plugin install atomiq@atomiq-agents`. In a Claude Code session, use `/plugin marketplace add Atomiq-Labs/atomiq-agents`, then `/plugin install atomiq@atomiq-agents`.

Codex:

```sh
codex plugin marketplace add Atomiq-Labs/atomiq-agents && codex plugin add atomiq@atomiq-agents
```

Start a new session after the install.

## Sign in

- The skill uses the command-line tool. At the first use, the agent asks to install it (`npm install -g @atomiq-labs/cli`) and runs `atomiq login`, which opens your browser.
- The MCP server has its own sign-in. In Claude Code, run `/mcp`, select `plugin:atomiq:atomiq` and authenticate. In Codex, run `codex mcp login atomiq`.
- Claude Code receives the sign-in at `http://localhost:47654/callback`, and Codex at `http://127.0.0.1:47655/callback`. If another program uses that port, stop it and sign in again.

## Update and remove

- Claude Code: `claude plugin marketplace update atomiq-agents`, then `claude plugin update atomiq@atomiq-agents`. To remove: `claude plugin uninstall atomiq@atomiq-agents`.
- Codex: `codex plugin marketplace upgrade atomiq-agents && codex plugin add atomiq@atomiq-agents`. To remove: `codex plugin remove atomiq@atomiq-agents`.

## Files

| File | For |
| --- | --- |
| `.claude-plugin/marketplace.json` | The marketplace for Claude Code |
| `.agents/plugins/marketplace.json` | The marketplace for Codex |
| `plugins/atomiq/.claude-plugin/plugin.json`, `plugins/atomiq/.mcp.json` | Claude Code: the plugin, and the MCP server with the client "Atomiq for Claude Code" (callback port 47654) |
| `plugins/atomiq/.codex-plugin/plugin.json`, `plugins/atomiq/codex-mcp.json` | Codex: the plugin, and the MCP server with the client "Atomiq for Codex" (callback port 47655 and its callback address) |
| `plugins/atomiq/skills/atomiq/SKILL.md` | The skill, for both clients |

The skill is the text of `https://tryatomiq.com/SKILL.md` with its section for Claude and the MCP server. Do not edit it here. Change `website/lib/agents.ts` in the site repository and copy the output of `skillMarkdown({ clientSetup: true })`.
