---
title: "练习 5 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义代理][previous-lesson] |
|:--|

使用 GitHub Copilot 代理模式时，它会自主工作：探索代码库、提出更改、编辑文件并运行命令。由于这些工作会在你的计算机上实时进行，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。你可以在聊天中查看每个差异、接受或拒绝单项更改，并通过后续提示指导对话，在不离开编辑器的情况下完善或扩展工作。

本练习将介绍如何：

- 实时监控无障碍代理的工作。
- 审查并接受建议的文件编辑。
- 在会话进行中指导代理，在高对比度模式之外添加浅色模式切换开关。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义代理正在实现高对比度模式。开发过程中，设计团队又提出了一个请求：为觉得默认主题太暗的用户添加浅色模式切换开关。你无需从头开始新对话，可以指导现有会话继续完成这项工作。

## 监控 Copilot 的进度

Copilot Chat 视图会显示代理执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会在聊天中以内联差异的形式显示，并提供 **Keep** / **Undo** 控件。

1. 返回练习 4 中使用的 Copilot Chat 视图。
2. 代理工作时滚动聊天内容，查看每次工具调用。你会看到文件读取、文件编辑以及需要运行的终端命令。
3. 代理提出文件编辑时，差异会以内联方式显示：
    - 选择 **Keep** 接受更改。
    - 选择 **Undo** 撤销更改，让代理重新尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看该会话中代理修改的全部文件。

> [!NOTE]
> 如果工具调用请求许可（例如运行终端命令），代理会暂停并显示 **Allow** 提示。只批准你信任的命令。

5. 等待代理完成高对比度模式的实现。完成后应会显示总结更改内容的消息。

## 指导代理添加浅色模式

高对比度模式实现后，在同一对话中继续添加浅色模式切换开关。由于仍在同一个聊天会话中，代理会保留之前工作的上下文，包括修改的组件、使用的样式方案和设置的本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 代理会接着此前的工作，探索已做的更改并提出浅色模式的新增内容。
3. 与高对比度模式一样，逐项审查新更改。对每项差异使用 **Keep** 或 **Undo**。
4. 如果代理的方向不符合预期（例如尝试重构切换 UI），可以选择聊天输入框旁的 **Stop** 按钮停止任务，然后发送澄清后的后续消息。

> [!TIP]
> 指导进行中的会话比重新开始更快。可以使用后续提示要求调整（“简化 CSS，改用 CSS 变量，不要重复选择器”）、纠正方向（“不要添加第三个开关，将浅色模式整合到现有设置面板”），或扩展范围（“同时为两个开关添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查代理修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 查看更改文件列表。应该能看到 Astro 组件、样式和相关测试的更新。
3. 打开几个更改文件并检查差异。确认自定义代理中的无障碍模式已体现在代码中，例如 ARIA 属性、键盘导航、语义化 HTML 和本地存储。
4. 确认满意后，在 Source Control 面板中暂存并提交更改。下一课会发布这些更改。

## 总结和后续步骤

你使用 Copilot Chat 代理模式监控并指导了进行中的会话：逐项审查文件编辑、接受或拒绝更改，并通过后续提示扩展工作，同时保留现有上下文。

本课程介绍了以下概念：

- 实时监控代理工作。
- 接受或拒绝单项文件编辑。
- 通过后续提示指导进行中的会话。

在[下一课][next-lesson]中，你将把无障碍工作发布为拉取请求，并审查本实验中本地自定义代理生成的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
