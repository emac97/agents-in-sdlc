---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)は、GitHub 上で Copilot を非同期に実行します。GitHub の作業を割り当てると、cloud agent がバックグラウンドでリポジトリを調査し、変更を加え、プルリクエストを作成します。

演習では、cloud agent が参照するカスタム指示を追加し、GitHub Issue を割り当てて実装を任せます。カスタムエージェントで作業方針を調整し、エージェントダッシュボードでセッションを監視・案内し、最後に PR をレビューして反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成 |
| [1. カスタム指示][ex1] | コンテキスト | cloud agent が参照する指示を追加 |
| [2. Cloud Agent][ex2] | 非同期エージェント | Copilot cloud agent に Issue を割り当て |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用 |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視して案内 |
| [5. 反復改善][ex5] | レビュー | PR をレビューし、Copilot の成果を改善して次へ進む |

## 前提条件

- [ ] GitHub Copilot Student、Pro、Pro+、Business、または Enterprise が有効な GitHub アカウント
- [ ] アカウントまたは Organization で Copilot cloud agent が有効

> [!TIP]
> GitHub Education の認証済み学生は、GitHub Copilot を無料で利用できます。Copilot Student プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI が含まれます。

> [!NOTE]
> Cloud agent は Copilot Student、Pro、Pro+、Business、Enterpriseで利用できます。Copilot Business または Enterpriseでは、管理者が Organization に対して有効化する必要があります。

## 開始

**[演習 0: 前提条件から開始][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
