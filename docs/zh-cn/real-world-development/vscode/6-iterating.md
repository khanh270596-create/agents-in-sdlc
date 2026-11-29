---
title: "练习 6 - 迭代优化 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← 上一课：监控和管理代理][previous-lesson] |
| :-- |

## 审查工作成果

在整个实验中，你与 GitHub Copilot 合作完成了多个任务，以改进用户体验。你使用代理模式实现了客户端和服务器端筛选功能，使用 Playwright MCP 服务器在浏览器中手动测试，然后使用自定义代理实现了高对比度和浅色模式切换等无障碍功能，并在会话进行期间引导代理扩展工作。现在该发布本地更改，并按照团队平时的方式审查它们了。

### 场景

引入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。Copilot 生成的内容仍然需要经过正式的审查流程。现在将 Codespace 中的无障碍功能更改推送到分支、创建拉取请求，并在让团队其他成员参与之前完整审查差异。

## 发布无障碍功能

你在[练习 4][exercise-4]和[练习 5][exercise-5]中使用无障碍访问自定义代理实现的高对比度和浅色模式切换，现已作为已提交的更改保存在 Codespace 中。接下来将它们推送到分支并创建拉取请求，供团队其他成员审查。

1. 返回 Codespace。
2. 在 VS Code 中打开 **Source Control** 视图。
3. 确认无障碍功能更改已经提交。如果练习 5 后仍有未提交的更改，请暂存并提交，使用类似 `Add high-contrast and light-mode toggles` 的描述性消息。
4. 选择 **Publish Branch** 发布分支（也可以使用 **...** 菜单 → **Push**）。
5. VS Code 会提供在 github.com 上打开新分支的选项。接受提示，或者手动打开存储库，并选择分支横幅中的 **Compare & pull request**。
6. 设置清晰的标题（例如 `Add high-contrast and light-mode toggles`），并简要说明所做的工作及其原因。
7. 选择 **Create pull request**。
8. PR 创建后，选择 **Files changed** 选项卡，完整审查更改。特别留意：
   - 用于切换模式的 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

9. 返回 **Conversation** 选项卡。
10. 如果工作流正在等待批准，请选择 **Approve and run workflows**。

    ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

11. 等待工作流完成。一切正常时，检查应该会通过。

> [!TIP]
> 想让其他人审查无障碍功能吗？可以在 PR 评论中提及 `@copilot`，并请求它执行类似“审查此 PR 是否存在其他 WCAG 问题”或“提出键盘导航改进建议”的任务。Copilot 会启动新会话来处理评论。

## 可选练习 - 继续在本地探索

在 IDE 中与代理迭代协作是一项技能，只有不断练习才能提高。可以在 VS Code 中启动后续会话，尝试：

- 在游戏详情页添加支持者兴趣表单。
- 在游戏列表页实现分页。
- 为 `src/lib/` 中的数据访问辅助函数添加输入验证和错误处理。
- 扩大无障碍访问代理的工作范围，例如审查整个网站中的键盘焦点顺序。

## 总结

恭喜——你已完成 VS Code 实验环境中的练习！通过本实验，你：

- **使用 Playwright MCP 手动测试了功能。** 你添加了 Playwright MCP 服务器，并让 Copilot 在创建拉取请求前操控浏览器验证筛选功能。
- **使用代理模式协调跨层更改。** 你在单个会话中添加了涉及客户端、服务器和测试的筛选功能。
- **使用了自定义代理。** 你在代理选择器中选择无障碍访问代理，并观察它如何根据存储库要求实现高对比度模式。
- **管理并引导代理会话。** 你以内联方式审查建议的更改，接受所需内容，并通过浅色模式提示扩展会话工作。
- **通过拉取请求完成工作流程。** 你发布了本地更改，并像团队一样从头到尾审查了它们。

## 回顾和后续步骤

本次 VS Code 实验环境的必修内容到此结束。你可以就此停下，研讨会已经完成。

如果想继续探索 Copilot 代理功能，其他实验环境也会通过不同界面提供相关场景：

- 💻 **[CLI 实验环境](../../cli/)** — 在终端中交付两项经过审查的更改，体验 Plan 和 Autopilot 模式、技能、自定义 QA 代理、Playwright MCP、Agent Merge 和上下文感知交接。
- ☁️ **[Cloud agent 实验环境](../../cloud/)** — 将 issue 分配给 cloud agent，通过 agents 页面监控会话，并异步迭代优化拉取请求。

也可以继续扩展本次练习。在 [awesome-copilot][awesome-copilot] 中可以找到更多指令文件、自定义代理和技能，并根据自己的项目进行调整。

如果想尝试可选扩展，[可选：集成 Foundry][exercise-7] 会介绍如何使用 VS Code 和 Microsoft Foundry Toolkit 准备模型、部署 Backer Concierge 并将其连接到网站。

## 资源

- [GitHub Copilot][github-copilot]
- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一课：管理代理][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
