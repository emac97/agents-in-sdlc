---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

[カスタムエージェント][custom-agents-concept]は、開発ワークフローの特定タスクや領域向けに作成する GitHub Copilot の専門アシスタントです。リポジトリの `.github/agents` に Markdown ファイルを定義し、指示、ベストプラクティス、コーディングパターン、ドメイン知識を Copilot に提供できます。アクセシビリティエージェントやセキュリティエージェントなど、チームの専門知識を再利用可能なエージェントへ定式化できます。

カスタムエージェントは、プロジェクトの `.github/agents` または `~/.copilot/agents` に配置します。各ファイルには少なくとも `name` と `description` を含む YAML フロントマターと、動作、専門性、指示を定義する Markdown プロンプトがあります。

## シナリオ

Tailspin Toys はアクセシビリティを重視しており、高コントラストモードの切り替えを実装するカスタムエージェントを使用します。

## アクセシビリティカスタムエージェントを確認

1. Codespace に戻ります。
2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` を含む YAML フロントマターを確認します。

> [!CAUTION]
> カスタムエージェントでは、`name` と `description` を含むフロントマターが必須です。

4. コード生成時の責任、アクセシビリティのベストプラクティス、HTML/CSS/JavaScript の例、よくある落とし穴を確認します。

## Issue を作成して割り当て

Mission control を使うと、すべてのエージェントタスクを監視し、追加の案内を送れます。

1. リポジトリで **Issues** を開きます。
2. **New issue**、続いて **Blank issue** を選択します。
3. タイトルを `Add high contrast mode to website` にします。
4. 説明に次の要件を記載します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. Issue を作成します。
6. **Assign to Copilot** を開き、**Accessibility agent** を選択します。
7. **Assign** を選択します。

## 要約と次のステップ

カスタムエージェントは、特定のタスクやドメイン向けの専門 AI アシスタントです。チームの専門知識と標準を再利用可能なエージェントへ定式化できます。

次は、[エージェントセッションを監視して案内][next-lesson]します。

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
