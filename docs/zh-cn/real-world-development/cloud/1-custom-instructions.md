---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

上下文是使用生成式 AI 的关键。如果任务需要以特定方式完成，或者 Copilot 应了解某些背景信息，就要确保它能访问这些上下文。[说明文件][instruction-files]可以提供指导，让 Copilot 不仅了解要做*什么*，还了解应该*如何*完成。

本练习将学习如何：

- 了解项目上下文、编码指南和文档标准如何通过存储库自定义说明及按路径限定的说明文件传递给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作流不同，本练习不会运行修改前后的提示进行对比。Copilot 云智能体会异步处理 GitHub 议题，因此很难实时并列演示说明的影响。之后审查云智能体创建的拉取请求时，可以观察说明文件的作用。

## 说明文件

### 场景

Tailspin Toys 有一套开发实践指南和要求，包括：

- 数据层必须始终有单元测试。
- UI 应采用暗色模式并具有现代感。
- 代码中应通过 TSDoc 文档注释提供说明。
- 每个文件开头都应添加一段注释，介绍文件的用途。

使用说明文件，可以确保 Copilot 获得正确的信息，并遵循这些实践完成任务。

### 自定义说明

自定义说明可以向 Copilot 提供上下文和偏好，帮助它了解你的编码风格和要求，从而获得更相关的建议和代码片段。可以指定编码约定、库以及偏好的注释形式。既可以为整个存储库创建说明，也可以为特定文件类型或任务创建说明。

说明文件有两种：

- `.github/copilot-instructions.md`：每次请求都会发送给 Copilot 的单个说明文件。应在其中记录与存储库大多数聊天或 CLI 请求相关的项目级信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建的文件，用于提供 TypeScript、Astro 等语言指南，或 UI 组件、单元测试等任务指南。

> [!NOTE]
> 在 IDE 中，说明文件只用于 Copilot Chat 生成代码，不用于代码补全或下一处编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级说明和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还支持使用其他标准的说明文件，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

全面讨论如何创建说明文件超出了本工作坊的范围，但示例项目展示了一种常见做法：

- 将 `copilot-instructions.md` 中的内容限定为项目级指导，例如项目描述、结构和全局编码标准。
- 使用 `*.instructions.md` 为特定文件类型（单元测试、Astro 组件、数据层）或任务提供指导。
- 使用自然语言并保持说明清晰，提供正确和错误代码的示例。

说明文件没有唯一正确的写法，使用 AI 也没有唯一的方法。通过实践可以发现适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有完善的说明文件集合。浏览项目文件时，可能会看到针对 [UI 更新][ui-instructions]和 [Astro][astro-instructions] 等任务的说明。
>
> Copilot 也可以帮助生成说明文件。不同界面的操作方式各异，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。相关课程会在适用时介绍这些操作。
>
> 想寻找模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中包含大量说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看项目中的自定义说明文件

先阅读此存储库自带的说明文件。项目中有一个核心 `copilot-instructions.md` 文件，以及一组用于不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，留意项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。**Code standards** 下还包括 **GitHub Actions Workflows** 指导。这些说明适用于你与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意 Astro、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它会设置相对于存储库根目录的 glob 模式。这里，任何符合 `**/*.test.ts` 的 TypeScript 测试文件都会匹配。
5. 阅读此项目中用于创建单元测试的具体说明。
6. 打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件末尾。查看其中指向其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的说明集拆分成较小、可复用的文件，并指向 Copilot 可参考的示例。链接路径相对于说明文件，而不是存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求代码中添加文档注释。接下来的步骤会添加 TSDoc 文档注释和文件注释标题的规则。

## 添加新的存储库标准

接下来只需编辑一次：添加一项项目级规则，要求在代码中使用 TSDoc 文档注释和文件级注释标题。之后本工作坊分配议题时，云智能体会采用这项规则。

编辑前，先创建一个分支（云智能体会从议题目标分支读取说明，但仍应规范地提交更改）：

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

之前提到，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在将编码标准写入其中，提升代码建议的质量。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。查看其中记录的编码标准；目前还没有代码文档规则，因此生成的辅助函数没有文档注释。
3. 在现有标准下方添加以下 Markdown，要求 Copilot 添加文件注释标题和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，可以在存储库级文件（`.github/copilot-instructions.md`）中添加全局说明，也可以使用 `*.instructions.md` 为特定语言、文件类型或任务提供指导。项目级文档注释标准适合放在存储库级文件中。

## 提交、推送并合并说明更新

云智能体会从议题所针对的分支读取说明。下一练习中，将议题分配给 Copilot 时，它会从 `main` 创建分支，因此必须先将说明更改合入 `main`，云智能体才能加载。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 指向 `main` 的拉取请求并将其合并。之后的练习中，云智能体就会使用这些说明。

> [!TIP]
> 如果希望在本工作坊中直接使用 `main`，可以跳过分支步骤并直接提交到 `main`。创建分支是为了让工作坊更贴近真实项目的处理方式。

## 总结和后续步骤

你了解了 Copilot 如何加载此项目中的说明文件，并在 `.github/copilot-instructions.md` 中添加了新的存储库级标准。接下来的工作流中，可以在云智能体生成的拉取请求中看到该标准的应用。

接下来，[将第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 的说明文件][instruction-files]
- [创建有效自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 说明文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
