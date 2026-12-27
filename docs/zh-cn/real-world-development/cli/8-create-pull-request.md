---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起评审筛选、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选功能实现、说明更新、技能更新、质量保证 (QA) 配置和测试都已保存在同一分支中。现在可以一起评审并创建拉取请求。之前，您自行合并了星级评分拉取请求（PR）；这一次将让 **Agent Merge** 管理合并流程。

> [!NOTE]
> 通常会把功能、说明更新、技能更新和 QA 代理拆分到几个 PR 中。为简化本工作坊，您已在同一对话和分支中完成整个筛选和质量工作流，并将所有更改放入此 PR。

在本课中，您将：

- 了解 Agent Merge 及其如何自动化合并生命周期。
- 检查完整的功能更改和验证证据。
- 创建筛选 PR。
- 仅在评审后启用 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选功能工作流中，您已使用 Copilot 规划、实现和验证功能。Tailspin Toys 现在希望自动处理剩余 PR 工作，同时由开发人员掌控合并授权。

## 认识 Agent Merge

**Agent Merge** 会自动完成将拉取请求合并到代码库所需的其余工作。启用后，Copilot 会处理阻碍 PR 合并的问题，包括修复失败的持续集成 (CI) 检查、回复评审评论，以及在需要时进行变基；随后，在代码库允许的情况下启用 GitHub 自动合并。

到目前为止，您都是自行选择 **Merge pull request**。Agent Merge 可以代为处理这项工作，但启用前仍需先评审并确认更改已经准备就绪。

## 使用 Agent Merge 管理 PR

代码已全部准备就绪，现在一起评审、创建 PR，并让 Agent Merge 管理后续流程。

1. 返回 Codespace。
2. 输入 `/agent`，打开代理对话框。
3. 从选项列表中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用命令 `/pr create` 创建新的 PR。
5. 使用 `/pr agentmerge` 启用 Agent Merge。
6. Copilot 将监控 PR 的持续集成流程。一切成功后，它会执行合并。
7. 确认收到 Copilot 的消息，内容类似于 “PR #14 was squash-merged successfully.”

> [!IMPORTANT]
> Agent Merge 不会绕过必需的审批、分支保护、合并队列、代码库设置或权限限制。如果流程受阻，请查看报告的原因，并在代码库允许时手动完成已评审的合并。

## 总结和后续步骤

您已自动处理开发流程的多个环节，包括生成代码、测试和验证代码，以及处理拉取请求。在本课中，您：

- 了解了 Agent Merge 及其如何自动化合并生命周期。
- 检查了完整的功能更改和验证证据。
- 创建了筛选 PR。
- 仅在评审后启用了 Agent Merge，并确认 PR 已合并。

接下来，您将[探索更多实用的 Copilot CLI 斜杠命令][next-lesson]，管理上下文、模型和共享，以及选择性地委派给云代理。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
