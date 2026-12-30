---
title: "练习 6 - 使用 Playwright MCP 验证功能"
description: "在 CLI 中配置 Playwright MCP，并在真实浏览器中检查筛选行为。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Model Context Protocol（MCP）可以把外部工具连接到 Copilot。本练习配置 Playwright MCP，使 Copilot 能在浏览器中观察筛选功能。

## 配置 MCP

使用项目提供的 MCP 配置或 Copilot CLI 的 MCP 命令添加 Playwright 服务。确认配置引用的是当前环境，并且服务已启用。

## 启动应用

请求 Copilot 启动应用并报告可访问的 URL：

```plaintext
Start the app and leave the development server running. Report the forwarded browser URL.
```

## 使用浏览器验证筛选

请求 Copilot 在浏览器中执行筛选操作，并检查：

- 默认状态。
- 每个筛选选项。
- 无匹配结果状态。
- 筛选结果与页面数据一致。

要求智能体报告观察到的行为，并对失败情况提供可复现的证据。

> [!WARNING]
> 不要将浏览器截图或自动检查作为唯一证据。还应查看代码、运行测试并确认 MCP 工具的实际结果。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
