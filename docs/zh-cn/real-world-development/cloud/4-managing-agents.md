---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你要求 Copilot 云代理分别处理了三项任务，以改善用户体验并添加功能。云代理虽然设计为异步、自主运行，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云代理的任务，包括 GitHub.com 上的[代理页面][agents-page]。在这个任务控制中心中，你可以查看所有具有未关闭拉取请求（PR）的代理任务、了解代理执行的操作，并在会话进行中提供指导。

本课程将介绍如何：

- 使用代理页面监控云代理任务。
- 在会话进行中提供指导，请求增加功能。

## 场景

将任务分配给代理以创建高对比度模式后，团队意识到也可以同时添加浅色模式。由于代理正在更新网站样式并添加切换功能，因此加入此功能很合理。现在你要指导代理工作，确保它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云代理任务

查看当前分配给 Copilot 云代理的任务状态。

1. 访问 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。你应该能看到已分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 具体显示的步骤因 Copilot 当前工作状态和处理方案而异。

4. 同时留意右侧显示的 PR 面板。你可以在此查看 PR 和更改的文件，以便进一步监控。

## 指导云代理

了解当前活动任务后，现在请 Copilot 在实现高对比度模式时加入浅色模式切换开关。

1. 选择与添加高对比度模式相关的会话。确切标题会因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到代理完成设置并开始工作。看到类似下方的消息时，就表示已开始处理任务。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![代理页面上 Copilot 任务的屏幕截图，其中高亮显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 会继续处理更新后的任务！收到消息时，Copilot 会先完成当前步骤，然后将新请求纳入后续工作。

这同样需要几分钟。等待时，可以停下来回顾目前学到和探索的内容。

## 总结和后续步骤

本课程介绍了 Copilot 代理页面，它是监控和指导 GitHub Copilot 云代理任务的中心位置。你可以在此跟踪所有活动和已完成的任务、审查代理执行的工作，并重定向正在运行的任务以调整范围或提供更多指导。

本课程介绍了以下概念：

- 使用任务控制中心和代理页面监控云代理任务。
- 重定向进行中的会话以请求增加功能。

Copilot 正在完成无障碍功能，接下来[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
