---
title: "レッスン 6 - Playwright MCPで機能を検証"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くだけでは十分ではありません。データや外部サービスの扱い、Copilot で利用できる追加ツールも必要です。ここで MCP サーバーが役立ちます。MCP サーバーを使うと、Copilot は CLI に組み込まれた機能を超えてツールやサービスへアクセスできます。

このレッスンでは、次のことを行います。

- Model Context Protocol（MCP）と Copilot CLI の連携を理解する。
- 未設定の場合は Playwright MCP サーバーを追加する。
- エージェントにブラウザー操作とフィルタリング機能の検証を依頼する。

## シナリオ

UI の更新は、実際に UI を操作しないと十分に検証できません。Copilot がユーザー同様にウェブサイトを操作できるようにし、変更が期待どおりに動作するか確認します。

## Model Context Protocol（MCP）

[Model Context Protocol（MCP）][mcp-blog-post]は、AI エージェントが外部ツールやサービスと通信する方法です。MCP を使うと、エージェントは最新情報へアクセスし、代理で操作を実行できます。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、Issue、プルリクエストを管理する API へアクセスします。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化機能を提供します。

> [!CAUTION]
> MCP サーバーはプロジェクトの依存関係と同じように扱ってください。使用前にソースコードを確認し、公開元とセキュリティ影響を評価してください。

## Playwright MCP サーバーを追加

Playwright MCP サーバーが利用可能でない場合は、ユーザーと同じように Copilot がウェブサイトを操作できるよう追加します。

> [!NOTE]
> Copilot CLI に Playwright MCP が設定済みの場合は、セットアップを省略して次へ進んでください。

1. Codespace に戻ります。
2. 次のコマンドを入力します。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` を入力し、<kbd>Tab</kbd> を押します。
4. サーバータイプが **STDIO** のままであることを確認し、<kbd>Enter</kbd> を押してから <kbd>Tab</kbd> を押します。
5. **Command** に次を入力します。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）を押して保存します。
7. <kbd>Esc</kbd> で MCP ダイアログを終了します。

## Copilot に Playwrightで機能を確認させる

これまで手動で機能を確認しました。次は Playwright MCP を使って同じ検証を実行します。

1. 次のプロンプトを使用します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常 MCP サーバーの必要性を判断しますが、使用するツールを明示するとより一貫した結果が得られます。

2. Copilot がブラウザーで実行する手順を確認します。
3. レポートを読み、すべてが期待どおり動作することを確認します。

## 要約と次のステップ

Playwright MCP サーバーを使って、Copilot CLI から実ブラウザーで機能を確認しました。

次は、スキルとブラウザーツールを専門ロールへ統合する[QA カスタムエージェントを作成][next-lesson]します。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
