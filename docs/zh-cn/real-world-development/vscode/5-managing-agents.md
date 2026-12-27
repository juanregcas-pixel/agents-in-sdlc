---
title: "练习 5 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义代理][previous-lesson] |
|:--|

在代理模式下使用 GitHub Copilot 时，它会自主探索代码库、提出更改、编辑文件并运行命令。由于这些工作会在您的计算机上实时进行，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。您可以内联评审每项差异、接受或拒绝单项更改，并通过后续提示引导对话，在不离开编辑器的情况下完善或扩展工作。

在本练习中，您将：

- 实时监控无障碍代理的工作。
- 评审并接受建议的文件编辑。
- 在会话进行中引导代理，在高对比度模式旁添加浅色模式切换。

## 场景

您在[练习 4][previous-lesson]中使用的无障碍自定义代理正在实现高对比度模式。工作进行期间，设计团队又提出了新要求：为觉得默认主题过暗的用户添加浅色模式切换。您无需从头开始新对话，而是可以引导现有会话扩展工作范围。

## 监控 Copilot 的进度

Copilot Chat 视图会显示代理执行的每一步，包括它探索的文件、运行的命令和提出的编辑。每项文件编辑都会以内联方式显示在聊天中，并提供差异和 **Keep** / **Undo** 控件。

1. 返回练习 4 中使用的 Copilot Chat 视图。
2. 代理工作时，滚动聊天内容并查看每次工具调用。您会看到文件读取、文件编辑以及代理要求运行的终端命令。
3. 代理提出文件编辑时，差异会以内联方式显示：
    - 选择 **Keep** 接受更改。
    - 选择 **Undo** 撤销更改，让代理重新尝试。
4. 您也可以打开聊天顶部的 **Files changed** 指示器，查看代理在此会话中修改的全部文件。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），代理会暂停并显示 **Allow** 提示。只批准您信任的命令。

5. 等待代理完成高对比度模式。它会发送一条最终消息，总结所做的更改。

## 引导代理添加浅色模式

现在高对比度模式已经完成，接下来在同一对话中扩展功能，添加浅色模式切换。由于继续使用同一聊天会话，代理会保留先前工作的所有上下文，包括修改过的组件、使用的样式方式和设置的本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 代理会基于现有更改继续工作，探索先前实现的内容，并提出添加浅色模式的更改。
3. 与评审高对比度模式时一样，逐项检查新编辑。对每项差异选择 **Keep** 或 **Undo**。
4. 如果代理的方向不符合预期（例如，它试图以不喜欢的方式重构切换 UI），可以使用聊天输入框旁的 **Stop** 按钮停止它，然后发送更清晰的后续消息。

> [!TIP]
> 引导正在进行的会话比从头开始更快。可以使用后续提示提出调整（“简化 CSS，使用 CSS 变量而非重复选择器”）、纠正方向（“不要添加第三个切换开关，将浅色模式整合到现有设置面板中”），或扩展范围（“同时为两个切换开关添加键盘快捷键”）。

## 评审工作集

提交工作前，快速检查代理修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 评审所有已更改文件。您应该会看到 Astro 组件、样式和相关测试的更新。
3. 打开几个已更改文件并查看差异。确认自定义代理提出的无障碍模式已经应用，包括 ARIA 属性、键盘导航、语义化 HTML，以及通过本地存储保留用户选择。
4. 确认无误后，在 Source Control 面板中暂存并提交更改。下一课将发布这些更改。

## 总结和后续步骤

您已使用 Copilot Chat 代理模式监控并引导正在进行的会话：逐项评审文件编辑、接受或拒绝更改，并在保留上下文的同时使用后续提示扩展工作。

在本课中，您了解了以下内容：

- 实时监控代理的工作。
- 接受和拒绝单项文件编辑。
- 使用后续提示引导正在进行的会话。

在[下一课][next-lesson]中，您将发布无障碍功能工作成果作为拉取请求，并评审本实验中本地自定义代理生成的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
