---
title: "练习 1 - 自定义指令（云代理）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置要求][previous-lesson] · [下一课：Copilot 云代理 →][next-lesson]

上下文对于生成式 AI 至关重要。如果任务需要按特定方式完成，或者 Copilot 应了解背景信息，就需要确保这些上下文可以被访问。[指令文件][instruction-files]用于提供此类指导，让 Copilot 不仅理解要做什么，还理解如何完成。

在本练习中，你将：

- 了解项目上下文、编码准则和文档标准如何通过仓库级自定义指令和路径限定指令文件传递给 Copilot；
- 在 `.github/copilot-instructions.md` 中添加一项新的全仓库标准。

> [!NOTE]
> 与 VS Code 和 CLI 研讨会不同，本练习不进行前后提示对比；Copilot 云代理会在 GitHub 上异步工作。稍后审阅云代理创建的拉取请求时，会看到指令文件产生的影响。

## 指令文件

### 场景

Tailspin Toys 制定了一组开发实践准则：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应使用 TSDoc 文档注释为代码添加文档。
- 每个文件顶部应添加说明文件用途的注释块。

通过指令文件，可确保 Copilot 按照上述实践执行任务。

### 自定义指令

自定义指令用于向 Copilot 提供上下文和偏好，使其更好地理解编码风格和要求。

指令文件主要有两种：

- `.github/copilot-instructions.md`：面向仓库中每个请求的单一指令文件，用于描述项目级信息、技术栈、项目结构、最佳实践和全局准则。
- `.github/instructions/*.instructions.md`：面向特定任务或文件类型的指令文件，可用于 TypeScript、Astro、UI 组件或单元测试等。

> [!NOTE]
> Copilot Chat、Copilot CLI 和 Copilot 云代理都会在生成代码时使用仓库级指令和带 `applyTo` frontmatter 的 `*.instructions.md` 文件。

## 添加新的仓库标准

在本练习中，你会添加一项项目级规则：使用 TSDoc 文档注释说明导出的函数，并在文件顶部添加用途注释块。

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. 打开 `.github/copilot-instructions.md`。
3. 找到 **Code formatting requirements** 部分，在现有标准下方添加：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

## 提交、推送并合并指令更新

云代理会从 Issue 指向的分支读取指令，因此更改必须进入 `main` 分支才能对后续工作生效。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 中从 `custom-instructions-cloud` 创建拉取请求并合并到 `main`。

## 总结和后续步骤

你已了解指令文件如何向 Copilot 提供上下文，并添加了新的全仓库标准。下一步将[把第一个 Issue 分配给 Copilot 云代理][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
