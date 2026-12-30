---
title: "演習 3 - Playwright MCPサーバーで機能をテスト"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルタリング機能を作成しました。PR を作成する前にブラウザーで実際に動作することを確認します。Playwright MCP サーバーを接続し、Copilot に実ブラウザーでテストさせます。

この演習では、MCP、MCP サーバーの追加、Playwright によるフィルタリング検証、ブランチの公開、PR 作成を行います。

## Model Context Protocol（MCP）

![エージェントモードのコンテキスト、LLM、MCP サーバーや VS Code 拡張機能から提供されるツールとのやり取りを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol（MCP）][mcp-blog-post]は、AI エージェントが外部ツールやサービスと通信する標準です。MCP サーバーはリソースやツールへの橋渡しを行います。

- **[GitHub MCP Server][github-mcp-server]**: リポジトリ、Issue、プルリクエストを管理する API を提供します。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ってブラウザー操作を行います。

> [!CAUTION]
> MCP サーバーは依存関係と同じように扱います。ソース、公開元、セキュリティ影響を確認し、信頼できるサーバーだけを使用してください。

## MCP 設定を確認

`.vscode/mcp.json` に使用可能な MCP サーバーが設定されています。

1. `.vscode/mcp.json` を開きます。
2. `github` サーバーが設定されていることを確認します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この設定により、前の演習で Copilot がバックログの Issue を参照できました。

## Playwright MCP サーバーを追加

1. `.vscode/mcp.json` に `playwright` を追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

ローカルサーバーでは、VS Code が `npx @playwright/mcp@latest` を実行して起動します。Codespace にはデスクトップがないため、`--headless` が必要です。

> [!NOTE]
> ブラウザーが見つからない場合は、`npx playwright install chromium` を実行します。

## サーバーを起動して信頼

MCP サーバーは必要時に起動します。`.vscode/mcp.json` の `playwright` に表示される **Start** を選択し、設定を確認します。

## フィルタリング機能をテスト

アプリが `http://localhost:4321`で起動している状態で、Copilot に次の検証を依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot の結果を Issue の受け入れ基準と照合し、問題があれば修正を依頼します。

## ブランチを公開して PR を作成

1. **Source Control** で Copilot の変更を確認します。
2. **+** アイコンでステージします。
3. コミットメッセージを生成し、コミットします。
4. **Publish** を選択してブランチをプッシュします。
5. Copilot Chat の新しいセッションで Agent を選択します。
6. 次のプロンプトを送信します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

7. PR リンクを開きますが、まだマージしません。

## 要約と次のステップ

MCP を使って外部ツールへアクセスし、Playwright でフィルタリング機能を検証し、PR を作成しました。次は[カスタムエージェントを作成][next-lesson]します。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
