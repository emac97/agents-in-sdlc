---
title: "レッスン 2 - 星評価を追加する: 小さな成果"
description: "Copilot CLI を使ってゲームカードに小さな変更を加え、転送されたブラウザーでレビューし、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したので、次にプロジェクトへ最初の変更を加えます。変更は小さくします。ゲームのデータには星評価がすでにありますが、ホームページのゲームカードには表示されていません。エージェントに表示を追加してもらい、変更をレビューし、最初のプルリクエストとしてマージします。

このレッスンでは、次のことを行います。

- 機能ブランチで Copilot に特定の会話を開始する。
- エージェントにプロジェクトへ小さな変更を依頼する。
- `/diff` を使って変更をレビューする。
- 転送されたブラウザーでアプリを実行し、変更を確認する。
- 最初のプルリクエストを作成してマージする。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、すでにゲーム詳細ページに表示されています。一方、ホームページのゲームカードにはタイトル、カテゴリ、発行元、説明だけが表示されています。ウォームアップとして、エージェントに既存の評価を各カードへ表示させます。これは初回セッションに適した、自己完結した小さな変更です。

## 会話のしくみ

**会話**は、タスクを Copilot CLI と進める場所です。Copilot app と異なり、通常の CLI 会話では専用の worktree を作成せず、ターミナルで現在チェックアウトしているリポジトリと Git ブランチを使用します。保存した会話に戻ることもできますが、ファイルとブランチはディスク上の通常の Git 状態として残ります。

会話には、プロンプトとエージェントの応答、プロジェクトを調査してファイルを編集するエージェントのツール操作、`/diff` で確認できる変更、という要素があります。

## 会話を開始して変更を依頼

新しい会話を開始し、機能の実装を依頼します。

1. Codespace に戻ります。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
3. Copilot を起動します。

   ```bash
   copilot --yolo
   ```

4. `/new` スラッシュコマンドを使用し、<kbd>Enter</kbd> を押して新しいセッションを開始します。
5. 次のプロンプトで変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot がプロジェクトを調査し、ゲーム詳細の表示に使用されるファイルを特定し、必要なコードを作成します。これで Copilot CLI を使った新機能の追加が完了します。

## 差分をレビュー

マージ前に、AI が生成した変更は小さくても必ずレビューしてください。

1. `/diff` を入力し、変更されたファイルをすべて確認します。
2. 評価が存在する場合は数値として表示され、`starRating` が `null` の場合は `No rating yet` と表示されることを確認します。
3. 両方の状態をテストがカバーしていることを確認します。
4. Copilot が実行したチェックの結果を確認し、失敗があれば修正を依頼します。
5. レビューが完了したら、<kbd>Esc</kbd> を押して差分画面を終了します。

> [!NOTE]
> Copilot を含む生成 AI は確率的で決定論的ではないため、生成されるコードは例と異なる場合があります。実装内容ではなく、期待どおりに動作するかを確認してください。

## 変更を確認

コードを読むだけでなく、変更が実際に動作することを確認します。Copilot にウェブサイトを起動し、Codespaces が転送するブラウザーで更新された UI を確認します。

1. 次のプロンプトでアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能と通知したら、**ブラウザーで開く**を選択します。
3. ゲームカードに 5 点満点の評価が表示されることを確認します。
4. Copilot に開発サーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初のプルリクエストを作成してマージ

機能を作成できたので、変更をプロジェクトへマージするプルリクエストを作成します。

1. デフォルトエージェントに変更のコミットを依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。Copilot CLI が既存のコミットをプッシュし、PR の URL を表示します。
3. Copilot CLI が表示した URL を、<kbd>Command</kbd>（Mac）または <kbd>Ctrl</kbd>（Windows/Linux）を押しながら選択して PR を開きます。
4. 変更されたファイルとチェックをレビューします。
5. 問題がなければ **Merge pull request** を選択し、マージを確定します。
6. Codespace に戻り、`/exit` で Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## 要約と次のステップ

GitHub Copilot CLI を使って最初の変更を公開できました。具体的には次のことを行いました。

- 機能ブランチで特定の Copilot 会話を開始した。
- エージェントにゲームカードの小さな変更を依頼した。
- `/diff` を使って変更をレビューした。
- 転送されたブラウザーで星評価を確認した。
- 最初のプルリクエストを作成してマージした。

次はフィルタリング Issue から開始し、[Plan モードと Autopilot モードを使って][next-lesson]、より大きな機能を作成します。

## リソース

- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
