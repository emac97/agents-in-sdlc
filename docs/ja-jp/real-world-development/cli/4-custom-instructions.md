---
title: "レッスン 4 - カスタム指示で Copilot を案内する"
description: "リポジトリの指示を確認し、ドキュメント標準を追加してフィルタリングコードへ適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使う場合、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合、そのガイダンスを Copilot が参照できる状態にします。[Instruction files][instruction-files] は、必要なコードだけでなく、コードをどのように構成すべきかを示します。フィルタリングを作成した後、Copilot が使用した指示を確認し、ドキュメント標準を追加してコードへ適用します。

このレッスンでは、次のことを行います。

- リポジトリの指示とパススコープ指示ファイルがエージェントへ届く仕組みを確認する。
- コーディング標準に従うよう指示ファイルを更新する。
- 指示ファイルがコードへ与える影響を確認する。

## シナリオ

Tailspin Toys には、開発手順に関するガイドラインがあります。

- コメントはコードの反復ではなく、意図と重要でない決定を説明する。
- `db/` と `src/lib/` のエクスポート関数には、目的、引数、戻り値を示す TSDoc/JSDoc を記述し、該当する場合は注入可能な `db` 引数も文書化する。
- 再利用可能な Astro コンポーネントには `Props` の契約を記述し、関連コードの変更時にはコメントを最新に保つ。
- 既存のフォーマットと lint ガイドを維持する。

Instruction files を使うことで、Copilot がこれらの方針に沿った作業を行える情報を提供します。

## Instruction files

カスタム指示を使うと、コーディングスタイルや要件を Copilot に伝えられます。リポジトリ全体の指示と、特定のファイルやタスク向けの指示があります。

- `.github/copilot-instructions.md`: リポジトリへのほぼすべてのリクエストで Copilot に送られる、単一の指示ファイルです。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種類、タスク向けのガイドラインです。

> [!NOTE]
> Instruction formats とサポート状況は環境によって異なります。特定の形式を使用する前に、[カスタム指示のサポートリファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム指示を確認

スタータープロジェクトには Instruction files が含まれています。変更による影響を確認する前に、既存の内容を確認します。

1. Codespace に戻ります。
2. Codespaces エディター（ターミナルではなく）で `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイダンスを確認します。これらの指示は、このリポジトリでの Copilot のすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle、テストなどの指示ファイルを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が指示の適用対象を決める glob であることを確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、他の指示ファイルや既存プロジェクトファイルへの参照を確認します。

## チームのガイダンスに合わせて指示を更新

次に、新しく生成する TypeScript に TSDoc コメントを追加するよう、コアの `copilot-instructions.md` を更新します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを探します。
2. 最後の項目として、次の内容を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

保存するとファイルは自動的に更新されます。

## 更新したガイダンスを使用

Copilot CLI は会話開始時にリポジトリの指示を読み込みます。指示を保存したらフィルタリングの会話を終了して再開し、機能コンテキストを失わずに新しいガイダンスを適用します。

1. フィルタリング会話が開いている場合は `/exit` を入力します。
2. `game-filters-cli` ブランチのリポジトリルートから保存済み会話を再開します。

   ```bash
   copilot --resume
   ```

3. 更新したガイダンスの適用を Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントがコードを正確に説明していることを確認します。

## 要約と次のステップ

Instruction files から Copilot CLI がコンテキストを取得する仕組みを確認し、新しい標準を機能へ適用しました。

次は、[再利用可能な `quality-checks` スキルをカスタマイズして実行][next-lesson]し、lint とテストを一貫して実行します。

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
