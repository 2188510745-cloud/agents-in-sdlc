---
title: "第 9 课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云端委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

和其他优秀的 CLI 工具一样，GitHub Copilot CLI 提供了许多斜杠命令。这些命令可以访问高级功能、后台信息和其他配置选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令，现在再探索一些实用命令。

本课将完成以下任务：

- 使用 `/context` 和 `/compact` 查看 Copilot 如何管理对话上下文。
- 使用 `/model` 了解可用模型。
- 了解如何使用 `/share` 导出或共享会话。
- 探索用于并行工作、工作树以及委派给 cloud agent 的可选命令。

## 场景

核心 CLI 工作流已完成。现在了解其他一些功能：管理上下文、切换模型、共享会话，以及选择是否将任务委派给 [Copilot cloud agent][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理较大或较复杂的任务时，可能会达到模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩对话；你也可以使用斜杠命令检查或手动压缩。

1. 返回 Codespace。如果 Copilot CLI 尚未打开，请从存储库根目录启动。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前 token 使用量，以及上下文在系统说明、工具、消息和剩余空间之间的分布。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果当前对话较短，差异可能不明显。

> [!NOTE]
> Copilot CLI 会在上下文窗口即将填满时自动压缩上下文。想自行决定压缩时机时，可以使用 `/compact`。如果要切换到无关任务并开始新对话，可以使用 `/clear` 或 `/new`。

## 选择模型

不同模型各有优势，开发者的偏好也各不相同。Copilot CLI 可以列出可用模型，并允许你选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 查看可用模型和用量信息。
3. 保留当前模型、选择其他模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

团队成员共享经验有助于提升所有人使用 AI 工具的能力。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布为 GitHub gist。

1. 输入 `/help`，查看当前安装版本中 `/share` 的选项。
2. 如果要共享此会话，请选择适合的目标，例如使用 `/share file` 在本地导出 Markdown 文件。
3. 发送或发布导出内容前先进行审查。会话导出内容可能包含提示、回复和项目详情。

发布链接或 gist 是可选的。不要发布团队不打算公开的存储库或对话内容。

## 可选：扩展并行工作或委派任务

核心工作坊内容已完成。Copilot CLI 还为较大型的任务提供以下命令：

- `/fleet` 可以将相互独立的子任务分配给子智能体并行执行。
- `/worktree` 可以为单独任务创建隔离的 Git 工作树。
- `/delegate` 可以将任务发送给 Copilot cloud agent，由它异步工作并可能打开拉取请求。

这些命令是可选的，因为它们可能会创建额外的工作树或远程工作。尝试前，请开始一个范围明确的新任务，并按照常规流程审查结果。想进一步了解异步智能体工作，可以继续学习 [cloud agent 工作坊][cloud-workshop]。

## 总结和后续步骤

Copilot CLI 斜杠命令可以帮助你配置工具、共享会话并查看后台状态。本课中，你：

- 使用 `/context` 和 `/compact` 查看 Copilot 如何管理对话上下文。
- 使用 `/model` 了解可用模型。
- 了解了如何使用 `/share` 导出或共享会话。
- 探索了用于并行工作、工作树以及委派给 cloud agent 的可选命令。

Copilot CLI 还有更多斜杠命令值得探索！接下来，[回顾本工作坊内容][next-lesson]，并了解后续学习方向。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
