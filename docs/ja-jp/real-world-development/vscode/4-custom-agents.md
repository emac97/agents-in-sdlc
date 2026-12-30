---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

[カスタムエージェント][custom-agents-concept]は、特定のタスクやドメイン向けに作成する GitHub Copilot の専門アシスタントです。`.github/agents` に Markdown ファイルを定義し、ベストプラクティス、コーディングパターン、ドメイン知識を提供できます。

カスタムエージェントは、プロジェクトの `.github/agents` または `~/.copilot/agents` に配置します。各ファイルには `name` と `description` を含む YAML フロントマターと、動作や指示を定義するプロンプトがあります。

カスタムエージェントは作業者、スキルはツールと考えると整理しやすいです。この演習では、アクセシビリティガイドラインに沿ってサイトをレビュー・更新するアクセシビリティカスタムエージェントを使用します。

## シナリオ

Tailspin Toys はアクセシビリティを重視しており、ユーザーが切り替えられる高コントラストモードを追加します。

## アクセシビリティカスタムエージェントを確認

1. Codespace に戻り、新しいブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` を含む YAML フロントマターを確認します。

> [!CAUTION]
> カスタムエージェントではフロントマターが必須です。

4. アクセシブルなウェブサイトの生成、ベストプラクティス、コード例、一般的な落とし穴を確認します。

## Copilot Chatでカスタムエージェントを使用

VS Code のエージェントピッカーには、`.github/agents` に定義されたカスタムエージェントが表示されます。

1. Copilot Chat を開き、**New Chat** を選択します。
2. エージェントピッカーで **Accessibility agent** を選択します。
3. 次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Copilot がコードベースを調査し、変更を提案し、プロジェクトへ適用します。
5. 変更されたファイルと差分を確認します。

> [!NOTE]
> 作業には数分かかる場合があります。Astro コンポーネント、CSS、関連テストへ実際に変更が加えられます。

## 要約と次のステップ

カスタムエージェントを使って、アクセシビリティ対応の専門指示を Copilot に適用しました。

次は、[エージェントの作業を監視して案内][next-lesson]し、ライトモードの切り替えを追加します。

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
