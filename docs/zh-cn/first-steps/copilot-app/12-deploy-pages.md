---
title: "练习 12 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot app 配置 Pages 工作流，检查其拉取请求，并验证上线的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages 为 Space Quiz 提供公开访问地址。Copilot 可以准备工作流并指导部署，但仍需由你检查更改并确认网站已上线。

在本课程中，将：

- 要求 Copilot 配置 GitHub Pages 部署。
- 合并前检查工作流和拉取请求。
- 跟踪部署并验证发布的网站。

## 场景

Space Quiz 已位于 GitHub 存储库中，但用户仍需要一种简单的方式来体验它。使用 GitHub Pages 发布单文件网站，可以通过公开 URL 访问，无需添加服务器或运行时依赖项。

## 请 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。发送提示前，请检查批准设置和目标存储库。使用 **Approve all** 时，可能不会再次显示确认提示。

在 `space-quiz` 的 Copilot app 会话中发送：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 检查工作流和拉取请求

1. 确认只有在存储库不存在 README 时才添加它。
2. 检查拉取请求中的工作流构建和部署步骤、触发器及权限。
3. 确认工作流从默认分支部署，而不是从未合并的拉取请求部署。
4. 根据需要请求修正并检查更新后的差异；必需检查通过后再授权合并。

## 授权合并和部署

> [!WARNING]
> 以下提示授权智能体合并已检查的拉取请求、修改存储库 Pages 设置并发布网站。请仅在完成检查并确认存储库和拉取请求后发送。

将 `<PR_NUMBER>` 替换为已检查的拉取请求编号，然后发送单独的提示：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：已合并的 space-quiz 拉取请求；成功运行的 GitHub Actions Deploy website，其中包含 Build website、Upload artifact 和 Deploy to Pages 步骤；以及位于 yourname.github.io/space-quiz/ 的在线 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 持续跟踪 GitHub Actions 部署，直至成功。
2. 打开报告的 URL，并确认 Space Quiz 已加载。

如果智能体无法启用 Pages 或合并拉取请求，请按其提供的具体说明操作。只有部署成功且网站可加载时，才算完成任务。

## 总结和后续步骤

Space Quiz 现已作为在线网站提供，并已亲自验证部署，而不是仅依赖智能体的报告。继续访问[练习 13：检查并规划后续步骤][next-lesson]。

[next-lesson]: ../13-review/
