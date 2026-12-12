---
title: "练习 2 - GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都面临技术债务问题。这可能是尚未解决的安全问题、需要更新的旧代码，也可能是因为一直没有时间实现而搁置的功能请求。GitHub Copilot 云代理可以自主处理代码更新和功能添加等任务。任务完成后，代理会创建草稿 PR，供开发者审查。这样可以将繁琐任务交给代理，加快开发流程，让开发者专注于更重要的工作。

本练习将介绍如何使用 Copilot 云代理：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 理解 issue 范围明确的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初创建网站的承包商没有留下完善的文档，事实上，代码完全缺少文档。首先，团队希望为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现体验。他们想在每款游戏的详情页显示相关游戏（同类别的其他游戏），让用户继续浏览。当前不需要完善的实现，只需要一个可用于用户体验验收测试的版本。这项工作目前受其他优先级更高的 issue 阻塞。

这两项任务都可能很快被降级为低优先级，适合分配给 Copilot 云代理。代理可以在后台处理这些任务，让开发者继续其他工作，之后再回来审查 Copilot 的成果并确认一切符合预期。

## 了解 GitHub Copilot 云代理

[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像开发者一样在后台执行任务。你可以通过多种方式启动任务，例如[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求以跟踪进度、设置工作环境并开始处理任务。你可以在任务进行中或完成后查看 Copilot 会话。提出的解决方案准备好供你审查时，Copilot 会在拉取请求中提及你。

## 明确指令范围的重要性

GitHub Copilot 没有魔法，不会让你跳过思考。即使看似简单的操作，也可能包含复杂细节，因此[为 Copilot 云代理明确任务范围][cloud-agent-best-practices]非常重要。应将它视为 AI 结对编程伙伴：分阶段工作、学习、尝试并不断调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义指令

前面的练习介绍了自定义指令及其如何引导 Copilot。如果你已经完成自定义指令练习，就已看到 `.github/copilot-instructions.md` 的作用；如果还没完成，现在可以快速查看。将工作分配给 Copilot 云代理前，先只读查看存储库中已有的指令文件，稍后便能观察它们的影响。

在 GitHub 网站界面中打开存储库的以下文件；如果已启动 Codespace，也可以在其中打开：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其留意 TypeScript 规范和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter，它将指令限定在 `**/*.test.ts` 文件中。

下一节将 `Code lacks documentation` issue 分配给云代理时，注意查看生成的拉取请求中是否包含 TSDoc 文档注释、TypeScript 规范和文件注释头。这些内容来自上述指令文件。后续练习审查 PR 时还会再次提到。

## 设置 Copilot 云代理的开发环境

无论由谁编写代码，通常都需要特定环境并运行一些设置脚本，以确保环境准备就绪。将任务分配给 Copilot 也是如此，因为它会像软件工程师一样处理任务。

云代理使用 [GitHub Actions][github-actions] 作为工作环境。你可以创建[专用设置工作流][setup-workflow]，并将其配置在 `.github/workflows/copilot-setup-steps.yml` 文件中，让它在代理开始工作前运行，以便安装所需的开发工具和依赖项。实验室已预先配置此工作流，以便顺利完成实验并展示相关功能。它会为单体 Astro 应用安装 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及已迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可在存储库的“Actions”选项卡中测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 仅授予这些步骤所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果设置步骤不克隆存储库，步骤完成后 Copilot 会自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用环境设置 - Node.js（整个应用现在基于 Astro 和 Drizzle/libSQL）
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

      # 迁移并填充本地 SQLite 数据库，为构建和测试准备数据。
      - name: Set up the database
        run: npm run db:setup
```

此文件与其他 GitHub 工作流类似，但有几个关键点：

- 其中只有一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- 注意 `workflow_dispatch` 触发器。它允许你从存储库的 **Actions** 选项卡手动运行工作流，这样可以先测试工作流是否成功，而不必等待 Copilot 启动它。

## 添加文档

大家都知道文档的重要性，但大多数项目要么文档过时，要么完全缺少文档。这类技术债务经常被忽视，降低工作效率，也让维护代码库或帮助新开发者加入团队变得更加困难。幸运的是，Copilot 擅长编写文档，因此非常适合将此 issue 分配给 Copilot 云代理。它会在后台生成所需文档。之后的练习会再回来审查其成果。

1. 在新浏览器标签页中访问 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新 issue 对话框。
4. 选择 **Blank issue** 创建空白 issue。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开新创建的拉取请求（PR），其标题类似于 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，你应该会看到 Copilot 创建的待办清单。

> [!NOTE]
> Copilot 可能需要几分钟才能在 PR 中显示待办清单。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定最佳处理方案。

13. 查看待办清单和计划执行的任务。
14. 向下滚动拉取请求时间线，查看 Copilot 已开始处理 issue 的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新页面才能看到更新后的状态指示器。

16. 浏览实时会话，观察 Copilot 如何解决问题，包括探索代码、了解当前状态、暂停思考并决定合适方案，以及编写代码。

这可能需要几分钟。Copilot 云代理的主要目标之一是异步执行任务，让我们能处理其他工作。接下来利用这一特点，再为 Copilot 云代理分配另一项任务，然后我们会转而为应用编写新功能。

## 在游戏详情页添加相关游戏部分

如前所述，GitHub Copilot 云代理的一项优势是可以拆分工作：你专注于一组任务，代理则处理另一组任务。即使为设计团队添加相关游戏部分并不需要太长时间，也可以把这段时间用于其他工作。现在将任务分配给 Copilot 云代理。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新 issue 对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为：`Show related games on the game details page`
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

随后，你应该会在 issue 的第一条评论中看到一组 👀，表示 Copilot 已开始处理！

![Copilot 用眼睛表情符号表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 现在正在认真处理第二项请求！Copilot 云代理的工作方式类似软件工程师，因此你不需要一直监控它；等任务完成后再审查即可。现在来创建并使用自定义代理。

## 总结和后续步骤

本课程介绍了 [GitHub Copilot 云代理][copilot-agents]。使用云代理可以将 issue 分配给 Copilot，让它异步处理任务。你可以让 Copilot 处理技术债务、创建新功能，或协助将代码从一个框架迁移到另一个框架。

本课程介绍了以下概念：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 明确 issue 范围的重要性。
- 将 issue 分配给 Copilot。

Copilot 正在后台处理任务，现在可以转而创建和使用自定义代理。[Copilot 云代理也可以使用 MCP 服务器][cloud-agent-mcp]，并且能够读取前面模块中介绍的自定义指令。

## 资源

- [关于 Copilot 云代理][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
