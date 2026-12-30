---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を開始する前に、環境を準備します。Tailspin Toys リポジトリのコピーを作成し、作業用の[Codespace][codespaces]を起動し、エディターで GitHub Copilot Chat が動作することを確認します。

## ラボリポジトリをセットアップ

1. [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. **Use this template** を選択し、**Create a new repository** を選択します。

   ![Use this template button](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの場合はメンターの指示に従います。それ以外の場合は、GitHub Copilot にアクセスできる Organization またはリポジトリを作成します。

   ![Input the repository template settings](../../../_images/ex0-repository-settings.png)

4. 後で参照するリポジトリパス（**organization-or-user-name/repository-name**）をメモします。

> [!NOTE]
> テンプレートからリポジトリを作成すると、バックログの GitHub Issue が自動作成されます。ワークショップ全体でこれらの Issue を使用します。

## Codespace を作成

1. 新しく作成したリポジトリへ移動します。
2. 緑色の **Code** ボタンを選択します。
3. **Codespaces** タブで **+** を選択して新しい Codespace を作成します。

   ![Create a new codespace](../../../_images/ex0-create-codespace.png)

## Copilot Chat とエージェントモードを使用

Copilot Chat エージェントモードには、GitHub Copilot Chat 拡張機能が必要です。Codespace では通常、すでにインストールされています。

> [!TIP]
> 拡張機能がない場合は、[Visual Studio Code Marketplace][copilot-chat-extension]から GitHub Copilot Chat をインストールします。

1. Codespace に戻ります。
2. Copilot Chat が右側に表示されていない場合は、上部の **Copilot Chat** アイコンを選択します。
3. 「Hello world」などのメッセージを入力し、Enter を押します。
4. 未認証の場合は GitHub アカウントへサインインします。

## 要約

ラボリポジトリと Codespace を作成し、Copilot Chat を使う準備ができました。

## 次のステップ

[演習 1 - カスタム指示][next-lesson]へ進み、Copilot のプロジェクト規約を設定します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
