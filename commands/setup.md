---
name: setup
description: Configure Taskleef with your API key
---

# Taskleef Setup

Help the user configure their Taskleef API key for Claude Code.

## Steps

1. **Ask for the API key**

   Ask the user: "Please paste your Taskleef API key. You can get one from https://taskleef.com/settings/api-keys"

2. **Configure the MCP server**

   Once they provide the key, run this command (replacing `API_KEY` with their actual key):

   ```bash
   claude mcp add --transport sse taskleef https://taskleef.com/mcp/sse -H "X-API-Key: API_KEY"
   ```

3. **Verify setup**

   Tell the user: "Taskleef is now configured! You may need to restart Claude Code for the changes to take effect. Try saying 'show my tasks' to test it."

## Important

- The API key is stored in the user's MCP configuration
- If they already have a `taskleef` MCP server configured, the command will fail - they should run `claude mcp remove taskleef` first
- Direct them to https://taskleef.com/settings/api-keys if they need to create a key
