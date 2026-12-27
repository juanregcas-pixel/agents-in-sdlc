---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，您让 Copilot 云代理处理了三个不同的任务，以改善用户体验并添加功能。云代理虽可异步自主工作，但监控这些任务仍然十分重要。

您可以使用多种工具来管理分配给云代理的任务，包括 GitHub.com 上的[代理页面][agents-page]。在此控制台中，您可以查看所有具有未关闭拉取请求（PR）的代理任务、探索代理执行的操作，还可以引导正在进行的会话。

在本课中，您将：

- 浏览代理页面并监控云代理任务。
- 在会话进行中引导代理，要求其添加其他功能。

## 场景

在将任务分配给代理以创建高对比度模式后，团队发现也可以借此机会添加浅色模式。既然正在更新网站样式并添加切换功能，顺便实现这项功能也很合理。您将引导代理，确保它除了高对比度模式外还添加浅色模式。

## 查看 Copilot 云代理任务

查看当前分配给 Copilot 云代理的所有任务状态。

1. 打开 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。您应该能看到分配给 Copilot 的任务，包括：
    - 更新代码库文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从代码库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成所分配任务的各项操作。

> [!NOTE]
> 此处列出的具体步骤会根据 Copilot 的工作进度和所采用的方法而有所不同。

4. 同时留意右侧显示的拉取请求（PR）面板，您可以在其中查看 PR 和已更改的文件，以便进一步监控。

## 引导云代理

现在您已了解当前任务，接下来要求 Copilot 在处理高对比度模式时也添加浅色模式切换开关。

1. 选择与创建高对比度模式相关的会话。具体标题会因 Copilot 使用的名称和工作进度而有所不同。

    ![代理控制台中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，等它完成设置并开始工作。此时您会看到类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![代理页面上云代理任务的屏幕截图，其中突出显示了 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 将开始处理更新后的任务！在完成收到消息时正在执行的步骤后，它会将新要求纳入工作流程。

这同样需要几分钟，您可以借此机会停下来回顾目前学到的内容。

## 总结和后续步骤

本课介绍了 Copilot 代理页面，即监控和指导 GitHub Copilot 云代理任务的中心位置。在此控制台中，您可以跟踪所有正在进行和已完成的任务、评审正在执行的工作，甚至可以重定向正在进行的任务，以调整范围或提供更多指导。

您了解了以下内容：

- 使用代理控制台和代理页面监控云代理任务。
- 重定向正在进行的会话，要求它添加其他功能。

Copilot 即将完成无障碍功能。接下来，您将[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
