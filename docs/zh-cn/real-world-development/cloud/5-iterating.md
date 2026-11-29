---
title: "练习 5：迭代优化 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 审查工作成果

在整个实验中，你与 GitHub Copilot 合作完成了多个任务，以改进用户体验并添加功能。你请 Copilot 为代码添加文档、为设计团队实现相关游戏功能以便他们迭代优化，并添加高对比度和浅色模式切换等无障碍功能。现在来检查代码更改；必要时向 Copilot 提供反馈，改进它的工作。完成后，再让团队其他成员参与审查。

### 场景

如前所述，引入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并遵循正常的 DevOps 流程。基于此，在允许团队其他成员审查之前，先检查 GitHub Copilot 生成的文档、相关游戏功能和无障碍功能。

## GitHub Copilot cloud agent 的安全机制

由于 Copilot cloud agent 会在没有监督的情况下异步执行任务，因此它有一些安全约束，确保工作过程安全可靠：

- Copilot 对存储库只有读取权限，对它创建的代码分支才有写入权限。
- Cloud agent 在 GitHub Actions 中运行，并创建一个独立的临时工作环境。
- 运行任何 GitHub Actions 工作流前，都需要经过人工批准。
- [默认情况下，对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也包括在内。

## 审查生成的文档

先查看 GitHub Copilot cloud agent 创建的第一个拉取请求（PR）：为代码添加文档。此处会使用 GitHub.com 标准 PR 界面。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括调用外部 MCP 服务器。如果需要，可以[自定义或禁用 Copilot cloud agent 的防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation** 或更详细的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。请等待 Copilot 完成工作。这可能需要几分钟，你可以休息片刻或回顾之前学到的内容。

4. 拉取请求准备就绪后，选择 **Files changed** 选项卡，审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新更新的代码，其中包括新生成的 TSDoc 文档注释和其他文档。具体更改可能会有所不同。

    浏览更改时，留意 TSDoc 文档注释、TypeScript 规范和注释头。这些内容来自你在练习 2 开始时查看的自定义指令文件。

6. 完成审查并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
7. 你应该会看到一些工作流正在等待批准的提示。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)
9. 你应该会看到工作流在拉取请求的检查部分排队运行。如果一切正常，单个 Astro app 的项目检查应该会通过。这可能需要几分钟。

## 请求 GitHub Copilot 更改

与 Copilot 协作并不是单向的。你可以像提及团队成员一样，在拉取请求评论或代码行内评论中提及 Copilot。Copilot 会读取这些评论，并启动新的会话来处理请求。由于结果具有非确定性，我们无法提供固定的提示文本。你可以请 Copilot 更新以下内容：

- 在每个代码文件开头添加简短的注释头，说明文件用途。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro app 的结构。

1. 添加评论，请求 Copilot 更改生成的文档，并像提及其他用户一样提及 **@copilot**。可以使用上面的任一建议，也可以提出其他文档要求。
2. 选择 **View Session**，查看 Copilot 执行任务。留意 Copilot 如何启动新会话进行更新。
3. 可以选择 **Back to pull request** 返回拉取请求。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，拉取请求中应该会出现新的提交。
5. 选择 **Files changed** 选项卡，审查更改。

你可以继续迭代，直到满意为止。之后可以将 PR 从草稿转换为准备审查状态，并将其合并到主分支。

![将 PR 转为准备审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

接下来返回 Copilot 为“在游戏详情页显示相关游戏” issue 创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Show related games on the game details page** 或更详细的 PR。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 完成审查并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
6. 你应该会看到一些工作流正在等待批准的提示。
7. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)
8. 你应该会看到工作流在拉取请求的检查部分排队运行。如果一切正常，单个 Astro app 的项目检查应该会通过。这可能需要几分钟。
9. **可选：** 你也可以在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace 和终端，然后运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已实现相关游戏功能！和之前一样，你可以继续迭代并请求 Copilot 更新。例如，可以要求它调整显示的相关游戏数量，或添加注释头和 TSDoc 文档注释（请记住，分配此任务时，你还没有更新自定义指令！）。和之前一样，可以在 **Conversation** 选项卡中添加评论，Copilot 会读取评论并启动新会话。

## 审查无障碍功能

最后，审查使用无障碍访问自定义代理实现的功能。此 PR 应该同时包含练习 3 中分配的高对比度模式，以及练习 4 在任务控制中心中提出的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Add high contrast mode to website** 或更详细的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。请等待 Copilot 完成工作，这可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查实现，特别关注以下内容：
   - 用于切换模式的 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 完成审查并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
7. 你应该会看到一些工作流正在等待批准的提示。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)
9. 你应该会看到工作流在拉取请求的检查部分排队运行。如果一切正常，单个 Astro app 的项目检查应该会通过。这可能需要几分钟。
10. **可选：** 你也可以在 Codespace 中切换到此分支，手动测试无障碍功能。打开 Codespace 和终端，然后运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换功能，并确认刷新页面后设置仍然有效。

留意无障碍访问自定义代理如何引导 Copilot 按照无障碍最佳实践实现这些功能。如果发现无障碍问题或改进空间，可以像之前审查 PR 时一样在评论中提及 **@copilot**，请求更新。

## 可选练习 — 继续委派任务

当你可以把真实待办事项交给 cloud agent 并专注于其他工作时，它的效果最佳。为了养成这种习惯，可以在存储库中创建更多 issue 并分配给 Copilot。可以尝试：

- 在游戏详情页创建支持者兴趣表单。
- 在游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成 Cloud agent 实验环境中的练习。通过这些课程，你：

- **查看了存储库附带的自定义指令文件**，以便之后观察它们对 cloud agent 输出的影响。
- **将 issue 分配给 Copilot cloud agent**，并观察它设置环境、制定计划并异步执行任务。
- **创建并使用自定义代理**来实现无障碍访问功能，添加高对比度和浅色模式切换。
- **将 Copilot agents 页面用作任务控制中心**，在无障碍访问会话运行期间监控并引导它。
- **审查并迭代 cloud agent 的拉取请求**，通过提及 `@copilot` 请求更改，并批准工作流。

## 回顾和后续步骤

你已完成 Cloud agent 实验环境。如果想继续探索，其他实验环境也提供了互补的练习：

- 🖥️ **[VS Code 实验环境](../../vscode/)** — 直接在 IDE 中探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 实验环境](../../cli/)** — 在终端中交付两项经过审查的更改，体验 Plan 和 Autopilot 模式、代理技能、自定义 QA 代理、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云端代理桥接。

也可以在自己的存储库中尝试以下后续任务：

- 将重构或测试覆盖率 issue 分配给 cloud agent。
- 为其他领域创建自定义代理。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 代理][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent 防火墙][agent-firewall]

---

| [← 上一课：管理代理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
