---
title: "第 4 课 - 使用自定义说明引导 Copilot"
description: "了解存储库说明，添加文档标准，并将其应用到筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，就要确保 Copilot 能获取相关指导。[说明文件][instruction-files]不仅描述你想要什么代码，还描述代码应如何组织。现在已经构建了筛选功能，接下来将了解 Copilot 使用的说明、添加文档标准并将其应用到代码中。

本课将学习如何：

- 了解存储库说明和按路径限定的说明文件如何传递给智能体。
- 更新说明文件，确保遵循编码标准。
- 观察说明文件对代码的影响。

## 场景

像其他优秀的软件开发团队一样，Tailspin Toys 有一套开发实践指南和要求，包括：

- 注释应解释目的和不明显的设计决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明其用途、参数和返回值；如果有可注入的 `db` 参数，也应予以说明。
- 可复用 Astro 组件应说明其 `Props` 契约，并在相关代码变更时同步更新注释。
- 保留现有格式和 lint 指南。

通过说明文件，可以为 Copilot 提供正确的信息，使它按照上述实践完成任务。

## 说明文件

自定义说明可以向 Copilot 提供上下文和偏好，帮助它了解你的编码风格和要求，从而获得更相关的建议和代码片段。可以指定编码约定、库以及偏好的注释形式。既可以为整个存储库创建说明，也可以为特定文件类型或任务创建说明。

说明文件有两种：

- `.github/copilot-instructions.md`：每次向 Copilot 发送请求时都会提供的单个说明文件。应在其中记录与存储库大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务的指南。

> [!NOTE]
> 其他说明格式及其支持情况因环境而异。依赖特定格式前，请查阅[自定义说明支持参考][custom-instructions-support]。

## 查看项目中的自定义说明文件

为了开始了解影响，先查看入门项目中已包含的说明文件。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而非终端）中打开 `.github/copilot-instructions.md`。
3. 查看文件，了解其中的项目简介和编码指南。此说明适用于 Copilot 在此存储库中的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意 Astro、Drizzle 数据层、测试等方面的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它会设置说明适用的 glob 模式。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看其中指向其他说明文件和项目现有文件的链接。这样可以将较大的说明集拆分成较小、可复用的文件，并向 Copilot 提供示例。

## 更新说明文件以匹配团队指南

现有文件已是良好开端，但还缺少一项内容。修改核心的 `copilot-instructions.md` 文件，确保生成的 TypeScript 遵循代码文档标准。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，通常位于第 35 行附近。
2. 在该部分末尾添加以下项目符号：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的说明

Copilot CLI 会在对话开始时加载存储库说明。保存更新后，退出并恢复筛选功能对话，以便 Copilot 在保留功能上下文的同时加载新说明。

1. 如果筛选功能对话仍处于打开状态，请输入 `/exit` 关闭对话。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支上的存储库根目录中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选功能对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 要求 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`，检查已更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认其准确说明代码。

## 总结和后续步骤

你了解了 Copilot CLI 如何加载说明文件，并将新标准应用到了功能代码中。具体来说，你：

- 了解了存储库说明和按路径限定的说明文件如何传递给智能体。
- 更新了说明文件，确保遵循编码标准。
- 观察到说明文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保 lint 和测试得到一致执行。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建有效自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot — 说明文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
