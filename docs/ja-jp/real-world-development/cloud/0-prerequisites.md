---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、環境を準備します。Tailspin Toys リポジトリのコピーを作成し、Instruction files の編集と cloud agent の成果レビューに使用する[Codespace][codespaces]を起動します。

## ラボリポジトリをセットアップ

作成したコード用のリポジトリを用意するため、[テンプレート][template-repository]からインスタンスを作成します。

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボリポジトリページで **Use this template** を選択し、**Create a new repository** を選択します。

   ![Use this template button](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントで参加する場合はメンターの指示に従います。それ以外の場合は、GitHub Copilot へアクセスできる Organization または個人リポジトリを作成します。

   ![Input the repository template settings](../../../_images/ex0-repository-settings.png)

4. 後で使用するリポジトリパス（**organization-or-user-name/repository-name**）をメモします。

## Codespace を作成

次に演習で使用する Codespace を作成します。[GitHub Codespaces][codespaces]はブラウザー上でコードの作成、実行、デバッグを行えるクラウド開発環境です。

1. 新しく作成したリポジトリへ移動します。
2. 緑色の **Code** ボタンを選択します。

   ![Select the Code button](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** を選択して新しい Codespace を作成します。

   ![Create a new codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> 後の演習で Codespace を使用します。今はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの[開発コンテナー][dev-containers]で実行できるよう作成されています。いずれも必要な前提環境を用意します。ローカルで実行する場合は、リポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選択します。

## 要約

ラボリポジトリのコピーと Codespace を作成し、Copilot cloud agent と連携する準備ができました。

## 次のステップ

cloud agent が参照するカスタム指示を追加します。[演習 1 - カスタム指示][next-lesson]へ進んでください。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
