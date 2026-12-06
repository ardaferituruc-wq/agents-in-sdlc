---
title: "练习 3 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

[自定义代理][custom-agents-concept]是针对特定任务或领域定制的专用 AI 助手。代理通过仓库的 `.github/agents` 文件夹中的 Markdown 文件定义，可提供聚焦指令、最佳实践、编码模式和领域知识。团队可以把无障碍访问、安全或测试方面的专业知识编入可复用代理。

每个代理文件都包含至少具有 `name` 和 `description` 的 YAML frontmatter，后接定义行为和指令的 Markdown提示。

### 自定义代理与代理技能

自定义代理是执行工作的“worker”，而代理技能是可供调用的工具。自定义代理拥有自己的上下文窗口，并可编排技能或其他代理。

> [!NOTE]
> 作者没有唯一的正确方式；应针对具体环境和场景测试并迭代。

## 场景

Tailspin Toys 致力于确保所有用户都能使用平台。设计团队希望实现可切换的高对比度模式，并要求使用自定义代理加快实现。

## 审阅无障碍访问自定义代理

仓库中已经提供了无障碍访问代理。

1. 打开 `.github/agents/accessibility.md`。
2. 注意包含 `name` 和 `description` 的 YAML frontmatter。

> [!CAUTION]
> 自定义代理要求使用 `name` 和 `description` frontmatter。

## 创建并分配 Issue

1. 打开仓库中的 **Issues** 标签页。
2. 选择 **New issue**，再选择 **Blank issue**。
3. 标题设为 `Add high contrast mode to website`。
4. 描述设为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. 创建 Issue。
6. 在右侧选择 **Assign to Copilot**。
7. 从自定义代理列表中选择 **Accessibility agent**。

   ![选择无障碍访问代理](../../../_images/ex5-select-custom-agent.png)

8. 选择 **Assign**。

## 总结和后续步骤

你已了解自定义代理如何把团队的专业知识和标准固化为可复用代理。继续学习[监控和管理代理会话][next-lesson]。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[next-lesson]: ../4-managing-agents/
