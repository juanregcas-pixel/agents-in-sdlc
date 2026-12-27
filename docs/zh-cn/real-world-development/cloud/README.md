---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 可让 GitHub Copilot 在云端异步工作。您在 GitHub 上分配任务后，云代理会在后台接手工作，探索代码库、进行更改并创建拉取请求；此时您可以继续处理其他事情。

在这些练习中，您将添加云代理要遵循的自定义说明，然后分配一个 GitHub 议题，让代理实现相应任务。您还将评审和使用自定义代理来指导其工作方式，在代理仪表板中监控并引导会话，最后评审它创建的拉取请求并迭代改进结果。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建代码库和 Codespace |
| [1. 自定义说明][ex1] | 上下文 | 添加云代理要遵循的自定义说明 |
| [2. 云代理][ex2] | 异步代理 | 将议题分配给 GitHub Copilot 云代理 |
| [3. 自定义代理][ex3] | 专用代理 | 评审并使用自定义代理 |
| [4. 管理代理][ex4] | 监控 | 监控并引导代理会话 |
| [5. 迭代改进][ex5] | 评审 | 评审 PR、迭代改进 Copilot 的工作并选择后续步骤 |

## 先决条件

参加本工作坊前，请确保具备以下条件：

- [ ] 拥有有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 帐户
- [ ] 已为帐户或组织启用 Copilot 云代理

> [!TIP]
> 没有付费计划？经验证的学生可以通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊所用的代理、MCP、代码评审和 Copilot CLI 功能，因此您可以使用该计划完成所有练习。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 除 Copilot Free 外，Copilot Student、Pro、Pro+、Business 和 Enterprise 计划均提供云代理。对于 Copilot Business 或 Enterprise，管理员必须为组织启用该功能。

> [!NOTE]
> 本练习不涉及 MCP。若要探索如何将 MCP 服务器与 Copilot 搭配使用，请参阅 [CLI 练习](../cli/)或 [VS Code 练习](../vscode/)。

## 开始使用

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
