# AddToWallet plugin

Create and manage Apple Wallet and Google Wallet passes (loyalty cards, tickets, coupons, memberships) from your AI assistant. This repo contains only the skills and connection config. The tools run on the hosted AddToWallet MCP server at `https://mcp.addtowallet.co/mcp`.

| Platform | Manifest | MCP connection |
| --- | --- | --- |
| Claude Code / Claude | `claude/.claude-plugin/plugin.json` (marketplace: `.claude-plugin/marketplace.json`) | `claude/.mcp.json` |
| Cursor | `.cursor-plugin/plugin.json` | `mcp.json` |
| Codex (OpenAI) | `.codex-plugin/plugin.json` | `.codex.mcp.json` |
| Gemini CLI | `gemini-extension.json` + `GEMINI.md` | inline |

Claude lives in the `claude/` sub-folder (that is the folder to submit to Claude's plugin directory); Cursor, Codex and Gemini use the repo root. All platforms share the same skills (`skills/`, mirrored in `claude/skills/`) (9 skills; start with `addtowallet-getting-started`).

## Setup

1. In the AddToWallet dashboard, create an API key.
2. Install:
   - **Claude Code:** `/plugin marketplace add Hazelnut-Ventures/addtowallet-mcp-plugin`, then `/plugin install addtowallet@addtowallet`. It asks for your API key and stores it as a sensitive setting.
   - **Cursor:** `export ATW_API_KEY=<key>` (optionally `ATW_WORKSPACE_ID`), then symlink this folder to `~/.cursor/plugins/local/addtowallet`, or install from the marketplace once listed
   - **Gemini CLI:** `export ATW_API_KEY=<key>`, then `gemini extensions install https://github.com/Hazelnut-Ventures/addtowallet-mcp-plugin`
   - **Codex:** `export ATW_API_KEY=<key>`, then install from the plugin directory once listed.

Never paste the key into a chat.

## Safety

The assistant is instructed to read before writing and to ask for explicit confirmation before deleting anything or sending notifications. Every tool declares read-only / destructive hints.

Support: support@addtowallet.co · [Privacy](https://addtowallet.co/privacy-policy/) · [Terms](https://addtowallet.co/terms/)

> Maintainers: this repo is synced from `integrations/addtowallet-mcp-server/plugin/` in the private monorepo. Edit it there.
