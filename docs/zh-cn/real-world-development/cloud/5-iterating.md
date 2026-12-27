---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 评审工作成果

在本实验中，您与 GitHub Copilot 一起完成了多个任务，以改善用户体验并添加功能。您让 Copilot 为代码添加文档、为设计团队创建可迭代改进的相关游戏功能，并实现包括高对比度和浅色模式切换在内的无障碍功能。接下来，我们将查看代码更改，并在必要时向 Copilot 提供反馈，以改进其工作成果。

### 场景

如前所述，引入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要评审生成的代码，并遵循正常的 DevOps 流程。因此，在为团队其他成员启用评审功能前，我们先评审 GitHub Copilot 为文档、相关游戏功能和无障碍功能创建的建议。

## 安全性与 GitHub Copilot 云代理

由于 Copilot 云代理会在无人监督的情况下异步执行任务，因此系统设置了一些安全限制，确保操作安全：

- Copilot 只能读取代码库，并且仅能写入它将用于提交代码的分支。
- 云代理在 GitHub Actions 中运行，并会创建独立的临时工作环境。
- 任何 GitHub Actions 工作流都必须先由人工批准才能运行。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也不例外。

## 评审生成的文档

首先，通过 GitHub.com 上的标准 PR 界面，查看 GitHub Copilot 云代理创建的第一个拉取请求（PR），其中添加了代码文档。

> [!NOTE]
> 查看 PR 时，您可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为默认情况下 Copilot 对包括外部 MCP 服务器调用在内的外部资源访问受到限制。您可以根据需要[自定义或禁用 Copilot 云代理防火墙][agent-firewall]。

1. 返回 github.com 上的代码库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation** 或更具体的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会包含 **[WIP]** 标记。此时请等待 Copilot 完成任务，这可能需要几分钟。您可以休息片刻，或回顾一下学到的内容。

4. 拉取请求准备就绪后，选择 **Files changed** 选项卡并评审更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看更新后的代码，其中包含新添加的 TSDoc 文档注释和其他文档。实际更改内容会有所不同。

    查看时，留意 TSDoc 文档注释、TypeScript 约定和文件注释标题。这些要求来自您在练习 2 开始时查看的自定义说明文件。

6. 评审更新并确认没有问题后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果工作流正在等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)
9. 您应该会看到工作流已在拉取请求的检查区域中排队。如果一切正常，单体 Astro 应用的项目检查应全部通过。此过程可能需要几分钟。

## 向 GitHub Copilot 请求更改

与 Copilot 协作处理拉取请求并不是单向的。您可以像提及团队其他成员一样，在拉取请求评论或代码行内评论中提及 Copilot。Copilot 会读取这些评论，并启动新会话来处理请求。由于生成结果具有非确定性，无法提供固定的提示文本。您可以要求 Copilot 做出以下改进：

- 在每个代码文件顶部添加简要说明文件用途的注释标题。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用结构。

1. 添加评论，请求改进生成的文档，并像提及其他用户一样提及 **@copilot**。您可以从以上建议中选择一项，也可以提出其他与代码库文档有关的要求。
2. 选择 **View Session**，观察 Copilot 如何执行工作。请注意，它会启动新会话来完成更新。
3. 选择 **Back to pull request**，返回拉取请求。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，您应该会看到拉取请求中出现新的提交。
5. 选择 **Files changed** 选项卡，评审更改。

您可以继续迭代，直到满意为止。完成后，可以将 PR 从草稿状态改为准备评审，然后合并。

![将 PR 转为准备评审状态](../../../_images/ex7-ready-for-review.png)

## 评审相关游戏功能

现在返回 Copilot 为解决“在游戏详情页显示相关游戏”议题创建的 PR。

1. 返回 GitHub.com 上的代码库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Show related games on the game details page** 或更具体的 PR。
4. 选择 **Files changed** 选项卡，评审生成的代码。
5. 评审更新并确认没有问题后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流正在等待批准。
7. 如果工作流正在等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)
8. 您应该会看到工作流已在拉取请求的检查区域中排队。如果一切正常，单体 Astro 应用的项目检查应全部通过。此过程可能需要几分钟。
9. **可选：** 您可以在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace 中的终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！与之前一样，您可以通过迭代要求 Copilot 更新结果。例如，可以要求它调整显示的相关游戏数量，或添加文件注释标题和 TSDoc 文档注释（请记住，分配此任务时您还没有更新自定义说明）。与之前一样，可以在 **Conversation** 选项卡中添加评论来提出这些要求，Copilot 会读取评论并启动新会话。

## 评审无障碍功能

最后，评审使用无障碍自定义代理实现的功能。此 PR 应同时包含您在练习 3 中分配的高对比度模式，以及在练习 4 的代理控制台中要求添加的浅色模式。

1. 返回 GitHub.com 上的代码库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Add high contrast mode to website** 或更具体的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会包含 **[WIP]** 标记。此时请等待 Copilot 完成任务，这可能需要几分钟。

4. 选择 **Files changed** 选项卡，评审生成的代码。
5. 查看实现，特别留意：
   - 用于切换模式的切换 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 评审更新并确认没有问题后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果工作流正在等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)
9. 您应该会看到工作流已在拉取请求的检查区域中排队。如果一切正常，单体 Astro 应用的项目检查应全部通过。此过程可能需要几分钟。
10. **可选：** 您可以在 Codespace 中切换到此分支，手动测试无障碍功能。打开 Codespace 中的终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式切换，确认功能正常且页面重新加载后仍会保留用户选择。

请注意，无障碍自定义代理如何帮助 Copilot 按照无障碍最佳实践实现这些功能。如果发现无障碍问题或改进空间，可以像处理之前的 PR 一样，在评论中提及 **@copilot** 并要求更新。

## 可选练习 — 继续委派任务

云代理最适合处理真实待办事项，让您可以转而处理其他工作。可以在代码库中创建更多议题并分配给 Copilot，培养这种工作方式。例如：

- 在游戏详情页创建支持者兴趣表单。
- 在游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

您已完成云代理练习。在这些课程中，您：

- **查看了代码库附带的自定义说明文件**，了解它们如何影响云代理的输出。
- **将议题分配给 Copilot 云代理**，观察它设置环境、制定计划并异步执行任务。
- **创建并使用了自定义代理**，为网站添加高对比度和浅色模式切换。
- **使用 Copilot 代理页面作为控制台**，监控并引导正在进行的无障碍功能会话。
- **评审并迭代改进云代理的拉取请求**，通过提及 `@copilot` 请求更改并批准工作流。

## 评审和后续步骤

您已完成云代理练习。若要继续探索，其他练习可以补充您刚才实践的内容：

- 🖥️ **[VS Code 练习](../../vscode/)** — 在 IDE 中探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 练习](../../cli/)** — 在终端中交付两项经过评审的更改，并体验 Plan 和 Autopilot 模式、代理技能、自定义 QA 代理、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云代理连接方式。

您也可以在自己的代码库中尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云代理。
- 为其他领域创建自定义代理。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 代理][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云代理防火墙][agent-firewall]

---

| [← 上一课：管理代理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
