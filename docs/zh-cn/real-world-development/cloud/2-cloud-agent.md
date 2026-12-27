---
title: "练习 2 - GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都会面临技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因为一直没有时间实现而搁置在待办事项中的功能请求。GitHub Copilot 云代理可自主执行更新代码和添加功能等任务。代理完成工作后，会创建草稿 PR，供开发人员评审。这样可以将繁琐的任务交给代理，加快开发流程，让开发人员专注于更重要的工作。

您将通过 Copilot 云代理了解以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 明确界定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初承包网站开发的团队没有留下完善的文档，实际上，您会发现项目完全缺少文档。团队希望先为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队已准备好改进游戏发现体验。他们希望每个游戏详情页面都能显示相关游戏，也就是同类别的其他游戏。目前他们不需要精致的实现，只希望有可用于验收测试 UX 的版本。这项工作目前是阻碍因素，但优先级暂时低于其他议题。

这类任务很容易被不断推迟，因此非常适合交给 Copilot 云代理异步处理。开发人员可以继续完成其他工作，之后再回来评审 Copilot 的结果并确认一切符合预期。

## 认识 GitHub Copilot 云代理

[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像人类开发人员一样在后台执行任务。与人类开发人员协作类似，您可以通过多种方式分配工作，包括[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求以跟踪进度、设置工作环境并开始处理任务。您可以在会话进行期间或完成后查看 Copilot 的会话。待解决方案准备好供您评审时，Copilot 会在拉取请求中提及您。

## 编写范围明确的说明

GitHub Copilot 并非魔法工具，您仍需思考问题。即使看似简单的操作，深入分析后也会发现复杂性，因此[为 Copilot 云代理合理界定任务范围][cloud-agent-best-practices]非常重要。应将其视为 AI 结对程序员：分阶段开展工作、学习、试验并逐步调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此代码库中的自定义说明

在之前的练习中，您了解了自定义说明如何指导 Copilot。如果已完成自定义说明练习，就已经看到 `.github/copilot-instructions.md` 的作用；否则，现在可以快速查看。在将任务分配给 Copilot 云代理前，先只读查看代码库中已有的说明文件，以便稍后观察它们的效果。

在 GitHub 网页界面或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` 前置元数据，它将这些说明限定为 `**/*.test.ts` 文件。

在下一部分将 `Code lacks documentation` 议题分配给云代理时，留意生成的拉取请求是否包含 TSDoc 文档注释、TypeScript 约定和文件注释标题；这些内容来自刚才查看的说明文件。稍后的练习还会再次介绍这一点。

## 为 Copilot 云代理设置开发环境

无论由谁编写代码，通常都需要特定环境并运行一些设置脚本，以确保环境状态正常。将任务分配给 Copilot 时也一样，因为它会像软件工程师一样工作。

云代理通过 [GitHub Actions][github-actions]运行其工作环境。您可以通过创建专用设置工作流来自定义环境，在代理开始工作前安装所需的开发工具和依赖项。该工作流配置在 `.github/workflows/copilot-setup-steps.yml` 文件中。本实验已预先配置此工作流，确保 Copilot 可以使用 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及为单体 Astro 应用迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可通过代码库的 "Actions" 选项卡手动测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为这些步骤所需的最低级别。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆代码库（例如安装依赖项），需要授予 `contents: read` 权限。如果未在设置步骤中克隆代码库，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端 / 应用设置 - Node.js（整个应用现已采用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，为构建和测试准备数据。
      - name: Set up the database
        run: npm run db:setup
```

这看起来与其他 GitHub 工作流文件类似，但有几点值得注意：

- 其中包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- 注意 `workflow_dispatch` 触发器。它允许您在代码库的 **Actions** 选项卡中手动运行工作流，便于在等待 Copilot 运行前测试工作流是否成功。

## 添加文档

虽然每个人都知道文档的重要性，但大多数项目的信息都已过时或缺失。这类技术债务常常得不到处理，降低了工作效率，也增加了维护代码库或引入新团队成员的难度。Copilot 擅长创建文档，因此很适合将此议题分配给 Copilot 云代理。它会在后台生成所需文档，您将在后续练习中回来评审结果。

1. 在新浏览器标签页中打开 github.com 上的代码库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue**，打开新议题对话框。
4. 选择 **Blank issue**，创建空白议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求（PR），标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请等待一两分钟，然后刷新浏览器窗口。
12. 几分钟后，Copilot 应该会创建待办事项列表。

> [!NOTE]
> Copilot 可能需要几分钟才会在 PR 中显示待办事项列表。它正在创建工作环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方法。

13. 查看它将要完成的任务列表。
14. 向下滚动拉取请求时间线，查看 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口，才能看到更新后的指示器。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并确定合适的计划，以及创建代码。

这可能需要几分钟。Copilot 云代理的主要目标之一是异步执行任务，让开发人员可以专注于其他工作。我们将利用这一点，再分配一项任务给云代理，然后开始编写代码，为应用添加功能。

## 在游戏详情页中添加相关游戏

如前所述，GitHub Copilot 云代理的一大优势是可以拆分工作：您可以处理一组任务，同时让代理处理另一组任务。为设计团队添加相关游戏区域可能不会花很长时间，但也可以将这段时间用于其他工作。现在就将此任务分配给 Copilot 云代理。

1. 返回 github.com 上的代码库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue**，打开新议题对话框。
4. 选择 **Blank issue**，使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，您会看到议题的第一条评论中出现 👀 表情，表示 Copilot 已开始处理。

![Copilot 使用 👀 表情表示已开始处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理您的第二项请求！Copilot 云代理的工作方式类似软件工程师，因此您无需主动监控它；等任务完成后再评审即可。接下来，我们将创建并使用自定义代理。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云代理][copilot-agents]。使用云代理，您可以将议题分配给 Copilot 异步处理。您可以用 Copilot 处理技术债务、创建新功能，或协助将代码从一种框架迁移到另一种框架。

您了解了以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 明确界定议题范围的重要性。
- 将议题分配给 Copilot。

云代理正在后台工作，现在可以开始创建和使用自定义代理。[Copilot 云代理还可以使用 MCP 服务器][cloud-agent-mcp]，并能读取我们在前面模块中探索过的自定义说明。

## 资源

- [关于 Copilot 云代理][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
