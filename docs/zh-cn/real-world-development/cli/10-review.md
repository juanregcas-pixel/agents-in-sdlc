---
title: "第 10 课 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可重复使用的自定义配置和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

您已在 Tailspin Toys 的连续工作流中使用 GitHub Copilot CLI。您完成了以下工作：

- 准备 Codespace、安装 Copilot CLI、探索项目，并找到已建立的筛选议题。
- 添加星级评分、在转发的浏览器中评审结果，并手动合并第一个拉取请求（PR）。
- 从筛选议题开始，在 Plan 模式下确定方案、使用 Autopilot 模式构建，并在 Interactive 模式下评审。
- 使用自定义说明引导代理，然后自定义现有 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol (MCP) 服务器，并在真实浏览器中探索筛选功能。
- 创建并选择质量保证 (QA) 自定义代理，评估需求、覆盖率、技能结果和浏览器证据。
- 评审完整的筛选更改，并授权 Agent Merge 合并筛选 PR。
- 探索用于管理上下文、模型、共享和选择性委派给云代理的斜杠命令。

## 交付的成果

本工作坊包含两个 PR 阶段，每个阶段都从更新后的 `main` 分支创建独立分支：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating`，并明确展示未评分状态。
2. **筛选和质量工作流：** 实现筛选功能、更新说明并将其应用于该功能、自定义 `quality-checks` 报告、创建 QA 配置并添加相关测试。

从规划筛选功能到创建 PR，您一直使用同一对话和分支。为了简化本工作坊，我们将相关工作合并到一个 PR 中。

## 不同类型的验证

您通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及让 Copilot 通过 MCP 探索浏览器。`quality-checks` 技能运行了单元测试、lint 和类型检查，并以新格式报告结果。QA 汇总了这些结果，并在创建 PR 前评审需求和测试覆盖率。

添加测试应能填补实际缺口；如果 QA 运行后确认无需添加测试，也可能是正确结果。授权合并前，请评审代码和验证证据，并在更改后重新生成受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响其工作成果。在本工作坊中，您更新了说明、自定义了技能、创建了 QA 配置并配置了 MCP 服务器。可以在不同对话中重复使用这些自定义设置，并根据团队需求进行调整。说明用于设定标准，技能用于描述可重复执行的任务，自定义代理用于定义专用角色，而 MCP 服务器用于连接外部工具。请评审实际更改和工具运行结果，而不只是代理的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 在开始构建前考虑实现方案；使用 **Interactive** 协作完成范围明确的更改；使用 **Autopilot** 处理范围清晰的任务。日常编辑可选择更快的模型，复杂任务则可选择能力更强的模型。

上下文与基础设施同样重要。清晰地描述想构建的内容、原因和方式，会显著影响生成结果。

## 继续探索

您已完成核心工作流。还可以了解一些 Copilot CLI 功能：

- 使用 `/review` 让代码评审代理分析更改。
- 使用 `/rubber-duck` 讨论问题并获取不同观点。
- 使用 `/fleet` 并行协调相互独立的子任务。
- 使用 `/worktree` 隔离单独任务。
- 使用 `/delegate` 将任务发送给 Copilot 云代理。

## 后续步骤

要熟练掌握任何工具，最好的方法就是持续使用！可以将它用于生产代码、个人项目，或多年想构建却一直没机会动手的小应用。与团队分享您的经验，也向团队成员学习。最后，别忘了探索文档。

如果想通过终端扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，可以探索 [VS Code 工作坊][vscode]、[GitHub Copilot 应用工作坊][app]或 [Copilot 云代理工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
