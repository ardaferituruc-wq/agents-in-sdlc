---
title: "第 2 课：添加星级评分：快速获益"
description: "使用 Copilot CLI 对游戏卡片进行小改动，在转发的浏览器中审阅，并将其合并为第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在你已安装 Copilot CLI并尝试过对话，可以开始修改项目了。游戏数据中已有星级评分，但首页游戏卡片尚未显示。请代理展示现有评分、审阅更改并合并第一个拉取请求。

在本课中，你将：

- 在功能分支上开始一次聚焦的 Copilot 对话；
- 请代理对项目进行小规模修改；
- 使用 `/diff`审阅更改；
- 运行应用并在转发的浏览器中确认更改；
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 的每款游戏都可能有星级评分，详情页已显示该评分，但首页卡片只显示标题、类别、发行商和描述。本练习将让代理在每张卡片上显示现有评分。

## 开始对话并请求更改

1. 返回 Codespace。
2. 使用以下命令启动 Copilot：

   ```bash
   copilot --yolo
   ```

3. 使用 `/new`创建新会话。
4.发送以下提示：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## 审阅差异

1. 输入 `/diff`并检查每个已修改文件。
2. 确认有评分时显示数值，`starRating`为 `null`时显示 `No rating yet`。
3. 确认测试覆盖两种状态。
4. 审阅检查结果，并请 Copilot 修复失败项。

## 检查更改

请 Copilot 启动应用：

```plaintext
Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
```

端口 `4321`可用时，选择 **Open in Browser**并确认卡片按五分制显示评分。

## 创建并合并拉取请求

1. 请代理提交已审阅的修改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`创建拉取请求。
3. 审阅更改和检查。
4. 准备就绪后选择 **Merge pull request**并确认合并。
5. 使用 `/exit`退出 Copilot CLI。
6. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

你已使用 GitHub Copilot CLI 完成第一个更改：发起聚焦对话、修改游戏卡片、使用 `/diff`审阅、在浏览器中验证，并合并第一个拉取请求。

下一步将从筛选 Issue 出发，使用 Plan 和 Autopilot 模式构建更大的功能。

[previous-lesson]: ../1-install-copilot-cli/
