---
title: "第 2 课 - 添加星级评分：快速改进"
description: "使用 Copilot CLI 更改游戏卡片，在转发的浏览器中评审更改，并将其合并为第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试过一次对话后，现在可以开始对项目进行第一次更改。先从小处着手：游戏数据中已有星级评分，但主页上的游戏卡片还没有显示评分。您将要求代理显示评分、评审更改，并将其合并为第一个拉取请求。

在本课中，您将：

- 在功能分支上启动一个聚焦的 Copilot 会话。
- 要求代理对项目进行小幅更改。
- 使用 `/diff` 评审更改。
- 在转发的浏览器中运行应用并确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，该评分已显示在游戏详情页上，但主页上的游戏卡片只显示标题、类别、发行商和描述。作为热身练习，您将要求代理在每张卡片上显示已有评分。这项更改很小且独立，非常适合作为第一次会话的任务。

## 对话的组成

**对话**是您使用 Copilot CLI 处理任务的空间。与 Copilot 应用不同，CLI 中的普通对话使用终端当前检出的代码库和 Git 分支，而不是创建专用工作树。保存的对话可让您稍后回到同一讨论中，而文件和分支仍是磁盘上的普通 Git 状态。

对话中包含三类内容：您的提示和代理回复、代理探索和编辑文件时执行的工具操作，以及可通过 `/diff` 检查的更改。

## 开始对话并请求更改

启动新对话以开始实现功能。

1. 返回 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
3. 如果 Copilot 尚未启动，请运行以下命令：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保已启动新会话。
5. 使用以下提示请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件并创建所需代码。现在，您已使用 Copilot CLI 添加了一项新功能！

## 评审差异

所有 AI 生成的更改在合并前都应经过评审，即使更改很小也不例外。现在直接在 Copilot CLI 中查看更改。

1. 输入 `/diff` 并检查所有已更改文件。
2. 确认游戏卡片在评分存在时显示数值；当 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖了这两种状态。
4. 查看 Copilot 运行的检查结果，并要求它修复失败项。
5. 完成评审后，按 <kbd>Esc</kbd> 退出差异屏幕。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 具有概率性，因此生成的具体代码可能有所不同。应评审功能行为，而不是期待某种固定实现。

## 检查更改

不能只阅读代码并假设它能够正常运行。请让 Copilot 启动网站，然后在 Codespaces 转发的浏览器中检查更新后的用户界面（UI）。

1. 要求 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用后，选择 **Open in Browser**。
3. 确认游戏卡片显示了满分为五分的评分。
4. 返回 Copilot，并要求它停止刚启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

现在功能已经完成，可以创建拉取请求（PR），将新代码合并到项目中。

1. 要求默认代理提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Copilot CLI 显示的 URL，以打开 PR。
4. 评审已更改文件和检查结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace 并使用 `/exit` 退出 Copilot CLI。
7. 更新本地 `main` 分支：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！您已使用 GitHub Copilot CLI 交付了第一个更改。具体来说，您：

- 在功能分支上启动了聚焦的 Copilot 对话。
- 指导代理对游戏卡片进行小幅更改。
- 使用 `/diff` 评审了更改。
- 运行应用，并在转发的浏览器中确认了星级评分。
- 创建并合并了第一个拉取请求。

接下来，您将[从筛选议题开始，并使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
