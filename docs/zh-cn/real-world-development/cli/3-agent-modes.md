---
title: "第 3 课 - 代理模式：Plan 和 Autopilot"
description: "使用 Plan 就实现方式达成一致，使用 Autopilot 根据议题构建筛选功能，并在 Interactive 模式下评审结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们已在项目中添加一项小功能，但较大的更改需要更完善的流程。GitHub Copilot CLI 可以融入组织现有工作流，帮助我们以正确方式构建正确的功能。本课是多个课程中的第一课，您将按照常见的代理式开发流程推进：从议题开始实现新功能、确保代码有效且功能符合预期，最后成功合并到项目中。

> [!NOTE]
> 后续课程将继续使用同一对话和分支来完成此功能工作流。通常，不同文件类型的工作会放在不同分支或 PR 中，但本工作坊会简化这一流程，让您专注于核心概念。

本课将介绍如何：

- 从 GitHub 议题开始新的 Copilot 对话。
- 在 Plan 模式下定义需求。
- 使用 Autopilot 模式实现新功能。
- 评审代码。
- 在转发的浏览器中手动验证功能。

在继续实现此功能的过程中，您还将更新代码库说明、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 代理并打开功能 PR。

## 场景

Tailspin Toys 的目录正在扩大，访客需要按类别和发行商缩小游戏范围。待办事项中的议题介绍了这项功能，但组合类别等细节需要在编码前确定。您将使用 Plan 模式明确这些决定，然后授权 Autopilot 在限定范围内进行实现。

## 背景

在开发流程中引入 AI 编码代理不会改变基本原则，反而会让这些原则更重要！大多数开发人员遵循的流程大致如下：

1. 从描述所需工作的议题开始。
2. 制定实现计划。
3. 编写并评审代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 代码通过评审且持续集成检查成功后，合并代码。

> [!NOTE]
> 具体流程会因团队和组织而异，但大多数流程都与上述步骤类似。

遵循这一标准方法，可以确保 AI 生成的代码符合既定需求，并像手工编写的代码一样经过审查。

## 对话模式

**对话模式**决定代理具有多大自主权。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在不同模式间切换：

- **Interactive**：您与代理协作。代理提出更改建议，并等待您的输入后再继续。
- **Plan**：代理先制定计划，但不能编辑项目文件。
- **Autopilot**：代理自主工作，编写代码、运行测试并不断迭代，直到认为任务已完成。

先使用 Plan 模式，评审计划，然后使用 Autopilot 实现计划。

## 从议题开始

开始筛选功能工作前，返回 Codespace 并确保代码库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请先重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选功能创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd>，打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有议题。
8. 使用方向键突出显示标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd> 将议题添加到提示中，并返回 **Session** 选项卡。

请注意，提示现在以 `#7`（或类似编号）开头。使用 `#` 可以将 GitHub 上的议题或拉取请求（PR）添加到上下文中。

## 规划筛选功能

规划可以帮助您在将任务交给 Copilot 前确定功能实现方式或任务处理流程。遇到复杂任务时，最好先花些时间规划。现在切换到 Plan 模式，并要求 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的议题引用后，输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会先探索项目，再确定最佳方法并制定计划。

3. Copilot 可能会询问筛选功能应如何工作。请根据自己的偏好回答，没有错误答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 滚动查看并评审计划。
6. 如果计划的任何部分与您的决定不符，请要求 Copilot 修改。

## 批准 Autopilot

计划已经编写并评审，现在开始实现。启用 Autopilot，让 Copilot 自行完成工作。

Autopilot 会让 Copilot 持续迭代，直到它认为任务已完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或安装版本中含义相近的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 如何按照已确定的计划逐步实现功能并运行测试。

> [!NOTE]
> 批准计划后，Copilot 可能会立即开始实现，因此请先评审计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决环境问题，再判断检查是否完成。

## 评审并验证实现

代码生成后，与其他代码一样，合并前必须先进行评审。接下来一起评审代码并运行网站，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选实现和测试。
3. 将结果与议题以及规划时作出的决定进行对照。
4. 完成代码评审后，按 <kbd>Esc</kbd> 退出差异视图。
5. 查看项目检查的结果，并要求 Copilot 修复失败项。

## 探索新功能

代码看起来没问题，但能否正常运行？像之前一样启动应用，通过 Codespaces 转发的端口访问网站。

1. 要求 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用后，选择 **Open in Browser**。
3. 尝试按类别筛选、按发行商筛选，以及按计划中达成一致的组合条件筛选。
4. 确认重置和无结果时的行为符合议题和您的决定。
5. 返回 Codespace，并要求 Copilot 停止刚启动的开发服务器。

## 总结和后续步骤

您已使用不同的对话模式构建并评审一项功能。在本课中，您：

- 从 GitHub 议题开始新的 Copilot 对话。
- 在 Plan 模式下定义需求。
- 使用 Autopilot 模式实现新功能。
- 评审代码。
- 在转发的浏览器中手动验证功能。

接下来，您将通过[使用自定义说明][next-lesson]进一步了解代码生成过程，并确保代码遵循已记录的实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
