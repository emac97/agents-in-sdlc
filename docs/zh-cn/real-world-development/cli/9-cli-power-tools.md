---
title: "练习 9 - GitHub Copilot CLI 斜杠命令"
description: "探索上下文、模型、共享和可选云委派等实用 CLI 功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

本练习介绍可用于提高 Copilot CLI 工作效率的斜杠命令。

常用命令包括：

- `/review`：请求代码评审智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种视角。
- `/fleet`：并行编排独立子任务。
- `/worktree`：隔离独立任务。
- `/delegate`：将任务委派给 Copilot cloud agent。
- `/help`：查看当前会话可用命令。

## 选择合适工具

上下文和任务复杂度决定使用哪些命令。小幅修改可保持在一个会话中；独立任务可以使用 worktree；跨分支或异步工作可考虑委派。

> [!TIP]
> 委派前先确认目标分支、权限和验收标准。委派不会减少对结果的检查责任。

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
