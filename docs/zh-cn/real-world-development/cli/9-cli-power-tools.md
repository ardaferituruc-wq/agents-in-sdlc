---
title: "第 9 课：GitHub Copilot CLI中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话以及可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI提供了多种斜杠命令，可用于管理上下文、查看高级功能并配置行为。

在本课中，你将：

- 使用 `/context`和 `/compact`管理会话上下文；
- 使用 `/model`选择模型；
- 使用 `/share`导出或共享会话；
- 了解并行工作、worktree 和云委派的可选命令。

## 管理上下文

在较大任务中，模型可能达到上下文窗口上限。输入：

```plaintext
/context
```

查看令牌用量及上下文分布。可输入：

```plaintext
/compact
```

压缩对话。

切换无关任务时可使用 `/clear`或 `/new`开始全新会话。

## 选择模型

输入 `/model`查看可用模型及用量信息，然后保留当前模型或选择其他模型。

## 共享会话

`/share`可以将会话导出为 Markdown或 HTML文件、创建可共享链接或发布 GitHub gist。

发布前审阅导出内容。会话可能包含提示、回复和项目细节，不要共享团队不希望公开的仓库或对话内容。

## 可选：横向扩展或委派

- `/fleet`：在子代理间划分独立子任务并行运行；
- `/worktree`：为独立任务创建隔离 Git worktree；
- `/delegate`：将任务异步委派给 Copilot 云代理。

尝试这些命令前，请先创建范围明确的新任务，并通过正常工作流审阅结果。

下一步将[总结所学并查看后续步骤][next-lesson]。

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
