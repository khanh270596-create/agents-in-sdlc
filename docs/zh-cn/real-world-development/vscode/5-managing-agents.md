---
title: "练习 5 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义代理][previous-lesson] |
|:--|

在代理模式下使用 GitHub Copilot 时，它会自主探索代码库、提出更改建议、编辑文件并运行命令。由于这些工作会实时发生在你的计算机上，VS Code 中的 Copilot Chat 会显示所有工具调用和文件编辑。你可以直接在聊天中审查每个差异、接受或拒绝单项更改，并通过后续提示引导对话、优化或扩展工作，无需离开编辑器。

本练习将介绍如何：

- 实时监控无障碍访问代理的工作。
- 审查并接受建议的文件编辑。
- 在会话进行期间引导代理，在高对比度模式旁添加浅色模式切换开关。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍访问自定义代理正在实现高对比度模式。工作进行期间，设计团队提出了额外需求——他们也希望为觉得默认主题太暗的用户添加浅色模式切换开关。你无需从头开始新对话，而是引导当前会话扩展工作范围。

## 监控 Copilot 的进度

Copilot Chat 视图会显示代理执行的每个步骤，包括探索的文件、运行的命令和建议的编辑。每项文件编辑都会以内联差异的形式显示，并提供 **Keep** 和 **Undo** 控件。

1. 返回练习 4 中使用的 Copilot Chat 视图。
2. 代理工作期间，滚动聊天内容，查看每个工具调用。你会看到文件读取、文件编辑，以及它请求运行的终端命令。
3. 代理建议编辑文件时，差异会以内联方式显示：
    - 选择 **Keep** 接受更改。
    - 选择 **Undo** 撤销更改，让代理再次尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看代理在本次会话中修改的所有文件。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），代理会暂停并显示 **Allow** 提示。只批准你信任的命令。

5. 等待代理完成高对比度模式的实现。完成后应会显示更改摘要。

## 引导代理添加浅色模式

现在高对比度模式已经就绪，可以继续在同一对话中添加浅色模式切换开关。同一聊天会话会保留先前工作的上下文，包括代理修改的组件、采用的样式方案和设置的本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 代理会接着之前的工作继续探索已做的更改，并提出添加浅色模式的方案。
3. 像审查高对比度模式一样，逐项检查新建议的编辑。对每项差异使用 **Keep** 或 **Undo**。
4. 如果代理的方向不符合预期，例如试图以你不喜欢的方式重构开关 UI，可以选择聊天输入框旁的 **Stop** 按钮停止任务，然后发送说明需求的后续消息。

> [!TIP]
> 引导正在进行的会话比从头开始更快。可以使用后续提示要求调整（“简化 CSS，改用 CSS 变量而不是重复选择器”）、纠正方向（“不要添加第三个开关，将浅色模式整合到现有设置面板中”），或扩展范围（“为两个开关添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查代理修改的所有文件。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 审查已更改文件的完整列表。你应该会看到 Astro 组件、样式和相关测试的更新。
3. 打开几个已更改的文件并检查差异。确认自定义代理采用的无障碍模式已体现在代码中，例如 ARIA 属性、键盘导航、语义化 HTML 和本地存储。
4. 确认满意后，在 Source Control 面板中暂存并提交更改。下一课会发布这些更改。

## 总结和后续步骤

你使用 Copilot Chat 代理模式监控并引导正在进行的会话——审查每项文件编辑、接受或拒绝更改，并在保留上下文的情况下发送后续提示扩展工作。

本课程介绍了以下概念：

- 实时监控代理的工作。
- 接受或拒绝单项文件编辑。
- 在会话进行期间使用后续提示进行引导。

在[下一课][next-lesson]中，你将通过拉取请求发布无障碍功能，并审查本实验中本地自定义代理完成的工作。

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
