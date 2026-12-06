---
title: "练习 0：前置要求"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云代理练习前，需要准备环境。你将创建自己的 Tailspin Toys 仓库副本，并启动可用于编辑指令文件和审阅云代理成果的 [codespace][codespaces]。

## 设置实验仓库

你将从 [模板][template-repository]创建代码工作副本。新实例包含实验所需的全部文件。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template** 按钮，然后选择 **Create a new repository**。

    ![“Use this template”按钮](../../../_images/ex0-use-template.png)

3. 如果正在参加由 GitHub 或 Microsoft 主办的研讨会，请按照导师提供的说明操作。否则，请在可使用 GitHub Copilot 的组织中创建仓库。

    ![仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记录创建的仓库路径（**organization-or-user-name/repository-name**），后续练习会用到。

## 创建 codespace

接下来使用 codespace 完成实验。

[GitHub Codespaces][codespaces] 是一个云端开发环境，可直接在浏览器中编写、运行和调试代码，并提供功能齐全的 IDE。

1. 打开新创建的仓库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签页，然后选择 **+** 按钮创建新的 Codespace。

    ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> 后续练习会再次使用此 codespace。目前请将它保留在浏览器标签页中。

> [!NOTE]
> 本研讨会可在 codespace 或本地 [dev container][dev-containers] 中运行。两者都会提供所需的开发环境。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

你已创建实验仓库副本，并开始创建稍后与 Copilot 云代理协作使用的 codespace。

## 下一步

继续学习[练习 1：自定义指令][next-lesson]。

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
