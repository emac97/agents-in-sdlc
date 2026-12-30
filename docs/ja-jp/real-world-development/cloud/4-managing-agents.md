---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: 作業の反復 →][next-lesson] |
|:--|--:|

Cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。GitHub.com の[エージェントページ][agents-page]を使うと、進行中のタスク、実行内容、PR を確認できます。

このレッスンでは、エージェントページでタスクを監視し、進行中のセッションへ追加要件を送ります。

## シナリオ

高コントラストモードの作業中に、チームはライトモードの追加を決定しました。既存の作業へ追加要件を案内します。

## Cloud agent タスクを確認

1. [Copilot エージェントページ](https://github.com/copilot/agents)へ移動します。
2. 割り当て済みタスクの一覧を確認します。
3. タスクを選択し、リポジトリのチェックアウト、環境作成、MCP サーバー設定、タスク完了手順を確認します。
4. 右側の PR ペインで変更ファイルと PR を確認します。

> [!NOTE]
> Copilot の状態と選択したアプローチによって、表示される手順は変わります。

## Cloud agent を案内

1. 高コントラストモードに関するセッションを選択します。
2. セッションがセットアップを完了し、作業を開始するまで数分間確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. <kbd>Enter</kbd> を押します。
5. Copilot がプロンプトを認識し、作業へ追加要件を組み込むことを確認します。

## 要約と次のステップ

エージェントページを使ってタスクを監視し、進行中のセッションへ追加機能を案内しました。

次は、[Copilot が作成したプルリクエストを反復][next-lesson]します。

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
