---
title: "第 12 课 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot 应用配置 Pages 工作流、评审拉取请求，并验证太空问答应用已上线。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

使用 GitHub Pages 部署太空问答应用，为它提供公开访问入口。Copilot 可以准备工作流并引导部署，但您仍需负责评审更改并确认网站已上线。

在本课中，您将：

- 让 Copilot 配置 GitHub Pages 部署。
- 在合并前评审工作流和拉取请求。
- 跟进部署并验证已发布的网站。

## 场景

太空问答应用已存放在 GitHub 代码库中，但其他人仍需要一种简单的方式来试用它。使用 GitHub Pages 发布这个单文件网站后，用户便可通过公开 URL 访问，无需添加服务器或运行时依赖项。

## 让 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。发送此提示前，请检查审批设置和目标代码库。如果设置为 **Approve all**，不要期待系统再次单独请求确认。

在 Copilot 应用中打开 `space-quiz` 会话，并发送以下提示：

```plaintext
为此代码库准备 GitHub Pages 部署。如果需要构建网站，请创建 GitHub Actions 工作流，并在更改进入默认分支后将网站部署到 GitHub Pages。如果代码库中还没有 README，请添加一份，说明应用及如何在本地运行。使用这些更改创建拉取请求，并报告链接以及任何必需的 Pages 设置或权限。不要合并、启用自动合并、更改 Pages 设置或进行部署。完成后停止并等待我评审。
```

## 评审工作流和拉取请求

1. 确认只有在代码库尚无 README 时才添加了 README。
2. 评审拉取请求中的更改，包括工作流的构建和部署步骤、触发条件和权限。
3. 确认工作流从默认分支部署，而不是从尚未合并的拉取请求部署。
4. 如需更正，请提出要求并评审更新后的差异。授权合并前，等待所需的拉取请求检查全部通过。

## 授权合并和部署

> [!WARNING]
> 以下提示会授权代理合并已评审的拉取请求、更改代码库的 Pages 设置并发布网站。仅在完成评审并确认代码库和拉取请求无误后发送。审批设置可能会允许这些操作无需再次确认即可执行。

将 `<PR_NUMBER>` 替换为已评审的拉取请求编号，然后单独发送以下提示：

```plaintext
我已评审此代码库中的拉取请求 <PR_NUMBER>，并授权合并和部署。使用 GitHub Actions 启用 GitHub Pages，只有在必需的检查通过后才合并该拉取请求，并持续监控部署直至成功。报告已上线网站的最终 URL。如果您没有权限启用 Pages 或合并，请准确告知我需要批准或执行什么操作；在网站上线之前，不要报告成功。
```

![三阶段示意图：已合并的 space-quiz 拉取请求；GitHub Actions 中成功运行的 Deploy website 工作流，包含 Build website、Upload artifact 和 Deploy to Pages 步骤；以及已上线的 Space Quiz，网址为 yourname.github.io/space-quiz/。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟进 GitHub Actions 部署运行，直到其成功。
2. 打开报告的 URL，确认太空问答应用能够加载。

如果代理无法启用 Pages 或合并拉取请求，请按照它提供的具体说明操作。只有部署成功且网站可以正常加载，任务才算完成。

## 总结和后续步骤

太空问答应用现已作为网站上线；您也亲自验证了部署，而非仅依赖代理的报告。接下来请继续学习[第 13 课：评审和后续步骤][next-lesson]。

[next-lesson]: ../13-review/
