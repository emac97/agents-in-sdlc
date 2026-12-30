---
title: "レッスン 7 - QA エージェントを作成して使用"
description: "Issue 要件、quality-checks スキル、Playwright MCP を組み合わせた QA カスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルで自動チェックを実行し、Playwright MCP でブラウザーのフィルタリング体験を確認しました。次はこれらの機能を明確な QA プロセスを持つカスタムエージェントへ統合します。

このレッスンでは、次のことを行います。

- カスタムエージェントが指示、スキル、MCP ツールと連携する仕組みを確認する。
- 再利用可能な品質保証プロファイルを作成して確認する。
- QA エージェントを選択し、フィルタリング Issue に対する結果をレビューする。

## QA プロファイルを作成

機能 PR を作成する前に、再利用可能な QA プロファイルを作成します。プロファイルには QA が実行するチェックと、その境界を定義します。

1. Codespace に戻り、フィルタリング会話が Interactive モードであることを確認します。
2. デフォルトエージェントに新しいカスタムエージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認

新しいエージェントを使用する前に、意図した QA ワークフローと境界が反映されていることを確認します。

1. `/diff` を入力して `.github/agents/qa.agent.md` を開きます。
2. フロントマターを確認します。`description` は必須で、`name` は省略できますが、表示名を明確にできます。
3. プロファイルの指示を読み、要件から開始し、リポジトリの指示に従い、`quality-checks` スキルと Playwright MCP を使用することを確認します。
4. 根拠を示して報告し、実装コードの変更前に確認し、コミットや PR 作成を行わないことを確認します。
5. 責任または境界が不足している場合は、続行前にデフォルトエージェントへ修正を依頼します。

## Issue に対して QA を実行

Copilot CLI はプロジェクトエージェントを会話開始時に読み込みます。プロファイル作成後に同じフィルタリング会話を再開し、QA を選択します。

1. 次のプロンプトでエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成直後は一覧に表示されない場合があります。コマンドで有効化できます。

2. QA エージェントにレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を開始します。
4. 完了後に提供されたレポートを確認します。

## 要約と次のステップ

再利用可能な専門ロールをワークフローへ追加し、結果をレビューしました。

次は、実装、スキル更新、QA プロファイル、テスト、検証レポートを[機能 PR に統合し、Agent Merge を使用][next-lesson]します。

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
