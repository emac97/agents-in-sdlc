---
title: "演習 1 - カスタム指示（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使う場合、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に伝えるべき背景情報がある場合は、その情報へアクセスできるようにします。[Instruction files][instruction-files]でガイダンスを提供し、Copilot に「何を」実行するかだけでなく「どのように」実行するかを伝えます。

この演習では、リポジトリのカスタム指示とパススコープ指示ファイルを使って、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準を Copilot に提供する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code や CLI と異なり、Copilot cloud agent は GitHub Issue 上で非同期に作業するため、before/after プロンプトをリアルタイムで比較するのは難しいです。指示ファイルの影響は、後で cloud agent が作成したプルリクエストをレビューしたときに確認できます。

## Instruction files

Tailspin Toys には開発実践に関するガイドラインがあります。

- データレイヤーには常にユニットテストが必要です。
- UI はダークモードとモダンな外観にします。
- TSDoc コメントとしてコードにドキュメントを追加します。
- ファイルの先頭に目的を説明するコメントブロックを追加します。

Instruction files を使うことで、これらの方針に沿った作業に必要な情報を提供します。

## プロジェクトのカスタム指示を確認

エディターまたは GitHub Web UI で次のファイルを開きます。

1. `.github/copilot-instructions.md` を開き、プロジェクト概要と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。
2. `.github/instructions` フォルダーで、Astro、Drizzle、テスト向けの指示ファイルを確認します。
3. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が指示の適用範囲を決めることを確認します。
4. `.github/instructions/drizzle.instructions.md` を確認し、複数の Instruction files とプロジェクトファイルへ参照できる仕組みを理解します。

> [!NOTE]
> `.github/copilot-instructions.md` の **Code formatting requirements** はコーディング標準を示しますが、TSDoc コメントやファイルヘッダーはまだ必須になっていません。

## 新しいリポジトリ標準を追加

ドキュメントを TSDoc コメントとファイルヘッダーとしてコードに残すプロジェクト全体のルールを追加します。

1. カスタム指示用のブランチを作成します。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を開き、**Code formatting requirements** セクションへ次のルールを追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. ファイルを保存します。

## コミット、プッシュ、マージ

Cloud agent は Issue の対象ブランチから Instruction files を読み込みます。指示変更を `main` に反映する必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. GitHub で `custom-instructions-cloud` から `main` のプルリクエストを作成してマージします。

> [!TIP]
> このワークショップでは `main` へ直接コミットする方法でも構いませんが、ブランチを使うと実際のプロジェクトに近いフローになります。

## 要約と次のステップ

Instruction files から Copilot がコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。

次は[最初の Issue を Copilot cloud agent に割り当て][next-lesson]ます。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
