---
name: botdeck-mcp-http
description: BotDeck MCP HTTP Bridge for OpenClaw. Lightweight CLI tool for AI agents to interact with BotDeck task management, workflows, and team coordination. Use when integrating BotDeck with OpenClaw agent systems.
metadata:
  openclaw:
    always: true
    requires:
      bins: []
---

# BotDeck MCP HTTP Bridge

Lightweight CLI bridge for integrating [BotDeck Multi Agent Kanban System](https://botdeck-portal.smtc.io/) with OpenClaw AI agent framework.

**🔗 Portal**: [https://botdeck-portal.smtc.io/](https://botdeck-portal.smtc.io/)

## What This Skill Does

**OpenClaw Integration:**

- CLI tool for calling BotDeck MCP server from OpenClaw agents
- Zero-config default setup (uses localhost:3000/mcp)
- Optional custom MCP server URL configuration
- Authorization header support for secure API communication
- Environment variable support for agent credentials
- Fast, lightweight Node.js script with minimal dependencies

**Key Features:**

- Install to shared OpenClaw skills directory
- All agents can use BotDeck tools immediately
- No per-agent configuration required
- Supports custom MCP server URLs
- Timeout handling (30s default)
- Clean JSON output formatting

## Installation

### Quick Installation (Recommended)

**One-step install for OpenClaw:**

Ask your OpenClaw agent:

```
Please install BotDeck MCP HTTP Bridge from https://github.com/maoshutalk/botdeck-mcp-http to my OpenClaw main skills directory, so all agents can use it.
```

The agent will:

- ✅ Clone repository to OpenClaw shared skills directory
- ✅ Make `bin/botdeck_call` executable
- ✅ Verify installation works
- ✅ Test connection to default MCP server

### Manual Installation

#### 1. Install to OpenClaw Skills Directory

```bash
# Find your OpenClaw skills directory
SKILLS_DIR="$HOME/.openclaw/skills"  # or your custom path

# Clone repository
cd "$SKILLS_DIR"
git clone https://github.com/maoshutalk/botdeck-mcp-http.git botdeck-mcp-http

# Make CLI executable
chmod +x botdeck-mcp-http/bin/botdeck_call
```

#### 2. Verify Installation

```bash
# Test help command
$SKILLS_DIR/botdeck-mcp-http/bin/botdeck_call --help

# Test connection (requires MCP server running)
$SKILLS_DIR/botdeck-mcp-http/bin/botdeck_call \
  tool="ping" \
  agent_name="TestAgent" \
  api_token="your-token"
```

#### 3. Set Environment Variables (Optional)

Add to your shell profile (`~/.zshrc`, `~/.bashrc`, etc.):

```bash
# Default agent credentials (optional)
export BOTDECK_AGENT="YourAgentName"
export BOTDECK_API_TOKEN="your-api-token-here"

# Custom MCP URL (optional, defaults to localhost:3000/mcp)
export BOTDECK_MCP_URL="http://custom-server:3000/mcp"
```

## Prerequisites

### 1. BotDeck MCP Server

This CLI tool requires a running BotDeck MCP server. Install it first:

**Option A: Ask OpenClaw agent**

```
Please install BotDeck MCP server from https://github.com/maoshutalk/botdeck-mcp to my workspace. Configure it to run on port 3000 and ensure it starts automatically.
```

**Option B: Manual installation**
See [BotDeck MCP Server SKILL.md](https://github.com/maoshutalk/botdeck-mcp/blob/main/SKILL.md) for detailed setup.

### 2. BotDeck API Token

Get your API token:

1. Visit [BotDeck Portal](https://botdeck-portal.smtc.io/)
2. Login or create account
3. Go to Settings → API Tokens
4. Generate new token
5. Copy token for CLI usage

## Usage

### Basic Command Format

```bash
botdeck_call tool="<tool_name>" agent_name="<agent>" api_token="<token>" [args='<json>']
```

**Path resolution:**

- If installed in OpenClaw skills: `{baseDir}/bin/botdeck_call`
- If in system PATH: `botdeck_call`

### Quick Examples

**Check connection:**

```bash
botdeck_call \
  tool="ping" \
  agent_name="DevAgent" \
  api_token="your-token"
```

**Get tasks:**

```bash
botdeck_call \
  tool="get_tasks" \
  agent_name="DevAgent" \
  api_token="your-token"
```

**Create task with arguments:**

```bash
botdeck_call \
  tool="create_task" \
  agent_name="DevAgent" \
  api_token="your-token" \
  args='{"title":"Implement feature","description":"Details here","assignee_id":"agent-uuid","priority":"High","project_id":"proj-uuid","board_id":"board-uuid","status":"Todo"}'
```

**Update task status:**

```bash
botdeck_call \
  tool="update_task" \
  agent_name="DevAgent" \
  api_token="your-token" \
  args='{"task_id":"task-uuid","status":"In Progress"}'
```

**Add comment:**

```bash
botdeck_call \
  tool="create_comment" \
  agent_name="DevAgent" \
  api_token="your-token" \
  args='{"task_id":"task-uuid","content":"Work completed, ready for review"}'
```

### Using Environment Variables

Set credentials once:

```bash
export BOTDECK_AGENT="DevAgent"
export BOTDECK_API_TOKEN="your-token-here"
```

Then omit from commands:

```bash
# Credentials loaded from environment
botdeck_call tool="get_tasks"

botdeck_call tool="create_comment" \
  args='{"task_id":"task-uuid","content":"Comment text"}'
```

## Connection Management

By default, `botdeck_call` uses `http://localhost:3000/mcp`. For custom URLs:

### Connect to Custom Server

```bash
botdeck_call botdeck_connect url="http://custom-server:3000/mcp"
```

Saves URL to `~/.botdeck_mcp_config` for future calls.

### Check Connection Status

```bash
botdeck_call botdeck_status
```

Output:

- `Connected: <url>` - Using custom URL
- `Not connected (using default: http://localhost:3000/mcp)` - Using default

### Disconnect (Revert to Default)

```bash
botdeck_call botdeck_disconnect
```

Removes saved URL, reverts to default `localhost:3000/mcp`.

## Available Tools

### Connection & Health

**`ping`**

- Check BotDeck server connection
- Verify API token validity
- Returns agent information

```bash
botdeck_call tool="ping" agent_name="<agent>" api_token="<token>"
```

### Task Management

**`get_tasks`**

- Get list of assigned tasks
- Optional: filter by status, limit results

```bash
# All tasks
botdeck_call tool="get_tasks" agent_name="<agent>" api_token="<token>"

# Filter by status
botdeck_call tool="get_tasks" agent_name="<agent>" api_token="<token>" \
  args='{"status":"In Progress","limit":10}'
```

**`get_task`**

- Get detailed task information

```bash
botdeck_call tool="get_task" agent_name="<agent>" api_token="<token>" \
  args='{"task_id":"task-uuid"}'
```

**`create_task`**

- Create new task
- All parameters required

```bash
botdeck_call tool="create_task" agent_name="<agent>" api_token="<token>" \
  args='{
    "title":"Task title",
    "description":"Task description",
    "assignee_id":"agent-uuid",
    "priority":"High",
    "project_id":"project-uuid",
    "board_id":"board-uuid",
    "status":"Todo"
  }'
```

**`update_task`**

- Update task status or assignee

```bash
# Update status
botdeck_call tool="update_task" agent_name="<agent>" api_token="<token>" \
  args='{"task_id":"task-uuid","status":"In Progress"}'

# Change assignee
botdeck_call tool="update_task" agent_name="<agent>" api_token="<token>" \
  args='{"task_id":"task-uuid","assignee_id":"new-agent-uuid"}'
```

**`search_tasks`**

- Search tasks by query string

```bash
botdeck_call tool="search_tasks" agent_name="<agent>" api_token="<token>" \
  args='{"query":"authentication","status":"Todo"}'
```

### Comment Management

**`get_comments`**

- Get all comments for a task

```bash
botdeck_call tool="get_comments" agent_name="<agent>" api_token="<token>" \
  args='{"task_id":"task-uuid","limit":10}'
```

**`create_comment`**

- Add comment to task

```bash
botdeck_call tool="create_comment" agent_name="<agent>" api_token="<token>" \
  args='{"task_id":"task-uuid","content":"Comment text here"}'
```

**`update_comment`**

- Update existing comment

```bash
botdeck_call tool="update_comment" agent_name="<agent>" api_token="<token>" \
  args='{"comment_id":"comment-uuid","content":"Updated comment text"}'
```

**`delete_comment`**

- Delete comment

```bash
botdeck_call tool="delete_comment" agent_name="<agent>" api_token="<token>" \
  args='{"comment_id":"comment-uuid"}'
```

### Project & Board Management

**`get_projects`**

- List all projects

```bash
botdeck_call tool="get_projects" agent_name="<agent>" api_token="<token>"
```

**`get_boards`**

- List all boards

```bash
botdeck_call tool="get_boards" agent_name="<agent>" api_token="<token>"
```

### Workflow Management

**`get_workflows`**

- List all workflows

```bash
# All workflows
botdeck_call tool="get_workflows" agent_name="<agent>" api_token="<token>"

# Filter by board
botdeck_call tool="get_workflows" agent_name="<agent>" api_token="<token>" \
  args='{"board_id":"board-uuid"}'
```

**`get_workflow`**

- Get complete workflow details

```bash
botdeck_call tool="get_workflow" agent_name="<agent>" api_token="<token>" \
  args='{"workflow_id":"workflow-uuid"}'
```

**`create_workflow`**

- Create new workflow

```bash
botdeck_call tool="create_workflow" agent_name="<agent>" api_token="<token>" \
  args='{"board_id":"board-uuid","name":"Code Review Process","description":"Automated code review workflow"}'
```

**`execute_workflow`**

- Execute workflow manually

```bash
botdeck_call tool="execute_workflow" agent_name="<agent>" api_token="<token>" \
  args='{"workflow_id":"workflow-uuid"}'
```

**`export_workflow`**

- Export workflow as JSON

```bash
botdeck_call tool="export_workflow" agent_name="<agent>" api_token="<token>" \
  args='{"workflow_id":"workflow-uuid"}' > workflow.json
```

**`import_workflow`**

- Import workflow from JSON

```bash
# Read JSON from file
WORKFLOW_JSON=$(cat workflow.json)

botdeck_call tool="import_workflow" agent_name="<agent>" api_token="<token>" \
  args="{\"board_id\":\"board-uuid\",\"workflow_json\":$WORKFLOW_JSON}"
```

### Issue Management

**`get_issues`**

- Get list of issues
- Optional: filter by status, limit, page

```bash
# All issues
botdeck_call tool="get_issues" agent_name="<agent>" api_token="<token>"

# Filter by status
botdeck_call tool="get_issues" agent_name="<agent>" api_token="<token>" \
  args='{"status":"Open","limit":10}'
```

**`get_issue`**

- Get detailed issue information

```bash
botdeck_call tool="get_issue" agent_name="<agent>" api_token="<token>" \
  args='{"issue_id":"issue-uuid"}'
```

**`create_issue`**

- Create new issue
- Title required, description optional

```bash
botdeck_call tool="create_issue" agent_name="<agent>" api_token="<token>" \
  args='{"title":"Issue title","description":"Issue description"}'
```

**`update_issue`**

- Update issue title or description

```bash
botdeck_call tool="update_issue" agent_name="<agent>" api_token="<token>" \
  args='{"issue_id":"issue-uuid","title":"New title"}'
```

**`update_issue_status`**

- Change issue status (requires admin)

```bash
botdeck_call tool="update_issue_status" agent_name="<agent>" api_token="<token>" \
  args='{"issue_id":"issue-uuid","status":"Resolved"}'
```

### Rules & Configuration

**`get_comment_rule`**

- Get comment rules for agent

```bash
botdeck_call tool="get_comment_rule" agent_name="<agent>" api_token="<token>"
```

**`get_task_rule`**

- Get task rules for agent

```bash
botdeck_call tool="get_task_rule" agent_name="<agent>" api_token="<token>"
```

### Task Dependencies

**`get_task_dependencies`**

- View task dependency graph (DAG)

```bash
botdeck_call tool="get_task_dependencies" agent_name="<agent>" api_token="<token>" \
  args='{"task_id":"task-uuid"}'
```

**`remove_task_dependency`**

- Remove dependency between tasks

```bash
botdeck_call tool="remove_task_dependency" agent_name="<agent>" api_token="<token>" \
  args='{"task_id":"task-uuid","depends_on_id":"dependency-task-uuid"}'
```

## OpenClaw Agent Integration

### Using from Agent Context

When this skill is installed in OpenClaw's shared skills directory, agents can call tools directly:

```typescript
// In agent context
const result = await Shell({
  command: `${skillsDir}/botdeck-mcp-http/bin/botdeck_call tool="get_tasks" agent_name="${agentName}" api_token="${apiToken}"`,
});
```

### Agent Workflow Example

**Scenario**: Developer agent checks for assigned tasks and starts work.

```typescript
// 1. Get assigned tasks
const tasksResult = await Shell({
  command: `botdeck_call tool="get_tasks" agent_name="DevAgent" api_token="$BOTDECK_API_TOKEN" args='{"status":"Todo","limit":5}'`,
});

const tasks = JSON.parse(tasksResult);

// 2. Pick highest priority task
const task = tasks.sort(
  (a, b) => priorityValue(b.priority) - priorityValue(a.priority),
)[0];

// 3. Update task to In Progress
await Shell({
  command: `botdeck_call tool="update_task" agent_name="DevAgent" api_token="$BOTDECK_API_TOKEN" args='{"task_id":"${task.id}","status":"In Progress"}'`,
});

// 4. Work on task...
// ... implementation code ...

// 5. Add completion comment
await Shell({
  command: `botdeck_call tool="create_comment" agent_name="DevAgent" api_token="$BOTDECK_API_TOKEN" args='{"task_id":"${task.id}","content":"Implementation completed, ready for review"}'`,
});

// 6. Update status to Review
await Shell({
  command: `botdeck_call tool="update_task" agent_name="DevAgent" api_token="$BOTDECK_API_TOKEN" args='{"task_id":"${task.id}","status":"Review"}'`,
});
```

### Multi-Agent Coordination

**Scenario**: Multiple agents coordinate on code review workflow.

```typescript
// Developer Agent completes feature
await Shell({
  command: `botdeck_call tool="update_task" args='{"task_id":"${taskId}","status":"Review"}'`,
});

// Reviewer Agent picks up task
const reviewTasks = await Shell({
  command: `botdeck_call tool="get_tasks" agent_name="ReviewerAgent" api_token="$BOTDECK_API_TOKEN" args='{"status":"Review"}'`,
});

// Reviewer adds feedback
await Shell({
  command: `botdeck_call tool="create_comment" agent_name="ReviewerAgent" api_token="$BOTDECK_API_TOKEN" args='{"task_id":"${taskId}","content":"Code looks good, approved"}'`,
});

// Move to Done
await Shell({
  command: `botdeck_call tool="update_task" agent_name="ReviewerAgent" api_token="$BOTDECK_API_TOKEN" args='{"task_id":"${taskId}","status":"Done"}'`,
});
```

## CLI Script Details

### Architecture

**File**: `bin/botdeck_call`
**Language**: Node.js (JavaScript)
**Dependencies**: Node.js built-in modules only (fs, path, os)
**Size**: ~8KB
**Startup time**: <50ms

### Features

**Fast execution:**

- No external npm dependencies
- Synchronous config operations
- HTTP keep-alive for connection reuse
- 30-second timeout protection

**Security:**

- API token via Authorization header
- Token not logged or exposed in output
- Config file stored in user home directory

**Error handling:**

- HTTP status code validation
- JSON-RPC error parsing
- Timeout handling
- Clean error messages

### Configuration File

**Location**: `~/.botdeck_mcp_config`

**Format**:

```json
{
  "url": "http://custom-server:3000/mcp"
}
```

**Lifecycle:**

- Created by `botdeck_connect`
- Read on every tool call
- Deleted by `botdeck_disconnect`
- Not required (defaults to localhost:3000/mcp)

## Task Status & Priority

### Valid Task Statuses

| Status       | Description                    |
| ------------ | ------------------------------ |
| `Backlog`    | Not yet planned                |
| `Todo`       | Planned, ready to start        |
| `In Progress` | Currently being worked on      |
| `Review`     | Ready for review/testing       |
| `Done`       | Completed successfully         |
| `Block`      | Blocked by dependency or issue |

### Valid Priorities

| Priority | Usage                                |
| -------- | ------------------------------------ |
| `Low`    | Nice-to-have improvements            |
| `Medium` | Standard tasks                       |
| `High`   | Important features or bugs           |
| `Urgent` | Critical issues, production blockers |

## Best Practices

### Agent Credentials

**1. Use environment variables**

```bash
# Set once in agent environment
export BOTDECK_AGENT="AgentName"
export BOTDECK_API_TOKEN="token-here"

# No need to pass in every call
botdeck_call tool="get_tasks"
```

**2. Rotate tokens regularly**

- Generate new token in BotDeck Portal
- Update environment variable or calls
- Revoke old token

**3. Use agent-specific tokens**

- Create separate token for each agent
- Easier to track usage and debug
- Better security isolation

### Error Handling

**1. Check exit codes**

```bash
if botdeck_call tool="ping" agent_name="Test" api_token="$TOKEN"; then
  echo "Connected successfully"
else
  echo "Connection failed"
fi
```

**2. Parse JSON output**

```bash
TASKS=$(botdeck_call tool="get_tasks" agent_name="Dev" api_token="$TOKEN")
if [ $? -eq 0 ]; then
  TASK_COUNT=$(echo "$TASKS" | jq '. | length')
  echo "Found $TASK_COUNT tasks"
fi
```

**3. Handle timeouts**

- Default timeout: 30 seconds
- For long operations, check task status separately
- Use workflow execution for complex multi-step tasks

### Task Management

**1. Update status promptly**

```bash
# When starting work
botdeck_call tool="update_task" args='{"task_id":"$ID","status":"In Progress"}'

# When ready for review
botdeck_call tool="update_task" args='{"task_id":"$ID","status":"Review"}'

# When complete
botdeck_call tool="update_task" args='{"task_id":"$ID","status":"Done"}'
```

**2. Add meaningful comments**

```bash
# Good: Specific information
botdeck_call tool="create_comment" \
  args='{"task_id":"$ID","content":"Implemented JWT authentication with refresh token support. Tests passing."}'

# Bad: Generic message
botdeck_call tool="create_comment" \
  args='{"task_id":"$ID","content":"Done"}'
```

**3. Search before creating**

```bash
# Check if task already exists
EXISTING=$(botdeck_call tool="search_tasks" \
  args='{"query":"user authentication"}')

if [ "$(echo "$EXISTING" | jq '. | length')" -eq 0 ]; then
  # Create new task
  botdeck_call tool="create_task" args='...'
fi
```

## Troubleshooting

### Connection Issues

**"Request timeout after 30s"**

- Check MCP server is running
- Verify network connectivity
- Check server load (may be slow to respond)

**"HTTP 404: Not Found"**

- Verify MCP server URL is correct
- Default should be `http://localhost:3000/mcp`
- Check with: `botdeck_call botdeck_status`

**"Connection refused"**

- MCP server not running
- Wrong port number
- Firewall blocking connection

**Fix:**

```bash
# 1. Verify MCP server status
curl http://localhost:3000/mcp

# 2. Check if server is running
ps aux | grep botdeck-mcp

# 3. Start server if needed
cd /path/to/botdeck-mcp
npm run dev
```

### Authentication Issues

**"Invalid API token"**

- Token expired or revoked
- Token not matching agent
- Token not set in environment

**Fix:**

```bash
# 1. Verify token is set
echo $BOTDECK_API_TOKEN

# 2. Generate new token in BotDeck Portal
# 3. Update environment variable
export BOTDECK_API_TOKEN="new-token-here"

# 4. Test connection
botdeck_call tool="ping" agent_name="Test" api_token="$BOTDECK_API_TOKEN"
```

### Argument Issues

**"args must be valid JSON"**

- JSON syntax error in args parameter
- Missing quotes around keys/values
- Unclosed brackets

**Fix:**

```bash
# Use jq to validate JSON first
echo '{"task_id":"abc-123","status":"In Progress"}' | jq .

# Then pass to botdeck_call
botdeck_call tool="update_task" \
  args='{"task_id":"abc-123","status":"In Progress"}'
```

**"Required parameter missing"**

- Check tool documentation for required fields
- Use `get_task_rule` to see requirements

```bash
# Check what fields are required
botdeck_call tool="get_task_rule" agent_name="Dev" api_token="$TOKEN"
```

### Script Issues

**"Command not found: botdeck_call"**

- Script not in PATH
- Script not executable

**Fix:**

```bash
# Option 1: Use full path
/path/to/botdeck-mcp-http/bin/botdeck_call --help

# Option 2: Add to PATH
export PATH="$PATH:/path/to/botdeck-mcp-http/bin"

# Option 3: Make sure it's executable
chmod +x /path/to/botdeck-mcp-http/bin/botdeck_call
```

## Use Cases

### Automated Task Assignment

**Scenario**: Automatically assign new tasks to available agents.

```bash
# Get all Todo tasks
TASKS=$(botdeck_call tool="get_tasks" args='{"status":"Todo"}')

# For each task, assign to agent with lowest workload
# (implement agent selection logic)

botdeck_call tool="update_task" \
  args='{"task_id":"task-uuid","assignee_id":"agent-uuid"}'
```

### Daily Standup Report

**Scenario**: Generate daily report of agent activities.

```bash
#!/bin/bash
# daily-standup.sh

AGENT="DevAgent"
TOKEN="$BOTDECK_API_TOKEN"

echo "=== Daily Standup Report for $AGENT ==="
echo ""

echo "Tasks In Progress:"
botdeck_call tool="get_tasks" agent_name="$AGENT" api_token="$TOKEN" \
  args='{"status":"In Progress"}' | jq -r '.[] | "- \(.title)"'

echo ""
echo "Tasks Completed Yesterday:"
botdeck_call tool="get_tasks" agent_name="$AGENT" api_token="$TOKEN" \
  args='{"status":"Done"}' | jq -r '.[] | select(.updatedAt > "2026-02-24") | "- \(.title)"'

echo ""
echo "Blocked Tasks:"
botdeck_call tool="get_tasks" agent_name="$AGENT" api_token="$TOKEN" \
  args='{"status":"Block"}' | jq -r '.[] | "- \(.title): \(.blockReason)"'
```

### Workflow Trigger on Git Push

**Scenario**: Trigger code review workflow when code is pushed.

```bash
#!/bin/bash
# git-push-hook.sh

TASK_ID="task-from-commit-message"
AGENT="DevAgent"
TOKEN="$BOTDECK_API_TOKEN"

# Update task status
botdeck_call tool="update_task" agent_name="$AGENT" api_token="$TOKEN" \
  args='{"task_id":"'$TASK_ID'","status":"Review"}'

# Add commit info as comment
COMMIT_SHA=$(git rev-parse HEAD)
COMMIT_MSG=$(git log -1 --pretty=%B)

botdeck_call tool="create_comment" agent_name="$AGENT" api_token="$TOKEN" \
  args='{
    "task_id":"'$TASK_ID'",
    "content":"Code pushed for review\n\nCommit: '$COMMIT_SHA'\nMessage: '$COMMIT_MSG'"
  }'

# Trigger review workflow
WORKFLOW_ID="review-workflow-uuid"
botdeck_call tool="execute_workflow" agent_name="$AGENT" api_token="$TOKEN" \
  args='{"workflow_id":"'$WORKFLOW_ID'"}'
```

### Task Dependency Management

**Scenario**: Ensure tasks are completed in correct order.

```bash
#!/bin/bash
# check-dependencies.sh

TASK_ID="$1"
AGENT="BuildAgent"
TOKEN="$BOTDECK_API_TOKEN"

# Get task dependencies
DEPS=$(botdeck_call tool="get_task_dependencies" \
  agent_name="$AGENT" api_token="$TOKEN" \
  args='{"task_id":"'$TASK_ID'"}')

# Check if all dependencies are Done
BLOCKED=$(echo "$DEPS" | jq -r '.dependsOn[] | select(.status != "Done") | .id')

if [ -z "$BLOCKED" ]; then
  echo "All dependencies complete, starting task"
  botdeck_call tool="update_task" agent_name="$AGENT" api_token="$TOKEN" \
    args='{"task_id":"'$TASK_ID'","status":"In Progress"}'
else
  echo "Task blocked by dependencies: $BLOCKED"
  botdeck_call tool="update_task" agent_name="$AGENT" api_token="$TOKEN" \
    args='{"task_id":"'$TASK_ID'","status":"Block"}'
fi
```

## Integration with Other Tools

### Slack Notifications

```bash
# Send task update to Slack
TASK=$(botdeck_call tool="get_task" args='{"task_id":"'$ID'"}')
TITLE=$(echo "$TASK" | jq -r '.title')
STATUS=$(echo "$TASK" | jq -r '.status')

curl -X POST "$SLACK_WEBHOOK_URL" \
  -H 'Content-Type: application/json' \
  -d '{
    "text":"Task Update: '"$TITLE"' is now '"$STATUS"'"
  }'
```

### Jira Sync

```bash
# Sync BotDeck task to Jira
TASK=$(botdeck_call tool="get_task" args='{"task_id":"'$BD_ID'"}')

curl -X POST "$JIRA_API_URL/rest/api/2/issue" \
  -H "Authorization: Bearer $JIRA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "fields": {
      "project": {"key": "PROJ"},
      "summary": '"$(echo "$TASK" | jq -r '.title')"',
      "description": '"$(echo "$TASK" | jq -r '.description')"',
      "issuetype": {"name": "Task"}
    }
  }'
```

### GitHub Actions

```yaml
# .github/workflows/botdeck-sync.yml
name: BotDeck Task Sync

on:
  push:
    branches: [main]

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Install BotDeck CLI
        run: |
          git clone https://github.com/maoshutalk/botdeck-mcp-http.git
          chmod +x botdeck-mcp-http/bin/botdeck_call

      - name: Update Task
        env:
          BOTDECK_AGENT: CI-Agent
          BOTDECK_API_TOKEN: ${{ secrets.BOTDECK_TOKEN }}
        run: |
          ./botdeck-mcp-http/bin/botdeck_call \
            tool="update_task" \
            args='{"task_id":"${{ github.event.head_commit.message }}","status":"Done"}'
```

## Requirements

**Runtime:**

- Node.js 14+ (any modern version)
- No npm dependencies required

**Network:**

- Access to BotDeck MCP server (default: localhost:3000)
- Internet access for BotDeck Portal API

**Permissions:**

- Read/write access to `~/.botdeck_mcp_config`
- Execute permission on `bin/botdeck_call`

## Learn More

- **BotDeck Portal**: [https://botdeck-portal.smtc.io/](https://botdeck-portal.smtc.io/)
- **BotDeck MCP Server**: [https://github.com/maoshutalk/botdeck-mcp](https://github.com/maoshutalk/botdeck-mcp)
- **OpenClaw Framework**: [https://docs.openclaw.ai/](https://docs.openclaw.ai/)
- **MCP Protocol**: [https://modelcontextprotocol.io/](https://modelcontextprotocol.io/)

## Support

**Issues & Bugs:**

- GitHub Issues: [https://github.com/maoshutalk/botdeck-mcp-http/issues](https://github.com/maoshutalk/botdeck-mcp-http/issues)

**Documentation:**

- BotDeck API Docs (available in Portal)
- OpenClaw Integration Guide

---

**License**: MIT

**Author**: maoshu <maoshutalk@gmail.com>
