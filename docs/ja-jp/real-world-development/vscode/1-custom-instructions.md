---
title: "演習 1 - カスタム指示（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使う場合、タスクを特定の方法で実行するためのコンテキストが重要です。[Instruction files][instruction-files]を使うと、Copilot のコード生成にガイダンスを提供できます。

この演習では、リポジトリのカスタム指示とパススコープ指示ファイルを確認し、現在の指示でフィルタリング用の publishers ヘルパーを生成し、新しいリポジトリ全体の標準を追加して同じプロンプトを再実行し、指示更新とフィルタリング基盤を `main` にコミットします。

> [!CAUTION]
> 生成コードは設定したすべての標準と完全には一致しない場合があります。ポイントは、指示更新後に動作がどのように変わる傾向を示すかです。

## プロジェクトの Instruction files を確認

リポジトリには `.github/copilot-instructions.md` と、タスクやファイル種類ごとの `*.instructions.md` が含まれています。

1. `.github/copilot-instructions.md` を開き、プロジェクト概要、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** を確認します。
2. `.github/instructions` フォルダーで、Astro、Drizzle、テスト向けの指示を確認します。
3. `.github/instructions/unit-tests.instructions.md` の `applyTo` がテスト対象を決めることを確認します。
4. `.github/instructions/drizzle.instructions.md` を確認し、他の指示ファイルや既存ファイルへの参照を確認します。

## 現在の指示でヘルパーを生成

1. `src/lib/publishers.ts` を開きます。
2. Copilot Chat のエージェントピッカーで **Agent** を選択します。
3. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Copilot がプロジェクトを調査し、ヘルパーとテストを更新するのを確認します。
5. 提案されたコードに TSDoc コメントとファイルヘッダーがないことを確認します。

## 新しいリポジトリ標準を追加

1. `.github/copilot-instructions.md` の **Code formatting requirements** セクションを探します。
2. 次の 2 行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. ファイルを保存します。

## 同じプロンプトを再実行

1. Copilot Chat で **New Chat** を選択し、バッファをクリアします。
2. `src/lib/publishers.ts` を開いたまま、同じプロンプトを再送します。
3. ファイル先頭に目的を説明するコメントブロックが追加され、関数に目的、引数、戻り値を示す TSDoc コメントが追加されることを確認します。

## 変更をコミットしてプッシュ

1. `git status` で変更を確認します。
2. 指示ファイル、ヘルパー、必要なテストをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージ

Copilot Chat を使って、バックログの Issue を検索し、現在のブランチから PR を作成し、マージします。

1. Copilot Chat のエージェントモードで、次のように依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

2. GitHub 操作の許可を確認します。
3. PR 作成後、次のプロンプトでマージし、ローカルを `main`へ戻します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

## 要約と次のステップ

Instruction files を確認し、新しいリポジトリ標準を追加し、Copilot Chat で変更の効果を確認しました。次は[エージェントモード][next-lesson]を使ってフィルタリング機能を作成します。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
