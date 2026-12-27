---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要先完成准备工作。您将创建 Tailspin Toys 代码库的副本、启动一个用于工作的 [Codespace][codespaces]，并确认 GitHub Copilot Chat 已在编辑器中正常运行。

## 设置实验代码库

要创建代码副本，请使用[模板][template-repository]创建一个实例。新实例包含实验所需的全部文件，后续练习都将在此代码库中完成。

1. 在新的浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验代码库页面上选择 **Use this template** 按钮，然后选择 **Create a new repository**，创建自己的代码库副本。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果您参加的是由 GitHub 或 Microsoft 举办的活动，请遵循导师提供的说明。否则，可以在您有权使用 GitHub Copilot 的组织中创建新代码库。

    ![输入代码库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下新建代码库的路径（**organization-or-user-name/repository-name**），稍后将在实验中使用。

> [!NOTE]
> **待办事项已准备就绪**
>
> 从模板创建代码库时，系统会自动为您创建一组 GitHub 议题。您将在整个工作坊中处理这些议题，无需自行创建。

## 创建 Codespace

接下来，使用 Codespace 完成本实验练习。

[GitHub Codespaces][codespaces] 是基于云的开发环境，可让您直接在浏览器中编写、运行和调试代码。它提供功能齐全的 IDE，并支持多种编程语言、扩展和工具。

1. 打开刚创建的代码库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 选项卡，然后选择 **+** 按钮创建新的 Codespace。

    ![创建新的 Codespace](../../../_images/ex0-create-codespace.png)

创建 Codespace 需要几分钟，不过仍比手动安装所有服务快得多。等待期间，可以探索 GitHub Copilot 的其他功能，接下来我们会介绍这些功能。

> [!CAUTION]
> 您将在后续练习中返回此 Codespace。现在先不要关闭浏览器标签页。

> [!NOTE]
> 本工作坊可在 Codespace 或本地[开发容器][dev-containers]中运行，两者都已安装顺利完成练习所需的先决条件。如果希望在本地运行，请在 VS Code 中打开克隆的代码库，并在出现提示时选择 **Reopen in Container**。VS Code 将构建与 Codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 使用 GitHub Copilot Chat 和代理模式

若要在 IDE 中使用 GitHub Copilot Chat 代理模式，需要安装 GitHub Copilot Chat 扩展。如果您使用的是 GitHub Codespace，通常已经安装了该扩展。

> [!TIP]
> 如果尚未安装 GitHub Copilot Chat 扩展，可以从 [Visual Studio Code Marketplace 安装][copilot-chat-extension]。也可以在 Visual Studio Code 中打开“扩展”视图，搜索 **GitHub Copilot Chat**，然后选择 **Install**。

安装扩展后，可能还需要使用 GitHub 帐户进行身份验证才能启用它。

1. 返回 Codespace。
2. 如果编辑器右侧没有显示 Copilot Chat，请选择 Codespace 顶部的 **Copilot Chat** 图标。
3. 在 Copilot Chat 窗口中输入类似 “Hello world” 的消息并按 Enter。这会启动 Copilot Chat。
4. 如果尚未通过身份验证，系统会提示您登录 GitHub 帐户。按照说明完成身份验证。

    ![Copilot Chat 身份验证提示示例](../../../_images/ex1-copilot-authentication.png)

5. 完成身份验证后，Copilot Chat 窗口应会显示出来。

## 总结

恭喜，您已创建实验代码库的副本！您也已开始创建 Codespace，接下来会在其中编写代码。

## 下一步

现在开始让 Copilot 工作。请继续学习[练习 1 - 自定义说明][next-lesson]，教 Copilot 遵循项目约定。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建代码库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
