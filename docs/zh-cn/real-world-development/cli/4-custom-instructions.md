---
title: "第 4 课 - 使用自定义说明引导 Copilot"
description: "探索代码库说明、添加文档标准，并将其应用于筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要采用特定方式完成，就需要确保 Copilot 可以获取相应指导。[说明文件][instruction-files]不仅能说明您希望编写什么代码，还能说明代码应如何组织。现在筛选功能已经构建完成，您将探索 Copilot 使用的说明、添加一项文档标准，并将其应用于代码。

在本课中，您将：

- 了解代码库说明和按路径指定的说明文件如何传递给代理。
- 更新说明文件，确保遵循编码标准。
- 了解说明文件对代码的影响。

## 场景

Tailspin Toys 为开发实践制定了一系列准则和要求：

- 注释应说明意图和不明显的决定，而不是复述代码。
- `db/` 和 `src/lib/` 中的导出函数应通过 TSDoc/JSDoc 说明其用途、参数和返回值；如果有可注入的 `db` 参数，也应包括在内。
- 可重复使用的 Astro 组件应记录其 `Props` 约定；相关代码更改时也要及时更新注释。
- 应保留现有格式设置和 lint 指南。

通过说明文件，您可以确保 Copilot 了解这些实践，并据此完成任务。

## 说明文件

自定义说明可为 Copilot 提供上下文和偏好设置，帮助它更好地理解您的编码风格和要求。借助这项功能，您可以指定偏好的编码约定、库以及希望添加的注释类型。您可以为整个代码库创建说明，也可以针对特定文件类型创建说明。

说明文件分为两类：

- `.github/copilot-instructions.md`：针对代码库的每个请求都会发送此说明文件，其中包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导的说明文件。

> [!NOTE]
> 不同环境对其他说明格式的支持有所差异。在依赖特定格式前，请查阅[自定义说明支持参考][custom-instructions-support]。

## 探索本项目中的自定义说明文件

项目模板中已经包含一组说明文件。在修改之前，先了解现有内容，之后可以观察更改的影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器中（而非终端中）打开 `.github/copilot-instructions.md`。
3. 浏览项目简介和编码指导。此说明适用于在此代码库中与 Copilot 进行的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它指定说明适用文件的 glob 模式。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看其中指向其他说明文件和项目现有文件的链接。通过这种方式，可以将较大的说明拆分成较小、可重复使用的文件，并提供示例供 Copilot 参考。

## 更新说明以符合团队指导

现有文件虽然已经很完善，但仍有不足。我们需要修改核心 `copilot-instructions.md` 文件，确保生成的新 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，位置大约在第 35 行。
2. 在该部分的最后添加以下规则：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在对话开始时加载代码库说明。保存说明更改后，退出并恢复筛选功能对话，让 Copilot 在保留功能上下文的同时加载新指导。

1. 如果筛选对话仍处于打开状态，输入 `/exit` 关闭它。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的代码库根目录中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选功能对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 要求 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`，阅读已更改的 TypeScript 文件。查看新生成的 TSDoc 注释，并确认其准确说明代码。

## 总结和后续步骤

您已了解 Copilot CLI 如何从说明文件获取上下文，并将新标准应用于功能代码。具体来说，您：

- 探索了代码库说明和按路径指定的说明文件如何传递给代理。
- 更新了说明文件，要求遵循编码标准。
- 了解了说明文件对代码的影响。

接下来，您将[自定义并运行可重复使用的质量检查技能][next-lesson]，确保按一致方式运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot — 说明文件和其他资源合集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
