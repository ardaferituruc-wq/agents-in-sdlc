---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

分配给云代理的任务需要持续监控。GitHub.com 的[代理页面][agents-page]会汇总所有正在运行或已完成且有关联拉取请求的代理任务。

在本课中，你将：

- 在代理页面监控云代理任务；
- 引导运行中的会话以请求额外功能。

## 审阅云代理任务

1. 打开 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 查看任务列表以及左侧和右侧面板。
3. 选择一个运行中的任务，审阅 Copilot 已执行的步骤，例如检出代码、创建环境、设置 MCP 服务器和完成任务。

> [!NOTE]
> 所列步骤会随工作状态和 Copilot 的处理方式变化。

## 引导云代理

为高对比度模式任务添加浅色模式要求：

1. 选择与添加高对比度模式相关的会话。

   ![任务控制中心中的无障碍访问会话](../../../_images/ex6-accessibility-session.png)

2. 等待会话完成设置并开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中发送：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. 按 <kbd>Enter</kbd>发送提示。
5. 注意 Copilot 如何确认并将请求纳入执行流程。

## 总结和后续步骤

你已使用代理页面监控任务并引导运行中的会话。继续学习[迭代 Copilot 的工作][next-lesson]。

[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[next-lesson]: ../5-iterating/
