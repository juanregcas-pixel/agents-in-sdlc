---
title: "练习 1 - 自定义说明（云代理）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云代理 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要采用特定方式完成，或 Copilot 应了解一些背景信息，就需要确保这些上下文可供 Copilot 使用。[说明文件][instruction-files]可以提供这类指导，让 Copilot 不仅了解您希望它做什么，还知道应该如何完成。

在本练习中，您将：

- 了解如何通过代码库自定义说明和按路径指定的说明文件，为 Copilot 提供项目上下文、编码指南和文档标准。
- 在 `.github/copilot-instructions.md` 中添加一条新的代码库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 练习不同，本练习不会使用“前后对比”提示。Copilot 云代理会异步处理 GitHub 议题，因此很难实时并排展示效果。稍后在评审云代理创建的拉取请求时，您会看到说明文件产生的影响。

## 说明文件

### 场景

Tailspin Toys 作为一家优秀的开发公司，为开发实践制定了一系列准则和要求：

- 数据层必须始终具有单元测试。
- 用户界面应采用暗色模式，并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 每个文件开头都应添加一段注释，说明文件的用途。

通过使用说明文件，您可以确保 Copilot 了解这些实践，并据此完成任务。

### 自定义说明

自定义说明可为 Copilot 提供上下文和偏好设置，帮助它更好地理解您的编码风格和要求。借助这项强大功能，您可以指定偏好的编码约定、库，以及希望添加的注释类型。您可以为整个代码库创建说明，也可以针对特定文件类型或任务创建说明。

说明文件分为两类：

- `.github/copilot-instructions.md`：每次针对该代码库发起请求时，都会将此单个说明文件发送给 Copilot。它应包含适用于大多数聊天或 CLI 请求的项目级上下文，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建的说明文件，例如 TypeScript 或 Astro 文件，也可以用于创建 UI 组件或特定类型的单元测试。

> [!NOTE]
> 在 IDE 中，这些说明文件仅用于 Copilot Chat 生成代码，不适用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云代理在生成代码时都会使用代码库级说明文件和带有 `applyTo` 前置元数据的 `*.instructions.md` 文件。
>
> 此外，Copilot 还[支持其他标准的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

关于如何创建说明文件的详细讨论超出了本工作坊的范围。不过，示例项目展示了一种有代表性的方法。总体而言：

- 将 `copilot-instructions.md` 中的内容限定为项目级指导，例如项目用途、项目结构和全局编码标准。
- 使用 `*.instructions.md` 为特定文件类型（例如单元测试、Astro 组件和数据层）或特定任务提供说明。
- 使用自然语言，让指导清晰易懂，并提供代码示例，展示应当和不应当采用的写法。

创建说明文件没有唯一正确的方法，使用 AI 也是如此。通过试验，找到适合您环境和场景的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应拥有完善的说明文件。在探索本项目中的说明文件时，您会看到用于多种任务的说明，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助您生成说明文件。不同界面提供的操作有所不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。当前界面对应的课程会在适用时介绍这些功能。
>
> 需要模板或起点？可以浏览 [awesome-copilot][awesome-copilot]，其中包含大量说明文件、自定义代理和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看本项目中的自定义说明文件

请花些时间阅读本代码库附带的说明文件：其中包括一个核心的 `copilot-instructions.md`，以及针对不同任务的多个 `*.instructions.md` 文件。您可以在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，留意项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards** 下，还可以找到嵌套的 **GitHub Actions Workflows** 指导。这些内容适用于您使用 Copilot 进行的任何交互。
3. 打开 `.github/instructions` 文件夹并浏览其中内容。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它指定了相对于代码库根目录的 glob，用于确定说明适用于哪些文件。此处的模式可匹配任何 TypeScript 测试文件，例如符合 `**/*.test.ts` 的文件。
5. 查看专门用于为本项目创建单元测试的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件末尾。留意它指向其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的说明集拆分成更小、可重复使用的文件，并提供示例供 Copilot 参考。（这些路径相对于说明文件，而不是代码库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目的编码标准，但尚未要求在代码中添加文档注释。接下来的步骤将添加 TSDoc 文档注释和文件注释标题的规则。

## 添加新的代码库标准

接下来，您将进行本练习中唯一一项编辑：添加一条项目范围的规则，要求在代码中使用 TSDoc 文档注释和文件级注释标题。云代理稍后在本练习中处理分配的议题时会应用这条规则。

编辑前，请先创建一个分支（云代理会读取议题目标分支中的说明，但仍建议单独提交更改）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。我们要将编码标准记录在此文件中，从而改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，该部分应位于第 27 行附近。请注意，其中介绍了项目的编码标准，但尚未要求添加代码文档注释，这也是生成的帮助函数没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件注释标题和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，可以在代码库级别（`.github/copilot-instructions.md`）创建全局说明，也可以使用 `*.instructions.md` 文件针对特定语言、文件类型或任务添加说明。刚添加的文档注释规则属于项目级标准，因此放在代码库级说明文件中最合适。

## 提交、推送并合并说明更新

云代理会从议题目标分支读取说明。在下一练习中将议题分配给 Copilot 时，它会从 `main` 分支创建分支，因此必须先将说明更改合并到 `main`，云代理才能使用这些说明。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。这样，云代理处理下一练习中的议题时就能读取这些说明。

> [!TIP]
> 如果希望在本工作坊中直接使用 `main`，可以跳过分支步骤并直接提交到 `main`。这里使用分支是为了模拟真实项目中的常见做法。

## 总结和后续步骤

您已了解 Copilot 如何从说明文件获取上下文，并在 `.github/copilot-instructions.md` 中添加了一条代码库级标准。在本系列的后续练习中，您会看到云代理创建的拉取请求如何遵循该标准。

接下来，请[将第一个议题分配给 Copilot 云代理][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 响应的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 说明文件和其他资源合集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
