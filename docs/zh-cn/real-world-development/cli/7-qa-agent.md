---
title: "第 7 课：创建并使用 QA 代理"
description: "创建一个结合 Issue 要求、quality-checks 技能和 Playwright MCP 的 QA 自定义代理。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks`技能运行自动检查，并使用 Playwright MCP在浏览器中观察筛选体验。现在将这些能力整合到具有明确 QA 流程的自定义代理中。

在本课中，你将：

- 了解自定义代理如何使用指令、技能和 MCP工具；
- 创建并审阅可复用的质量保证档案；
- 选择 QA 代理并依据筛选 Issue审阅其发现。

## 创建 QA档案

在打开功能 PR之前，请代理创建可复用的 QA档案：

```plaintext
Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

Just create the profile for now so I can review it.
```

## 审阅档案

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 确认 frontmatter中的 `description`存在。
3. 确认档案要求从需求出发、遵循仓库指令、运行 `quality-checks`技能并使用 Playwright MCP。
4. 确认代理报告证据、修改实现代码前先询问且不得提交或创建 PR。

## 针对 Issue运行 QA

恢复筛选会话并选择 QA：

```plaintext
/agent QA
```

然后发送：

```plaintext
Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
```

审阅报告并确认实现、技能更新、QA档案、测试和验证结果已准备就绪。

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
