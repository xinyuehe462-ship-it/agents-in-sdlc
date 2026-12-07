---
title: "第 8 课 - 创建并合并功能 PR"
description: "一并审查筛选功能、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能实现、说明更新、技能更新、质量保证（QA）配置和测试都已保存在同一个分支中。现在一起审查并创建拉取请求。你已自行合并星级评分 PR；这次将让 **Agent Merge** 管理流程。

> [!NOTE]
> 通常会把功能、说明更新、技能更新和 QA 智能体拆分到几个独立的 PR。为了简化研讨会流程，筛选功能和质量工作都保留在同一个会话和分支中，并通过这个 PR 一起提交。

本课将介绍如何：

- 了解 Agent Merge 及其如何自动处理合并流程；
- 查看完整功能 PR 和验证证据；
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选工作流中，你使用 Copilot 规划、实现并验证了一项功能。Tailspin Toys 现在希望自动处理剩余 PR 工作，同时让开发者保留合并授权权。

## 认识 Agent Merge

**Agent Merge** 可以在 GitHub Copilot app 中自动处理拉取请求合并前的剩余工作。启用后，应用会话会读取 PR 并处理阻塞项——修复失败的持续集成（CI）检查、回应审查评论，并在需要时变基——在 GitHub 允许合并后完成合并。它会在后台运行，应用重启后仍会继续，并在 PR 合并后自动关闭。

到目前为止，你都是自行选择 **Merge pull request**。Agent Merge 可以接手这项工作，但编辑代码和合并仍需要明确授权。授予合并权限前，请审查它被允许执行的操作和工作内容。

## 使用 Agent Merge 管理 PR

代码已全部完成并审查，现在让 Agent Merge 管理 PR 流程。

1. 在智能体选择器中选择 **Default agent**。
2. 选择 **Create PR** 旁的下拉菜单。
3. 选择 **Agent Merge**。此时按钮会更改为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮以启动流程。仅选择下拉菜单中的选项并不会启动流程。

Agent Merge 流程随即启动。它将：

- 创建包含标题和说明的拉取请求；
- 如果会话从 issue 开始，则在说明正文中引用相关 issue；
- 对目标分支变基，或处理潜在的合并冲突；
- 监视 CI 流程，确保所有检查通过；
- 监视 PR 中其他开发人员或 Copilot 代码审查的反馈，并进行更新以解决评论；
- 可以选择在所有操作成功后自动合并 PR。

现在让 Agent Merge 在所有检查通过后合并 PR。

5. 授予合并权限前，审查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉菜单。
7. 确认 **Merge pull request** 旁有勾选标记。
8. 明确要求智能体合并：

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 跟踪进度并解决报告的阻塞项。继续前确认 PR 状态为 **Merged**；启用了合并权限或智能体仍在运行，都不代表已完成合并。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护或缺失的权限。继续前请先解决这些阻塞项。

## 总结和后续步骤

你已自动处理开发流程中的多个环节，包括生成代码、测试和验证代码，以及管理拉取请求。本课中你：

- 了解了 Agent Merge 及其自动处理合并流程的方式；
- 查看了完整功能 PR 和验证证据；
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

接下来，你将[使用现有画布并创建一个分流画布][next-lesson]，体验与智能体共同检查、规划和可视化工作的更多方式。

## 资源

- [使用 GitHub Copilot app 管理 issue 和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
