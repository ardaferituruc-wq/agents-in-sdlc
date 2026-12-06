---
title: "练习 3 - 使用 Playwright MCP服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：代理模式][previous-lesson] · [下一课：自定义代理 →][next-lesson]

使用代理模式构建筛选功能后，应在浏览器中确认功能确实有效。可连接 Playwright MCP服务器，让 Copilot驱动真实浏览器测试功能。

在本练习中，你将：

- 了解 Model Context Protocol (MCP)及 MCP服务器；
- 添加 Playwright MCP服务器；
- 请 Copilot在浏览器中手动测试筛选功能；
- 发布分支并创建拉取请求。

## 查看 MCP配置

`.vscode/mcp.json`配置工作区可用的 MCP服务器。确认项目已包含 GitHub服务器：

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

## 添加 Playwright MCP服务器

在 `github`项旁添加 `playwright`：

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

保存文件并启动或信任服务器。

> [!NOTE]
> Playwright需要浏览器。如果 Copilot报告缺少浏览器，可运行 `npx playwright install chromium`。

## 测试筛选功能

请 Copilot打开页面、应用筛选并报告结果。审阅浏览器验证和可访问性基础检查，然后发布分支并打开 PR。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
