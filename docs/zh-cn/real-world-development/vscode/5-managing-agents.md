---
title: "练习 5 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义代理][previous-lesson] |
|:--|

Agent Mode会自主探索代码库、提出并应用更改、运行命令。Copilot Chat会实时显示工具调用和文件编辑，供你审阅并引导。

在本练习中，你将：

- 实时监控无障碍访问代理；
- 审阅并接受或拒绝文件编辑；
- 在会话中添加浅色模式切换。

## 监控 Copilot进度

1. 返回 Copilot Chat。
2. 滚动查看代理读取的文件、运行的命令和提出的编辑。
3. 对差异选择 **Keep**接受或 **Undo**撤销。
4. 使用 **Files changed**查看完整工作集。
5. 如果工具调用请求权限，只批准你能接受的命令。

## 引导代理添加浅色模式

发送后续提示：

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

审阅新差异，可使用 **Keep**或 **Undo**。需要纠正方向时，发送明确的后续提示或选择 **Stop**。

## 审阅工作集

提交前：

1. 打开 VS Code的 **Source Control**视图。
2. 审阅所有更改文件。
3. 确认无障碍模式包含 ARIA属性、键盘导航、语义化 HTML和 local storage持久化。
4. 满意后暂存并提交。

下一步将把无障碍访问工作发布为拉取请求并审阅。[下一课][next-lesson]。

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
