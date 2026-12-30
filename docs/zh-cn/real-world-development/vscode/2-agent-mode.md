---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并运行测试等操作。开发人员的工作流程通常包括查找所有相关文件、修改代码、运行测试、调试、发现遗漏文件、再次修改……诸如此类。

这时就可以使用 Copilot 智能体模式。

Copilot 智能体模式能够在 IDE 中更自主地工作。它的行为类似开发人员：先探索现有项目结构，再执行必要的更新、运行测试等任务，并自动修复发现的问题。接下来了解如何使用智能体模式为网站添加新功能。

> [!NOTE]
> 尽管名称相似，智能体模式和云智能体提供的是两种不同体验。智能体模式直接在 IDE 中执行任务，便于快速反馈和交互。云智能体则像团队中的程序员一样异步工作，通过议题和拉取请求与你交互。

本练习将学习如何：

- 使用 Copilot 智能体模式探索项目、查找相关文件并协调修改。
- 使用 GitHub Copilot 智能体模式跨 UI 和数据层实现新功能。
- 在将更改合入代码库前，审查 Copilot 智能体模式生成的更改和测试。

## 场景

游戏列表不断增长，你希望用户可以按类别和发行商筛选。上一练习中已经添加了发行商辅助函数，现在将使用 Copilot 智能体模式完成其余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

进行任何更改之前，先浏览 Tailspin Toys 网站，了解其当前功能。

该网站是一个以开发者为主题的桌游众筹平台，用户可以浏览游戏列表并查看详情。网站是单个 Astro 应用程序，构建时会将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，没有单独的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/`，交互功能则通过小型、作用范围明确的 Astro `<script>` 使用标准 DOM API 实现。

### 启动网站

项目提供了 `npm run dev` 命令来启动单个 Astro 开发服务器。可以按以下步骤在 GitHub Codespace 中运行：

1. 返回 codespace。上一练习完成后，当前分支应为 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新的终端窗口。
3. 为筛选功能创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器准备就绪后，会显示类似以下内容的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框，询问是否要为 `http://localhost:4321` 打开浏览器窗口，请选择 **x** 将其关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择终端中显示的 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 codespace 中选择终端里的 localhost 链接时，系统会自动将其重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是指向 codespace 的私有隧道，网站服务器现在就在其中运行。

### 浏览网站

网站运行后，可以体验其功能。主要页面包括：

- **主页**：显示桌游列表及其标题、图片和说明。
- **游戏详情页**：选择游戏后进入详情页，可查看标题、说明、发行商和类别等信息。

## 与 Copilot 一起查看待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始一个全新对话。不同练习使用的模式和模型可能不同，相关步骤会在需要时说明。

网站的初始实现已可正常运行，但我们希望添加新功能。先查看待办工作。使用模板创建项目时，系统已自动创建一组议题；请 GitHub Copilot 列出这些议题。

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。**Agent** 智能体可以自主规划并修改多个文件、运行终端命令和调用工具。

   ![显示 Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并未表示偏好任何特定模型。编写本工作坊时使用了 Claude Sonnet 4.5，因此将其写入说明，希望确保建议较为一致并提供良好体验。不过，大型语言模型具有概率性，收到的建议可能与工作坊中的示例不同。这是完全正常且符合预期的。

> [!NOTE]
> 由于大型语言模型具有概率性，Copilot 可能使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示，询问待办议题：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，运行列出所有议题的命令。
5. 审查生成的议题列表。

请注意，Copilot 还会根据它认为对用户最有帮助的程度对议题进行排序。

## 查看说明文件

在启动智能体生成代码之前，先查看用于向 Copilot 提供上下文的说明文件。这里会使用 [user interface (UI)][ui-instructions] 文件，其中包含如何为网站添加功能的指导。

1. 在 codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 留意其中关于添加功能的总体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 指向多种文件类型专用说明的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 说明文件可以引用其他说明文件和项目文件。路径相对于说明文件所在位置。这样可以复用说明、将复杂说明拆分成较小部分，并提供示例和模板。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## 实现筛选功能

完成筛选功能至少需要对应用程序进行三项独立更新：

- 添加或改进数据层中其余的筛选逻辑（`src/lib/`）。
- 为筛选行为添加或更新测试。
- 更新游戏列表页面，添加筛选 UI。

此外，将所有内容合入代码库前，需要运行测试并确保测试通过。Copilot 智能体模式可以为你完成这些任务！现在开始添加功能。

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions** 和 **ui** 说明文件。

   ![选择 UI 说明文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉菜单中仍然选择了 **Agent**。

   ![显示 Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确认模型仍为 **Claude Sonnet 4.5**。
5. 使用以下提示，请 Copilot 根据待办列表中的相关议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何先探索项目并查找相关文件。你会看到它查找数据层辅助函数、UI 和测试，然后修改文件并运行测试。

   ![Copilot 探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个步骤，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂度，可能需要几分钟。过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，每项更改都会显示 **Keep** 或 **Undo** 按钮，因此无需在工作进行时选择它们。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 窗格中请求确认运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，也可能看到某些测试失败。这没有关系！Copilot 会在生成代码和运行测试之间反复迭代，直到完成任务且不再检测到错误。

   ![包含 Copilot 智能体模式完整会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 务必审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，体验新功能！
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习中，你了解了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加新功能。你学习了如何：

- 使用 GitHub Copilot 智能体模式跨 UI 和数据层实现新功能。
- 使用 Copilot 智能体模式探索项目、查找相关文件并协调修改。
- 在将更改合入代码库前，审查 Copilot 智能体模式生成的更改和测试。

接下来，[使用 Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 额外探索练习 — 实现分页

随着游戏列表不断增长，需要添加分页功能。运用本练习中学到的技能，提示 Copilot 更新网站并实现分页。可以考虑以下方面：

- 遵循现有最佳实践，包括使用现有说明文件。
- 考虑分页方式：允许用户选择每页大小，还是使用固定值。
- 编写提示时，应提供 Copilot 所需的指导，以按预期实现功能。
- 可能需要与 GitHub Copilot 迭代交互，请求修改并提供上下文。这是使用 Copilot 时的正常流程！

## 资源

- [Copilot ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
