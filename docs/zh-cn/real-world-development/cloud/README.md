---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent][cloud-agent]** 可以在云端异步处理工作。可以在 GitHub 上分配任务，cloud agent 会在后台探索存储库、修改文件并创建拉取请求。

在这些练习中，将添加 cloud agent 遵循的自定义说明，分配议题并让智能体实现更改。随后查看并使用自定义智能体来调整工作方式、监控并引导智能体会话，最后检查拉取请求并迭代结果。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 Codespace |
| [1. 自定义说明][ex1] | 上下文 | 添加 cloud agent 遵循的说明 |
| [2. Cloud Agent][ex2] | 异步智能体 | 将议题分配给 Copilot cloud agent |
| [3. 自定义智能体][ex3] | 专用智能体 | 查看并使用自定义智能体 |
| [4. 管理智能体][ex4] | 监控 | 监控并引导智能体会话 |
| [5. 迭代][ex5] | 检查 | 检查 PR、迭代 Copilot 的工作并选择后续步骤 |

## 先决条件

参加本工作坊前，请确保具备：

- [ ] 已启用 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 账户
- [ ] 已为账户或组织启用 Copilot cloud agent

> [!TIP]
> 没有付费计划？经验证的学生可通过 [GitHub Education][student-plan] 免费使用 GitHub Copilot。

> [!NOTE]
> Cloud agent 可用于 **Copilot Student、Pro、Pro+、Business 和 Enterprise**；Copilot Free 不支持。使用 Business 或 Enterprise 时，管理员必须为组织启用。

> [!NOTE]
> 本工作坊不涉及 MCP。若要使用 MCP 服务器，请参阅 [CLI 工作坊][cli-workshop]或 [VS Code 工作坊][vscode-workshop]。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[student-plan]: https://github.com/education/students
[cli-workshop]: ../cli/
[vscode-workshop]: ../vscode/
[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
