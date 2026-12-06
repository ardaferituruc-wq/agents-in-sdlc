---
title: "练习 4 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

[自定义代理][custom-agents-concept]是针对特定任务或领域定制的专用 AI助手。代理通过仓库 `.github/agents`中的 Markdown文件定义，可提供聚焦指令、最佳实践、编码模式和领域知识。

每个代理文件包含至少具有 `name`和 `description`的 YAML frontmatter，后接定义行为的 Markdown提示。

## 场景

Tailspin Toys致力于确保平台对所有用户可访问。设计团队希望实现可切换的高对比度模式。

## 审阅无障碍访问代理

1. 创建独立分支：

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. 打开 `.github/agents/accessibility.md`。
3. 注意 `name`和 `description`frontmatter。
4. 审阅职责、最佳实践、HTML/CSS/JavaScript示例和常见陷阱。

## 在 Copilot Chat中使用代理

1. 在 Copilot Chat的代理下拉列表中选择 **Accessibility agent**。
2. 发送：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

3. 审阅代理提出的文件编辑和差异。

下一步将[监控并引导代理工作][next-lesson]。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[next-lesson]: ../5-managing-agents/
