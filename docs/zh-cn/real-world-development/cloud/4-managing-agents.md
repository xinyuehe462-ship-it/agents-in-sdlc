---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两个练习中，你让 Copilot 云智能体执行了三项任务，目标是改善用户体验并添加功能。虽然云智能体能够异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，你可以查看所有有未关闭拉取请求（PR）的智能体任务、了解它们执行的操作，还可以引导正在进行的会话。

本课程将学习如何：

- 浏览智能体页面并监控云智能体任务；
- 引导正在进行的会话，要求添加其他功能。

## 场景

将高对比度模式任务分配给智能体后，团队意识到也可以同时添加浅色模式。网站正在更新样式并增加模式切换功能，因此加入此功能很合适。你将引导智能体，使它同时实现浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

先查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。列表应包含分配给 Copilot 的任务，例如：
   - 更新代码文档；
   - 生成用于修改游戏的 API；
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码；
   - 为 Copilot 创建工作环境；
   - 设置 MCP 服务器；
   - 执行完成任务所需的其他操作。

> [!NOTE]
> 具体显示的步骤会根据 Copilot 的工作状态和执行方式而变化。

4. 留意右侧的拉取请求面板。在这里可以查看 PR 和已更改的文件，以便进一步监控。

## 引导云智能体

现在你已了解正在运行的任务，可以在 Copilot 实现高对比度模式时要求它也加入浅色模式。

1. 选择正在添加高对比度模式的会话。会话标题会根据 Copilot 使用的名称和当前进度而变化。

    ![Mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成环境设置并开始工作。此时会出现类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面上的云智能体任务截图，突出显示 Steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务。收到消息时，它正在进行的步骤完成后，就会把新要求纳入工作流程。

这同样需要几分钟。等待期间，可以暂停一下，回顾目前学到和探索的内容。

## 总结和后续步骤

本课程介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot 云智能体任务的中心位置。通过这个控制中心，你可以跟踪所有正在进行和已完成的任务、审查工作，也可以重定向正在运行的任务以调整范围或补充指导。

你了解了以下内容：

- 使用任务控制中心和智能体页面监控云智能体任务；
- 重定向正在进行的会话以请求添加功能。

Copilot 正在完成无障碍功能。接下来请[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
