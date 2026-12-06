---
title: "第 6 课：使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[Model Context Protocol (MCP)][mcp-blog-post]让 AI 代理可以与外部工具和服务通信。MCP 服务器充当代理与工具之间的桥梁。

在本课中，你将：

- 了解 MCP以及 Copilot CLI 如何使用它；
- 在尚未配置时添加 Playwright MCP服务器；
- 请代理驱动浏览器并探索筛选功能。

## 添加 Playwright MCP服务器

在 Copilot CLI 中输入：

```plaintext
/mcp add
```

1. 名称输入 `playwright`。
2. 服务器类型选择 **STDIO**。
3. **Command**中输入：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

4. 保存并退出 MCP 对话框。

## 使用 Playwright 探索功能

发送提示：

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

Copilot 将启动应用、使用 Playwright 与网站交互、停止服务器并报告结果。审阅报告以确认一切符合预期。

下一步将[创建 QA 自定义代理][next-lesson]。

[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[next-lesson]: ../7-qa-agent/
