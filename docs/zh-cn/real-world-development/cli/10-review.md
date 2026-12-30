---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在 Tailspin Toys 的完整工作流中使用了 GitHub Copilot CLI。你完成了以下工作：

- 准备 Codespace、安装 Copilot CLI、了解项目并找到预先创建的筛选议题。
- 添加星级评分，在转发的浏览器中审查结果，并亲自合并第一个拉取请求（PR）。
- 从筛选议题开始，在 Plan 模式中确定方案，在 Autopilot 模式中构建功能，并在 Interactive 模式中审查。
- 使用自定义说明引导智能体，然后自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议（MCP）服务器，并在真实浏览器中体验筛选功能。
- 创建并选择质量保证（QA）自定义智能体，以检查需求、覆盖率、技能结果和浏览器证据。
- 审查完整的筛选功能更改，并授权 Agent Merge 合并筛选 PR。
- 探索用于上下文、模型、共享和可选委派给云智能体的斜杠命令。

## 交付的内容

本工作坊包含两个 PR 阶段，每个阶段都从更新后的 `main` 分支创建独立分支：

1. **星级评分**：在游戏卡片上显示已有的 `starRating`，以及明确的未评分状态。
2. **筛选和质量工作流**：实现筛选功能、更新说明并将其应用到功能中、自定义 `quality-checks` 报告、创建 QA 配置文件，并添加相关测试。

从规划筛选功能到创建 PR，你一直在使用同一对话和分支。为了简化工作坊，我们将这些工作放进同一个 PR。

## 不同类型的验证

你通过多种方式检查代码：自动测试、自己在浏览器中检查，以及通过 MCP 让 Copilot 在浏览器中体验。`quality-checks` 技能运行了单元测试、lint 和类型检查，并采用你新设置的格式报告结果。QA 则将这些结果与需求审查和测试覆盖率检查整合起来，再供 PR 使用。

新增测试应当弥补真实缺口；QA 执行后认为无需新增测试，也可能是正确的。授权合并前，请审查代码和证据。更改后应重新生成受影响的验证证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作方式。在本工作坊中，你更新了说明、自定义了技能、创建了 QA 配置文件并配置了 MCP 服务器。这些自定义项可以在不同会话中复用，也可以随着团队需求变化进行调整。说明用于设定标准，技能用于描述可重复执行的任务，自定义智能体用于定义专业角色，MCP 服务器则连接外部工具。请审查实际更改和工具结果，不要只看智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 在构建前梳理方案，使用 **Interactive** 协作完成范围明确的更改，使用 **Autopilot** 处理范围清晰的任务。常规编辑可选用更快的模型，复杂工作则可选择能力更强的模型。

上下文和基础设施同样重要。清楚说明要构建*什么*、*为什么*以及*如何实现*，能显著影响输出结果。

## 继续探索

核心工作流已完成。还可以了解一些 CLI 功能：

- 使用 `/review` 请求代码审查智能体分析更改。
- 使用 `/rubber-duck` 讨论问题并获得不同视角。
- 使用 `/fleet` 并行协调相互独立的子任务。
- 使用 `/worktree` 隔离单独任务。
- 使用 `/delegate` 将任务发送给 Copilot 云智能体。

## 后续步骤

提升工具使用能力的最佳方式就是持续使用它！可以用它编写生产代码、个人项目，或者实现你多年来一直想做却还没来得及动手的小应用。与团队分享经验，也向团队成员学习。别忘了继续查阅文档。

如果想在终端中扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列课程][foundry]。若要比较其他开发环境，可以浏览 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot 云智能体工作坊][cloud]。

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
