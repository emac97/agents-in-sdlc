---
title: "演習 2 - Copilot エージェントモードで新機能を追加"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの変更では、複数ファイルの更新、テスト、デバッグ、見落としたファイルの修正などが必要になります。Copilot エージェントモードは、プロジェクト構造の調査、変更の実行、テスト、検出した問題の修正を自律的に支援します。

この演習では、エージェントモードがプロジェクトを調査して関連ファイルを特定し、UI とデータレイヤーをまたぐ機能を実装し、マージ前に生成された変更とテストをレビューする方法を学びます。

## シナリオ

ゲーム数が増えたため、ユーザーがカテゴリと発行元で絞り込めるようにします。前の演習で publishers ヘルパーを追加したため、残りのデータレイヤー、UI、テストをエージェントモードで完成させます。

## Tailspin Toys を起動

1. Codespace に戻り、`main` であることを確認します。
2. フィルタリング用ブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. アプリを起動します。

   ```bash
   npm run dev
   ```

4. ターミナルの `http://localhost:4321` または Codespaces の転送 URLを開きます。

## バックログを確認

1. Copilot Chat のエージェントピッカーで **Agent** を選択します。
2. モデルとして Claude Sonnet 4.5 を選択します。
3. 次のプロンプトを送信します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して Issue 一覧を取得します。
5. 生成された優先順位を確認します。

> [!CAUTION]
> モデルは確率的であるため、提案はワークショップと完全に一致しない場合があります。

## フィルタリングを実装

次の更新が必要です。

- `src/lib/` のフィルタリングロジック。
- フィルタリング動作のテスト。
- ゲーム一覧ページのフィルタリング UI。

1. Copilot Chat のコンテキスト、**Instructions**、**ui** を選択します。
2. **Agent** が選択されていることを確認します。
3. 次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

4. Copilot がプロジェクトを調査し、関連ファイルを特定して変更し、テストを実行する様子を確認します。
5. テスト実行の確認が表示されたら **Continue** を選択します。
6. 生成されたコードとテストに問題がないか確認します。
7. ブラウザーでフィルタリング機能を確認します。
8. 問題がない場合は Copilot Chat の **Keep** を選択します。

> [!CAUTION]
> Copilot を含む AI が生成したコードは、必ずマージ前にレビューしてください。

## 要約と次のステップ

エージェントモードで、プロジェクト調査、ファイル変更、テスト実行、フィルタリング機能の実装を確認しました。次は[Playwright MCP サーバーで機能をテスト][next-lesson]し、PR を作成します。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
