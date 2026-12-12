---
title: "课程 8 - 创建并合并功能 PR"
description: "一起审查筛选功能、指令、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能实现、指令更新、技能更新、质量保证（QA）配置文件和测试都已保存在同一分支上。现在一起审查这些更改并创建拉取请求。你已亲自合并星级评分拉取请求（PR）；这次将让 **Agent Merge** 管理流程。

> [!NOTE]
> 通常会把功能、指令更新、技能更新和 QA 代理拆分成几个独立的 PR。为了简化研讨会流程，筛选功能和质量工作都保留在同一个会话和分支中，并一并放入此 PR。

本课程将介绍如何：

- 了解 Agent Merge 以及它如何自动处理合并生命周期。
- 检查完整的功能 PR 和验证证据。
- 完成审查后授权 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选功能工作流中，你使用 Copilot 规划、实现并验证了功能。现在 Tailspin Toys 希望自动处理剩余的 PR 工作，同时由开发者掌控合并授权。

## 了解 Agent Merge

**Agent Merge** 会在 GitHub Copilot app 中自动处理合并拉取请求所需的剩余工作。启用后，应用会话会读取 PR 并处理阻塞事项，包括修复持续集成（CI）检查失败、回复审查意见，以及在需要时进行变基；GitHub 允许后便会合并。它会在后台运行，应用重启后仍会继续，并在 PR 合并后自动关闭。

此前你都是亲自选择 **Merge pull request**。Agent Merge 可以代为处理，但编辑代码和合并仍需要你的明确授权。授予合并权限前，请审查代理获准执行的操作和实际工作。

## 使用 Agent Merge 管理 PR

所有代码都已创建并审查完成，现在让 Agent Merge 管理 PR 流程。

1. 使用代理选择器选择 **Default agent**。
2. 选择 **Create PR** 旁的下拉菜单。
3. 选择 **Agent Merge**。按钮会变为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮，启动流程。仅选择下拉菜单中的选项并不会启动该流程。

Agent Merge 流程将开始执行以下工作：

- 使用标题和说明创建拉取请求。
- 如果会话从 issue 开始，则在说明正文中引用相关 issue。
- 对目标分支执行变基或处理潜在合并冲突。
- 监控 CI 流程，确保所有检查通过。
- 监控 PR 中其他开发人员或 Copilot 代码审查提供的反馈，并进行更新以解决意见。
- 可以选择在所有操作成功后自动合并 PR。

现在让 Agent Merge 在所有检查通过后合并 PR。

5. 授予合并权限前，先审查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉菜单。
7. 确认 **Merge pull request** 旁已勾选。
8. 明确要求代理合并：

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 跟踪代理进度并解决它报告的任何阻塞事项。继续之前确认 PR 状态为 **Merged**；仅启用合并权限或代理仍在运行，都不能证明已完成合并。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护或权限限制。继续前先解决这些阻塞事项。

## 总结和后续步骤

你已自动处理开发流程中的多个环节，包括生成代码、测试和验证代码，以及管理拉取请求。本课程中，你：

- 了解了 Agent Merge 以及它如何自动处理合并生命周期。
- 检查了完整的功能 PR 和验证证据。
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

接下来，你将[使用现有画布并创建分类画布][next-lesson]，探索使用代理检查、规划和可视化工作的更多方式。

## 资源

- [使用 GitHub Copilot app 管理 issue 和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
