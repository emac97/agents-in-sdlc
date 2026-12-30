---
title: "练习 10 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用定制及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

已在一个连续的 Tailspin Toys 工作流中使用 GitHub Copilot CLI：

- 准备 Codespace，安装 CLI，并找到筛选议题。
- 添加星级评分，在转发的浏览器中检查结果，并合并第一个拉取请求。
- 在 Plan、Autopilot 和 Interactive 模式之间规划、构建并检查筛选功能。
- 使用自定义说明，并更新 `quality-checks` 技能以运行项目检查。
- 配置 Playwright MCP，在真实浏览器中检查筛选行为。
- 创建 QA 自定义智能体并收集需求、覆盖率和验证证据。
- 检查完整更改并通过 Agent Merge 合并筛选 PR。
- 探索上下文、模型、共享和可选云委派。

## 已交付的内容

工作坊包含两个 PR：

1. **星级评分**：在游戏卡片上显示现有 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流**：实现筛选、应用说明、更新质量检查报告、创建 QA 配置并添加测试。

## 验证方式

已通过自动化测试、人工浏览器检查和 Copilot 的 MCP 浏览器观察验证代码。若测试缺口真实存在，则补充测试；若无需新测试即可覆盖需求，则无需为了覆盖率数字而添加无关测试。

## 最佳实践

提供给 Copilot 的上下文和工具会影响其工作。说明设定标准，技能描述可重复任务，自定义智能体定义专业角色，MCP 服务器连接外部工具。合并前应检查实际更改和工具结果，而不只读取智能体摘要。

根据任务选择模式和模型：Plan 用于构建前的规划，Interactive 用于保持参与，Autopilot 用于范围明确的任务。例行修改使用较快模型，复杂工作使用能力更强的模型。

## 后续步骤

继续在生产代码、个人项目或团队工作中使用这些工具，并与团队分享经验。

若要继续扩展 Tailspin Toys，可探索[Foundry Backer Concierge 系列][foundry]；若要比较其他环境，请访问 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或[Copilot cloud agent 工作坊][cloud]。

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
