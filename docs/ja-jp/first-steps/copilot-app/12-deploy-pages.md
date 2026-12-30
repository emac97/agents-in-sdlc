---
title: "レッスン 12 - GitHub Pagesでサイトを公開する"
description: "GitHub Copilot appを使って Pages ワークフローを設定し、プルリクエストをレビューし、公開中の Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz を公開し、一般に利用できるサイトとして提供します。Copilot はワークフローの準備と公開手順の案内を支援できますが、変更のレビューとサイト公開の確認は学習者の責任です。

このレッスンでは、次のことを行います。

- Copilot に GitHub Pages の公開設定を依頼する。
- マージ前にワークフローとプルリクエストをレビューする。
- 公開を確認し、公開されたサイトを検証する。

## シナリオ

Space Quiz はすでに GitHub リポジトリへ保存されていますが、利用者が試せる簡単な公開方法が必要です。単一ファイルのサイトを GitHub Pages で公開すると、サーバーやランタイム依存関係を追加せずに公開 URL で利用できます。

## Copilot に公開準備を依頼

> [!WARNING]
> プルリクエストの作成ではコードがコミットされ、プッシュされる場合があります。プロンプトを送信する前に承認設定と対象リポジトリを確認してください。**Approve all** を使用する場合は、個別の確認プロンプトが表示されない可能性があります。

Copilot app の `space-quiz` セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストをレビュー

1. リポジトリに README がない場合のみ追加されることを確認します。
2. ビルドと公開手順、トリガー、権限など、PR の変更をレビューします。
3. ワークフローが未マージのプルリクエストではなくデフォルトブランチから公開することを確認します。
4. 必要な修正を依頼し、更新された差分を確認します。マージを承認する前に、必須のプルリクエストチェックが通過するまで待ちます。

## マージと公開を承認

> [!WARNING]
> 次のプロンプトは、エージェントにレビュー済みプルリクエストのマージ、リポジトリの Pages 設定変更、サイト公開を承認します。レビューを完了し、リポジトリとプルリクエストを確認した後にだけ送信してください。承認設定によっては確認プロンプトなしで実行される場合があります。

`<PR_NUMBER>` をレビューしたプルリクエスト番号へ置き換えて、別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた space-quiz プルリクエスト、Build website、Upload artifact、Deploy to Pages のステップを含む GitHub Actions の Deploy website 実行、公開された yourname.github.io/space-quiz/ を示す 3 段階図。](../../../_images/first-steps-app-pages-deploy.svg)

## 公開を検証

1. GitHub Actions の公開実行を完了まで確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages を有効化できない、または PR をマージできない場合は、提示された手順に従ってください。公開が完了し、サイトが読み込まれるまでタスク完了とは扱わないでください。

## 要約と次のステップ

Space Quiz は公開サイトとして利用可能になりました。エージェントの報告だけでなく、自分で公開を確認しました。[レッスン 13: レビューと次のステップ][next-lesson]へ進んでください。

[next-lesson]: ../13-review/
