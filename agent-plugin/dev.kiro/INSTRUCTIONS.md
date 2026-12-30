# AgentPhone

Gives the agent a real US or Canadian phone number through the hosted AgentPhone MCP server: voice calls, SMS, iMessage, WhatsApp, contacts and call transcripts.

- Start with `account_overview`. It is read-only and returns the agent and number IDs the other tools need. The first call opens a browser sign-in.
- Calls, messages and number purchases cost money and can reach real people. Show the user the preview and get a clear yes before sending `confirm: true`.
- The `agentphone` skill has the steps for texting, calling, waiting for replies and fixing failed sends.
