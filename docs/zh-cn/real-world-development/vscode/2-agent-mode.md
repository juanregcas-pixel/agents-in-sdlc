---
title: "练习 2 - 使用 Copilot 代理模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行测试等操作。开发人员一般需要查找相关文件、进行修改、运行测试、调试、找出遗漏的文件并再次修改，如此反复。

这时就可以使用 Copilot 代理模式。

Copilot 代理模式可以在 IDE 中更自主地工作。它的行为类似开发人员：先探索现有项目结构，执行必要的更新，运行测试等任务，并自动修复发现的问题。接下来了解如何使用代理模式为网站添加新功能。

> [!NOTE]
> 尽管名称相似，代理模式和云代理适用于两种不同的体验。代理模式在 IDE 中执行任务，便于快速反馈和交互；云代理则像团队成员一样异步工作，通过议题和拉取请求与您协作。

在本练习中，您将了解：

- Copilot 代理模式如何探索项目、识别相关文件并协调更改。
- GitHub Copilot 代理模式如何在 UI 和数据层中实现新功能。
- 如何在将 Copilot 代理模式生成的更改合并到代码库之前评审代码和测试。

## 场景

随着游戏列表不断增长，您希望用户可以按类别和发行商筛选。上一练习已添加发行商辅助函数；现在将使用 Copilot 代理模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

进行更改前，先探索 Tailspin Toys 网站，了解其当前功能。

该网站是一个以开发者为主题的桌游众筹平台，允许用户浏览游戏列表并查看游戏详情。网站是单体 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在前置元数据中直接查询本地 SQLite 数据库，不使用独立后端 API 或客户端 UI 框架。可重复使用的数据访问辅助函数位于 `src/lib/` 中；交互功能则通过使用标准 DOM API 的轻量级 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单个 Astro 开发服务器。请按以下步骤在 GitHub Codespace 中运行：

1. 返回 Codespace。上一练习完成后，当前应处于 `main` 分支。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux），在 Codespace 中打开新终端。
3. 更新 `main`，并为筛选工作创建分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似以下的 URL 提示：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现提示，询问您是否要为 `http://localhost:4321` 打开浏览器窗口，请选择 **x** 关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后在终端中选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 中，从终端选择 localhost URL 会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往 Codespace 的专用隧道，您的 Web 服务器现已通过隧道提供服务。

### 探索网站

网站运行后，可以浏览其功能。主要功能包括：

- **主页：** 显示桌游列表，包括标题、图像和描述。
- **游戏详情页：** 选择游戏后会打开详情页，显示标题、描述、发行商和类别等信息。

## 使用 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始新对话。不同练习使用的模式和模型可能不同，相关步骤会在适用时说明。

网站的初始实现已可以正常运行，但我们希望添加新功能。先查看待办事项。使用模板设置项目时，系统已自动为您创建一组议题；现在要求 GitHub Copilot 显示这些议题。

1. 在 Chat 视图的代理下拉列表中选择 **Agent**。**Agent** 代理可以自主规划并修改多个文件、运行终端命令和调用工具。

   ![显示 Chat 视图中代理选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并未表示偏好任何特定模型。构建本工作坊时使用了 Claude Sonnet 4.5，因此将其列入说明，以期让代码建议相对一致并提供良好体验。不过，大型语言模型具有概率性，您看到的建议可能与示例不同。这完全正常且符合预期。

> [!NOTE]
> 由于大型语言模型具有概率性，Copilot 可能使用不同的 MCP 命令，但仍应能够完成任务。

3. 向 Copilot 发送以下提示，询问待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，运行列出所有议题的命令。
5. 评审生成的议题列表。

请注意，Copilot 还根据它认为对用户最有帮助的程度为待办事项排序。

## 查看说明文件

让代理生成代码之前，先查看用于向 Copilot 提供上下文的说明文件。我们将使用[用户界面 (UI) 说明][ui-instructions]，其中包含如何为网站添加功能的指导。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 留意文件中关于如何添加功能的总体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 指向多种文件类型专用说明的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 说明文件可以引用其他说明文件和项目中的文件。路径相对于说明文件所在位置，因此可以重复利用内容、将复杂说明拆分成较小部分，并提供示例和模板。

## 实现筛选功能

完成筛选至少需要对应用进行三项独立更新：

- 在数据层（`src/lib/`）中添加或完善剩余筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页以加入筛选 UI。

此外，将所有内容合并到代码库之前，测试必须运行并通过。Copilot 代理模式可以为您完成这些任务！现在开始添加功能。

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 **ui** 说明文件。

   ![选择 UI 说明文件的示例屏幕截图](../../../_images/ex3-select-instructions-file.png)

3. 确认已在 Chat 视图的代理下拉列表中选择 **Agent**。

   ![显示 Chat 视图中代理选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 确认当前模型仍为 **Claude Sonnet 4.5**。
5. 使用以下提示，要求 Copilot 根据待办事项中的相关议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何先探索项目并查找与所需功能相关的文件，包括数据层辅助函数、UI 和测试，然后修改文件并运行测试。

   ![Copilot 正在探索项目文件的屏幕截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 将执行多项任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂程度，这可能需要几分钟。过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，您会看到所有更改对应的 **Keep** 或 **Undo** 按钮；工作进行期间无需选择这些按钮。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 面板中要求用户确认是否运行测试的对话框屏幕截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，也可能会看到一些测试失败。这没有问题！Copilot 会在生成代码和运行测试之间反复迭代，直到完成任务并且未发现错误。

   ![Copilot 代理模式完整 Chat 会话的屏幕截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 请务必评审 Copilot 或任何 AI 工具生成的代码。

10. 返回网站所在的浏览器，探索新功能。
11. 确认一切正常并完成代码评审后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习介绍了如何使用 GitHub Copilot 代理模式为 Tailspin Toys 网站添加新功能。您了解了以下内容：

- GitHub Copilot 代理模式如何在 UI 和数据层中实现新功能。
- Copilot 代理模式如何探索项目、识别相关文件并协调更改。
- 如何在将 Copilot 代理模式生成的更改合并到代码库之前评审代码和测试。

接下来，使用 [Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 扩展探索练习 — 实现分页

随着游戏列表不断增长，需要添加分页功能。使用本练习中学到的技能，要求 Copilot 更新网站并实现分页。编写提示时可以考虑以下内容：

- 遵循现有最佳实践，包括使用现有说明文件。
- 考虑分页方式：允许用户选择每页条目数，还是使用固定值。
- 编写提示时，提供 Copilot 所需的指导，确保实现符合预期。
- 您可能需要与 GitHub Copilot 多次迭代，要求它进行更改并提供上下文。这是使用 Copilot 的正常方式！

## 资源

- [Copilot ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的代理模式][vs-code-agent-mode]

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
