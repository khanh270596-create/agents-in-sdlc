---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot cloud agent 执行了三个独立任务，用于改进用户体验和添加功能。Cloud agent 虽然可以异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[代理页面][agents-page]。在这个任务控制中心中，你可以查看所有具有未关闭拉取请求（PR）的代理任务。你可以探索代理执行的操作，甚至可以引导仍在进行的会话。

本课程将介绍如何：

- 使用代理页面监控 cloud agent 任务。
- 引导正在进行的会话，请求添加其他功能。

## 场景

将高对比度模式任务分配给代理后，团队意识到同时添加浅色模式也是个好时机。网站样式和切换功能已经在更新，将这项功能一并纳入似乎合乎逻辑。你需要引导代理的工作，确保它同时添加浅色模式和高对比度模式。

## 查看 Copilot cloud agent 任务

现在查看所有已分配给 Copilot cloud agent 的任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。你应该能看到已分配给 Copilot 的任务，包括：
    - 更新代码库文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择正在运行的任务之一，查看 Copilot 已执行的工作。这些操作可能包括：
    - 从存储库检出代码。
    - 创建 Copilot 的工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会因 Copilot 当前的工作状态和所采用的方法而异。

4. 同时留意右侧显示的拉取请求（PR）窗格。你可以通过该窗格查看 PR 及已更改的文件，以便进一步监控任务。

## 引导 cloud agent

查看当前正在执行的任务后，请求 Copilot 在实现高对比度模式时一并添加浅色模式切换开关。

1. 选择有关添加高对比度模式的会话。具体标题可能因 Copilot 使用的名称和当前任务状态而异。

    ![任务控制中心中的无障碍访问会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。出现类似下方的消息时，就表示已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot agents 页面中的任务截图，其中高亮显示了 steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 完成工作

和之前一样，Copilot 会继续处理更新后的任务！它会先完成发送消息时正在执行的步骤，再将新请求加入工作流程。

这同样需要几分钟，正好可以暂停一下，回顾目前学到和探索的内容。

## 总结和后续步骤

本课程介绍了 Copilot agents 页面，这是监控和引导 GitHub Copilot cloud agent 任务的中心位置。通过此任务控制中心，你可以跟踪所有活动和已完成的任务、审查代理执行的工作，并重定向正在进行的任务以调整范围或提供额外指导。

本课程介绍了以下概念：

- 使用任务控制中心和代理页面监控 cloud agent 任务。
- 重定向正在进行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能。接下来，你将[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
