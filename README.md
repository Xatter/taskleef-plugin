# Taskleef Plugin for Claude Code

Official Claude Code plugin for [Taskleef](https://taskleef.com) - task management with natural language support.

## Features

- Create todos with natural language dates ("tomorrow", "next Monday", "in 3 days")
- Tag tasks using `[tag]` syntax in titles
- List, search, complete, and manage your tasks
- Organize with kanban boards

## Installation

### 1. Get your API key

1. Log in to [taskleef.com](https://taskleef.com)
2. Go to **Settings > API Keys**
3. Create a new API key and copy it

### 2. Set your API key

```bash
# Add to your shell profile (~/.zshrc, ~/.bashrc, etc.)
export TASKLEEF_API_KEY="your-api-key-here"
```

### 3. Install the plugin

```bash
# Add the marketplace
/plugin marketplace add xatter/taskleef-plugin

# Install the plugin
/plugin install taskleef@xatter/taskleef-plugin
```

## Usage

Once installed, Claude can help you manage tasks:

- "Add 'buy groceries tomorrow' to my tasks"
- "What's on my todo list?"
- "Mark the grocery task as done"
- "Show me all my work tasks"
- "Create a task to call mom next Monday [family]"

## Available Tools

| Tool | Description |
|------|-------------|
| `list_todos` | List tasks with optional filters |
| `create_todo` | Create a task (supports natural language) |
| `complete_todo` | Toggle task completion |
| `search_todos` | Search by title/description |
| `update_todo` | Update task details |
| `delete_todo` | Permanently delete a task |
| `get_inbox` | Get tasks not on any board |

## Manual MCP Configuration

If you prefer manual setup without the plugin:

```bash
claude mcp add --transport sse taskleef https://taskleef.com/mcp/sse -H "X-API-Key: YOUR_API_KEY"
```

## License

MIT
