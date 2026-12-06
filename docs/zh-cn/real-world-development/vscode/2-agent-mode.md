---
title: "练习 2 - 使用 Copilot Agent Mode 添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，也通常涉及多个文件并需要运行测试。Copilot Agent Mode可以自主探索项目结构、协调修改、运行任务并修复发现的问题。

在本练习中，你将：

- 了解 Agent Mode如何探索项目并识别相关文件；
- 使用 Agent Mode实现跨 UI和数据层的新功能；
- 在合并前审阅更改和测试。

## 场景

随着游戏数量增加，用户需要按类别和发行商筛选。上一课已添加发行商辅助函数，本课将使用 Agent Mode完成剩余的数据层、UI和测试工作。

## 启动 Tailspin Toys网站

1. 在 Codespace中打开终端并创建筛选分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

2. 启动网站：

   ```bash
   npm run dev
   ```

3. 从终端打开 `http://localhost:4321`。

> [!NOTE]
> Codespace的本地主机链接会自动转到私有转发 URL。

## 使用 Copilot探索待办事项

1. 在 Copilot Chat中选择 **Agent**。
2. 选择可用模型。
3. 使用提示：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

审阅代理提出的更改，确认相关文件、测试及行为符合 Issue要求。
