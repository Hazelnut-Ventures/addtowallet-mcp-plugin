# AddToWallet plugin

Create and manage Apple Wallet and Google Wallet passes (loyalty cards, tickets, coupons, memberships) from your AI assistant. This repo contains only the skills and connection config. The tools run on the hosted AddToWallet MCP server at `https://mcp.addtowallet.co/mcp`.

| Platform | Manifest | MCP connection |
| --- | --- | --- |
| Claude Code / Claude | `.claude-plugin/plugin.json` (+ `marketplace.json`) | `.mcp.json` |
| Cursor | `.cursor-plugin/plugin.json` | `mcp.json` |
| Codex (OpenAI) | `.codex-plugin/plugin.json` | `.codex.mcp.json` |
| Gemini CLI | `gemini-extension.json` + `GEMINI.md` | inline |

All four share `skills/` (9 skills; start with `addtowallet-getting-started`).

## Setup

1. In the AddToWallet dashboard, create an API key.
2. Install the plugin for your tool (below).
   - **Claude Code** asks for the key when you enable the plugin and stores it as a sensitive setting.
   - **Cursor, Codex, Gemini CLI** read it from the `ATW_API_KEY` environment variable: `export ATW_API_KEY=<key>` (Cursor can also use `ATW_WORKSPACE_ID` for a client workspace).
   Never paste the key into a chat.
3. Install:
   - **Claude Code:** `/plugin marketplace add Hazelnut-Ventures/addtowallet-mcp-plugin`, then `/plugin install addtowallet@addtowallet`
   - **Gemini CLI:** `gemini extensions install https://github.com/Hazelnut-Ventures/addtowallet-mcp-plugin`
   - **Cursor:** symlink this folder to `~/.cursor/plugins/local/addtowallet`, or install from the marketplace once listed
   - **Codex:** install from the plugin directory once listed

## Safety

The assistant is instructed to read before writing and to ask for explicit confirmation before deleting anything or sending notifications. Every tool declares read-only / destructive hints.

Support: support@addtowallet.co · [Privacy](https://addtowallet.co/privacy-policy/) · [Terms](https://addtowallet.co/terms/)

> Maintainers: this repo is synced from `integrations/addtowallet-mcp-server/plugin/` in the private monorepo. Edit it there.
