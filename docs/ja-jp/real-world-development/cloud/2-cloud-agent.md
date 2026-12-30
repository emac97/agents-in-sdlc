---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

GitHub Copilot cloud agent は、コード更新や機能追加などのタスクをバックグラウンドで自律的に実行します。完了時にはレビュー可能なドラフト PR を作成するため、開発者はより大きな作業へ集中できます。

この演習では、次のことを確認します。

- コード生成環境のカスタマイズ。
- 安全な操作。
- タスクを明確に定義する重要性。
- Issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys の技術的負債には、ドキュメント不足とゲーム詳細ページでの関連ゲーム表示があります。エクスポート関数へ TSDoc コメントを追加し、同じカテゴリの関連ゲームを表示する機能を作成します。

## Copilot cloud agent を利用

[GitHub Copilot cloud agent][copilot-agents]は、人間の開発者と同じようにバックグラウンドで作業します。[GitHub Issue の割り当て][assign-issue]を使うと、Copilot はドラフト PR を作成し、環境をセットアップし、タスクへ着手します。進行中または完了後のセッションを確認でき、レビュー対象が準備できると PR で通知します。

タスクを明確にスコープ設定してください。[ベストプラクティス][cloud-agent-best-practices]に従い、段階的に作業を依頼し、学習と調整を繰り返します。

## カスタム指示を確認

前の演習で追加した `.github/copilot-instructions.md` の影響を確認できるよう、リポジトリの Instruction files を読み取り専用で確認します。

- `.github/copilot-instructions.md` の **Code standards** を確認します。
- `.github/instructions/unit-tests.instructions.md` の `applyTo` フロントマターを確認します。

`Code lacks documentation` Issue を割り当てると、TSDoc コメント、TypeScript の規約、コメントヘッダーが PR に反映されることを確認します。

## cloud agent の開発環境

Cloud agent は環境で [GitHub Actions][github-actions]を使用します。`.github/workflows/copilot-setup-steps.yml` のセットアップワークフローで、Node.js、依存関係、ブラウザー、データベースなどを準備できます。

セットアップワークフローには、次のような処理が含まれます。

- Node.js と npm の依存関係をセットアップ。
- Playwright Chromium をインストール。
- データベースのマイグレーションとシードを実行。

## ドキュメント Issue を作成

1. GitHub でリポジトリを開きます。
2. **Issues** タブから **New issue** を選択します。
3. タイトルを `Code lacks documentation` にします。
4. 説明には、TSDoc コメントとドキュメント標準を追加する要件を記述します。
5. Issue を作成し、右側の **Assign to Copilot** を選択します。
6. **Assign** を選択します。

Copilot はセッションを作成し、環境をセットアップし、作業計画を作成します。数分後に PR タイトルが更新され、セッションを確認できます。

## 関連ゲームセクションを追加

デザインチームの依頼に基づき、ゲーム詳細ページへ関連ゲームを表示します。

1. Issue タブから新しい Issue を作成します。
2. タイトルを `Show related games on the game details page` にします。
3. 説明に次の要件を記載します。
   - 指定されたゲームと同じカテゴリのゲームを返し、そのゲーム自身は除外する `src/lib/` ヘルパーを追加する。
   - ゲーム詳細ページに **Related games** セクションを追加する。
   - 関連ゲームがない場合を処理する。
   - 新しいヘルパーのユニットテストを作成する。
   - PR 作成前にすべてのテストを実行する。

4. Issue を作成し、Copilot に割り当てます。

Copilot はバックグラウンドで作業するため、カスタムエージェントの作成へ進めます。

## 要約と次のステップ

Copilot cloud agent を使って、Issue の割り当て、非同期作業、ドラフト PR の作成を確認しました。次は[カスタムエージェントを作成して使用][next-lesson]します。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
