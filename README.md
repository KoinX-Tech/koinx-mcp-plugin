# KoinX

Look up a KoinX account from Cursor, Claude Code, or claude.ai. The plugin connects to the KoinX MCP server and includes a skill that tells the agent how to use the tools.

Ask about transactions, integrations, tax settings, gains, prices, or missing acquisition history. The agent calls the KoinX tools for the signed-in user. Sign in when the connector asks. The plugin does not ask for an API key.

## Data

Tool calls go to `https://mcp.koinx.com/mcp`. KoinX returns the authenticated user's tax and portfolio data. The plugin stores nothing itself. Do not send that data to other tools or services.
