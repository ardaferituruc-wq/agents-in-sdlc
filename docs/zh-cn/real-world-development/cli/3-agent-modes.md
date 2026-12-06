---
title: "第 3 课：代理模式：Plan 和 Autopilot"
description: "使用 Plan 约定方案，使用 Autopilot 实现筛选功能，并在 Interactive 模式中审阅结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

较大的更改需要更完善的流程。GitHub Copilot CLI 遵循团队现有开发流程，确保构建正确的功能并经过验证。

在本课中，你将：

- 从 GitHub Issue 开始新的 Copilot 对话；
- 在 Plan 模式中明确需求；
- 在 Autopilot 模式中实现功能；
- 审阅代码并在转发的浏览器中验证。

## 场景

Tailspin Toys 的目录不断扩大，访问者需要按类别和发行商筛选游戏。Issue 描述了功能，但类别组合等细节应在编码前确定。

## 对话模式

对话模式控制代理的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换：

- **Interactive**：代理提出更改并等待输入。
- **Plan**：代理先创建计划，不得编辑项目文件。
- **Autopilot**：代理自主编写代码、运行测试并迭代直至任务完成。

先在 Plan 模式中审阅计划，再使用 Autopilot 实现。

## 从 Issue 开始

1. 返回 Codespace并确认星级评分 PR 已合并。
2. 更新 `main`并创建筛选分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

3. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

4. 按 <kbd>Tab</kbd>两次打开 **Issues** 标签页。
5. 按 <kbd>A</kbd>显示所有 Issue。
6. 选择标题为 **Allow users to filter games by category and publisher**的 Issue。
7. 按 <kbd>C</kbd>将 Issue 添加到提示并返回 **Session**。

## 规划筛选功能

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan 模式。
2. 在 Issue 引用后发送：

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. 审阅计划，并请 Copilot 修正不符合决策的部分。

> [!NOTE]
> Copilot 是概率性工具；所生成的具体代码可能与示例不同，应审阅行为和要求，而不是追求完全一致的实现。
