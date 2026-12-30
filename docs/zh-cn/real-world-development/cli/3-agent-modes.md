---
title: "练习 3 - 智能体模式：Plan 和 Autopilot"
description: "从议题规划筛选功能，以 Autopilot 构建，再以 Interactive 模式检查并迭代。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

本练习根据筛选议题规划并实现一个较大的功能。将依次使用 Plan 模式制定方案、用 Autopilot 模式构建、用 Interactive 模式检查。

## 查看议题

打开存储库中的筛选议题，记录要求、边界条件和验证标准。先理解现有筛选体验，再选择实现位置。

## 使用 Plan 模式

切换到 Plan 模式，让 Copilot 制定方案但暂不修改项目。要求智能体说明要修改的文件、测试策略和潜在权衡。

```plaintext
Plan the filtering feature described in the repository issue. Identify the relevant files, implementation steps, edge cases, and verification approach. Do not edit files yet.
```

检查方案是否满足议题，并根据需要请求澄清或修正。

## 使用 Autopilot 模式构建

确认方案后切换到 Autopilot 模式，并要求智能体实现筛选功能。允许自动运行项目检查，但仍需复核所有修改。

```plaintext
Implement the filtering feature from the approved plan. Add tests and run the relevant checks. Keep the implementation focused on the issue.
```

## 使用 Interactive 模式检查

切换到 Interactive 模式，检查差异并验证筛选行为。请求修正明显问题，并在浏览器中确认成功及失败状态。

> [!NOTE]
> 模式影响交互方式，不会消除代码检查责任。合并前仍需审核代码、测试和实际行为。

## 总结和后续步骤

已体验从议题到计划，再到构建和检查的完整流程。接下来使用自定义说明指导 Copilot。

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
