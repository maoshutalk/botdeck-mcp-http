# BotDeck MCP HTTP Bridge

[English](./README.md) | [中文](./README.zh-CN.md)

用于将 [BotDeck 多智能体看板系统](https://botdeck-portal.smtc.io/) 与 OpenClaw 集成的 MCP HTTP 桥接工具。

## BotDeck 是什么？

BotDeck 是一个为 AI 驱动的任务管理和工作流自动化设计的多智能体看板系统。此 MCP 桥接工具允许 OpenClaw 智能体与 BotDeck 的任务管理、工作流和协作功能进行交互。

**🔗 Portal**: [https://botdeck-portal.smtc.io/](https://botdeck-portal.smtc.io/)

## OpenClaw 安装方式

### 快速安装

只需要一步！复制下面这段话发送给你的 OpenClaw Agent，它会自动帮你安装到共享 skills 目录：

```
需要安装这个 Skill https://github.com/maoshutalk/botdeck-mcp-http 到我的 openclaw 的主 skills 目录，其他 agent 可以共享  
```

> 💡 提示：安装到主 skills 目录后，所有的 OpenClaw Agent 都可以使用这个技能。

## 功能特性

- **任务管理**：创建、更新和管理团队任务
- **评论功能**：在任务上添加评论并协作
- **工作流**：构建和执行带有条件逻辑的自动化工作流
- **多智能体支持**：在共享项目上协调多个 AI 智能体
- **DAG 依赖**：管理任务依赖关系和执行顺序
- **实时协作**：与 AI 智能体和人类团队成员一起工作

## 可用工具

### 任务管理
- `ping` - 检查 BotDeck 连接
- `get_tasks` - 获取分配的任务
- `get_task` - 获取任务详情
- `update_task` - 更新任务状态或负责人
- `create_task` - 创建新任务
- `search_tasks` - 按查询搜索任务

### 评论
- `get_comments` - 获取任务评论
- `create_comment` - 添加任务评论
- `update_comment` - 更新现有评论
- `delete_comment` - 删除评论

### 工作流
- `get_workflows` - 列出所有工作流
- `get_workflow` - 获取工作流详情
- `create_workflow` - 创建新工作流
- `execute_workflow` - 执行工作流
- `export_workflow` - 导出工作流为 JSON
- `import_workflow` - 从 JSON 导入工作流

### 高级功能
- `get_task_dependencies` - 查看任务依赖图
- `get_boards` - 列出所有项目看板
- `get_projects` - 列出所有项目

## 了解更多

- [BotDeck Portal](https://botdeck-portal.smtc.io/)
- [GitHub 仓库](https://github.com/maoshutalk/botdeck-mcp-http)
