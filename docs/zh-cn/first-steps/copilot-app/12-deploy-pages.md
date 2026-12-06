---
title: "第 12 课：使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot 应用配置 Pages 工作流、审阅拉取请求并验证已上线的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages 为 Space Quiz 提供公开访问地址。Copilot 可以准备工作流并指导部署，但仍由你负责审阅变更并确认网站已上线。

在本课中，你将：

- 请 Copilot 配置 GitHub Pages 部署。
- 在合并前审阅工作流和拉取请求。
- 跟踪部署并验证已发布的网站。

## 场景

Space Quiz 已经位于 GitHub 仓库中，但需要一种简单的方式供用户体验。使用 GitHub Pages 发布这个单文件网站后，无需服务器或运行时依赖即可通过公开 URL 访问。

## 请 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。在发送提示前，请审阅批准设置和目标仓库。启用 **Approve all** 后，不应期待额外的确认提示。

在 `space-quiz` 的 Copilot 应用会话中发送以下提示：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审阅工作流和拉取请求

1. 确认仅在仓库尚未包含 README 时才添加 README。
2. 审阅拉取请求中的变更，包括工作流的构建和部署步骤、触发器及权限。
3. 确认工作流从默认分支部署，而不是从尚未合并的拉取请求部署。
4. 请求所需修正并审阅更新后的差异。授权合并前，请等待必需的拉取请求检查通过。

## 授权合并和部署

> [!WARNING]
> 以下提示授权代理合并已审阅的拉取请求、修改仓库的 Pages 设置并发布网站。请只在完成审阅并确认仓库和拉取请求后发送。批准设置可能允许这些操作而无需再次确认。

将 `<PR_NUMBER>` 替换为已审阅拉取请求的编号，然后发送这个独立提示：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段图：已合并的 space-quiz 拉取请求；成功运行的 GitHub Actions Deploy website，其中包含 Build website、Upload artifact 和 Deploy to Pages 步骤；以及位于 yourname.github.io/space-quiz/ 的已上线 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟踪 GitHub Actions 部署运行直至成功。
2. 打开报告的 URL，并确认 Space Quiz 已加载。

如果代理无法启用 Pages 或合并拉取请求，请按照其提供的具体说明操作。只有部署成功且实时网站能够加载，才可将任务视为完成。

## 总结和后续步骤

现在，Space Quiz 已作为实时网站可用，并且你已验证部署，而不是只依赖代理的报告。继续学习[第 13 课：审阅和后续步骤][next-lesson]。

[next-lesson]: ../13-review/
