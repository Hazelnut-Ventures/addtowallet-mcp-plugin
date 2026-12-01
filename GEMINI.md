# AddToWallet

Use the `addtowallet` MCP tools (`atw_*`) to create and manage Apple Wallet and Google Wallet passes. Start with the `addtowallet-getting-started` skill in `skills/`.

Rules:
- Never ask the user to paste an API key in chat; it is configured as `ATW_API_KEY`.
- Read before you write, and get explicit confirmation before deleting anything or sending notifications.
- Do not invent pass fields; copy the field names of an existing pass or template.
