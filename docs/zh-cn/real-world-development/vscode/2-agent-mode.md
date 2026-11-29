---
title: "练习 2 - 使用 Copilot Agent Mode 添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使对应用程序进行最简单的更新，通常也需要修改多个文件并执行一些操作，例如运行测试。作为开发人员，工作流程通常包括：找到所有相关文件、进行更改、运行测试、调试、找出遗漏的文件、再次修改……后面还有很多步骤。

Copilot Agent Mode 正是为此而设计的。

Copilot Agent Mode 可以在 IDE 中更自主地工作。它的行为类似开发人员：先探索现有项目结构，再执行所需更新、运行测试等任务，并自动修复发现的问题。接下来了解如何使用 Agent Mode 为网站添加新功能。

> [!NOTE]
> 名称相似，但代理模式和 cloud agent 面向两种不同的体验。代理模式在 IDE 中执行任务，支持快速反馈和交互。Cloud agent 则像团队成员一样异步工作，通过 issue 和拉取请求与你协作。

本练习将介绍如何：

- 使用 Copilot Agent Mode 探索项目并找到相关文件，再协调修改这些文件。
- 使用 GitHub Copilot Agent Mode 跨 UI 和数据层实现新功能。
- 在将代码合并到代码库之前，审查 Copilot Agent Mode 生成的更改和测试。

## 场景

游戏列表不断扩大，你希望用户能够按类别和发行商筛选。上一项练习中已经添加了发行商辅助函数，现在将使用 Copilot Agent Mode 完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

修改任何内容之前，先探索 Tailspin Toys 网站，了解它目前的功能。

该网站是一个围绕开发者主题的桌游众筹平台。用户可以浏览游戏列表并查看游戏详情。整个网站是一个 Astro app，在构建时将页面渲染为静态 HTML。页面在 frontmatter 中直接通过 Drizzle ORM 查询本地 SQLite 数据库——没有单独的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数放在 `src/lib/` 中；需要交互功能时，则使用调用标准 DOM API 的精简 Astro `<script>`。

### 启动网站

项目提供了 `npm run dev` 命令，用于启动单体 Astro 开发服务器。可以按照以下步骤在 GitHub Codespace 中运行：

1. 返回 Codespace。上一项练习后应已切回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新终端。
3. 创建并切换到用于筛选功能的新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，你会看到类似以下内容的横幅，其中显示服务器 URL：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框，询问是否要为 `http://localhost:4321` 打开浏览器窗口，请选择 **x** 关闭它。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 中选择终端里的 localhost URL 时，系统会自动将其重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是指向 Codespace 的私有隧道，此时网站服务器由 Codespace 提供！

### 探索网站

网站启动后，可以探索它的功能。网站主要包含以下功能：

- **主页**：显示桌游列表，包括标题、图片和说明。
- **游戏详情页**：选择游戏后，会打开详情页，显示标题、说明、发行商和类别等信息。

## 使用 Copilot 探索待办列表

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板，然后选择 **New Chat** 开始干净的新对话。模式和模型的选择因练习而异；每个步骤会在相关位置说明。

网站的初始实现已经可以正常工作，但我们希望添加更多功能。先查看待办列表。根据模板设置项目时，系统已自动创建一组 issue——请 GitHub Copilot 显示这些项目。

1. 在 Chat 视图的代理下拉菜单中选择 **Agent**。**Agent** 代理可以自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![Chat 视图中代理选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并未偏好某个特定模型。构建本研讨会时，我们使用了 Claude Sonnet 4.5，因此将它写入操作说明，希望代码建议相对一致，从而提供良好的体验。不过，由于 LLM 具有概率性，你看到的建议可能与研讨会中的说明不同。这完全正常，也是预期情况。

> [!NOTE]
> 由于 LLM 具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应该能够完成任务。

3. 发送以下提示，请 Copilot 查看 issue 待办列表：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```
4. 选择 **Continue**，运行列出所有 issue 的命令。
5. 审查生成的 issue 列表。

留意 Copilot 还会根据它认为对用户最有用的程度，为这些项目排定优先级。

## 查看指令文件

开始让代理生成代码之前，先查看用于向 Copilot 提供工作上下文的指令文件。你将使用[用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)文件，其中包含向网站添加功能时的指导。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 留意如何添加功能的整体指导，包括：
   - 架构概览。
   - 组件设计、可测试性和无障碍访问原则。
   - 指向特定文件类型指令的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指令文件可以引用其他指令文件和项目中的文件。路径相对于当前指令文件，这样便于复用内容、将复杂指令拆分成更小的部分，并提供示例和模板。

## 实现筛选功能

要完成筛选功能，至少需要对应用进行以下三项独立更新：

- 在数据层 (`src/lib/`) 添加或完善剩余筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页面，加入筛选 UI。

此外，合并前还需要运行测试并确保测试通过。Copilot Agent Mode 可以帮你完成这些任务！现在开始添加此功能。

1. 可以继续使用当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui` 指令文件。

   ![选择 UI 指令文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的代理下拉菜单中仍然选中 **Agent**。

   ![Chat 视图中代理选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确认仍然选中 **Claude Sonnet 4.5** 模型。
5. 使用以下提示，请 Copilot 根据待办列表中的相关 issue 实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何先探索项目并找到相关文件。你应该会看到它查找数据层辅助函数、UI 和测试，然后开始修改文件并运行测试。

   ![Copilot 正在探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多项任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂程度，这可能需要几分钟。过程中代码编辑器可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，每项更改都会显示 **Keep** 或 **Undo** 按钮，因此无需在工作进行期间选择它们。

7. 按 Copilot 的提示选择 **Continue**，运行测试。

   ![Copilot Chat 面板中的对话框截图，提示用户确认是否运行测试](../../../_images/ex3-agent-mode-run-tests.png)

8. 工作过程中可能会暂停，甚至出现测试失败。这没有关系！Copilot 会在生成代码和运行测试之间不断迭代，直到任务完成且未发现错误。

   ![Copilot Agent Mode 完成的 Chat 会话截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查看是否存在潜在问题。

> [!CAUTION]
> 请记住，始终需要审查 Copilot 或其他 AI 工具生成的代码。

10. 返回运行着网站的浏览器，探索新功能！
11. 确认一切正常并完成代码审查后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习介绍了如何使用 GitHub Copilot Agent Mode 为 Tailspin Toys 网站添加新功能。我们了解了如何：

- 使用 GitHub Copilot Agent Mode 跨 UI 和数据层实现新功能。
- 使用 Copilot Agent Mode 探索项目、找到相关文件并协调修改。
- 在将代码合并到代码库之前，审查 Copilot Agent Mode 生成的更改和测试。

接下来，使用 [Playwright MCP 服务器测试功能][next-lesson]并创建拉取请求。

### 扩展探索练习——实现分页

随着游戏列表不断增加，之后可能需要启用分页。使用本练习中学到的技能，请 Copilot 更新网站以实现分页。可以考虑：

- 遵循现有最佳实践，包括使用已有指令文件。
- 确定分页方式：允许用户选择每页大小，还是使用固定值。
- 编写提示时，提供 Copilot 所需的指导，确保实现符合你的要求。
- 你可能需要与 GitHub Copilot 多次迭代，提出更改请求并提供上下文。这是使用 Copilot 的正常流程！

## 资源

- [Copilot ask、edit 和 agent 模式：功能和适用场景][choose-mode]
- [VS Code 中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
