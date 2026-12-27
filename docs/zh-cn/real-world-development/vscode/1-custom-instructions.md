---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要采用特定方式完成，或 Copilot 应了解一些背景信息，就需要确保这些上下文可供 Copilot 使用。您可以通过多种方式向 Copilot 提供特定上下文，其中最重要的是[说明文件][instruction-files]，它们可以为代码生成提供指导。

在本练习中，您将：

- 了解如何通过代码库自定义说明和按路径指定的说明文件，为 Copilot 提供项目上下文、编码指南和文档标准。
- 在现有说明下生成用于筛选功能的第一个数据切片（发行商辅助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的代码库级标准。
- 再次运行相同提示，观察生成的代码如何遵循新标准。
- 将说明更新和筛选功能切片提交到 `main`，以便 Copilot 在下一练习中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能不会完全遵循您设定的所有标准，因为 Copilot 具有非确定性。本练习的重点是观察更新说明后行为的*趋势*，而不是要求生成结果与示例逐字一致。

## 说明文件

### 场景

Tailspin Toys 为开发实践制定了一系列准则和要求：

- 数据层必须始终具有单元测试。
- 用户界面应采用暗色模式，并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 每个文件开头都应添加一段注释，说明文件的用途。

通过使用说明文件，您可以确保 Copilot 了解这些实践，并据此完成任务。

### 自定义说明

自定义说明可为 Copilot 提供上下文和偏好设置，帮助它更好地理解您的编码风格和要求。借助这项功能，您可以指定偏好的编码约定、库以及希望添加的注释类型。您可以为整个代码库创建说明，也可以针对特定文件类型创建说明。

说明文件分为两类：

- `.github/copilot-instructions.md`：针对代码库的每个请求都会发送此说明文件，其中应包含适用于大多数聊天或 CLI 请求的项目级上下文，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建说明，例如 TypeScript 或 Astro 文件，也可以为创建 UI 组件或新单元测试等任务提供指导。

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

创建说明文件没有唯一正确的方法，使用 AI 也是如此。通过试验，找到适合您项目的方法。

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

## 探索本项目中的自定义说明文件

请花些时间阅读本代码库附带的说明文件：其中包括一个核心的 `copilot-instructions.md`，以及针对不同任务的多个 `*.instructions.md` 文件。您可以在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，留意项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards** 下，还可以找到嵌套的 **GitHub Actions Workflows** 指导。这些内容适用于您使用 Copilot 进行的任何交互。
3. 打开 `.github/instructions` 文件夹并浏览其中内容。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它指定了相对于代码库根目录的 glob，用于确定说明适用于哪些文件。此处的模式可匹配任何 TypeScript 测试文件，例如符合 `**/*.test.ts` 的文件。
5. 查看专门用于为本项目创建单元测试的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件末尾。留意它指向其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的说明集拆分成更小、可重复使用的文件，并提供示例供 Copilot 参考。（这些路径相对于说明文件，而不是代码库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目的编码标准，但尚未要求在代码中添加文档注释。接下来的步骤将添加 TSDoc 文档注释和文件注释标题的规则。

## 为更改创建分支

遵循最佳实践，为更改创建一个分支。

1. 返回上一练习中使用的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux），打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新说明*之前*使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始新对话。不同练习使用的模式和模型可能不同，相关步骤会在适用时说明。

为了观察自定义说明的效果，先在当前说明文件下发送提示。稍后更新说明后，再次发送相同提示并比较差异。

1. 关闭之前练习中打开的编辑器标签页，确保 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放在哪里。
3. 在 Chat 视图的代理下拉列表中选择 **Agent**，以便 Copilot 应用文件更改。

   ![显示 Chat 视图中代理选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时更改辅助函数文件和测试。
6. 注意生成的辅助函数是有类型的函数：它将 `db` 客户端作为第一个参数，并返回有类型的发行商数组。这是 `.github/instructions/drizzle.instructions.md` 中的数据层约定所要求的，该文件适用于 `src/lib/*.ts`。
7. 注意生成的代码**缺少** TSDoc 文档注释和文件级注释标题。

> [!CAUTION]
> Copilot 具有概率性，因此即使没有相关要求，它也可能添加文档注释。如果发生这种情况也没有问题；本练习重点仍然是观察更新说明后行为的一致性变化。

## 添加新的代码库标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在将编码标准记录在此文件中，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，该部分应位于第 27 行附近。注意其中记录了项目编码标准，但尚未要求添加代码文档注释，这也是生成的辅助函数没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件注释标题和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，可以在代码库级别（`.github/copilot-instructions.md`）创建全局说明，也可以使用 `*.instructions.md` 文件针对特定语言、文件类型或任务添加说明。刚添加的文档注释规则属于项目级标准，因此放在代码库级说明文件中最合适。

## 再次发送提示并观察更改

1. 返回 Copilot Chat 并选择 **New Chat**，清除当前对话内容。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 聚焦于正确文件。
3. 发送与之前**相同的提示**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意现在生成的文件开头包含类似以下的注释：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 注意现在生成的函数包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

您已引导 Copilot 遵循新的项目标准，并将其应用于实际代码；下一练习将继续使用这些代码。

## 提交说明并推送分支

说明文件与代码库中的其他文件一样，需要通过源代码管理进行维护。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux），打开新终端。
2. 在终端中运行以下命令，确认说明更新和辅助函数更改均已存在：

   ```bash
   git status
   ```

3. 在终端中暂存并提交说明更新以及 Copilot 为辅助函数基础代码所做的所有更改：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他支持性更改（例如测试），也请添加这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 在终端中将分支推送到代码库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支已推送，可以创建拉取请求并将其关联到待办事项中的文档标准议题。您可以手动完成，也可以让 Copilot 使用已连接到项目的 GitHub 工具代为创建 PR。接下来要求 Copilot 查找议题、创建用于关闭该议题的 PR，然后合并它。

> [!NOTE]
> 这是第一次让 Copilot 代表您在 GitHub 上执行操作。项目模板已将 GitHub 工具连接到工作区，无需额外设置。Copilot 首次使用工具时，VS Code 可能会提示您登录 GitHub。按照提示完成操作。后续课程将介绍此连接方式，即 Model Context Protocol。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确保在代理选择器中选择了 **Agent**。
3. 要求 Copilot 查找与更新说明文件有关的议题，并根据当前分支创建 PR，同时说明说明更新和新增的发行商辅助函数基础代码：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 将开始查找议题并创建 PR。
5. 当 Copilot 提示您 **Allow** 它代表您执行 GitHub 操作时，请先检查命令，然后酌情选择 **Allow**。
6. 创建 PR 后，使用以下提示要求 Copilot 合并 PR 并将本地分支切回 `main`：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当 Copilot 提示您 **Allow** 它执行 GitHub 操作和 shell 命令时，请先检查命令，然后酌情选择 **Allow**。

现在，您已借助 GitHub Copilot 创建并合并拉取请求！

## 总结和后续步骤

您已了解 Copilot 如何从本项目的说明文件获取上下文，并在 VS Code 中使用 Copilot Chat 完成以下工作：

- 发送代码生成提示，并观察 Copilot 在*现有*说明下生成的内容。
- 在 `.github/copilot-instructions.md` 中添加新的代码库级标准。
- 再次发送相同提示，观察生成的代码如何遵循新标准。
- 将说明更新和辅助函数基础代码提交到 `main`，为下一练习做好准备。

接下来，您将通过[代理模式][next-lesson]应用这些说明，让 Copilot 在整个代码库中添加新功能。

## 资源

- [用于自定义 GitHub Copilot 的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义说明][personal-instructions]
- [Awesome Copilot — 说明文件和其他资源合集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
