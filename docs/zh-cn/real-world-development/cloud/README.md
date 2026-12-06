---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 可以让 GitHub Copilot 在云端异步工作。你在 GitHub 上分配工作后，云代理会在后台探索存储库、进行更改并创建拉取请求，你则可以继续处理其他事情。

在这些练习中，你将添加云代理遵循的自定义指令，然后分配一个 GitHub Issue，让它完成工作。你还会审阅并使用自定义代理来影响其处理方式，从代理仪表板监控和引导会话，最后审阅拉取请求并迭代处理结果。

## 练习

| 练习 | 主题 | 描述 |
|----------|-------|-------------|
| [0. 前置要求][ex0] | 设置 | 创建仓库和 codespace |
| [1. 自定义指令][ex1] | 上下文 | 添加云代理遵循的自定义指令 |
| [2. 云代理][ex2] | 异步代理 | 将 Issue 分配给 Copilot 云代理 |
| [3. 自定义代理][ex3] | 专用代理 | 审阅并使用自定义代理 |
| [4. 管理代理][ex4] | 监控 | 监控并引导代理会话 |
| [5. 迭代][ex5] | 审阅 | 审阅 PR、迭代 Copilot 的工作并选择后续步骤 |

## 前置要求

参加本研讨会之前，请确认：

- [ ] 已拥有 GitHub 帐户，并开通有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 已为帐户或组织启用 Copilot 云代理

> [!TIP]
> 没有付费计划？经认证的学生可通过 [GitHub Education][callout-student-plan-education] 免费获得 GitHub Copilot。**Copilot Student** 计划包含代理、MCP、代码审阅和 Copilot CLI 功能，可用于本研讨会的所有练习。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot 云代理适用于 **Copilot Student、Pro、Pro+、Business 和 Enterprise**，不适用于 Copilot Free。使用 Copilot Business 或 Enterprise 时，管理员必须为组织启用该功能。

> [!NOTE]
> 本研讨会不涵盖 MCP。如需了解如何在 Copilot 中使用 MCP 服务器，请参阅 [CLI 研讨会](../cli/)或 [VS Code 研讨会](../vscode/)。

## 开始

**[从练习 0：前置要求开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
