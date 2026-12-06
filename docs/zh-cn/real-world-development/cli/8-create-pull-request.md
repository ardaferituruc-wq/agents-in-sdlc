---
title: "第 8 课：创建并合并功能 PR"
description: "一起审阅筛选功能、指令、技能更新、QA档案和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、QA档案和测试已保存在同一分支上。现在一起审阅并打开拉取请求。本课使用 **Agent Merge**管理合并流程。

在本课中，你将：

- 了解 Agent Merge及其合并生命周期；
- 检查完整功能和验证证据；
- 创建筛选 PR；
- 审阅后启用 Agent Merge并确认合并。

## 使用 Agent Merge管理 PR

1. 返回 Codespace。
2. 输入 `/agent`并选择 **Default**。
3. 输入 `/pr create`创建 PR。
4. 输入 `/pr agentmerge`启用 Agent Merge。
5. 代理会监控 PR的持续集成。全部成功后会执行合并。

> [!IMPORTANT]
> Agent Merge不会绕过必需批准、分支保护、合并队列、仓库设置或权限。如果合并受阻，请阅读报告原因，并在仓库允许时手动完成已审阅的合并。

下一步将[探索其他 Copilot CLI斜杠命令][next-lesson]。

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
