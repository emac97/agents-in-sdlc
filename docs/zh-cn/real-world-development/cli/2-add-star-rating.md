---
title: "练习 2 - 添加星级评分：快速入门"
description: "使用 Copilot CLI 修改游戏卡片，在转发的浏览器中检查，并合并第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在已安装 Copilot CLI并尝试过对话，可以开始对项目做第一次小改动。游戏数据已有星级评分，但主页的游戏卡片尚未显示它。

在本练习中，将：

- 在功能分支上开始一次专注的 Copilot 对话。
- 请求智能体对项目做小幅修改。
- 使用 `/diff` 检查更改。
- 启动应用并在转发的浏览器中确认结果。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，详情页已经显示。练习中将让智能体在每张游戏卡片上显示现有评分，并保留现有布局。

## 开始对话并请求更改

1. 返回 Codespace，并在终端中启动 Copilot：

   ```bash
   copilot --yolo
   ```

2. 使用 `/new` 开始新会话，然后发送：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## 检查差异

使用 `/diff` 检查每个已修改文件，确认有评分时显示数值，`starRating` 为 `null` 时显示 `No rating yet`，并确认测试覆盖这两种状态。

> [!NOTE]
> Copilot 是概率性的，不是确定性的。应检查行为，而不是要求完全相同的实现。

## 检查更改

请 Copilot 启动应用，并在 Codespaces 转发的浏览器中确认星级评分：

```plaintext
Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
```

确认端口 `4321` 可用后，选择 **Open in Browser**。

## 创建并合并拉取请求

1. 请求智能体提交已检查的更改。
2. 输入 `/pr create` 创建拉取请求。
3. 检查更改和检查结果。
4. 准备就绪后选择 **Merge pull request**。
5. 使用 `/exit` 退出 Copilot CLI，并更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

恭喜，已使用 GitHub Copilot CLI 完成第一次更改。

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
