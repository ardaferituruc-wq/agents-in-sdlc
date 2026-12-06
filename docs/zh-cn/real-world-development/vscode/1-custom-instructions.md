---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置要求][previous-lesson] · [下一课：代理模式 →][next-lesson]

上下文对于生成式 AI 至关重要。[指令文件][instruction-files]用于向 Copilot提供项目特定的代码生成指导。

在本练习中，你将：

- 了解仓库指令和路径限定指令如何传递上下文；
- 使用现有指令生成筛选数据切片；
- 添加全仓库标准并再次运行相同提示；
- 提交指令更新和筛选切片。

> [!CAUTION]
> 生成的代码可能与设置的部分标准存在差异。Copilot具有概率性，本练习重点是观察更新指令后的行为趋势，而不是逐字符匹配输出。

## 场景

Tailspin Toys制定了开发实践准则，包括数据层需有单元测试、UI采用深色现代风格、代码使用 TSDoc文档注释，以及文件顶部包含用途说明。

通过指令文件，Copilot能够获得与这些实践相符的上下文。

## 探索现有指令

1. 打开 `.github/copilot-instructions.md`并审阅项目说明、编码标准、脚本和仓库结构。
2. 打开 `.github/instructions`并查看 Astro、Drizzle、测试等指令。
3. 打开 `.github/instructions/unit-tests.instructions.md`，确认 `applyTo`确定适用的测试文件。

## 创建分支

打开终端并创建分支：

```bash
git checkout -b custom-instructions
```

## 添加新的仓库标准

在 `.github/copilot-instructions.md`的 **Code formatting requirements**下添加：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存后再次运行相同提示，并审阅生成代码是否遵循新标准。

下一步将进入[代理模式][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
