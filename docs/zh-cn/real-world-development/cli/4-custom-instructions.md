---
title: "第 4 课：使用自定义指令指导 Copilot"
description: "探索仓库指令、添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

上下文对于生成式 AI 至关重要。[指令文件][instruction-files]不仅说明需要什么代码，还说明代码应如何构建。

在本课中，你将：

- 了解仓库指令和路径限定指令如何传递给代理；
- 更新指令文件以确保遵循编码标准；
- 查看指令文件对代码的影响。

## 场景

Tailspin Toys 制定了开发实践准则，包括：

- 注释应说明意图和非显而易见的决策；
- `db/`和 `src/lib/`中的导出函数应使用 TSDoc/JSDoc说明用途、参数和返回值；
- 可复用 Astro组件应记录 `Props`约定；
- 保留现有格式化和 lint 准则。

## 自定义指令

有两类指令文件：

- `.github/copilot-instructions.md`：每个仓库请求都会使用的项目级指令；
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务的指令。

## 更新指令文件

1. 打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting guidance**。
3. 添加：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

保存后，Copilot CLI 在会话启动时会加载新指令。

## 使用更新后的准则

1. 使用 `/exit`关闭筛选对话；会话会自动保存。
2. 在 `game-filters-cli`分支中恢复会话：

   ```bash
   copilot --resume
   ```

3. 请 Copilot 应用更新后的准则：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并审阅新生成的 TSDoc 注释。

下一步将[自定义并运行可复用的 quality-checks 技能][next-lesson]。

[instruction-files]: https://docs.github.com/copilot/how-tos/configure-custom-instructions/add-repository-instructions
[next-lesson]: ../5-agent-skills/
