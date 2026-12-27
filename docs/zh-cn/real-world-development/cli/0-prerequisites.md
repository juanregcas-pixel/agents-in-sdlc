---
title: "第 0 课 - 先决条件"
description: "创建 Tailspin Toys 项目副本，并准备 GitHub Codespace 以参加 Copilot CLI 工作坊。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

开始 Copilot CLI 课程前，需要先完成准备工作。您将创建 Tailspin Toys 代码库的副本，并启动一个 [Codespace][codespaces]。下一课将使用其中集成的终端安装并运行 Copilot CLI。

在本课中，您将：

- 通过模板创建自己的 Tailspin Toys 项目副本。
- 创建 Codespace，并确认项目已准备就绪。

## 设置实验代码库

您将使用自己的 Tailspin Toys 项目副本。现在通过[模板代码库][tailspin-template]创建副本。新代码库包含实验所需的全部文件。

1. 在新的浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 选择 **Use this template**，然后选择 **Create a new repository**，创建自己的代码库副本。
3. 如果您参加的是由 GitHub 或 Microsoft 举办的活动，请遵循导师提供的说明。否则，可以在您有权使用 GitHub Copilot 的组织中创建新代码库。
4. 记下新建代码库的路径（`organization-or-user-name/repository-name`），稍后将在工作坊中使用。

> [!NOTE]
> 从模板创建代码库时，系统会自动为您创建一组 GitHub 议题。您将在整个工作坊中处理这些议题，无需自行创建。

使用工作坊模板的新副本。其中包含代码库说明、应用代码、测试、`quality-checks` 技能和待办事项。如果使用旧副本，请向导师确认其中包含所需文件。

## 创建 Codespace

接下来，使用 Codespace 完成本工作坊。

[GitHub Codespaces][codespaces] 是基于云的开发环境，可让您直接在浏览器中编写、运行和调试代码。它提供功能齐全的编辑器，并支持多种编程语言、扩展和工具。

1. 打开刚创建的代码库。
2. 选择 **Code**。
3. 选择 **Codespaces** 选项卡，然后选择 **Create codespace on main**。
4. 等待 Codespace 完成设置。模板会自动安装项目依赖项、Playwright Chromium 和本地数据库。
5. 如果系统询问 **Do you trust the authors of the files in this folder?**，请选择 **Trust Folder & Continue**。
6. 在代码库根目录中打开终端并启动应用：

   ```bash
   npm run dev
   ```

7. Codespaces 报告端口 `4321` 可用后，选择 **Open in Browser**，并确认 Tailspin Toys 网站可以正常加载。
8. 返回终端，按 <kbd>Ctrl</kbd>+<kbd>C</kbd> 停止开发服务器。

## 总结和后续步骤

准备工作已完成。本课中，您：

- 通过模板创建了自己的 Tailspin Toys 项目副本。
- 创建了 Codespace，并确认项目已准备就绪。

接下来，您将在 Codespace 中[安装 GitHub Copilot CLI][next-lesson]，并使用 GitHub 帐户完成身份验证。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建代码库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-install-copilot-cli/
[codespaces]: https://github.com/features/codespaces
