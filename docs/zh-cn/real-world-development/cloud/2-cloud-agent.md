---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云智能体可以自主更新代码和添加功能。完成工作后，它会创建草稿 PR，供开发人员审查。这样可以将繁琐任务交给智能体，加快开发流程，让开发人员专注于更重要的工作。

本练习将探索 Copilot 云智能体的以下方面：

- 自定义代码生成环境。
- 确保操作安全。
- 编写范围明确的议题。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初承包网站开发的团队没有为代码添加文档。团队希望先为应用程序中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改善游戏发现体验。他们希望每款游戏的详情页显示相关游戏，即相同类别的其他游戏，方便用户继续浏览。他们目前不需要经过精细设计的实现，只想要一个可用于验收测试 UX 的初步版本。这项工作目前会阻碍团队进度，但还有优先级更高的议题。

这两项任务很容易被不断推迟，因此适合分配给 Copilot 云智能体。它可以在后台异步处理，开发人员则继续其他工作，稍后再回来审查 Copilot 的成果。

## 介绍 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像人类开发人员一样在后台执行任务。和与开发人员协作一样，有多种方式使用云智能体，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求跟踪进度、设置工作环境并开始处理任务。你可以在会话进行中或结束后查看详情。解决方案准备好审查时，Copilot 会在拉取请求中提及你。

## 编写范围明确的说明很重要

GitHub Copilot 并没有魔法，也不能替代思考。即使看似简单的操作，深入分析后也会发现复杂性，因此要注意[明确云智能体的任务范围][cloud-agent-best-practices]。应把它看作 AI 配对程序员，分阶段工作、持续学习、尝试和调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义说明

之前的练习介绍了自定义说明及其如何引导 Copilot。如果已经完成自定义说明练习，就会看到 `.github/copilot-instructions.md` 的实际作用；如果还没有完成，现在可以快速查看。将任务分配给 Copilot 云智能体之前，先只读浏览存储库现有说明文件，以便之后观察它们的影响。

在 GitHub 网页界面或已运行的 codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，特别留意 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter，它将说明限定到 `**/*.test.ts` 文件。

下一节将 **Code lacks documentation** 议题分配给云智能体时，留意生成的 PR 中的 TSDoc 注释、TypeScript 约定和文件注释标题；这些要求来自上述说明文件。稍后练习中审查 PR 时还会再次说明。

## 设置 Copilot 云智能体的开发环境

无论由谁编写代码，通常都需要特定环境和一些设置脚本，确保所有内容可正常运行。将任务分配给 Copilot 时也是如此，它会像软件工程师一样工作。

云智能体使用 [GitHub Actions][github-actions] 作为工作环境。你可以创建专用设置工作流 `.github/workflows/copilot-setup-steps.yml`，在它开始工作前运行，以便访问开发工具和依赖项。本实验已预先配置此工作流，以便顺利进行并提供学习机会。它会为 Copilot 准备 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及单个 Astro 应用程序已迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可从存储库的 "Actions" 选项卡测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 权限应仅满足这些步骤所需的最低要求。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果不在设置步骤中克隆，步骤完成后 Copilot 会自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，使构建和测试有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

该文件看起来和其他 GitHub 工作流相似，但有几点需要注意：

- 它包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- `workflow_dispatch` 触发器允许你在存储库的 **Actions** 选项卡中手动运行工作流。这样可以先验证工作流运行成功，不必等待 Copilot 启动它。

## 添加代码文档

每个人都知道文档的重要性，但大多数项目的信息都已过时或完全缺失。这类技术债务常常无人处理，降低工作效率，也增加维护代码库或帮助新开发人员熟悉项目的难度。Copilot 擅长创建文档，因此这是分配给云智能体的理想任务。它会在后台生成所需文档。之后的练习会审查这项工作。

1. 在新浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建新议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

   ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的 PR，标题类似 `[WIP]: Code lacks documentation`。如果列表中暂时没有新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 的待办事项列表可能需要几分钟才会显示在 PR 中。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的方案。

13. 查看待办事项和它计划完成的任务。
14. 向下滚动 PR 时间线，查看 Copilot 开始处理议题的更新。
15. 选择 **View session** 按钮。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新页面才能看到状态更新。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码、了解当前状态、暂停思考并确定合适计划，以及生成代码。

此过程可能需要几分钟。Copilot 云智能体的主要目的之一是异步执行任务，让我们能专注于其他工作。现在就利用这一点：再分配一项任务给云智能体，同时开始编写代码，为应用添加功能。

## 在游戏详情页添加相关游戏

如前所述，Copilot 云智能体的一大优势是可以拆分工作：你专注于一组任务，它则处理另一组。为设计团队添加相关游戏部分可能不需要很长时间，但也可以把这段时间用来处理其他工作。现在将任务分配给 Copilot 云智能体。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

   ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，议题的第一条评论上会出现一组 👀，表示 Copilot 正在处理任务！

![Copilot 使用眼睛表情表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求！云智能体的工作方式与软件工程师类似，因此无需主动监控；任务完成后再审查即可。现在可以继续了解如何创建和使用自定义智能体。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。你可以将议题分配给云智能体，让 Copilot 异步完成任务，例如解决技术债务、创建新功能或迁移代码框架。

本课探索了以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 编写范围明确的议题。
- 将议题分配给 Copilot。

云智能体正在后台工作，现在可以开始创建并使用自定义智能体。[Copilot 云智能体也可以使用 MCP 服务器][cloud-agent-mcp]，并能读取之前模块介绍的自定义说明。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
