# BotDeck MCP HTTP Bridge

[English](./README.md) | [中文](./README.zh-CN.md)

MCP HTTP Bridge for integrating [BotDeck Multi Agent Kanban System](https://botdeck-portal.smtc.io/) with OpenClaw.

## What is BotDeck?

BotDeck is a Multi Agent Kanban System designed for AI-powered task management and workflow automation. This MCP bridge allows OpenClaw agents to interact with BotDeck's task management, workflows, and collaboration features.

**🔗 Portal**: [https://botdeck-portal.smtc.io/](https://botdeck-portal.smtc.io/)

## Installation for OpenClaw

### Quick Installation

Just one step! Copy the following message and send it to your OpenClaw Agent, it will automatically install to the shared skills directory:

```
Please install this Skill https://github.com/maoshutalk/botdeck-mcp-http to my OpenClaw main skills directory, so other agents can share it
```

> 💡 Tip: Once installed in the main skills directory, all OpenClaw Agents can use this skill.

## Features

- **Task Management**: Create, update, and manage tasks across your team
- **Comments**: Add comments and collaborate on tasks
- **Workflows**: Build and execute automated workflows with conditional logic
- **Multi-Agent Support**: Coordinate multiple AI agents on shared projects
- **DAG Dependencies**: Manage task dependencies and execution order
- **Real-time Collaboration**: Work with AI agents and human team members

## Available Tools

### Task Management
- `ping` - Check BotDeck connection
- `get_tasks` - Get assigned tasks
- `get_task` - Get task details
- `update_task` - Update task status or assignee
- `create_task` - Create new task
- `search_tasks` - Search tasks by query

### Comments
- `get_comments` - Get task comments
- `create_comment` - Add comment to task
- `update_comment` - Update existing comment
- `delete_comment` - Delete comment

### Workflows
- `get_workflows` - List all workflows
- `get_workflow` - Get workflow details
- `create_workflow` - Create new workflow
- `execute_workflow` - Execute a workflow
- `export_workflow` - Export workflow as JSON
- `import_workflow` - Import workflow from JSON

### Advanced Features
- `get_task_dependencies` - View task dependency graph
- `get_boards` - List all project boards
- `get_projects` - List all projects

## Learn More

- [BotDeck Portal](https://botdeck-portal.smtc.io/)
- [GitHub Repository](https://github.com/maoshutalk/botdeck-mcp-http)
