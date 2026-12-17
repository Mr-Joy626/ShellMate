# ShellMate

ShellMate 是一个基于 Python 的终端 AI 编程助手，支持交互式开发、非交互任务执行、多模型接入与 MCP 工具扩展。

## 功能特性

- **交互式终端界面**：基于 Textual，支持计划模式、权限确认与连续对话。
- **工具驱动的编程任务**：提供文件操作、代码检索、命令执行及任务管理等能力。
- **多模型接入**：支持 Anthropic、OpenAI 及兼容协议的模型提供方。
- **扩展与协作**：支持 MCP Server、Agent、Hooks、Skills 与 Git Worktree。
- **上下文与会话管理**：支持上下文压缩、会话持久化、文件历史和 Remote Web 模式。
- **权限控制**：按配置管理工具执行权限，并提供沙箱相关选项。

## 技术栈

Python 3.11+ · Textual · Anthropic SDK · OpenAI SDK · MCP · Pydantic · PyYAML · httpx · websockets

## 快速开始

需要 Python 3.11+ 与 [uv](https://docs.astral.sh/uv/)。

```bash
uv sync
mkdir -p .shellmate
```

在 `.shellmate/config.yaml` 中配置模型提供方：

```yaml
providers:
  - name: anthropic
    protocol: anthropic
    base_url: https://api.anthropic.com
    api_key: ${ANTHROPIC_API_KEY}
    model: claude-sonnet-4-20250514

permission_mode: default
mcp_servers: []
```

先设置 `ANTHROPIC_API_KEY` 环境变量，再启动：

```bash
uv run shellmate
uv run shellmate -p "总结当前项目结构"
uv run shellmate --mode plan
uv run shellmate --remote
```

## 项目结构

```text
shellmate/      应用源码
tests/          自动化测试
pyproject.toml  项目元数据、依赖与命令行入口
uv.lock         锁定的依赖版本
```

## 测试

```bash
uv run pytest -q
```
