---
title: "第 10 课：总结和后续步骤"
description: "回顾 Copilot CLI工作流、两个拉取请求、可复用定制和进一步资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在持续的 Tailspin Toys工作流中使用了 GitHub Copilot CLI：

- 准备 Codespace、安装 Copilot CLI并探索项目；
- 添加星级评分并合并第一个拉取请求；
- 从筛选 Issue出发，在 Plan中规划、在 Autopilot中构建；
- 更新指令和 quality-checks技能；
- 使用 Playwright MCP验证浏览器行为；
- 创建 QA 自定义代理并审阅结果；
- 使用 Agent Merge处理筛选 PR；
- 掌握上下文、模型、共享和云委派等斜杠命令。

## 已交付的内容

研讨会包含两个 PR：

1. **星级评分**：在游戏卡片上显示现有 `starRating`和明确的未评分状态。
2. **筛选和质量工作流**：实现筛选，更新指令，定制 quality-checks报告，创建 QA档案，并包含相关测试。

## 验证方式

应从多方面验证代码：自动化测试、浏览器检查和 MCP浏览器探索。审阅实际代码和证据，不要只依赖代理摘要。

## 最佳实践

- 给 Copilot提供的上下文和工具会影响结果；
- 指令定义标准，技能描述可重复任务，自定义代理定义专用角色，MCP服务器连接外部工具；
- 根据任务选择 **Plan**、**Interactive**或 **Autopilot**模式；
- 为日常修改选择更快的模型，为复杂工作选择更强的模型；
- 清楚说明要构建什么、为什么以及如何实现。

## 后续步骤

持续使用工具并与团队分享学习成果。可继续探索可选的 [Foundry Backer Concierge 系列][foundry]，或比较 [VS Code研讨会][vscode]、[GitHub Copilot 应用研讨会][app]和 [Copilot 云代理研讨会][cloud]。

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
