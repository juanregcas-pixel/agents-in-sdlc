---
title: "练习 4 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

GitHub Copilot 中的[自定义代理][custom-agents-concept]是针对开发工作流中特定任务或领域定制的 AI 助手。您可以在代码库的 `.github/agents` 文件夹中使用 Markdown 文件定义代理，并提供聚焦的说明、最佳实践、编码模式和特定领域知识，帮助 Copilot 更有效地完成特定类型的工作。团队可以将专业知识整理成可重复使用的代理，例如负责遵循 [WCAG][wcag] 标准的无障碍代理、遵循安全编码实践的安全代理，或维护一致测试模式的测试代理。

自定义代理通过项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可以在全局路径 `~/.copilot/agents` 中定义。每个文件都包含至少带有 `name` 和 `description` 字段的 YAML 前置元数据，后面接着定义代理行为、专业知识和说明的 Markdown 提示。

### 自定义代理与代理技能的区别

自定义代理与[代理技能][agent-skills-concept]在概念上有一些重叠。两者主要通过 Markdown 文件定义，并告诉 AI 如何执行操作。最简单的区分方法是：**自定义代理**是工作者，**技能**是工具。

自定义代理拥有自己的上下文窗口，并负责协调技能（甚至其他代理）来完成工作。在本实验中，无障碍自定义代理会根据无障碍指南评审并更新网站；在执行过程中，它可以调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 创建自定义代理没有唯一正确的方法。与 AI 的其他应用方式一样，应根据环境和场景进行测试和迭代。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于让所有用户都能使用其众筹平台，不受视觉能力或个人偏好的限制。近期用户反馈指出，当前的暗色主题对比度不足，文字难以辨认。为解决这一无障碍问题，设计团队要求实现一种可由用户切换的高对比度模式。

无障碍功能至关重要，因此您希望尽快实现这项功能。接下来将使用自定义代理来生成所需功能。

在本练习中，您将：

- 查看现有的无障碍自定义代理。
- 在 Copilot Chat 中使用无障碍代理实现高对比度模式。

## 查看无障碍自定义代理

我们已为您创建了一个无障碍自定义代理。先查看其内容，了解它将如何指导 Copilot。

返回 Codespace，打开终端，并从 `main` 创建一个用于无障碍工作的新分支（将练习 3 中的筛选 PR 保持独立）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中包含 `name` 和 `description` 字段的 YAML 前置元数据。

> [!CAUTION]
> 自定义代理必须包含带有 `name` 和 `description` 的前置元数据。

3. 浏览并查看后续部分，其中包括：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 代码示例。
   - 常见问题和错误列表。

## 在 Copilot Chat 中使用自定义代理

VS Code 会在 Copilot Chat 视图底部的代理下拉列表中显示 `.github/agents` 中定义的所有自定义代理。选择自定义代理后，该聊天会话会遵循代理的说明和工具配置。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始新对话。不同练习使用的模式和模型可能不同，相关步骤会在适用时说明。

1. 如果 Chat 视图的代理下拉列表中尚未选择 **Agent**，请选择它。

   ![显示 Chat 视图中代理选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 选择聊天视图底部的代理下拉列表（其中显示当前代理，默认值为 **default**）。
3. 从可用代理列表中选择 **Accessibility agent**。
4. 向无障碍代理发送以下提示：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat 将开始工作：探索代码库、提出更改并编辑项目文件。每项编辑都会在聊天中以内嵌形式显示，包括文件路径和供您评审的差异。
6. 随着编辑完成，**Files changed** 指示器会更新，显示代理修改过的文件。

> [!NOTE]
> 此过程可能需要几分钟。Copilot 会实际更改代码库，例如编辑 Astro 组件、CSS 和相关测试文件。

下一练习将评审并引导这项正在进行的工作。

## 总结和后续步骤

本课介绍了 GitHub Copilot 中的[自定义代理][custom-agents]，即针对特定任务和领域定制的 AI 助手。借助自定义代理，您可以将团队的专业知识和标准整理成可重复使用的代理，从而指导 Copilot 更有效地完成特定类型的工作。

您了解了以下内容：

- 自定义代理的定义方式。
- 如何在 Copilot Chat 代理模式下使用自定义代理。

接下来，您将[监控并引导代理的工作][next-lesson]，评审实时更改，并在同一会话中添加浅色模式切换。

## 资源

- [关于自定义代理][custom-agents]
- [在 IDE 中创建自定义代理][creating-custom-agents-ide]
- [VS Code 中的自定义代理][custom-agents-vscode]
- [自定义代理配置][custom-agents-config]
- [awesome-copilot 上的自定义代理][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP 服务器测试功能][previous-lesson] | [下一课：监控和管理代理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
