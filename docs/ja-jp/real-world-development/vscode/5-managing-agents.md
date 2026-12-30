---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタムエージェント][previous-lesson] |
|:--|

エージェントモードでは、Copilot がコードベースを調査し、変更を提案し、ファイルを編集し、コマンドを実行します。VS Code の Copilot Chat では、ツール呼び出しとファイル編集をリアルタイムで確認し、変更を個別に承認または却下し、フォローアップで作業を案内できます。

この演習では、アクセシビリティエージェントの作業を監視し、提案された編集をレビューし、高コントラストモードに加えてライトモードを追加するようセッションを案内します。

## Copilot の進捗を監視

1. 前の演習の Copilot Chat ビューへ戻ります。
2. エージェントがファイルを読み、編集し、コマンドを実行する過程を確認します。
3. ファイル編集の差分では、**Keep**で変更を採用、**Undo**で変更を元に戻します。
4. **Files changed** インジケーターで、セッション中に変更されたファイル全体を確認します。

> [!NOTE]
> ターミナルコマンドなどのツール呼び出しには許可が必要な場合があります。実行内容を確認してから承認してください。

エージェントの最終メッセージで、行った変更の概要を確認します。

## ライトモードを追加するよう案内

高コントラストモードが実装されたら、同じ会話へライトモードの追加を依頼します。

1. Copilot Chat に次のフォローアップを送信します。

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. エージェントが既存のコンテキストを維持しながら、ライトモードへ必要な変更を提案します。
3. 各差分を確認し、**Keep** または **Undo** を選択します。
4. 不要な方向へ進む場合は **Stop** を選択し、明確化のフォローアップを送信します。

> [!TIP]
> フォローアップを使うと、簡素化、UI の統合、キーボードショートカットの追加などを依頼できます。

## 作業セットをレビュー

コミット前に、エージェントが変更したファイルを確認します。

1. VS Code の **Source Control** ビューを開きます。
2. 変更された Astro コンポーネント、スタイル、テストを確認します。
3. 差分から ARIA 属性、キーボード操作、セマンティック HTML、ローカルストレージによる設定保持を確認します。
4. 問題がなければステージしてコミットします。

## 要約と次のステップ

エージェントモードで進行中のセッションを監視し、個別の編集を承認または却下し、フォローアップで作業を拡張しました。

次は、[アクセシビリティ作業を PR として公開][next-lesson]し、レビューします。

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
