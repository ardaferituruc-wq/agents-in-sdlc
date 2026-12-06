---
title: "练习 2 - GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

许多组织都面临技术债务：未解决的安全问题、需要更新的旧代码，以及因时间不足而搁置的功能请求。[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)可以异步更新代码和添加功能，完成后创建供人工审阅的草稿 PR。

本练习将探索：

- 为代码生成自定义环境；
- 确保操作安全；
- 明确限定任务范围的重要性；
- 将 Issue 分配给 Copilot。

## 场景

Tailspin Toys 希望解决技术债务并改善游戏发现体验。两个任务示例是：

- 为所有导出的函数添加 TSDoc 文档注释；
- 在游戏详情页中显示同类别的相关游戏，以支持用户体验验收测试。

这些任务可以委派给云代理异步执行，开发人员则可专注于其他工作。

## 将文档 Issue 分配给云代理

1. 在新浏览器标签页中打开仓库。
2. 选择 **Issues** 标签页。
3. 选择 **New issue**。
4. 选择 **Blank issue**。
5. 将标题设为 `Code lacks documentation`。
6. 将描述设为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 创建 Issue。
8. 在右侧选择 **Assign to Copilot**。

![将 Copilot 分配给 Issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 在 **Pull Requests** 标签页中打开生成的拉取请求。
11. 等待 Copilot 创建待办事项并开始工作。
12. 审阅任务清单并选择 **View session** 查看进度。

![Copilot 会话视图](../../../_images/ex4-view-session.png)

## 添加相关游戏部分

1. 再创建一个 Issue。
2. 标题设为 `Show related games on the game details page`。
3. 描述设为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

  - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
  - Show a "Related games" section on the game details page that uses the helper
  - Handle the case where a game has no related games
  - There should be unit tests created for the new helper
  - Before creating the PR, ensure all tests pass
   ```

4. 创建 Issue，并将其分配给 Copilot。

## 总结和后续步骤

你已了解云代理如何异步分配工作、设置环境并创建拉取请求。继续学习[自定义代理][next-lesson]。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
